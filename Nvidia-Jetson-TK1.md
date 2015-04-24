# Fresh Install (Flashing)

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