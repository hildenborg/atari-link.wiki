# Getting started
This page takes a newly built device to a working development setup. If you have not built it yet, start with [build hardware](BuildHardware).

## You need
* A finished Atari-Link with RS-232 cable (and a DB-9 to DB-25 adapter for computers with a DB-25 modem port, such as ST/STE).
* A micro USB **data** cable. Charge-only cables do not work.
* A microSD card and a way to write to it from your PC.
* An Atari with an ACSI port. The Falcon does not have one.

## Step1 - download
Go to [Atari-Link releases](https://github.com/hildenborg/atari-link/releases), download "atari_link.zip" from the latest release and unpack it. It contains:

| File                       | Purpose                                                           |
| -------------------------- | ----------------------------------------------------------------- |
| `atari_link.uf2`           | Firmware for the Pico                                             |
| `config.txt`               | Settings for the device                                           |
| `tos32mb_ahdi5_boot.img`   | Bootable 32MB disk with hard disk driver, for the Atari           |
| `tos32mb_gdbsrv.img`       | 32MB development disk with gdbserver, shared with the PC          |

## Step2 - install firmware
1. Press and hold the "bootsel" button on the Pico while connecting the USB cable between the Pico and your PC.
2. A USB drive named "RPI-RP2" appears. Release the button.
3. Copy "atari_link.uf2" to that drive. The drive disappears when the copy is done.
4. Disconnect the USB cable.

Firmware is updated in the same way, see [firmware](Firmware).

## Step3 - prepare the SD-Card
1. Format the card as FAT32 (exFAT also works).
2. Copy "config.txt", "tos32mb_ahdi5_boot.img" and "tos32mb_gdbsrv.img" to the root of the card.
3. If other ACSI devices (hard disks, laser printer) are connected to the Atari, edit `AcsiId:` in "config.txt" so the id's do not collide. See [configuration](Configuration#system).
4. Insert the card into the device.

Always insert the card **before** connecting USB. The card is only read when the device starts.

## Step4 - connect
1. Turn the Atari off.
2. Put the device into the ACSI port of the Atari.
3. Connect the RS-232 cable to the modem port.
4. Connect the USB cable to the PC. The device gets its power from USB, so it must be connected for the Atari to see any drive.

The LED on the Pico should start blinking slowly: one second on and one second off. If it does something else, look at the [LED table](Troubleshooting#led).

A USB drive with the two files "GDBSRV.TTP" and "GDBSRV.GTP" should appear on the PC. A serial port appears as well, "/dev/ttyACM0" on most Linux systems.

## Step5 - boot the Atari
Turn the Atari on. It should boot from "tos32mb_ahdi5_boot.img" and you should have:

| Atari drive | Image                    | Atari access   | PC access      |
| ----------- | ------------------------ | -------------- | -------------- |
| C:          | `tos32mb_ahdi5_boot.img` | Read and write | Not visible    |
| D:          | `tos32mb_gdbsrv.img`     | Read only      | Read and write |

If D: has no icon, open C: once, select it and use "Install disk drive" (or the equivalent in your TOS version) to add drive D, then save the desktop.

## Step6 - test file transfer
1. Copy any file to the USB drive on the PC.
2. Make sure it is written: run `sync` on Linux, or wait a few seconds.
3. On the Atari, open D:. Press Esc in an already open window to make it update.

The file should be there. Continue with [debugging](Debugging).

## Daily use
* Connect USB first, then turn on the Atari.
* Never remove the SD-Card while the device has power.
* Let the PC finish writing before you reset or turn off the Atari or disconnect USB.
* If you "eject" a drive on the PC, it stays ejected until the device is restarted. Disconnect and reconnect USB to get it back.
