For [Series 7 FPGAs](https://www.xilinx.com/support/documentation/selection-guides/7-series-product-selection-guide.pdf) from [Xilinx](https://www.xilinx.com) we currently use the [Xilinx Vivado Design Suite](https://www.xilinx.com/products/design-tools/vivado.html).

Vivado is free as in beer but **not** free as in freedom, this is the only non-FOSS tool used.

We are using *"Vivado Design Suite - HLx Editions"*. 
You will also need the free WebPack license.

Vivado does not support the Spartan 6 or Spartan 3 series of parts (such as found on the Atlys. MimasV2 and Opsis boards), for these FPGAs you will need to use [[Xilinx ISE]] instead.

<br><br><br>

# Download & Install Vivado

The Xilinx Vivado toolchain is 24GB and **will take many hours to download**. 

<br><br><br>

## Downloading Vivado

Go to https://www.xilinx.com/support/download.html - click download. 

You will be required to create a free account and log in.

### Option 1 - Offline install

**16GiB download -- do this if you already have a local copy of the file already.**

The offline install is called *"All OS installer Single-File Download"*. 

From the download page click through to download the `Xilinx_Vivado_SDK_2017.3_1005_1.tar.gz` file (A link is provided below but Xilinx regularly breaks it).

currently it is 2 files:

 * [Vivado HLx 2018.2: All OS installer Single-File Download (TAR/GZIP - 17.11 GB)](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Vivado_SDK_2018.2_0614_1954.tar.gz) MD5: e878f870bb9d1dfc882b005550cfdbef
 * [Vivado HLx 2018.2 Update 1 (TAR/GZIP - 5.76 GB)](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Vivado_SDx_Update_2018.2.1_0726_1815.tar.gz) MD5: 99a30a0023b55a06d78797d54ba509aa

Once downloaded, untar the file and follow the ["Installing Vivado"](#installing-vivado) instructions, below.

### Option 2 - Linux-only install

**100MiB initial download, allows you to select specific features -- do this if you're downloading from scratch.**

The online install is called "Linux self-extracting Web Installer". From the download page click through to download the `Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.tar.gz` file (A link is provided below but Xilinx regularly breaks it).

 * [Vivado HLx 2017.3: WebPACK and Editions - Linux Self Extracting Web Installer (BIN - 100.61 MB)](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.bin&akdm=1)
 * MD5 SUM Value: d80a2721483fd5b1a6a77c481f98f988

Unpack this to get a shell script -- `Xilinx_Vivado_SDK_2017.3_1005_1_Lin64.bin`, run `chmod +x` the .bin file and follow the ["Installing Vivado"](#installing-vivado) instructions.

<br><br><br>

## Installing Vivado

Vivado can be installed to any path that has enough free space. 

We recommend not installing as root, to do this you can
**either**;
 * *(Preferred)* Create /opt/Xilinx and make it owned by your user via;
    ```bash
    sudo mkdir /opt/Xilinx
    sudo chown $USER:$USER /opt/Xilinx
    ```
**or**
 * *(Advanced users only)* Use another path owned by you and set the `XILINX_PATH` environment variable.

To actually install;
 * If when downloading you went with [**Option 1**](#option-1---offline-install) - Install via running `xsetup` from the extracted tarball
 * If when downloading you went with [**Option 2**](#option-2---linux-only-install) - Install via running running the `.bin` file you downloaded

Select "Vivado HL WebPack"  (the free version)

We only need the minimal features -- untick all but the following:
 * Design Tools / Vivado Design Suite / Vivado
 * Devices / Production Devices / 7 Series / <all>

["Installing Vivado screen shots"](Xilinx-Vivado-screen-shots)

You may need to install `libtinfo5` for it to work.
<br><br><br>

## Setting up a license

You will need to create a Xilinx account in order to obtain a license, after you’ve created an account, navigate to the following link: https://www.xilinx.com/member/forms/license-form.html 

You will need to generate the license of type: *Vivado Design Suite: HL WebPACK 2015 and Earlier License*. If you have previously generated a license you should be able to find it somewhere on this page too.

This license will be emailed to you, copy the file to `~/.Xilinx/Xilinx.lic`.

<br><br><br>

# Ensure the License Works -- Using Vivado GUI

There should now be an icon for Vivado on your desktop. Regardless, you should ensure that the Vivado GUI runs.

Depending on how you installed it, you can also run it from the command line:
```bash
source /opt/Xilinx/Vivado/2017.3/settings64.sh
vivado
```

Check you have a valid license: `Help -> Manage License`

Maybe a CLI install option::
https://xxoo.ws/0xdc/xilinx-fpga/blob/master/README.md

If Java errors right at the start, 
`sudo apt install libxrender1:amd64`