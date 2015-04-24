# Install L4T 21.3.2 (Boot from SD card Image)

The **first thing** that you need to do if you want to boot from an SD card image is flash the eMMC (Internal memory - 16gb). The reason you want to do this is so that the bootloader (u-boot) can be hard coded to always use the u-boot bootloader image from the internal memory. The reason you want to do this is so that in the case you pull out the SD card we will later setup to want and use, and still want to boot the Jetson without a SD card in it, the startup process will still be able to point to the path of the bootloader (u-boot). 

So, in order to flash the internal memory first, you will want to first:

`mkdir -p ~/Jetson/L4T_21.3`

We will only be flashing R21.3 and not R21.3.2 because R21.3.2 is the modified Grinch Kernel that we will want on the SD card; we could put the grinch kernel on eMMC if we wanted to, but not necessary to just want to boot from SD Card.

Next, grab the file for Linux4Tegra R21.3.0

`wget http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra124_Linux_R21.3.0_armhf.tbz2`

Then grab a sample linux root-filesystem

`wget http://developer.download.nvidia.com/embedded/L4T/r21_Release_v3.0/Tegra_Linux_Sample-Root-Filesystem_R21.3.0_armhf.tbz2`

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