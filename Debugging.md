# Debugging with VsCode and gdb
With Atari-Link, debugging on a real Atari works in the same way as on the Hatari emulator: the program is copied to a drive, gdbserver runs on the Atari, and gdb on the PC connects to it over the serial port.

## You need
* A working setup according to [getting started](GettingStarted).
* The [m68k-atari-dev toolchain](https://github.com/hildenborg/m68k-atari-dev), built and installed.
* `gdb-multiarch`.
* VsCode, unless you only use gdb in a terminal.

The steps below are for Linux.

## Hello world in VsCode
The example is in the "extras/hello_world" directory of the [Atari-Link repository](https://github.com/hildenborg/atari-link).

### Step1 - install extensions
Only needed once:
```
./install_vscode_extension.sh
```

### Step2 - edit vscode.sh
Check these lines so they match your system:

| Variable        | What it is                                                | Default                          |
| --------------- | --------------------------------------------------------- | -------------------------------- |
| `TARGET_NAME`   | Name of your program, without extension                   | `hello`                          |
| `ST_HD_PATH`    | Where the USB drive of the device is mounted              | `/media/$USER/B00B-5000`         |
| `TOOLCHAIN_M68K`| Where the toolchain is installed                          | `$HOME/toolchain/m68k-atari-elf` |
| `GDB_COM_PORT`  | Serial port of the device                                 | `/dev/ttyACM0`                   |

TOS partitions get the volume id's B00B-5000, B00B-5001 and so on. Linux may use either the id or the volume label as directory name, so check with `lsblk -f`, and make sure that the drive is mounted.

### Step3 - start VsCode
Always start it with the script, as the project depends on the variables in it:
```
./vscode.sh
```

### Step4 - build
Press Ctrl-Shift-B. This makes two files in "build": `hello` (elf with debug symbols, for gdb) and `hello.prg` (for the Atari).

### Step5 - start gdbserver
On the Atari, open D:, start "GDBSRV.TTP" and enter:
```
--multi hello.prg
```
The program does not have to be on the drive yet, as it is not loaded until gdb connects.

### Step6 - debug
Press F5 in VsCode. The program is copied to the USB drive, gdb connects, and you can set breakpoints and step in the source code.

With `--multi` gdbserver keeps running when the debug session ends, so after a change you only need to build and press F5 again.  
Press F4 on the Atari to exit gdbserver.

## Debugging GEM programs
Use "GDBSRV.GTP" instead of "GDBSRV.TTP". It is the same program, but the extension makes TOS start it as a GEM program that takes parameters.

## Using gdb in a terminal
Copy "build/hello.prg" to the USB drive, run `sync` and start gdbserver as above. Then on the PC:
```
gdb-multiarch build/hello
(gdb) target remote /dev/ttyACM0
(gdb) break main
(gdb) continue
```

## Gdbserver options

| Option           | Meaning                                                                |
| ---------------- | ---------------------------------------------------------------------- |
| `--multi`        | Keep running between debug sessions                                    |
| `--once`         | Exit when the debugged program is killed                               |
| `--baud=rate`    | Serial speed, default 19200                                            |
| `--debug`        | Show status information                                                |
| `--debug-remote` | Show the communication with gdb                                        |
| `--log`          | Must be first. Writes the above two to "gdblog.txt" instead of screen  |

"gdblog.txt" can not be written to the development drive, as the Atari can not write to it. Copy gdbserver and your program to C: and start it there when you need the log.

The gdbserver belongs to [m68k-atari-dev](https://github.com/hildenborg/m68k-atari-dev), look there for details and newer versions. To update it, copy the new "gdbsrv.ttp" to the USB drive, and a copy of it named "gdbsrv.gtp".

## Own projects
Copy the "hello_world" directory, change `TARGET_NAME` in "vscode.sh" and add your source files to the makefile. Keep `TARGET_NAME` to eight characters or less.
