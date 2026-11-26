# Configuration
The settings are in "config.txt" in the root of the SD-Card. It is only read when the device starts, so restart the device (disconnect and reconnect USB) after editing it.

If the file does not exist, the device creates one with example settings and comments.  
**NOTE:** the created example uses the image "ST_HD_1.IMG", with both `Acsi:` and `USB:` set to WRITEABLE. Change that before using it, see [sharing rules](DiskImages#sharing).

## Example
This is the setup used by the release:
```
Com:
	Baud:		19200
	Stop:		1
	Parity:		0

System:
	AcsiId:		0

# Boot drive, only for the Atari.
Drive:
	Image:		tos32mb_ahdi5_boot.img
	PartToLun:	YES
	Acsi:		WRITEABLE
	USB:		INVISIBLE
	Volume:		DEVDRIVE0

# Development drive. The PC writes, the Atari reads.
Drive:
	Image:		tos32mb_gdbsrv.img
	PartToLun:	YES
	Acsi:		READABLE
	USB:		WRITEABLE
	Volume:		DEVDRIVE1
```

## Format rules
The parser is strict. One error makes the whole file fail, and then neither drives nor serial port will work.
* `Com:`, `System:` and `Drive:` must be first on their line, without any space or tab before them.
* Settings must have at least one space or tab before them.
* No space is allowed between the name and the colon. `Image:` is correct, `Image :` is not.
* Names are case sensitive and unknown names are errors.
* Every setting must have a value, and the value can not contain a colon.
* Everything from `#` to the end of the line is a comment, so a value can not contain `#` either.
* Both Linux and Windows line endings work.
* Save as plain ASCII text or UTF-8 **without** BOM. A BOM is an error.

**Values are case sensitive as well, but a misspelled value is not reported as an error:**

| Setting        | Any other value than those documented acts as |
| -------------- | --------------------------------------------- |
| `USB:`         | INVISIBLE                                     |
| `Acsi:`        | READABLE                                      |
| `ICD:`         | OFF                                           |
| `PartToLun:`   | NO                                            |

So `USB: writeable` makes the drive disappear from the PC.

## Com
Settings for the RS-232 port. See [serial port](SerialPort).

| Setting   | Value                          | If missing |
| --------- | ------------------------------ | ---------- |
| `Baud:`   | Bits per second                | 19200      |
| `Stop:`   | Number of stop bits: 1 or 2    | 1          |
| `Parity:` | 0 = none, 1 = odd, 2 = even    | 0          |

The default is the same as for gdbserver. Firmware up to and including Release2 uses 9600 if `Baud:` is missing, so set it explicitly there.

## System

| Setting   | Value                                                  | If missing |
| --------- | ------------------------------------------------------ | ---------- |
| `AcsiId:` | ACSI device id for the first drive, 0 to 7             | 0          |
| `ScsiId:` | Same as `AcsiId:`, for the [SCSI variant](ScsiVariant)   | 0          |

Drives get their id's in the order they are listed: with `AcsiId: 2` the first drive has id 2, the second id 3 and so on. Change it if other ACSI devices already use some id's.  
Id 7 is reserved by some Atari systems, so avoid it if you can.

The highest id is 7, so `AcsiId:` plus the number of drives can not be more than 8. Put `System:` **before** the first `Drive:` to have this checked; too many drives are then an error. If `System:` comes last, drives that do not fit are just not visible to the Atari.

## Drive
One `Drive:` for each image file, up to eight. Some Atari computers and hard disk drivers have a lower limit.

| Setting      | Value                                                                       | If missing         |
| ------------ | --------------------------------------------------------------------------- | ------------------ |
| `Image:`     | Image file name, max 128 chars. Can have a path: `images/dev.img`           | `ST_HD_1.img`      |
| `Acsi:`      | Atari access: READABLE or WRITEABLE                                         | WRITEABLE          |
| `USB:`       | PC access: INVISIBLE, READABLE or WRITEABLE                                 | WRITEABLE          |
| `PartToLun:` | YES: each partition is its own USB drive. NO: the image is one USB drive    | YES                |
| `ICD:`       | ON: identify as a drive supporting ICD commands. OFF: plain ACSI            | OFF                |
| `Volume:`    | Volume label shown on the PC for TOS images, max 11 chars                   | `ATARI_RULES`      |
| `Vendor:`    | Vendor text, max 8 chars                                                    | `IsPotato`         |
| `Product:`   | Product text, max 16 chars                                                  | `AtariST SD Drive` |
| `Version:`   | Version text, max 4 chars                                                   | `1.0b`             |

WRITEABLE also means readable. Too long texts are cut, but a too long `Image:` is an error.

* If an image file can not be opened, that drive is skipped without any error, and the drives after it get a **lower** ACSI id than expected.
* `PartToLun: YES` is recommended. Windows only finds the first partition otherwise.
* `ICD:` is explained in [disk images](DiskImages#large-images).
