# Firmware
The firmware runs on the Raspberry Pico. One core handles the ACSI port (with help from PIO and DMA) and the other core handles USB and the serial port.

## Updating
1. Let the PC finish writing, turn off the Atari and disconnect the USB cable.
2. Hold the "bootsel" button while connecting USB again.
3. Copy the new "atari_link.uf2" to the "RPI-RP2" drive.
4. Disconnect and reconnect USB.

The SD-Card is not changed. Check the notes of the [release](https://github.com/hildenborg/atari-link/releases) for changes in settings or disk images.

## Building
Get the source with its submodule:
```
git clone https://github.com/hildenborg/atari-link.git
cd atari-link
git submodule init
git submodule update
```

### With VsCode
1. Install the "Raspberry Pi Pico" extension.
2. Open the "firmware" directory as a project. The extension installs the Pico SDK (2.2.0) and compiler it needs.
3. Select "Compile Project".

### In a terminal
With the Pico SDK, CMake, Ninja and an ARM compiler installed:
```
cd firmware
export PICO_SDK_PATH=/path/to/pico-sdk
cmake -B build -G Ninja
cmake --build build
```
The result is "build/atari_link.uf2", which is installed as described above.

For the [SCSI variant](ScsiVariant), add `-DATARI_LINK_VARIANT=SCSI` and use another build directory.

## Logging
For debugging the firmware itself. Do not use these in normal use.

**Serial log:** remove the `#` before `add_compile_definitions(SERIAL_LOGGING)` in "firmware/CMakeLists.txt" and rebuild. ACSI commands and USB disk accesses are then written to the USB serial port. The log is mixed with the RS-232 data, so **gdb can not be used** with this firmware.

A command in the log looks like this: `CMD bytes: 0x080000000100 -> 0`. The bytes are the command received from the Atari, where the first byte has the device number, counted from `AcsiId:`, in its upper three bits. The number after the arrow is the status, 0 for success and 2 for error, and for errors it is followed by the error code.

**USB write log:** remove the comment before `#define USB_DIFF_LOGGING` in "firmware/src/drive/usb_diff_log.h" and rebuild. What the PC changes is then written to a file with the name of the image followed by ".log" on the SD-Card. This is slow.

## Source overview

| Directory            | Contents                                                    |
| -------------------- | ----------------------------------------------------------- |
| `src/main.cpp`       | Startup, LED error codes                                    |
| `src/acsi`           | ACSI port: PIO program and commands                         |
| `src/scsi`           | SCSI port (SCSI variant): PIO program, phases and commands  |
| `src/board`          | GPIO numbers for each variant                               |
| `src/config`         | Reading of "config.txt"                                     |
| `src/drive`          | Image files, TOS to DOS translation, access rules           |
| `src/sd`             | SD-Card pins and speed                                      |
| `src/usb`            | USB drive, USB serial port                                  |

## Supported ACSI commands

| Command     | Function                                                      |
| ----------- | ------------------------------------------------------------- |
| 0x00        | Test unit ready                                               |
| 0x03        | Request sense                                                 |
| 0x04        | Format (accepted, does nothing)                               |
| 0x08, 0x0A  | Read, write                                                   |
| 0x0B        | Seek (accepted, does nothing)                                 |
| 0x12        | Inquiry                                                       |
| 0x1F        | ICD extended: 0x25 read capacity, 0x28 read, 0x2A write       |
