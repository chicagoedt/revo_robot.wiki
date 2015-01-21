# CLEAN INSTALL (Flashing)

1. Compile Kernel r19.3 (most stable with opencv4tegra lib release)
2. Install ROS on ARM (Indigo)
3. Install CUDA 6.0 https://developer.nvidia.com/linux-tegra-rel-19
3. Install opencv4tegra and make it work with ros
    * http://elinux.org/Jetson/Tutorials/OpenCV
    * Create dummy package using 'equivs' https://devtalk.nvidia.com/default/topic/779315/embedded-systems/jetson-tk1-opencv-and-ros/ http://shallowsky.com/blog/linux/install/blocking-deb-dependencies.html

# SETUP AFTER INSTALL

USB works better when autosuspend is turned off: 

`sudo su`    /* become root user 
`echo -1 > /sys/module/usbcore/parameters/autosuspend`
(put this line in `/etc/rc.local` to do this on boot) 
