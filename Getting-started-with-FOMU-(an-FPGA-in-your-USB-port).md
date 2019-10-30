## Introduction

This how-to guide is for people who want to get started running MicroPython on a [FOMU](https://www.crowdsupply.com/sutajio-kosagi/fomu)

This tutorial is for the hacker type FOMU. Find out more about the [different types of FOMUS](http://tomu.im/splash).

### Requirements

#### Hardware

- A computer running Linux, Mac or Windows with a USB port
- A FOMU of the hacker type

#### Teardown 2019 Workshop Files

The workshop files are available in the [Teardown 2019 Workshop](https://fomu.im/td19/) repository. You can clone them using git:

> $ git clone https://github.com/xobs/teardown2019-workshop.git

#### Linux

- [Risc-V Toolchain](https://www.sifive.com/boards/) - [CentOS](https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.2.0-2019.02.0-x86_64-linux-centos6.tar.gz) or [Ubuntu](https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.2.0-2019.02.0-x86_64-linux-ubuntu14.tar.gz)
- [Synthesis Tools](https://github.com/xobs/toolchain-nextpnr-ice40/) - [Linux](https://github.com/im-tomu/fomu.im/releases/download/td19/yosys-icestorm-nextpnr-linux_x64.0.1.tar.gz)
- dfu-util - `yum install dfu-util` or  `apt install dfu-util`
- udev rules installed as documented in the [tomu workshop](https://github.com/im-tomu/fomu-workshop#linux-only-setting-udev-permissions)

#### Mac

- [Risc-V Toolchain](https://www.sifive.com/boards/) - [Mac](https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.2.0-2019.02.0-x86_64-apple-darwin.tar.gz)
- [Python 3.7.3](https://www.python.org/downloads/release/python-373/) - [Mac](https://www.python.org/ftp/python/3.7.3/python-3.7.3-macosx10.9.pkg)
- [Synthesis Tools](https://github.com/xobs/toolchain-nextpnr-ice40/) - [Mac](https://github.com/im-tomu/fomu.im/releases/download/td19/yosys-icestorm-nextpnr-darwin.0.1.tar.gz)
- dfu-util - `brew install dfu-util`

#### Windows

- [Risc-V Toolchain](https://www.sifive.com/boards/) - [Windows](https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.2.0-2019.02.0-x86_64-w64-mingw32.zip)
- [Python 3.7.3](https://www.python.org/downloads/release/python-373/) -
  [Windows](https://www.python.org/ftp/python/3.7.3/python-3.7.3-amd64.exe)
- [Synthesis Tools](https://github.com/xobs/toolchain-nextpnr-ice40/) -
  [Windows](https://github.com/im-tomu/fomu.im/releases/download/td19/yosys-icestorm-nextpnr-win64.0.1.zip)
- [Tera Term](https://osdn.net/projects/ttssh2/releases/71232) - [Windows](https://osdn.net/frs/redir.php?m=gigenet&f=ttssh2%2F71232%2Fteraterm-4.103.exe)

#### Raspberry Pi

Add the Fomu Raspbian repo:

```{.highlight}
$ sudo mount -oremount,rw /
$ echo 'deb https://repo.fomu.im/debian/ stretch main' | sudo tee /etc/apt/sources.list.d/fomu.list
$ wget -O - https://repo.fomu.im/tomu-signing-key.asc | sudo apt-key add -
```

Or manually get the packages from the [Fomu
Repository](https://github.com/im-tomu/fomu-raspbian-packages/tree/master/debian/pool/main).

- riscv-toolchain
- yosys
- nextpnr-ice40
- icestorm
- picocom


### TOMU Firmware

- [Foboot v1.8.1 Prebuilt Binaries (`evt-installable.dfu`)](https://github.com/im-tomu/foboot/tree/master/releases/v1.8.1)

```bash
dfu-util -l
Found DFU: [1209:5bf0] name="Fomu DFU Bootloader v1.7.2"
$ dfu-util -D evt-installable.dfu
Download        [=========                ]  36%   38912 bytes
Download done.
$ dfu-util -l
Found DFU: [1209:5bf0] name="Fomu DFU Bootloader v1.8.1"
$
```

## Micropython

Micropython is a work-in-progress port to Fomu.  Currently the following features exist:

- Manipulate RGB LED
- Read SPI flash ID

### Required Software

- dfu-util
- terminal emulator (screen, Tera Term, picocom, etc.)

### Usage

To load Micropython, use `dfu-util`:

```sh
# If this is the first time loading Micropython
$ dfu-util -D micropython-fomu.dfu

# If Micropython has already been loaded
$ dfu-util -e
```

Then access the USB serial port using your serial program of choice.

> $ sudo minicom --device /dev/ttyACM0

## RISC-V

You can directly program the RISC-V softcore on Fomu.  The VexRiscv implements an RV32I core with no multiply unit.

### Required Software

- [Risc-V Toolchain](https://www.sifive.com/boards/)
- make

### Usage

The `riscv-blink/` directory contains a simple "blink" program.  This utilizes the LEDD hardware PWM block to produce a pleasing "fade" pattern.  The `riscv-blink/` example project is entirely self-contained.  All you have to do is go into the directory and run `make`.

For a more advanced example, the `riscv-usb-cdcacm/` directory contains a program that enumerates as a USB serial port.  This simply echoes back any characters that are typed, adding 1 to the value.  For example, if you send "a", it will respond with "b".

As with micropython, you can load these binaries with `dfu-util -D output.bin`.

## HDL

HDL interfaces directly with the hardware.  With Verilog, you have complete control over the chip.  For easier debugging, LiteX lets you write in Python, which provides you with a USB debug bridge.

### Required Software

- [Yosys](https://github.com/FPGAwars/toolchain-yosys/releases/latest)
- [Icestorm](https://github.com/FPGAwars/toolchain-ice40/releases/latest)
- [Nextpnr](https://github.com/FPGAwars/toolchain-ice40/releases/latest)
- [Python](https://www.python.org/downloads/) (for LiteX)

The first is a simple Verilog blink, and is located in the `verilog-blink/` directory.  Go into this directory and run `make FOMU_REV=???`.  You will need to specify the version of Fomu you're using.  Once it is built, you can load the bitstream with `dfu-util -D blink.bin`.
