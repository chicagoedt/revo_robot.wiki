# Install L4T 21.3.2 (Boot from SD card Image)

## Flash Internal Memory First
The **first thing** that you need to do if you want to boot from an SD card image is flash the eMMC (Internal memory - 16gb). The reason you want to do this is so that the bootloader (u-boot) can be hard coded to always use the u-boot bootloader image from the internal memory. The reason you want to do this is so that in the case you pull out the SD card we will later setup to want and use, and still want to boot the Jetson without a SD card in it, the startup process will still be able to point to the path of the bootloader (u-boot). 

So, in order to flash the internal memory first, you will want to first:

`mkdir -p ~/Jetson/L4T_21.3`

We will only be flashing R21.3 and not R21.3.2 because R21.3.2 is the modified Grinch Kernel that we will want on the SD card; we could put the grinch kernel on eMMC if we wanted to, but not necessary to just want to boot from SD Card.

Next, grab the file for Linux4Tegra R21.3.0

`wget http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra124_Linux_R21.3.0_armhf.tbz2`

Then grab a sample linux root-filesystem

`wget http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2`

`cd ~/Jetson/L4T_21_3`

`tar -xvf Tegra124_Linux_R21.3.0_armhf.tbz2`

`cd Linux_for_Tegra/rootfs`

`sudo tar xpf ../../Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2`

`cd ..`

`sudo ./apply_binaries.sh`

Now once thats done, you have to make sure you put the Jetson into recovery mode, and the micro usb is plugged into the jetson, and into the computer you are on. You can do so by:
* Hold the Recovery Button (3rd farthest away from Molex Power Connector) and then press the Reset button (Middle), let go of reset, keep holding the recovery button for about 2-3 more seconds.

Then type:

sudo ./flash.sh jetson-tk1 mmcblk0p1 

mmcb1k**0**p1 is the partition for the internal memory. mmcb1k**1**p1 is the partition for an SD Card.

This will be close to a 30 minute wait as the flash script is generating a system.img file and then copying over 15 gigs of data from the computer your are on over to the jetson, through the usb cable going between them.

## Make an SD Card Image for Jetson

### Format/Partition SD Card as ext4 file-system

Take the SD Card and connect it to your PC; you can get a SDcard-USB adaptor. On Ubuntu there is a application called "G-parted". Make sure it is installed:

`sudo apt-get install gparted`

Search for it and open it. Once you open it, then in the upper right corner you should see a dropdown box with different partitions (e.g. /dev/sda). Drop the box down and select the SD Card partition (for me it is /dev/sdb and the size says ~32gb, so thats the one i want). Select whatever partitions are in there and delete it all so that you have ~32gb of unallocated space. Then right click on the unallocated space, and select create new. Select `ext4` and give it a label of `R21.3.2`. Once you do this, you should then see a partition `/dev/sdb1'. It may seem confusing, but on x86 machines, an SD Card shows up like /dev/sdb , and on ARM boards it shows up as /dev/mmcblk1p1 , which makes sense since as i mentioned before mmcblk1p1 is the partition name for a SD card.

Then I ejected the SD Card from my computer, and plugged it into the jetson (which should already be booted into the internal memory). 

`lsblk` will show you all the mmcblk partitions; you should see both the mmcblk0p1 (eMMC) and mmcblk1p1 (SDCard).

`sudo mkfs.ext4 /dev/mmcblk1p1` Will then properly create the ext4 partiton on mmcblk0p1 (not sure if this could/or was already done in gparted, but doesnt hurt to re-partition if it was already done in gparted).

`sudo umount /dev/mmcblk1p1` to properly eject the SD Card from jetson and plug it back into your x86 machine. 

Remember, now that we are on x86 the SD Card partition will show up as `/dev/sdb1`. What we want to do now is copy the sample root file system files that we originally downloaded in the beginning, straight into the SD Card. **You have to mount the SD Card in a special way to do this:**

`mkdir /mnt/jetson`  <--- Creating a temporary folder. You can name it whatever: (e.g. /dev/superguyyy)

Then we want to mount the SD Card partition to the /mnt/jetson folder we just created. This will allow us to properly be able to normally edit files in a already-partitioned device.

`sudo mount /dev/sdb1 /mnt/jetson`

Now we want to copy the sample root filesystem straight into /mnt/jetson:

`cd ~/Jetson/L4T_21_3/Linux_for_Tegra/rootfs`

`sudo cp -a * /mnt/jetson && sync` **Make sure you dont forget the && sync**. (give this about 10 or so minutes)

Once its done, then unmount /mnt/jetson: `sudo umount /mnt/jetson` (**umount**, not u**n**mount)

## Configure extlinux.conf boot entry for u-boot

Now this part is kind of tricky and confusing. Here is the short breakdown of how the jetson u-boot bootloader works:

By default, u-boot does a scan for all available **mmc** partitions; mmc0 being internal, mmc1 being SD Card. The default boot priority is set like so:

1. SD Card (mmc1)
2. eMMC (mmc0)
3. ..few other types like SATA or USB

This basically means that u-boot always first searches for an SD Card partition to be present (mmc1). If no SD Card partition is available, then it will look for the next candidate in the list (mmc0), which will most definetely be there since we already flashed the internal and the mmcblk0p1 partition will always be present. The boot priority can obviously be changed, but you need to connect to the jetson over serial and interrupt the boot sequence to get into the u-boot menu. We dont need to/dont necessarily want to either, so i wont go into that. 

So the first thing you want to do is put the SD Card into the jetson. On Jetson, Type `lsblk` to make sure that mmcblk1p1 partition shows up. Now we will want to edit the `/boot/extlinux/extlinux.conf` file inside the SD Cards file system. So, we need to mount the SD Card partition to a temporary folder in /mnt, just like we did in the previous steps (make sure this is all done on jetson now):

`sudo mkdir /mnt/sdcard` (Like i said, you can name it whatever you want)

`sudo mount /dev/mmcblk1p1 /mnt/sdcard`

Now go into the /mnt/sdcard directory and then go into the /boot/extlinux/ folder:

`cd /mnt/sdcard/boot/extlinux`

List the files and you should now see 5 files, two of which we only **care about**:

* **extlinux.conf**
* jetson-tk1_extlinux.conf.emmc
* **jetson-tk1_extlinux.conf.sdcard**
* jetson-tk1_extlinux.conf.sata (i think its sata, doesnt matter)
* jetson-tk1_extlinux.conf.ntp (i think its ntp, doesnt matter)

You can look inside the extlinux.conf if you want, but basically it just describes to u-boot "If you chose me as a partition, here is the info for where to look for the kernel image i want you to load". So since as i said before, a SD Card partition is the first partition in u-boot search sequence, meaning, if u-boot recognizes that an SD Card partiton is available (mmc1) then it will load the /boot/extlinux/extlinux.conf file **from the SD Card partition**, and **NOT the eMMC partition**.

NOTE: The extlinux.conf thats on the internal memory basically just points to where the kernel image on the internal partition is, vs. the extlinux.conf on SD Card partition points u-boot to the kernel image on the mmcblk1p1 partition. 

So... back to being in the /mnt/sdcard/boot/extlinux folder...

We want to just copy what is in the jetson-tk1_extlinux.conf.sdcard into the extlinux.conf

`sudo cp jetson-tk1_extlinux.conf.sdcard extlinux.conf && sync`

`cd ~/` and then un-mount /mnt/sdcard with `sudo umount /mnt/sdcard`

`sudo reboot` and the Jetson should now boot into the SD Card Image.

### Add Grinch Kernel (R21.3.0 --> R21.3.2)

(Credit goes to Santyago Jarzebski)

(On Jetson)

`cd ~/Downloads`

`wget http://www.jarzebski.pl/files/jetsontk1/grinch-21.3.2/zImage`

`wget http://www.jarzebski.pl/files/jetsontk1/grinch-21.3.2/jetson-tk1-grinch-21.3.2-modules.tar.bz2`

`wget http://www.jarzebski.pl/files/jetsontk1/grinch-21.3.2/jetson-tk1-grinch-21.3.2-firmware.tar.bz2`

`sudo tar -C /lib/modules -vxjf jetson-tk1-grinch-21.3.2-modules.tar.bz2`

`sudo tar -C /lib -vxjf jetson-tk1-grinch-21.3.2-firmware.tar.bz2`

`sudo cp zImage /boot/zImage`

*_Enable SPI and replace .dtb file_*

`wget http://www.jarzebski.pl/files/jetsontk1/grinch-21.3.2/tegra124-jetson_tk1-pm375-000-c00-00.dtb -O /boot/tegra124-jetson_tk1-pm375-000-c00-00.dtb`

Now you can reboot, and waaalaahhh :)

------------------------------------------------

# Old Config (L4T 19.3)
1. Compile Kernel r19.3 (most stable with opencv4tegra lib release)
2. Install ROS on ARM (Indigo)
3. Install CUDA 6.0 https://developer.nvidia.com/linux-tegra-rel-19
3. Install opencv4tegra and make it work with ros
    * http://elinux.org/Jetson/Tutorials/OpenCV
    * Create dummy package using 'equivs' https://devtalk.nvidia.com/default/topic/779315/embedded-systems/jetson-tk1-opencv-and-ros/ http://shallowsky.com/blog/linux/install/blocking-deb-dependencies.html

# Hardware Setup After Install

### Turn off USB autosuspend 

1. `sudo su` -- become root user
2. `echo -1 > /sys/module/usbcore/parameters/autosuspend` -- (put this line in `/etc/rc.local` to do this on boot) 

### Set CPU to High-Performance

As of L4T r21.2.x, only 1 CPU is is running by default (power saving feature). You need to make sure that all 4 cores are running, and set them at their highest frequencies.

1. Open `/etc/rc.local` 
2. Set all CPU's online EXCEPT CPU0 because it is already on by DEFAULT.
    1. `echo 0 > /sys/devices/system/cpu/cpuquiet/tegra_cpuquiet/enable`
    2. `echo 1 > /sys/devices/system/cpu/cpu1/online`
    3. `echo 1 > /sys/devices/system/cpu/cpu2/online`
    4. `echo 1 > /sys/devices/system/cpu/cpu3/online`
    5. `echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor`

Refer to [Jetson Performance](http://elinux.org/Jetson/Performance)

## Useful links

http://devblogs.nvidia.com/parallelforall/low-power-sensing-autonomy-nvidia-jetson-tk1/

https://github.com/xlz/libfreenect2/wiki/Jetson-TK1-HOWTO

**Setup to Boot from SD CARD**
https://devtalk.nvidia.com/default/topic/809821/flash-jetson-tk1-on-sd-card/