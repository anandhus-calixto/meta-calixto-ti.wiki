PRP (Parallel Redundancy Protocol, IEC 62439-3) connects each device to two separate networks, **LAN A** and **LAN B**. Every frame is sent on both networks and the receiver drops the duplicate, so a failure of one network does not lose any data.

This page shows how to:
- Create a PRP connection between two AM64x Optima boards
- Disconnect one network and check that no data is lost
- Run PRP in software, and with hardware offload on the PRU-ICSSG

### PRP or HSR?

   | | PRP | HSR |
   | :--- | :--- | :--- |
   | Network layout | Two separate networks | One ring |
   | Ordinary switches | Yes, one set for each LAN | No |
   | Devices forward frames for others | No | Yes |

## 1. Requirements

   | Item | Details |
   | :--- | :--- |
   | Boards | 2 x AM64x Optima, running the `calixto-default-image` |
   | Cables | 2 x Ethernet cables (Cat5 or Above), or 4 when using switches |
   | Switches | Optional: 2 x ordinary Gigabit switches |
   | Console | Serial console of both boards, 115200 8N1 |
   | Ports | `eth1` for LAN A, `eth2` for LAN B (PRU-ICSSG). `eth0` is not used |

>The two boards are called **Board A** and **Board B** below.

   | Board | PRP address |
   | :--- | :--- |
   | Board A | `192.168.30.1` |
   | Board B | `192.168.30.2` |

>[!Note]
>
>Use a subnet that is not already in use on `eth0`.

## 2. Connect the boards

### 2.1 Direct connection

>The simplest setup. Each cable is one LAN.

```
   Board A                 Board B
  +--------+    LAN A     +--------+
  |   eth1 |--------------| eth1   |
  |        |              |        |
  |   eth2 |--------------| eth2   |
  +--------+    LAN B     +--------+
```

### 2.2 With switches

```
   Board A                                Board B
  +--------+      +------------+         +--------+
  |   eth1 |------|  Switch A  |---------| eth1   |
  |        |      +------------+         |        |
  |        |      +------------+         |        |
  |   eth2 |------|  Switch B  |---------| eth2   |
  +--------+      +------------+         +--------+
```

>[!Important]
>
>Never connect LAN A and LAN B to each other, and do not swap `eth1` and `eth2` on one board.

## 3. Check the image

>Run on both boards. The Linux `hsr` driver also handles PRP:

    modprobe hsr && echo OK

>Check the PRP firmware. This is only needed for hardware offload (section 6):

    ls /lib/firmware/ti-pruss/ | grep -c "am64x.*pruprp"

>The result should be `6`. If it is `0`, add the firmware to **conf/local.conf** and rebuild the image:

    IMAGE_INSTALL:append = " pruprp-fw"

## 4. Create the PRP interface

>If HSR was tested before this, reboot both boards first.

>Run on both boards.

```
ip link set eth1 down
ip link set eth2 down
MAC=$(cat /sys/class/net/eth1/address)
ip link set dev eth2 address $MAC
ip link add name prp0 type hsr slave1 eth1 slave2 eth2 supervision 45 proto 1
```

>`type hsr` is correct here. `proto 1` at the end selects PRP. Both ports of one board must use the same MAC address, which is why `eth2` takes the address of `eth1`.

>Set the address. On **Board A**:

    ip addr add 192.168.30.1/24 dev prp0

>On **Board B**:

    ip addr add 192.168.30.2/24 dev prp0

>Then on both boards:

```
ip link set prp0 up
ip link set eth1 up
ip link set eth2 up
```

>[!Note]
>
>Set the IP address on `prp0` only, not on `eth1` or `eth2`.

## 5. Test PRP in software

### 5.1 Check the connection

>On Board A:

    ping -c 5 192.168.30.2

>Expected: `0% packet loss`.

### 5.2 Check that the boards see each other

```
mount | grep -q debugfs || mount -t debugfs none /sys/kernel/debug
cat /sys/kernel/debug/hsr/prp0/node_table
```

>Expected: one line with the MAC address of the other board, and `1` in the last column (`DAN-P`).

### 5.3 Disconnect one LAN

>On Board A, start a fast ping for 90 seconds:

    ping -i 0.01 -w 90 -q 192.168.30.2

>While it runs:
>1. Unplug the LAN B cable (`eth2`), wait 10 seconds, and plug it back in.
>2. Wait until the console shows `eth2: Link is Up`, then wait 10 more seconds.
>3. Unplug the LAN A cable (`eth1`), wait 10 seconds, and plug it back in.

>[!Important]
>
>Make sure the first LAN is fully back before unplugging the other one. If both are down at the same moment, even briefly, some loss is normal.

>Expected: `0% packet loss`. With switches, you can also turn off one switch instead of unplugging a cable.

### 5.4 Measure the speed

>On Board B:

    iperf3 -s

>On Board A:

    iperf3 -c 192.168.30.2 -t 20

>Run `top` in a second terminal on Board A to see the CPU load, and note it to compare with section 6.

## 6. Test PRP with hardware offload

>With offload, the PRU-ICSSG copies the frames to both LANs, removes duplicates and handles the PRP trailer, which lowers the CPU load.

>[!Note]
>
>Offload was tested on a board with the AM6442. Boards with the AM6422 were tested with PRP in software. One board can use offload while the other uses software.

>On the board that will use offload, remove the existing PRP interface:

```
ip link set prp0 down
ip link del prp0
ip link set eth1 down
ip link set eth2 down
```

>Turn on offload for both ports, while the ports are down. The options are named `hsr` but also apply to PRP:

```
ethtool -K eth1 hsr-fwd-offload on hsr-dup-offload on hsr-tag-ins-offload on hsr-tag-rm-offload on
ethtool -K eth2 hsr-fwd-offload on hsr-dup-offload on hsr-tag-ins-offload on hsr-tag-rm-offload on
```

>Create the interface again as in section 4, with the same address as before.

>Check that offload is on and that the PRP firmware is loaded:

```
ethtool -k eth1 | grep hsr
dmesg | grep pruprp
```

>Expected: all four `hsr-` lines show `on`, and the log shows `Booting fw image ti-pruss/am64x-sr2-...-pruprp-fw.elf`.

>Repeat the tests in 5.1, 5.3 and 5.4. An occasional duplicate reply (`+1 duplicates`) when a LAN comes back is not data loss.

## 7. Reference results

>Measured between two directly connected AM64x Optima boards with kernel 6.18.38. Offload was on for Board A only.

   | Test | Software | Offload (Board A) |
   | :--- | :--- | :--- |
   | LAN B, then LAN A disconnected, ping every 10 ms | 0% loss | 0% loss |
   | iperf3, Board A to Board B | 314 Mbit/s | 327 Mbit/s |
   | CPU load on Board A | about 67% | about 47% |

>The speed was similar in both tests because Board B was still running PRP in software.

## 8. Return to normal Ethernet

>None of the settings on this page are saved. Reboot both boards to return to normal Ethernet.

## 9. Troubleshooting

   | Problem | Check |
   | :--- | :--- |
   | `Unknown device type` when creating `prp0` | The `hsr` driver is missing. Run `modprobe hsr` |
   | No ping reply | Both links are up (`ip link`), each board has its own address, and the address is on `prp0` |
   | Boards do not see each other | Both boards use `proto 1`, and neither is still set up for HSR |
   | Data is lost when one LAN is disconnected | The other LAN is faulty. Test with each LAN on its own |
   | Offload shows `on` but the log has no `pruprp` line | Delete `prp0`, bring `eth1` and `eth2` down, and repeat section 6 in order |
   | Ports do not come up with offload | The `pruprp` firmware is missing (section 3). See `dmesg` |

## 10. Reference

- [TI Processor SDK AM64x: PRP Offload](https://software-dl.ti.com/processor-sdk-linux/esd/AM64X/latest/exports/docs/linux/Foundational_Components/Kernel/Kernel_Drivers/Network/PRP_Offload.html)

Back to [[Industrial Protocol Validation]]