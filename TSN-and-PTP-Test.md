TSN (Time-Sensitive Networking) is a set of Ethernet standards that makes important traffic arrive on time, even when the network is busy. PTP (Precision Time Protocol) keeps the clocks of all devices in step, which TSN scheduling depends on.

This page shows how to test the following between two AM64x Optima boards:

   | Feature | Standard | What it does |
   | :--- | :--- | :--- |
   | PTP | IEEE 1588 / 802.1AS | Synchronises the clocks of the two boards |
   | Scheduled traffic | IEEE 802.1Qbv (EST) | Gives each type of traffic its own time window |
   | Frame preemption | IEEE 802.1Qbu / 802.3br (IET) | Lets an urgent frame interrupt a large one |
   | Bandwidth shaping | IEEE 802.1Qav (CBS) | Limits each type of traffic to a set bandwidth |

### Which port supports what

   | Feature | `eth0` (CPSW) | `eth1`, `eth2` (PRU-ICSSG) |
   | :--- | :--- | :--- |
   | PTP | Yes | Yes |
   | Scheduled traffic (Qbv) | Yes | Yes, cycle time of 1 ms or more |
   | Frame preemption (Qbu) | Yes | Not recommended, see section 9 |
   | Bandwidth shaping (Qav) | Yes | No |

>This page uses `eth0`.

## 1. Requirements

   | Item | Details |
   | :--- | :--- |
   | Boards | 2 x AM64x Optima, running `calixto-default-image` |
   | Cable | 1 x Ethernet cable (Cat5 or above) |
   | Console | Serial console of both boards, 115200 8N1. Do not use SSH over `eth0`, because the tests restart this port |

>Connect `eth0` of both boards directly, without a switch:

```
   Board A                Board B
  +--------+             +--------+
  |   eth0 |-------------| eth0   |
  +--------+             +--------+
   PTP master             PTP slave
   Sends traffic          Receives traffic
```

## 2. Check the image

>Run on both boards:

    which ptp4l phc2sys tc ethtool iperf3

>All five paths should be shown. `calixto-base-image` does not include `ptp4l`, `phc2sys` and `tc`. To add them, put this line in **conf/local.conf** and rebuild the image:

    IMAGE_INSTALL:append = " linuxptp iproute2-tc"

>Check that the port has hardware timestamps:

    ethtool -T eth0

>Expected: `hardware-transmit`, `hardware-receive` and a PTP hardware clock number are listed.

## 3. Set the addresses

>On **Board A**:

```
ip addr flush dev eth0
ip addr add 192.168.10.1/24 dev eth0
ip link set eth0 up
```

>On **Board B**:

```
ip addr flush dev eth0
ip addr add 192.168.10.2/24 dev eth0
ip link set eth0 up
```

>Check from Board A:

    ping -c 3 192.168.10.2

>[!Important]
>
>Sections 4 to 7 are separate tests. Reboot both boards and repeat section 3 before each one, so that settings from one test do not affect the next.

## 4. PTP clock synchronisation

>On both boards, create the configuration file:

    printf "[global]\ntx_timestamp_timeout 400\n" > ptp.cfg

>On **Board A** (master):

    ptp4l -E -2 -H -i eth0 -l 6 -m -q -f ptp.cfg

>On **Board B** (slave):

    ptp4l -E -2 -H -i eth0 -s -l 6 -m -q -f ptp.cfg | tee ptp.log

>Board B should settle in less than 30 seconds. The `master offset` value is the difference between the two clocks in nanoseconds:

```
ptp4l[691.133]: master offset         12 s2 freq    +173 path delay       414
```

>`s2` means that Board B is following the master. The offset can still be large at first and settles within a few seconds. Expected: after that it stays within about ±50 ns.

>Let it run for two minutes, press `Ctrl+C` on Board B, and calculate the average error over the last 60 values:

```
grep "master offset" ptp.log | tail -60 | awk '{o=$4; a=(o<0?-o:o); if(a>m)m=a; s+=o*o; n++} END{print "RMS", sqrt(s/n), "ns, max", m, "ns"}'
```

>To test PTP on the PRU-ICSSG, connect `eth1` of both boards and use `-i eth1` instead.

## 5. Scheduled traffic (802.1Qbv)

>This test repeats a 500 us schedule with three time windows:

   | Window | Share | Traffic in this test |
   | :--- | :--- | :--- |
   | 125 us | 25% | Port 5001 and PTP (highest priority) |
   | 125 us | 25% | Port 5002 |
   | 250 us | 50% | Everything else, such as port 5003 |

### 5.1 Prepare the port

>On **Board A**:

```
ip link set dev eth0 down
ethtool -L eth0 tx 3
ethtool --set-priv-flags eth0 p0-rx-ptype-rrobin off
ip link set dev eth0 up
```

>On **Board B**:

```
iperf3 -s -p 5001 -D
iperf3 -s -p 5002 -D
iperf3 -s -p 5003 -D
```

### 5.2 Measure without a schedule

>On Board A, one after the other:

```
iperf3 -c 192.168.10.2 -p 5001 -t 10
iperf3 -c 192.168.10.2 -p 5002 -t 10
iperf3 -c 192.168.10.2 -p 5003 -t 10
```

>Expected: each one runs at about 800 to 940 Mbit/s.

### 5.3 Synchronise the clocks

>On both boards:

    printf "[global]\ntx_timestamp_timeout 400\n" > ptp.cfg

>On **Board A**:

```
ptp4l -E -2 -H -i eth0 -l 6 -m -q -f ptp.cfg > ptp.log 2>&1 &
phc2sys -s CLOCK_REALTIME -c eth0 -m -O 0 > phc2sys.log 2>&1 &
sleep 10
tail -2 phc2sys.log
```

>On **Board B**, after the 10 seconds:

    ptp4l -E -2 -H -i eth0 -s -l 6 -m -q -f ptp.cfg > ptp.log 2>&1 &

### 5.4 Start the schedule

>On Board A. The schedule starts two minutes after this command:

```
base=$(( ($(date +%s) + 120) * 1000000000 ))
tc qdisc replace dev eth0 parent root handle 100 taprio num_tc 3 \
  map 0 0 1 2 0 0 0 0 0 0 0 0 0 0 0 0 \
  queues 1@0 1@1 1@2 base-time $base \
  sched-entry S 4 125000 \
  sched-entry S 2 125000 \
  sched-entry S 1 250000 \
  flags 2
```

>Put each type of traffic in its window:

```
tc qdisc add dev eth0 clsact
tc filter add dev eth0 egress protocol ip prio 1 u32 match ip dport 5001 0xffff action skbedit priority 3
tc filter add dev eth0 egress protocol ip prio 1 u32 match ip dport 5002 0xffff action skbedit priority 2
tc filter add dev eth0 egress protocol 0x88f7 prio 2 u32 match u32 0 0 action skbedit priority 3
```

>[!Note]
>
>The last line puts PTP in the highest priority window. Without it, PTP can lose synchronisation when the network is busy.

### 5.5 Measure with the schedule

>Wait at least two minutes, then repeat the three `iperf3` commands from 5.2.

>Expected: about 25%, 25% and 50% of the line speed:

   | Port | Without schedule | With schedule |
   | :--- | :--- | :--- |
   | 5001 | 878 Mbit/s | 255 Mbit/s |
   | 5002 | 923 Mbit/s | 255 Mbit/s |
   | 5003 | 838 Mbit/s | 483 Mbit/s |

>On Board B, check that PTP is still locked:

    tail -3 ptp.log

## 6. Frame preemption (802.1Qbu)

>Both boards must have preemption turned on. They check each other when the link comes up, so run this on **both boards within a few seconds of each other**:

```
ip link set dev eth0 down
ethtool -L eth0 tx 2
ethtool --set-priv-flags eth0 p0-rx-ptype-rrobin off
ethtool --set-mm eth0 pmac-enabled on tx-enabled on verify-enabled on verify-time 128 tx-min-frag-size 124
ip link set dev eth0 up
```

>After 10 seconds, check on both boards:

    ethtool --show-mm eth0

>Expected: `TX active: on` and `Verification status: SUCCEEDED`. If not, run the block again on both boards.

>On **Board A**, make ping traffic urgent and all other traffic interruptible:

```
tc qdisc replace dev eth0 handle 100: parent root mqprio num_tc 2 \
  map 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 \
  queues 1@0 1@1 hw 1 mode dcb fp P E
tc qdisc add dev eth0 clsact
tc filter add dev eth0 egress protocol ip prio 1 u32 match ip protocol 1 0xff action skbedit priority 3
```

>On **Board B**:

    iperf3 -s -D

>On **Board A**, send both types of traffic together:

```
iperf3 -c 192.168.10.2 -t 20 > iperf.log &
sleep 3
ping -c 50 -i 0.2 -q 192.168.10.2
```

>When `iperf3` has finished, read the counters on both boards:

    ethtool -I --show-mm eth0

>Expected:
>- The ping shows `0% packet loss`.
>- `MACMergeFragCountTx` on Board A is above 0: frames were interrupted.
>- `MACMergeFrameAssOkCount` on Board B is above 0: they were put back together.
>- The error counters, such as `MACMergeFrameSmdErrorCount`, are 0.

>[!Important]
>
>Reboot both boards after this test. Turning preemption off with `ethtool` is not enough, and the boards can then fail to communicate.

## 7. Bandwidth shaping (802.1Qav)

>This test limits port 5001 to 106 Mbit/s and port 5002 to 212 Mbit/s. Other traffic is not limited.

>On **Board B**:

```
iperf3 -s -p 5001 -D
iperf3 -s -p 5002 -D
iperf3 -s -p 5003 -D
```

>On **Board A**:

```
ip link set dev eth0 down
ethtool -L eth0 tx 8
ethtool --set-priv-flags eth0 p0-rx-ptype-rrobin off
ip link set dev eth0 up
sleep 5
tc qdisc replace dev eth0 handle 100: parent root mqprio num_tc 3 \
  map 0 0 0 0 0 0 1 2 0 0 0 0 0 0 0 0 \
  queues 1@0 1@6 1@7 hw 0
echo 106 > /sys/class/net/eth0/queues/tx-7/tx_maxrate
echo 212 > /sys/class/net/eth0/queues/tx-6/tx_maxrate
tc qdisc add dev eth0 clsact
tc filter add dev eth0 egress protocol ip prio 1 u32 match ip dport 5001 0xffff action skbedit priority 7
tc filter add dev eth0 egress protocol ip prio 1 u32 match ip dport 5002 0xffff action skbedit priority 6
```

>Then, one after the other:

```
iperf3 -c 192.168.10.2 -p 5001 -t 10
iperf3 -c 192.168.10.2 -p 5002 -t 10
iperf3 -c 192.168.10.2 -p 5003 -t 10
```

>Expected: port 5001 stays just below 106 Mbit/s, port 5002 stays just below 212 Mbit/s, and port 5003 is not limited. `iperf3` shows slightly less than the limit because it does not count the frame headers.

## 8. Reference results

>Measured between two directly connected AM64x Optima boards with kernel 6.18.38.

   | Test | Port | Result |
   | :--- | :--- | :--- |
   | PTP | `eth0` | 9.3 ns RMS, max 22 ns, locked in 7 s |
   | PTP | `eth1` | 15.6 ns RMS, max 34 ns, locked in 20 s |
   | PTP during the Qbv test | `eth0` | 19.6 ns RMS, max 44 ns |
   | Scheduled traffic (Qbv) | `eth0` | 255 / 255 / 483 Mbit/s for 25 / 25 / 50% |
   | Frame preemption (Qbu) | `eth0` | 49 fragments sent, 49 reassembled, 0 errors, 918 Mbit/s |
   | Bandwidth shaping (Qav) | `eth0` | 99.8 Mbit/s (limit 106), 199 Mbit/s (limit 212) |

## 9. Known limits on `eth1` and `eth2`

>- **Frame preemption:** interrupted frames were not put back together correctly in our test, which caused data loss. Use `eth0` for this feature.
>- **Scheduled traffic:** the shortest cycle time is 1 ms. To change a schedule, delete it first with `tc qdisc del dev eth1 root` and then add the new one.

## 10. Troubleshooting

   | Problem | Check |
   | :--- | :--- |
   | `ptp4l` does not lock | Both boards use the same port and cable, and the link is up |
   | `timed out while polling for tx timestamp` | `ptp.cfg` is used. During the Qbv test, the PTP filter (the `0x88f7` line) is set |
   | Large clock offset on Board B after starting `phc2sys` | Stop `ptp4l` on Board B with `killall ptp4l` and start it again |
   | Speed does not change after starting the schedule | Wait for the two minutes to pass. Check with `tc qdisc show dev eth0` |
   | `ethtool -L` gives an error | Bring the port down first, and remove old settings with `tc qdisc del dev eth0 root` |
   | Verification is not `SUCCEEDED` | Repeat the first block of section 6 on both boards at nearly the same time |

## 11. Reference

- [TI Processor SDK AM64x: PTP](https://software-dl.ti.com/processor-sdk-linux/esd/AM64X/latest/exports/docs/linux/Foundational_Components/Kernel/Kernel_Drivers/Network/CPSW-PTP.html)
- [TI Processor SDK AM64x: Scheduled traffic (EST)](https://software-dl.ti.com/processor-sdk-linux/esd/AM64X/latest/exports/docs/linux/Foundational_Components/Kernel/Kernel_Drivers/Network/CPSW-EST.html)
- [TI Processor SDK AM64x: Frame preemption (IET)](https://software-dl.ti.com/processor-sdk-linux/esd/AM64X/latest/exports/docs/linux/Foundational_Components/Kernel/Kernel_Drivers/Network/CPSW-IET.html)
- [TI Processor SDK AM64x: Bandwidth shaping (CBS)](https://software-dl.ti.com/processor-sdk-linux/esd/AM64X/latest/exports/docs/linux/Foundational_Components/Kernel/Kernel_Drivers/Network/CPSW-CBS.html)

Back to [[Industrial Protocol Validation]]