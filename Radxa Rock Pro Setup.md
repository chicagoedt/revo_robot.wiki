# Choosing Image
Since Radxa board can boot from two different storages, you need to pay attention to which image you download (http://radxa.com/Rock/prebuilt_images).
Any image found in Radxa download section will end with *_update.zip or *_sdcard.zip.

1. *_update.zip - This image is used when updating internal NAND Storage
2. *_sdcard.zip - This image is used when updating external micro SD Card.

This tutorial will cover SD Card install/update

# Download Latest Image
This document is based on radxa image radxa_rock_pro_ubuntu_14.04_server_140819_sdcard.zip. This image was downloaded from above link for Radxa Rock Pro version. Please pay close attantion when selecting image based on your hardware version.

# Updating SD Card


# Updating  Internal NAND
If you intend to use internal NAND storage you need to download image radxa_rock_pro_ubuntu_14.04_server_140819_update.zip. To update internal NAND you need to use Radxa tool found in download section on their website. Radxa update tool comes in Linux and Windows flavor.

# Creating Radxa/ROS Image

# Booting From Image And Login
After successful storage update (SD Card/NAND) you should be able to boot. There is a Serial headed on board that you might be able to connect using Serial TTL to USB and watch boot up process for any errors.

When successfully booted you should have ssh access to Radxa board. Root login is disabled and you should use following credentials

* User : Rock
* Pass : Rock
 
# Initial Setup

First thing is to install few usefull utilities that come handy in everyday use.

`apt-get update`
followed by
`apt-get install htop`

Since Radxa image comes with mysql and apache2 services installed we ned to uninstall them since we will not have use for them. Please execute following

`apt-get remove mysql`
followed by
`apt-get remove apache2`

Next step is to update irqbalance (/usr/sbin/irqbalance) service since one that did come with Radxa 14.04 image is leaking memory VERY FAST. To update irqbalance you need to install few missing utilities before building latest irqbalancer source.

`apt-get install autoconf libtool automake pkg-config make`

Next step is to get latest irqbalance source. You can clone or download zip from https://github.com/Irqbalance/irqbalance.

After downloading zip unzip it and go to that folder. Execute following command

`./autogen.sh`
followed by
`./configure`
followed by
`make`

Assuming there were no errors you should see binary file irqbalance in your folder. You can check it by issuing following command `file irqbalance`. Verify that this is ARM binary image. 

Next step is to shutdown running irqbalance service before copying it.

`service irqbalance stop`

You can use `htop` or `top` or `ps -ef | grep irqbalance` to check is service is not running.

Before we copy new image to /usr/sbin/ safe thing to do is to make a backup. 

`cp /usr/sbin/irqbanance /usr/sbin/irqbalance.bak`. Now we are ready to copy new image.

`cp irqbanance /usr/sbin/irqbalance`. Now are are ready to restart service.

`service irqbalance start`. Again use `htop` or `ps -ef | grep irqbalance` to check if service is running
