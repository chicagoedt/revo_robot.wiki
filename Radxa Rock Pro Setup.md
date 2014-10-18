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



apt-get install autoconf libtool automake pkg-config make

Get Latest source from https://github.com/Irqbalance/irqbalance