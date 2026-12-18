# Testing HSR on AM64x Optima

HSR (High-availability Seamless Redundancy, IEC 62439-3) connects devices in a ring. Every frame is sent both ways around the ring and the receiver drops the duplicate, so a single cable failure does not lose any data.

This page shows how to:
- Create an HSR ring between two AM64x Optima boards
- Pull a cable and check that no data is lost
- Run HSR in software, and with hardware offload on the PRU-ICSSG

## 1. Requirements

   | Item | Details |
   | :--- | :--- |
   | Boards | 2 x AM64x Optima, running `calixto-default-image` |
   | Cables | 2 x Ethernet cables (Cat5 or above) |
   | Console | Serial console of both boards, 115200 8N1 |
   | Ports | `eth1` and `eth2` (PRU-ICSSG) |

>The two boards are called **Board A** and **Board B** below.

   | Board | HSR address |
   | :--- | :--- |
   | Board A | `192.168.20.1` |
   | Board B | `192.168.20.2` |

>[!Note]
>
>Use a subnet that is not already in use on `eth0`.

## 2. Connect the boards

```
   Board A                Board B
  +--------+             +--------+
  |   eth1 |-------------| eth1   |
  |        |             |        |
  |   eth2 |-------------| eth2   |
  +--------+             +--------+
```

>[!Important]
>
>Do not connect either port to an ordinary switch. All ports in the ring must belong to HSR devices.

>For a ring with three or more boards, connect `eth2` of each board to `eth1` of the next board, and `eth2` of the last board back to `eth1` of the first. Give each board its own address.

## 3. Check the image

>Run on both boards. Check the HSR driver:

    modprobe hsr && echo OK

>Check the HSR firmware. This is only needed for hardware offload (section 6):

    ls /lib/firmware/ti-pruss/ | grep -c pruhsr

>The result should be `6` or more. If it is `0`, add the firmware to **conf/local.conf** and rebuild the image:

    IMAGE_INSTALL:append = " pruhsr-fw"

## 4. Create the HSR interface

>Run on both boards.

```
ip link set eth1 down
ip link set eth2 down
MAC=$(cat /sys/class/net/eth1/address)
ip link set dev eth2 address $MAC
ip link add name hsr0 type hsr slave1 eth1 slave2 eth2 supervision 45 version 1
```

>Both ports of one board must use the same MAC address, which is why `eth2` takes the address of `eth1`.

>Set the address. On **Board A**:

    ip addr add 192.168.20.1/24 dev hsr0

>On **Board B**:

    ip addr add 192.168.20.2/24 dev hsr0

>Then on both boards:

```
ip link set hsr0 up
ip link set eth1 up
ip link set eth2 up
```

>[!Note]
>
>Set the IP address on `hsr0` only, not on `eth1` or `eth2`.

## 5. Test HSR in software

### 5.1 Check the connection

>On Board A:

    ping -c 5 192.168.20.2

>Expected: `0% packet loss`.

### 5.2 Check that the boards see each other

```
mount | grep -q debugfs || mount -t debugfs none /sys/kernel/debug
cat /sys/kernel/debug/hsr/hsr0/node_table
```

>Expected: one line with the MAC address of the other board, and `1` in the `DAN-H` column. Example:

```
Node Table entries for (HSR) device
MAC-Address-A,    MAC-Address-B,    time_in[A], time_in[B], Address-B port, DAN-H
02:00:00:00:00:02 00:00:00:00:00:00   ffff1954,   ffff1954,              0,     1
```

### 5.3 Pull a cable

>On Board A, start a fast ping:

    ping -i 0.01 -w 60 192.168.20.2 | awk '/icmp_seq/ {n++; split($5,a,"="); if (n%100==0) {print "sent", a[2], "received", n; fflush()}} /packet loss|rtt/'

>This sends a ping every 10 ms for 60 seconds and prints one line per second. If no data is lost, `sent` and `received` stay equal. The summary at the end shows the total loss.

>While it runs:
>1. Unplug the `eth2` cable, wait 10 seconds, and plug it back in.
>2. Wait until the console shows `eth2: Link is Up`, then wait 5 more seconds.
>3. Unplug the `eth1` cable, wait 10 seconds, and plug it back in.

>Start step 1 right after the ping starts, so both cable pulls fit in the 60 seconds.

>[!Important]
>
>Unplug only one cable at a time. HSR protects against one break in the ring, not two.

>Expected: `0% packet loss`.

### 5.4 Measure the speed

>On Board B:

    iperf3 -s

>On Board A:

    iperf3 -c 192.168.20.2 -t 20

>Run `top` in a second terminal on Board A to see the CPU load, and note it to compare with section 6.

## 6. Test HSR with hardware offload

>With offload, the PRU-ICSSG forwards frames, removes duplicates and handles the HSR tags instead of the CPU.

>Run all steps in this section on **Board A** only. Board B keeps running HSR in software from section 4. Do not change it.

>[!Note]
>
>Offload was tested on a board with the AM6442. Boards with the AM6422 were tested with HSR in software.

### 6.1 Remove the HSR interface

```
ip link set hsr0 down
ip link del hsr0
ip link set eth1 down
ip link set eth2 down
```

### 6.2 Turn on offload

>The ports must be down for this step.

```
ethtool -K eth1 hsr-fwd-offload on hsr-dup-offload on hsr-tag-ins-offload on hsr-tag-rm-offload on
ethtool -K eth2 hsr-fwd-offload on hsr-dup-offload on hsr-tag-ins-offload on hsr-tag-rm-offload on
```

>Check both ports:

```
ethtool -k eth1 | grep hsr
ethtool -k eth2 | grep hsr
```

>Expected: all four `hsr-` lines show `on` for each port.

### 6.3 Create the HSR interface again

```
MAC=$(cat /sys/class/net/eth1/address)
ip link set dev eth2 address $MAC
ip link add name hsr0 type hsr slave1 eth1 slave2 eth2 supervision 45 version 1
ip addr add 192.168.20.1/24 dev hsr0
ip link set hsr0 up
ip link set eth1 up
ip link set eth2 up
```

>Wait until the console shows `eth1: Link is Up` and `eth2: Link is Up`.

### 6.4 Check the HSR firmware

    dmesg | grep pruhsr

>Expected: lines with `Booting fw image ti-pruss/am64x-sr2-...-pruhsr-fw.elf`.

>If there are no `pruhsr` lines, offload is not active. Go back to 6.1.

### 6.5 Check the connection and pull a cable

>On Board A:

    ping -c 5 192.168.20.2

>Expected: `0% packet loss`. Then start the fast ping:

    ping -i 0.01 -w 60 192.168.20.2 | awk '/icmp_seq/ {n++; split($5,a,"="); if (n%100==0) {print "sent", a[2], "received", n; fflush()}} /packet loss|rtt/'

>This sends a ping every 10 ms for 60 seconds and prints one line per second. If no data is lost, `sent` and `received` stay equal. The summary at the end shows the total loss.

>While it runs, pull the cables one at a time as in 5.3.

>Expected: `0% packet loss`.

>[!Note]
>
>With offload on, the node table (5.2) was empty in our test although HSR worked correctly. Use the ping and cable tests instead.

### 6.6 Measure the speed

>On Board B:

    iperf3 -s

>On Board A, with `top` running in a second terminal:

    iperf3 -c 192.168.20.2 -t 20

>Compare the CPU load with the result from 5.4.

## 7. Reference results

>Measured between two AM64x Optima boards with kernel 6.18.38. In the offload test, offload was on for Board A only.

   | Test | Software | Offload (Board A) |
   | :--- | :--- | :--- |
   | CPU load on Board A during iperf3 | about 67% | about 41% |
   | Cable pull, ping every 10 ms | 0% loss | 0% loss |
   | Longest ping time | 1.07 ms | 0.65 ms |
   | iperf3, Board A to Board B | 319 to 322 Mbit/s | 322 Mbit/s |

>Offload lowers the CPU load on Board A. The speed stays about the same because Board B still runs HSR in software and limits the speed.

## 8. Return to normal Ethernet

>Run on both boards.

```
ip link set hsr0 down
ip link del hsr0
ip link set eth1 down
ip link set eth2 down
ethtool -K eth1 hsr-fwd-offload off hsr-dup-offload off hsr-tag-ins-offload off hsr-tag-rm-offload off
ethtool -K eth2 hsr-fwd-offload off hsr-dup-offload off hsr-tag-ins-offload off hsr-tag-rm-offload off
```

>`eth2` still has the MAC address of `eth1` after this. Reboot the board to restore it. None of the settings on this page are saved, so a reboot alone also returns the board to normal Ethernet.

## 9. Troubleshooting

   | Problem | Check |
   | :--- | :--- |
   | `Unknown device type` when creating `hsr0` | The `hsr` driver is missing. Run `modprobe hsr` |
   | No ping reply | Both links are up (`ip link`), each board has its own address, and the address is on `hsr0` |
   | Data is lost when one cable is pulled | The other cable or port is faulty. Test with each cable on its own |
   | Offload shows `on` but the log has no `pruhsr` line | `hsr0` was not created again after offload was turned on. Repeat section 6 from 6.1 |
   | Ports do not come up with offload | The `pruhsr` firmware is missing (section 3). See `dmesg` |

## 10. Reference

- [TI Processor SDK AM64x: HSR Offload](https://software-dl.ti.com/processor-sdk-linux/esd/AM64X/latest/exports/docs/linux/Foundational_Components/Kernel/Kernel_Drivers/Network/HSR_Offload.html)

Go Back to [HOME](https://github.com/eaglelinuxplatform/meta-calixto-ti/wiki)