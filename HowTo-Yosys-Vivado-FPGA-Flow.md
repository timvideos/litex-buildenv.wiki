# Instructions to use Yosys + Vivado flow and boot Linux on Arty board

*This is a modified version of the [HowTo LCA2018 FPGA Miniconf VexRiscv Renode](https://github.com/timvideos/litex-buildenv/wiki/HowTo-LCA2018-FPGA-Miniconf-VexRiscv-Renode).*

## Download & Install Vivado

**The Xilinx Vivado toolchain is 16GB and may take many hours to download.**

Follow the [instructions on the LiteX BuildEnv Wiki to download, install and get a license to Vivado](https://github.com/timvideos/litex-buildenv/wiki/Xilinx-Vivado).

## Download & Install LiteX Dependencies

Install bash, wget and realpath (part of coreutils in newer Ubuntu / Debian).

## Download & setup udev rules

```
git clone https://github.com/litex-hub/litex-buildenv-udev
cd litex-buildenv-udev
make install
```

Reload udev rules:
```
sudo udevadm control --reload-rules
```

Get the right permissions
```
sudo adduser $USER video
sudo adduser $USER dialout
sudo reboot
```

## Download & setup the LiteX Build Environment

```
git clone https://github.com/timvideos/litex-buildenv.git
cd litex-buildenv
export CPU=vexriscv PLATFORM=arty TARGET=net
./scripts/download-env.sh
source ./scripts/enter-env.sh
(LX P=arty C=vexriscv) $
```

You should have "**<code>(LX P=arty C=vexriscv)</code>**" in your bash prompt now.

## Resuming Development

So you walked away and now need to start a new session. Here's how:
```
cd litex-buildenv
export CPU=vexriscv PLATFORM=arty TARGET=net
source ./scripts/enter-env.sh
(LX P=arty C=vexriscv) $
```


## Test building gateware

This tests that you have Yosys and Vivado successfully installed and are able to build gateware for the FPGA within a reasonable amount of time.

Enter the LiteX Build Environment and then type:
```
(LX P=arty C=vexriscv) $ MAKE_LITEX_EXTRA_CMDLINE="--build-option synth_mode yosys" make gateware
...
Writing log file ./top.prm
===================================
Configuration Memory information
===================================
File Format        BIN
Interface          SPIX4
Size               16M
Start Address      0x00000000
End Address        0x00FFFFFF

Addr1         Addr2         Date                    File(s)
0x00000000    0x0021728B    Jan 15 18:52:20 2020    top.bit
0 Infos, 0 Warnings, 0 Critical Warnings and 0 Errors encountered.
write_cfgmem completed successfully
# quit
INFO: [Common 17-206] Exiting Vivado at Wed Jan 15 18:52:25 2020...

real    3m52.418s
user    5m16.642s
sys     0m19.159s
(LX P=arty C=vexriscv) $
```

Load bitstream on FPGA now : 

```
(LX P=arty C=vexriscv) make gateware-load
openocd -f board/digilent_arty.cfg -c "init; pld load 0 build/arty_net_vexriscv//gateware/top.bit; exit"
Open On-Chip Debugger 0.10.0+dev-01012-ged8fa09cf-dirty (2020-01-15-04:14)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Info : auto-selecting first available session transport "jtag". To override use 'transport select <transport>'.
jtagspi_program
Info : ftdi: if you experience problems at higher adapter clocks, try the command "ftdi_tdo_sample_edge falling"
Info : clock speed 10000 kHz
Info : JTAG tap: xc7.tap tap/device found: 0x0362d093 (mfg: 0x049 (Xilinx), part: 0x362d, ver: 0x0)
```

Now we need to upload a firmware. Since board already booted, press enter and type "serialboot" command in order to start loading:

```
(LX P=arty C=vexriscv) [micko@beast litex-buildenv]$ make firmware-load

...
chmod -x firmware.bin
python -m litex.soc.software.mkmscimg -f --little firmware.bin -o firmware.fbi
make[1]: Leaving directory '/home/micko/src/litex-buildenv/build/arty_net_vexriscv/software/firmware'

real    0m4.451s
user    0m3.852s
sys     0m0.406s
flterm --port=/dev/ttyUSB1 --kernel=build/arty_net_vexriscv//software/firmware/firmware.bin --speed=115200
[FLTERM] v2.4-29-g47d3b15 Starting...

litex> serialboot
Booting from serial...
Press Q or ESC to abort boot completely.
sL5DdSMmkekro
[FLTERM] Received firmware download request from the device.
[FLTERM] Uploading kernel (57152 bytes)...
[FLTERM] Upload complete (7.7KB/s).
[FLTERM] Booting the device.
[FLTERM] Done.
Executing booted program at 0x40000000

--============= Liftoff! ===============--
HDMI2USB firmware booting...


hardware version info
===============================================
           DNA: 00541d2e50210854
           MAC: Unknown

gateware version info
===============================================
      platform: arty
        target: net
      revision: be809038ea75a313e8b6bb236c7643a51c1526fb

firmware version info
===============================================
      platform: arty
        target: net
    git commit: be809038ea75a313e8b6bb236c7643a51c1526fb
    git branch: master
  git describe: v0.0.4-681-gbe80903-dirty
    git status:
    --
     M ../../../../scripts/settings.sh
     m ../../../../third_party/litex
    --

         built: Jan 15 2020 18:54:46
        uptime: 00:00:00
-----------------------------------------------
MDIO mode: Reserved / link: up
uIP init done with ip 192.168.100.50
Etherbone listening on port 1234
Telnet listening on port 23
H2U 00:00:00>
```

# Linux

