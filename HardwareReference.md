# Hardware reference
The complete design is in the "kicad" directory of the [repository](https://github.com/hildenborg/atari-link), and as a [pdf of the schematics](images/schematic.pdf). Parts and assembly are in [build hardware](BuildHardware).

## Main parts

| Part | Type              | Function                                                              |
| ---- | ----------------- | --------------------------------------------------------------------- |
| U4   | Raspberry Pico    | Runs the firmware                                                     |
| U2   | 74LVC245          | ACSI data, both directions, between 5V Atari and 3.3V Pico            |
| U5   | 74LVC244          | ACSI control signals                                                  |
| U1   | MAX3232           | RS-232 levels                                                         |
| R1-R8| 47 ohm            | Protect the data lines if both sides drive them at the same time      |
| R9-R10| 10K ohm          | Pullups that keep the buffers disabled until the firmware has started |
| J1   | ACSI pins         | Goes into the Atari                                                   |
| J2   | 2x5 IDC header    | RS-232                                                                |
| J3   | SD Mod            | microSD card                                                          |

The device is powered by 5V from the Pico USB port, and its 3.3V regulator supplies the other parts. Nothing is powered by the Atari.

## Pico pins

| GPIO     | Pico pin | Signal                       | GPIO | Pico pin | Signal                          |
| -------- | -------- | ---------------------------- | ---- | -------- | ------------------------------- |
| 0        | 1        | RS-232 TX                    | 17   | 22       | SD chip select                  |
| 1        | 2        | RS-232 RX                    | 18   | 24       | SD SCK                          |
| 2        | 4        | RS-232 CTS                   | 19   | 25       | SD MOSI                         |
| 3        | 5        | RS-232 RTS                   | 20   | 26       | ACSI DRQ                        |
| 4-7      | 6,7,9,10 | ACSI D0-D3                   | 21   | 27       | ACSI IRQ                        |
| 8-11     | 11,12,14,15 | ACSI D4-D7                | 22   | 29       | Data direction (U2)             |
| 12       | 16       | ACSI ACK                     | 26   | 31       | ACSI RST                        |
| 13       | 17       | ACSI CS                      | 27   | 32       | Enable data and inputs, low     |
| 14       | 19       | ACSI A1                      | 28   | 34       | Enable DRQ and IRQ, low         |
| 16       | 21       | SD MISO                      |      |          |                                 |

GPIO 15 is intended for ACSI R/W, but is not connected.  
The SD chip select is labeled "CD" in the schematics and on the PCB. Card detect is not used.

## ACSI connector (J1)

| Pin | Signal | Pin | Signal | Pin | Signal | Pin | Signal        |
| --- | ------ | --- | ------ | --- | ------ | --- | ------------- |
| 1   | D0     | 6   | D5     | 11  | GND    | 16  | A1            |
| 2   | D1     | 7   | D6     | 12  | RST    | 17  | GND           |
| 3   | D2     | 8   | D7     | 13  | GND    | 18  | R/W, not used |
| 4   | D3     | 9   | CS     | 14  | ACK    | 19  | DRQ           |
| 5   | D4     | 10  | IRQ    | 15  | GND    |     |               |

## RS-232 header (J2)
Directions are seen from the device.

| Pin     | Signal                                    | Connects to on Atari |
| ------- | ----------------------------------------- | -------------------- |
| 2       | TX out                                    | RX                   |
| 3       | RX in                                     | TX                   |
| 5       | GND                                       | GND                  |
| 7       | CTS in                                    | RTS                  |
| 8       | RTS out                                   | CTS                  |
| 1, 4, 6 | Connected to each other                   | DCD, DTR, DSR        |
| 9, 10   | Not connected                             |                      |

Pin 1 to 9 has the same numbers as on a DB-9 connector.

## SD header (J3)

| Pin | Signal | Pin | Signal      |
| --- | ------ | --- | ----------- |
| 1   | 3.3V   | 5   | MOSI        |
| 2   | GND    | 6   | Chip select |
| 3   | SCK    | 7-9 | Not used    |
| 4   | MISO   |     |             |

The SPI clock is set to 12.5MHz in "firmware/src/sd/spi_config.cpp".

## USB
One full speed device with a serial port (CDC) and mass storage (MSC). It identifies itself as "TinyUSB Device" with vendor id 0xCAFE.
