# Welcome to the u-boot-nexusS wiki!

This is a fork of the [Samsung ARM U-Boot Custodian Tree](http://git.denx.de?p=u-boot/u-boot-samsung.git;a=summary).
The goal of this project is to run u-boot on a Google Nexus S (GT-I9023) Codename: crespo

## State of the project
Only a clone of the Samsung ARM U-Boot Custodian Tree.

## To Do
Use the goni board as starting point for the Google Nexus S because both use the same SoC.

## Additional information
The Google Nexus S uses a Samsung S5PC110 SoC.
A direct boot of u-boot is not possible because the bootloader have to be signed.
However only the first stage have to signed and thanks to AdamOutler it is possible to run costom code on the Google Nexus S. 

See: [http://forum.xda-developers.com/nexus-s/development/i9020t-nexus-s-development-platform-aka-t1566475](http://forum.xda-developers.com/nexus-s/development/i9020t-nexus-s-development-platform-aka-t1566475)