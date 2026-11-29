# SCSI variant
**Status: design only. The hardware has not been built and the SCSI firmware has not been tested on a real Atari.**

The SCSI variant is an Atari-Link for computers with a SCSI port instead of, or as well as, ACSI. It connects to the DB25 SCSI port of the Atari TT. Everything else works as in the ACSI version: SD-Card with disk images and "config.txt", USB drive and USB serial port on the PC, and RS-232 to the modem port.

| Part of the project | ACSI version            | SCSI variant                            |
| ------------------- | ----------------------- | --------------------------------------- |
| KiCad project       | `kicad`                 | `kicad_scsi`                            |
| Microcontroller     | Raspberry Pico (RP2040) | RP2350B chip on the board               |
| Firmware            | `atari_link.uf2`        | `atari_link_scsi.uf2`, same source code |

## Why it is different
* SCSI needs drivers that can pull a line low with 48mA, and that release the line instead of driving it high (open collector). The RP2040 can not do this, and its pins can not take 5V.
* SCSI uses more signals than ACSI. With RS-232 and SD-Card, 33 GPIO are needed, more than the Pico has. The RP2350B has 48.

So the board uses 74LVT parts between the RP2350B and the bus. They run on 3.3V, accept 5V, sink 64mA, and are high impedance when the device has no power:
* 74LVT245 for the data bus, and one more for the bus signals that are only read.
* 74LVT125 for REQ, BSY, MSG, C/D, I/O and DBP. Their inputs are tied to GND, so a buffer pulls the line low when it is enabled, and releases it otherwise (open drain).

The RP2350B is soldered directly to the board, with the parts it needs: 3.3V regulator, the inductor and capacitors for its internal 1.1V regulator, 12MHz crystal, 16MB flash, micro USB and a BOOTSEL button. There is no reset button: disconnect USB to restart, or use SWD. The parts and values in this part of the design are copied from Raspberry Pi's [RP2350B Minimal design](https://datasheets.raspberrypi.com/rp2350/hardware-design-with-rp2350.pdf) (MIT licensed). The layout of the core regulator (C14, C26, L1, R3, C30 and the copper between them) is copied from their RP2350B Minimal PCB (revision R4). The rest of the PCB layout is not a copy of theirs.

## Designed for manufacturing, not for building by hand
The ACSI version is designed to be built by hand by a hobbyist. The SCSI variant is not. It is designed to be cheap to have manufactured and assembled by a PCB manufacturer, and it is not practical to build by hand:
* The board is small, about 87 x 61mm, with 4 layers: signals on the outer layers, a GND plane and a 3.3V plane inside.
* Almost all parts are surface mount: the RP2350B (QFN-80, 0.4mm pitch), 0402 and 0603 resistors and capacitors, and SOIC chips. All parts are on the top side, so the board needs only one assembly pass.
* The only through-hole parts are the DB25 (J1), the DB9 (J2), the TERMPWR jumper (JP1) and the SWD header (J5). The manufacturer can fit them, or they can be soldered by hand afterwards.
* The design rules in the KiCad project follow PCBWay's [standard PCB capabilities](https://www.pcbway.com/capabilities.html): 0.1mm minimum track and spacing, 0.15mm minimum annular ring, and no holes smaller than 0.2mm, which avoids the extra charge for small holes. The tracks use 0.15mm spacing, so other manufacturers with similar standard capabilities should also work. Check the DRC against your manufacturer's rules before ordering.
* Parts that most boards do not need are marked "do not populate" in KiCad, so they are left out of the BOM and the placement files.

### Optional parts
| Ref | Default | Use |
| --- | ------- | --- |
| J5  | Not fitted | SWD header for debugging with a Raspberry Pi Debug Probe. Solder a 1x3 pin header if needed. Firmware can always be installed over USB with BOOTSEL. |
| R11 | Not fitted | 0 ohm resistor. Fit it when the RS-232 parts are left off, see below. |
| U1, C1-C5, J2 | Fitted | RS-232. Can be left off to make the board cheaper if the serial port is not needed. Then fit R11. |

### Board without RS-232
These parts are only used by the RS-232 port, and can all be left off:

| Ref    | Part                     | Use                                       |
| ------ | ------------------------ | ----------------------------------------- |
| U1     | MAX3232 RS-232 driver    | Converts the UART to RS-232 levels        |
| C1, C2 | 100nF 0603               | Charge pump capacitors for U1             |
| C3, C4 | 100nF 0603               | U1's +5.5V and -5.5V supplies (V+ and V-) |
| C5     | 100nF 0603               | Decoupling for U1                         |
| J2     | DB9 female, right angle  | RS-232 connector                          |

Everything else is still needed: the SCSI connector J1, the RP2350B U2 and the rest of the board do not depend on the RS-232 parts.

If the RS-232 parts are left off, fit R11 (0 ohm 0603). It connects GPIO 34 to GND, and the firmware then knows that there is no serial port:
* The UART is not started.
* The PC only sees the USB drive. The USB serial port is not reported, so no unused serial port appears on the PC. The board then uses USB product id 0x4002 instead of 0x4003, so the PC does not mix up the two kinds of board.

Without R11, the firmware assumes that the RS-232 parts are fitted.

## Parts

Every part in the KiCad schematic has "Manufacturer" and "MPN" fields, so the BOM exported from KiCad can be sent to the manufacturer as it is. The footprints of J1 and J2 follow Würth's recommended hole pattern, so another DB25/DB9 can only be used if it has the same pattern: pin rows 2.77 x 2.84mm, the row nearest the edge 8.0mm from the board edge, and 3.2mm mounting holes between the rows.

| Ref       | Part                                                    | Qty | Note                                                     |
| --------- | ------------------------------------------------------- | --- | -------------------------------------------------------- |
| U2        | RP2350B (QFN-80)                                        | 1   |                                                          |
| U7        | NCP1117ST33T3G (SOT-223)                                | 1   | 3.3V regulator                                           |
| U8        | W25Q128JVSIQ (SOIC-8 208mil)                            | 1   | 16MB flash                                               |
| L1        | Abracon AOTA-B201610S3R3-101-T, 3.3uH                   | 1   | Must be this part. Mount it with its polarity dot at the dot on the PCB (pin 1) |
| X1        | Abracon ABM8-272-T3, 12MHz                              | 1   | Must be this part                                        |
| J4        | Micro USB, Amphenol 10103594-0001LF                     | 1   |                                                          |
| J5        | Pin header 1x3, 2.54mm                                  | 0   | SWD: 1 SWCLK, 2 GND, 3 SWDIO. Do not populate            |
| R11       | 0 ohm 0603                                              | 0   | Do not populate. Fit only on boards without RS-232       |
| SW1       | Wurth 434133025816 push button                          | 1   | BOOTSEL                                                  |
| D2, R9    | LED 0603 and 470 ohm 0402                               | 1   | Status LED on GPIO 25                                    |
| C11-C13   | 10uF 0805                                               | 3   |                                                          |
| C14, C26, C30 | 4.7uF 0402                                          | 3   |                                                          |
| C15-C25, C27-C29 | 100nF 0402                                       | 14  | One per RP2350B supply pin, and the flash                |
| C31, C32  | 15pF 0402 C0G                                           | 2   |                                                          |
| R2        | 10k 0402                                                | 1   |                                                          |
| R3        | 33 ohm 0402                                             | 1   |                                                          |
| R4, R5    | 1k 0402                                                 | 2   |                                                          |
| R7, R8    | 27 ohm 0402                                             | 2   |                                                          |
| U3, U4    | SN74LVT245BDW (SOIC-20 wide)                            | 2   | Must be LVT                                              |
| U5, U6    | SN74LVT125D (SOIC-14)                                   | 2   | Must be LVT                                              |
| U1        | MAX3232, SOIC-16                                        | 1   | Optional, with C1-C5 and J2, see "Board without RS-232"  |
| RN1, RN12 | 4 x 10k resistor array 0603, e.g. Yageo YC164-JR-0710KL | 2   | Keeps the bus released while the RP2350 starts           |
| RN2-RN6   | 4 x 220 ohm resistor array 0603, e.g. Yageo YC164-JR-07220RL | 5 | Termination to TERMPWR                               |
| RN7-RN11  | 4 x 330 ohm resistor array 0603, e.g. Yageo YC164-JR-07330RL | 5 | Termination to GND                                   |
| R1        | 10k 0603                                                | 1   |                                                          |
| C1-C5, C7-C10 | 100nF 0603                                          | 9   | MAX3232 and SCSI buffers                                 |
| C6        | 10uF 0805 X5R, 16V                                      | 1   | TERMPWR                                                  |
| D1        | SS14 Schottky, SMA                                      | 1   | TERMPWR from USB                                         |
| F1        | Polyfuse 500mA, 1812, Bourns MF-MSMF050-2               | 1   |                                                          |
| JP1       | 2 pin header and jumper                                 | 1   | Connects TERMPWR to DB25 pin 25                          |
| J1        | DB25 female, right angle, Würth 618025231121            | 1   | SCSI, see below                                          |
| J2        | DB9 female, right angle, Würth 618009231121             | 1   | RS-232, see below                                        |
| J3        | microSD socket, Wurth 693072010801 (push-push)          | 1   | Card slot on the board edge                              |
| RN13, R10 | 4 x 10k array 0603 and 10k 0603                         | 2   | Pullups on all SD-Card data lines                        |
| C33, C34  | 10uF 0805 and 100nF 0603                                | 2   | SD-Card supply                                           |

## Termination
The board has a single SCSI connector, so it is always at the end of the bus and is always terminated: every line has 220 ohm to TERMPWR (RN2-RN6) and 330 ohm to GND (RN7-RN11).

The termination is always powered from USB through D1 and F1, whether JP1 is open or closed. JP1 only connects this termination power (TERMPWR) to DB25 pin 25.

### Power-up order
* Connect USB to the device before turning on the Atari.
* Turn off the Atari before disconnecting USB.

When the device has no USB power, its terminators have no power either, and they pull all the SCSI lines to an invalid level. The Atari may then see garbage on the bus, or the bus may hang, even if no SCSI drive is in use. The only exception is when JP1 is closed and the Atari supplies TERMPWR on pin 25, see below.

The termination alone takes about 150mA from USB when the bus is idle, and more when the bus is busy. Use a USB port that gives the full 500mA, not an unpowered hub.

### When to close JP1
Leave JP1 open unless one of these applies:
* **The Atari does not power its own terminator.** The Atari is the other end of the bus and normally powers its own termination. Close JP1 only if it depends on TERMPWR from the bus.
* **The Atari supplies TERMPWR on pin 25, and you want to use it without the device powered.** With JP1 open and USB disconnected, the device's terminators have no power and pull all SCSI lines to about 1.5V. That is neither a valid high nor a valid low, so the Atari may see garbage or a hung bus. With JP1 closed, the Atari's TERMPWR keeps the terminators powered, and the bus stays correctly terminated. If you always connect USB before turning on the Atari, as recommended, this is not needed.

### Check pin 25 before closing JP1
It has not been confirmed that pin 25 is TERMPWR on the TT. With JP1 open and the Atari turned on, measure the voltage between pin 25 and GND (for example pin 7) on the Atari's SCSI port:

| Measured                 | Meaning                         | JP1                                                         |
| ------------------------ | ------------------------------- | ----------------------------------------------------------- |
| About 4V to 5V           | Pin 25 is TERMPWR               | Can be closed. D1 stops the Atari from feeding USB          |
| 0V, and not connected    | Pin 25 is not used              | Closing it does no harm, but has no use                     |
| Anything else            | Unknown use                     | Leave open                                                  |

F1 limits the current if pin 25 turns out to be something unexpected.

## RS-232
J2 is a female DB9 wired as a modem (DCE), so a standard straight serial cable connects it to the Atari, or to any other computer:

| Atari port                     | Cable                                    |
| ------------------------------ | ---------------------------------------- |
| DB9 male (TT, Mega STE, PC)    | Straight DB9 male to DB9 female          |
| DB25 male (ST, STE, Mega ST)   | Straight DB25 female to DB9 male, or the DB9 cable above with a DB25 female to DB9 male adapter |

Do not use a null modem cable.

| J2 pin | Signal   | Direction            |
| ------ | -------- | -------------------- |
| 2      | RXD      | To the Atari         |
| 3      | TXD      | From the Atari       |
| 5      | GND      |                      |
| 7      | RTS      | From the Atari       |
| 8      | CTS      | To the Atari         |
| 1, 4, 6 | DCD, DTR, DSR | Connected together: the Atari's DTR answers its own DCD and DSR |
| 9      | Not connected |                 |

## SCSI connector
J1 is a female DB25 with the Macintosh DB25 SCSI pinout, which is the same as on the TT (checked with a multimeter on a TT: DB3 is on pin 10). Some German TT documentation has DB3 and DB4 swapped (pins 10 and 23); that table is wrong. Connect it to the Atari with a straight DB25 male to DB25 male SCSI cable, the kind used for external Macintosh SCSI devices such as the Iomega Zip drive. Keep the cable short.

| Pin | Signal | Pin | Signal | Pin | Signal  |
| --- | ------ | --- | ------ | --- | ------- |
| 1   | REQ    | 10  | DB3    | 19  | SEL     |
| 2   | MSG    | 11  | DB5    | 20  | DBP     |
| 3   | I/O    | 12  | DB6    | 21  | DB1     |
| 4   | RST    | 13  | DB7    | 22  | DB2     |
| 5   | ACK    | 14  | GND    | 23  | DB4     |
| 6   | BSY    | 15  | C/D    | 24  | GND     |
| 7   | GND    | 16  | GND    | 25  | TERMPWR (JP1) |
| 8   | DB0    | 17  | ATN    |     |         |
| 9   | GND    | 18  | GND    |     |         |

The Falcon has a 50 pin SCSI-2 connector. It should work with a Falcon to DB25 adapter cable, but that has not been checked.

## Check before ordering a PCB
The KiCad project is placed and routed, and passes DRC with no unconnected pads. Before ordering:
1. The core regulator layout is copied from Raspberry Pi's RP2350B Minimal PCB. Their design can be downloaded from the link in the [hardware design guide](https://datasheets.raspberrypi.com/rp2350/hardware-design-with-rp2350.pdf). The crystal is placed in the same way as theirs, but not copied exactly.
2. The USB data lines are not impedance controlled. This is normally fine at USB full speed with lines this short.
3. Check the design rules against the manufacturer's capabilities, and order the board assembled. When ordering, leave out the parts marked "do not populate" (J5, R11), and the RS-232 parts if they are not wanted (then fit R11).

## GPIO

| GPIO   | Use                          | GPIO   | Use                       |
| ------ | ---------------------------- | ------ | ------------------------- |
| 2-9    | DB0-DB7 (U3)                 | 18     | RST in                    |
| 10     | DBP out (U6)                 | 19     | ATN in                    |
| 11     | BSY out (U5)                 | 20     | ACK in                    |
| 12     | C/D out (U5)                 | 21     | BSY in                    |
| 13     | MSG out (U5)                 | 22     | SEL in                    |
| 14     | REQ out (U5)                 | 24     | DBP in (not used yet)     |
| 15     | I/O out (U6)                 | 25     | Status LED (D2)           |
| 16     | Data direction (U3)          | 36-39  | SD-Card: MISO, CS, SCK, MOSI |
| 17     | Data buffer enable (U3)      | 34     | Low when R11 is fitted: no RS-232 |
|        |                              | 44-47  | RS-232: TX, RX, CTS, RTS  |

The same list is in "firmware/src/board/pins.h".  
The buffer channels and terminator resistors are in the same order as the pins on the SCSI connector, to keep the tracks short. That is why the bus signals are not in alphabetical order.

## Firmware
Build it like the ACSI firmware (see [firmware](Firmware)), but with the variant set and in its own build directory:
```
cd firmware
cmake -B build_scsi -G Ninja -DATARI_LINK_VARIANT=SCSI
cmake --build build_scsi
```
The result is "build_scsi/atari_link_scsi.uf2". Install it by holding the BOOTSEL button (SW1) while connecting USB, then copy the file to the drive that appears. The first time, the flash is empty and the RP2350B starts in this mode by itself.

The board definition for the Pico SDK is "firmware/src/board/atari_link_scsi.h". The SWD header (J5: 1 SWCLK, 2 GND, 3 SWDIO) is not fitted on assembled boards. Solder a 1x3 pin header there to use a Raspberry Pi Debug Probe, with its 3 pin cable with female jumper ends.

The SCSI firmware:
* Is a SCSI-2 target with asynchronous transfers. It does not disconnect, and rejects synchronous transfer requests, which makes the initiator use asynchronous transfers.
* Answers on one SCSI id per drive. Each drive is LUN 0.
* Sends parity, but does not check it, like the TT's own driver.
* Supports: TEST UNIT READY, REQUEST SENSE, INQUIRY, READ/WRITE (6, 10 and 12), READ CAPACITY, MODE SENSE(6), MODE SELECT(6), VERIFY, START STOP UNIT, PREVENT ALLOW MEDIUM REMOVAL, SYNCHRONIZE CACHE, SEEK, FORMAT UNIT (does nothing).
* Reports "medium changed" (unit attention) once after the PC has written to a drive, so the Atari reads it again.

## Configuration
"config.txt" is the same as for the ACSI version, see [configuration](Configuration). `ScsiId:` can be used instead of `AcsiId:`:
```
System:
	ScsiId:		0
```
Id 7 is used by the TT itself, so the drives must have id 0 to 6. Drives that would get id 7 are not visible to the Atari.
