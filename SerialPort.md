# Serial port
The device works as a USB to RS-232 adapter with built in null modem. No driver is needed on Linux, macOS or Windows 10 and later.

| System  | Typical port name                                         |
| ------- | --------------------------------------------------------- |
| Linux   | `/dev/ttyACM0`                                            |
| macOS   | `/dev/cu.usbmodem...`                                     |
| Windows | `COM` and a number, see Device Manager                    |

On Linux, your user usually needs to be in the "dialout" group: `sudo usermod -aG dialout $USER`, then log out and in again.

## Settings
* Speed, stop bits and parity are set in "config.txt" ([Com](Configuration#com)). It is always 8 data bits.
* **The speed selected in the PC program has no effect.** Change "config.txt" and restart the device instead.
* RTS/CTS hardware flow control is always on. The Atari program must use it too.
* Data is only transferred when a program on the PC has opened the port.

The speed must be the same in "config.txt" and on the Atari. Gdbserver uses 19200 by default, which is the fastest TOS can set. It can be changed with `--baud=`:
```
gdbsrv.ttp --baud=9600 --multi hello.prg
```

## Testing the port
1. Start a terminal program on the Atari and set it to the speed in "config.txt", 8 bits, no parity, 1 stop bit and RTS/CTS.
2. On the PC, open the port, for example: `picocom /dev/ttyACM0`
3. Characters typed on one side should appear on the other.

Close the PC program before starting gdb. Only one program can use the port at a time.

## Cable
The port on the PCB is already null modem connected. Use a **straight** cable between it and the Atari, not a null modem cable. See [alternative RS-232](BuildHardware#alternative-rs-232) for the pins.

The serial port works as soon as the firmware is running with a valid "config.txt". The ACSI port does not have to be connected for it, but a SD-Card is always needed.
