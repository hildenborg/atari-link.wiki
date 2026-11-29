# Atari-link:
The purpose of Atari-Link is to give developers using [m68k-atari-dev toolchain](https://github.com/hildenborg/m68k-atari-dev) the possibillity of developing for real Atari computers the same way they are used to target the Hatari emulator.  
If you aren't a developer and only want a ACSI SD-Card hard disk emulator, then there are many other options with better support.  

## Project goals:
* Must work on any Atari ST/TT computer.
* Must work on any TOS version.
* No driver or software needed on Atari or PC.
* Must provide serial communication between Atari and PC.
* Must provide fast file transfers between Atari and PC.
* Hardware should be "easy" to build.

The solution is a device that connects to the Atari RS-232 port, the ACSI port and the PC USB port.  
This may sound simple, but it is filled with potential problems. There is a page describing [problems and solutions](ProblemsSolutions) if you want to know more.  

## How it fits together:
```
              +--------------------+
   PC  <=USB=>|     Atari-Link     |<=ACSI===>  Atari hard disk port
              |  Pico + microSD    |<=RS-232=>  Atari modem port
              +--------------------+
```
| PC sees (over one USB cable) | Atari sees                | Used for                          |
| ---------------------------- | ------------------------- | --------------------------------- |
| One or more USB drives       | One or more ACSI drives   | Moving programs to the Atari      |
| One USB serial port          | The modem (RS-232) port   | gdb talking to gdbserver          |

The drives are hard disk image files stored on the SD-Card, and "config.txt" on the same card decides who can see and write to each of them.

## Where to start:
1. [Build hardware](BuildHardware) - solder the device and the cable.
2. [Getting started](GettingStarted) - install firmware, prepare the SD-Card and boot the Atari.
3. [Debugging with VsCode and gdb](Debugging) - build and debug "hello world" on the Atari.

## Reference:
* [Configuration](Configuration) - everything in "config.txt".
* [Disk images and drives](DiskImages) - image formats, sharing rules and transferring files.
* [Serial port](SerialPort) - the RS-232 side.
* [Firmware](Firmware) - updating, building and logging.
* [Hardware reference](HardwareReference) - pins and signals.
* [Troubleshooting](Troubleshooting) - LED codes and common problems.
* [SCSI variant](ScsiVariant) - design for the SCSI port of the Atari TT, made to be ordered assembled (not yet built or tested).

## Hardware:
The ACSI version was designed with the goal of being possible for anyone with a hobby level of soldering knowledge to build.  
So no soldering of surface mount components. Several design desitions have been made to avoid mistakes when building the hardware.  
Check out the [build hardware page](BuildHardware) for a detailed step by step guide of building and setting up a device.

The [SCSI variant](ScsiVariant) has a different goal: to be cheap to manufacture. It is a small 4-layer board with surface mount parts, meant to be ordered assembled from a PCB manufacturer, and is not designed to be built by hand.
