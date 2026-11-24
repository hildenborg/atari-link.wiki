# Troubleshooting

## LED
The LED on the Pico shows the state of the device.

| LED                                                                             | Meaning                                      |
| ------------------------------------------------------------------------------- | -------------------------------------------- |
| Even blinking, 1/4 second on and 1/4 second off                                 | Running, but not connected to a PC           |
| Even blinking, 1 second on and 1 second off                                     | Running and connected to a PC                |
| Even blinking, 2.5 seconds on and 2.5 seconds off                               | Running, PC is sleeping                      |
| Five short blinks, pause, repeat                                                | Can not read the SD-Card                     |
| One longer blink followed by three short, pause, repeat                          | Error in "config.txt"                        |
| Never lit                                                                       | No power or no firmware                      |

After a SD-Card or "config.txt" error, the device does not continue: there is no USB drive, no serial port and no drive on the Atari. Correct the problem and reconnect USB.

## SD-Card error
* Is the card inserted all the way?
* Is it formatted as FAT32 or exFAT, with a partition table the way cards are normally formatted?
* Try another card. Not all cards work well in SPI mode.
* On a new build, check the soldering of the SD Mod pin header.
* Was the card inserted after USB was connected? Reconnect USB.

## Error in config.txt
Go through the [format rules](Configuration#format-rules). The usual causes are a missing tab before a setting, a space before a colon, an empty value, a misspelled name, too many drives, or an editor that saved the file with a BOM.  
You can also rename the file and restart. The device creates a new one to compare with.

## The Atari does not see any drive
* Is the LED blinking evenly? If not, see above.
* Does another ACSI device have the same id? Change `AcsiId:`.
* Is the image name in "config.txt" exactly the same as the file? A drive with a missing image is skipped without any error.
* Was the device started before the Atari? Connect USB, wait for the LED, then reset the Atari.
* Does the first drive have a hard disk driver installed? Without one, TOS does not use hard disks. EmuTos has a driver built in.
* Look for bad solder joints on the ACSI pins and on U2 and U5, and that U2 and U5 have not switched places.

## The Atari sees C: but not D:
* Install the drive on the desktop, see [getting started](GettingStarted).
* Old drivers may only look at the first device id's or stop at the first unused id. Keep the drives on consecutive id's starting at 0.

## The PC does not see any drive
* Try another USB cable. Many cables are only for charging.
* Is `USB:` correctly written, in upper case, and not INVISIBLE?
* Was the drive ejected? Reconnect USB.
* Is the image partitioned and formatted? See [disk images](DiskImages).
* On Windows, see [Windows issues](ProblemsSolutions#windows-issues). Never accept an offer to format the drive.

## New files are not seen
* On the Atari: run `sync` on the PC, then press Esc in the window on the Atari.
* On the PC: reconnect USB with the Atari off.

## Files are corrupted
* Are both `Acsi:` and `USB:` WRITEABLE? Do not do that, see [sharing](DiskImages#sharing).
* Was something disconnected or reset while writing?
* Restore the image from a backup or from the release. Keep a copy of your images on the PC.
* Windows makes a "System Volume Information" folder on drives it can write to. Make an empty file with that name to prevent this.

## Write protected
The Atari can not write to a drive with `Acsi: READABLE`. This is intended for the development drive. Let the program you debug save to C: instead.

## Serial port or gdb does not work
* Is `Baud:` the same as the speed of gdbserver (19200)? If `Baud:` is missing in the config, firmware up to and including Release2 uses 9600.
* Is the cable straight? A null modem cable does not work.
* Is it in the modem port, and not the printer port? On computers with more than one serial port, use Modem 1.
* Is another program using the port? On Linux, ModemManager may open new serial ports for a while.
* "Permission denied" on Linux: see [serial port](SerialPort).
* Is it firmware with serial log enabled? Use the released firmware.
* Restart gdbserver if the connection was broken in the middle of a session.
* Use `--debug-remote` on gdbserver to see if anything is received.

## Breakpoints or source lines are wrong
The program on the Atari is not the one gdb has symbols for. Build, copy, `sync` and start the session again.

## Reporting a problem
Make an [issue](https://github.com/hildenborg/atari-link/issues) with: Atari model and TOS version, hard disk driver, PC system, firmware release, your "config.txt" and what the LED does. A [serial log](Firmware#logging) is helpful for ACSI problems.
