(this page mostly done, possible missing steps that can be found on https://github.com/timvideos/litex-buildenv/wiki/Using )

### Install 
1. `sudo apt install build-essential`
1. [[litex-buildenv|Bootstrap]] (click and do, before going to the next step)
1.  get / setup the HDMI2USB-litex-firmware
```
git clone https://github.com/timvideos/HDMI2USB-litex-firmware.git
cd HDMI2USB-litex-firmware
export PLATFORM=opsis    # Or atlys
scripts/download-env.sh
```

### Building HDMI2USB
```
export PLATFORM=opsis
source scripts/enter-env.sh
make gateware
make image
```

The built gateware will be in `build/opsis_hdmi2usb_lm32/gateware/`

### Testing
To flash to a plugged in device:
```
make flash
```
