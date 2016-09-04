# Welcome to the u-boot-nexusS wiki!

This is a fork of the [Samsung ARM U-Boot Custodian Tree](http://git.denx.de?p=u-boot/u-boot-samsung.git;a=summary).
The goal of this project is to run u-boot on a Google Nexus S (GT-I9023) Codename: crespo

## State of the project
A fork of the Samsung ARM U-Boot Custodian Tree.
A board config was added for the Google Nexus S.

## How to build
### 1. Install [GNU ARM Embedded Toolchain](https://launchpad.net/gcc-arm-embedded/+download)  
   (teseted with gcc-arm-none-eabi-5_4-2016q2-20160622-linux.tar.bz2)
### 2. Set the eviroment variable CROSS_COMPILE to the toolchainpath by running the following commands
```
$ CROSS_COMPILE=<PATH-TO-YOUR-ARM-TOOLCHAIN>/bin/arm-none-eabi-
$ export CROSS_COMPILE
```
### 3. Clone this repro
```
$ git clone https://github.com/1500WK1500/u-boot-nexusS.git
```
### 4. Change directory and run make commands
```
$ cd u-boot-nexusS
$ make s5p_nexuss_defconfig
$ make
```
Now there should be a u-boot.bin file in the root directory.

## To do
Write an instruction how to flash the bootloader.

## Additional information
The Google Nexus S uses a Samsung S5PC110 SoC.
A direct boot of u-boot is not possible because the bootloader have to be signed.
However only the first stage have to signed and thanks to AdamOutler it is possible to run costom code on the Google Nexus S. 

See: [http://forum.xda-developers.com/nexus-s/development/i9020t-nexus-s-development-platform-aka-t1566475](http://forum.xda-developers.com/nexus-s/development/i9020t-nexus-s-development-platform-aka-t1566475)

### Components
* **SoC:**  S5PC110A01 1GHz Cortex A8 Hummingbird Processor
* **RAM:**  Samsung KB100D00WM-A453
* **EMMC:** SanDisk SDIN4C2 16GB