# Disk images and drives
Each drive is a hard disk image file on the SD-Card: a sector by sector copy of a hard disk with 512 byte sectors, the same kind that emulators such as Hatari use as ACSI hard disk image.

## Formats
The format is detected automatically when the device starts:

| Format | Detected by                                | What the PC sees                                                     |
| ------ | ------------------------------------------ | -------------------------------------------------------------------- |
| DOS    | Bytes 0x55 0xAA at the end of first sector | The image as it is                                                   |
| TOS    | Anything else                              | The image with boot and partition sectors translated to DOS format   |

The Atari always sees the image as it is. The translation is done in memory and never written to the image. [Problems and solutions](ProblemsSolutions) explains how it works.

The PC can write to the translated/boot sectors, but such writes only change the copy in memory and are lost at restart. This protects the image, but it also means that you **can not partition an image from the PC through the device**. Do that on the Atari, or on the image file itself.

With `PartToLun: YES`, these partitions are exposed as USB drives:
* TOS images: all partitions marked as existing, e.g. GEM and BGM.
* DOS images: FAT16 partitions of type 0x04 and 0x06. Other types are not exposed.
* Partitions inside extended partitions are included, but there is a known problem with these, as Atari and other systems handle them differently. Use primary partitions if you can.

TOS images with large partitions use sectors larger than 512 bytes, up to 8192. Some PC systems do not support this and will not be able to read the drive.

## Sharing
Two computers can not safely write to the same disk. Neither of them knows what the other one has changed, and the result is a destroyed file system.

| `Acsi:`   | `USB:`    | Use                                                                          |
| --------- | --------- | ---------------------------------------------------------------------------- |
| READABLE  | WRITEABLE | Development drive: PC to Atari. **Recommended.**                              |
| WRITEABLE | READABLE  | Get files from the Atari to the PC. Reconnect USB to make the PC see changes |
| WRITEABLE | INVISIBLE | Private Atari drive, such as boot drive. Fastest                             |
| READABLE  | READABLE  | Protected reference drive                                                    |
| WRITEABLE | WRITEABLE | **Not recommended**, will most likely corrupt the drive                      |

When one side writes, the other side must be told that the disk has changed:
* If the PC can write, the Atari sees the drive as removable and is told that the media has changed after a PC write. This makes it read the FAT again and lowers the speed a bit.
* If the Atari writes, the PC is told in a similar way, but this is known to not work reliably. Reconnect USB (with the Atari off) to be sure that the PC shows the current files.

A running Atari program with open files on a drive that the PC writes to can also get problems. Do not change files that are in use.

## Transferring files
**PC to Atari:** copy to the USB drive, let the PC finish writing (`sync` on Linux), then use the file on the Atari. Use 8.3 file names, as TOS does not show long names.

**Atari to PC:** use a separate drive with `Acsi: WRITEABLE` and `USB: READABLE`. Write the files on the Atari, then reconnect USB and copy them on the PC.

**Using the SD-Card:** disconnect the device, put the card in the PC and work on the image file with an emulator or other tools.

## Making your own image
1. Create an empty file of the wanted size. For 32MB on Linux: `dd if=/dev/zero of=mydisk.img bs=1M count=32`
2. Attach it to Hatari as an ACSI hard disk image, or put it on the SD-Card and add a `Drive:` with `Acsi: WRITEABLE` and `USB: INVISIBLE`.
3. Partition and format it with the tools of your hard disk driver (AHDI, HDDRIVER, ICD, ...).
4. Install the hard disk driver on it if it should be bootable.
5. Change `Acsi:` and `USB:` to what you want and restart the device.

**NOTE:** do not expose an empty image to USB. The device needs a valid partition table to be able to translate it.

Partition size limits depend on TOS version and hard disk driver. With AHDI compatible partitions, the usual limits are 256MB for TOS 1.00 and 1.02, 512MB for TOS 1.04 up to 3.x, and 1GB for TOS 4.x; old TOS versions should also keep away from many large partitions. A 32MB image, like those in the release, works on just about anything.

## Large images
* Image files over 4GB need an exFAT formatted SD-Card.
* Plain ACSI commands can only address the first 1GB of a drive. To use more, set `ICD: ON` and use a hard disk driver with support for ICD commands.
* The firmware uses 24 bits of the sector address in ICD commands, so do not use images larger than 8GB.
