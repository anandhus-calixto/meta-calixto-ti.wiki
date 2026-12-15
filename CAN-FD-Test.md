CAN FD (CAN with Flexible Data-rate) is a faster version of the CAN bus. It carries up to 64 bytes per frame instead of 8, and can send the data part at a higher speed.

This page shows how to:
- Check the CAN controller without any wiring
- Send classic CAN and CAN FD frames between two devices
- Run a load test and check for errors

## 1. Requirements

   | Item | Details |
   | :--- | :--- |
   | Board | AM64x Optima running `calixto-default-image` or `calixto-default-image` |
   | Second device | Another AM64x Optima, a TI AM64x EVM, or a USB CAN FD adapter |
   | Wiring | Twisted pair cable for CAN_H and CAN_L, and a ground wire |
   | Termination | One 120 ohm resistor at each end of the bus |
   | Console | Serial console, 115200 8N1 |

>[!Important]
>
>CAN FD depends on the processor fitted. AM64x parts with feature code **E** or **F** support CAN FD. Parts with other feature codes, such as **D**, support classic CAN only. The feature code is part of the processor part number.

>The CAN interface is called `main_mcan0` on the Calixto image.

## 2. Check the image

```
which candump cansend cangen
ip link show main_mcan0
```

>Both commands should give a result without errors. If `main_mcan0` is missing, load the driver with `modprobe m_can_platform`.

## 3. Test without wiring (loopback)

>In loopback mode the controller receives its own frames. This checks the controller and the driver, but not the transceiver or the cable.

```
ip link set main_mcan0 down
ip link set main_mcan0 type can bitrate 500000 dbitrate 2000000 fd on loopback on
ip link set main_mcan0 up
candump main_mcan0 &
cansend main_mcan0 123##1.00112233445566778899AABBCCDDEEFF
```

>Expected: `candump` shows the frame with ID `123` and 16 bytes of data. It appears twice, once as sent and once as received.

>Turn loopback off before the next test:

```
killall candump
ip link set main_mcan0 down
ip link set main_mcan0 type can loopback off
```

## 4. Connect the two devices

```
   Device A                    Device B
  +--------+                  +--------+
  |  CAN_H |---+----------+---| CAN_H  |
  |        |  120        120  |        |
  |  CAN_L |---+----------+---| CAN_L  |
  |   GND  |------------------| GND    |
  +--------+                  +--------+
```

>With the power off, measure the resistance between CAN_H and CAN_L. It should be about **60 ohm**. If it is about 120 ohm, one resistor is missing. Some boards and adapters already have a resistor fitted.

## 5. Set the bit rates

>Run on both devices. Both must use exactly the same settings:

```
ip link set main_mcan0 down
ip link set main_mcan0 type can bitrate 1000000 dbitrate 5000000 fd on restart-ms 100
ip link set main_mcan0 up
ip -details link show main_mcan0
```

   | Setting | Meaning |
   | :--- | :--- |
   | `bitrate 1000000` | 1 Mbit/s for the start of the frame |
   | `dbitrate 5000000` | 5 Mbit/s for the data part |
   | `fd on` | Turns on CAN FD |
   | `restart-ms 100` | Restarts the controller 100 ms after a bus-off error |

>Expected: `state ERROR-ACTIVE (berr-counter tx 0 rx 0)`. This is the normal state, not an error.

>[!Note]
>
>For long cables, or if you see errors, start with `bitrate 500000 dbitrate 2000000`. On a part without CAN FD, use `bitrate 500000 fd off` and only the classic frames in section 6.

## 6. Send single frames

>On **Device B**, listen:

    candump -t a main_mcan0

>On **Device A**, send one frame of each type:

```
cansend main_mcan0 123#DEADBEEF
cansend main_mcan0 1F334455#1122334455667788
cansend main_mcan0 456##1.00112233445566778899AABBCCDDEEFF
```

   | Frame | Type |
   | :--- | :--- |
   | `123#...` | Classic CAN, 11-bit ID |
   | `1F334455#...` | Classic CAN, 29-bit ID |
   | `456##1...` | CAN FD, 16 bytes, data part at the higher speed |

>In `cansend`, one `#` is a classic frame and `##` is a CAN FD frame. The `1` after `##` selects the higher speed for the data.

>Expected: Device B shows all three frames with the same ID and data. Then swap the devices and repeat, to test the other direction.

## 7. Load test

>On **Device B**, note the `RX` packet count, then listen:

```
ip -s link show main_mcan0
timeout 30 candump main_mcan0 > /tmp/can.txt &
```

>On **Device A**, send 10,000 CAN FD frames of 64 bytes as fast as possible:

    cangen main_mcan0 -f -b -L 64 -g 0 -p 10 -n 10000 -I i -D i

>After the 30 seconds, check on both devices:

    ip -s -details link show main_mcan0

>Expected:
>- The `RX` packet count on Device B has gone up by 10,000.
>- `errors` and `dropped` are 0 on both devices.
>- The state is still `ERROR-ACTIVE (berr-counter tx 0 rx 0)`.

>Repeat in the other direction.

>[!Note]
>
>Keep `-p 10` in the command. Without it, `cangen` stops with `No buffer space available` when the send queue is full. This is not a bus error.

## 8. Reference results

>Measured between an AM64x Optima (AM6442, feature code F) and a TI AM64x EVM, with kernel 6.18.38, at 1 Mbit/s and 5 Mbit/s.

   | Test | Result |
   | :--- | :--- |
   | Classic CAN, 11-bit and 29-bit ID, both directions | Pass |
   | CAN FD, 16 and 64 bytes, both directions | Pass |
   | 10,000 frames of 64 bytes, Optima to EVM, 1 ms apart | 10,000 received, 0 errors |
   | 10,000 frames of 64 bytes, EVM to Optima, without a gap | 10,000 received in 1.6 s, 0 errors |

## 9. Troubleshooting

   | Problem | Check |
   | :--- | :--- |
   | Nothing is received and the `tx` error counter goes up | No other device is answering. Check the wiring, the ground, and that the second device is up |
   | Classic frames work but CAN FD frames fail | Both devices use the same `dbitrate` and `fd on`, and the processor supports CAN FD |
   | Errors only at high speed | Termination (60 ohm), cable length and quality. Try a lower `dbitrate` |
   | State is `BUS-OFF` | CAN_H and CAN_L are swapped or shorted, or the bit rates are different |
   | `Device or resource busy` when changing settings | Run `ip link set main_mcan0 down` first |

## 10. Reference

- [Linux kernel: SocketCAN](https://docs.kernel.org/networking/can.html)
- [can-utils](https://github.com/linux-can/can-utils)

Back to [[Industrial Protocol Validation]]