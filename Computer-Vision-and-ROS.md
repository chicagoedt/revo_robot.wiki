# ROS/Images/OpenCV
### Useful links 
* [_**`image_pipeline`**_](http://wiki.ros.org/image_pipeline) is the stack for dealing with ROS Image messages. _The packages below_ are part of `image_pipeline`:
  1. [`image_view`](http://wiki.ros.org/image_view) 
      * Package used to view ROS Image messages.
  2. [`image_proc`](http://wiki.ros.org/image_proc?distro=indigo) 
      * Package used to process images (often takes input from camera driver or rosbag) and undistorts it. See [stereo_image_proc](http://wiki.ros.org/stereo_image_proc) for the stereo equivalent.
  3. [`camera_calibration`](http://wiki.ros.org/camera_calibration?distro=indigo) 
      * Package used to calibrate the camera (to get intrinsic parameters).
      * After calibrating the camera, the camera node (i.e. `usb_cam`) will take care of publishing the calibration information for that camera on the `/camera_info` topic along with the raw image topic.
    * [Intrinsic camera parameters](http://en.wikipedia.org/wiki/Camera_resectioning#Intrinsic_parameters) are those that are independent of the camera position or orientation. They are essentially focal length and the distortion coefficients.
    * [Extrinsic camera parameters](http://en.wikipedia.org/wiki/Camera_resectioning#Extrinsic_parameters) are those that describe the "coordinate system transformations from 3D world coordinates to 3D camera coordinates." In other words, how to turn the pixels in an image to points in 3D space.


* [`image_transport`](http://wiki.ros.org/image_transport) is the hidden layer underneath nodes that use ROS messages. Essentially, it takes care of publishing all the extra "topics" for the different compression formats (`image_transport` doesn't use ROS topics, but something very similar and transparent for the user).
     * ROS `Image` messages can be in RAW format (not encoded or compressed), or they can be compressed (in JPEG format mostly), in which case they would be `CompressedImage` ROS message types. In order to take care of all this nonsense compression magic, `image_transport` is used as a hidden layer underneath nodes that use ROS `Image` messages (such as `image_view` or `image_proc`).

* [Notes on Images in ROS](http://www.cse.sc.edu/~jokane/teaching/574/notes-images.pdf)
* Besides the image_resizer we have, you can also compress/decompress images in rosbags by playing them and recording them at the same time using the different transport (compressed or not). Also, check out [this](https://github.com/ros/rosbag_image_compressor) image_compressor node (this one uses PNG compression).

## Going from Image coordinates (pixels) to World coordinates (x,y,z relative to camera)
There's two approaches I can think of:

1. [This answer here](http://stackoverflow.com/questions/22389896/finding-the-real-world-coordinates-of-an-image-point). The main idea is that given an intrinsic camera matrix (obtained from calibration), we can multiply the inverse intrinsic matrix by the pixel coordinates to get a normalized x,y,z coordinate (think of this as the 3d Ray coming out from the center of the camera), which we will intersect with the ground plane (fixed known height). We can then solve for actual x and y coordinates.

2. Using a library (image_geometry) function called [projectPixelTo3dRay(uv)](http://docs.ros.org/api/image_geometry/html/python/#image_geometry.PinholeCameraModel.projectPixelTo3dRay), which will give us that 3D ray. Then we intersect it with our ground plane.

# Cameras and Lenses
* List of companies: 
    * [Pointgrey](http://www.ptgrey.com/camera-selector)
    * [Axis](http://www.axis.com/products/cam_acc/addon/lenses/cs_lenses/index.htm)
    * [Edmund Optics](http://www.edmundoptics.com/)
    * [Thor Labs](http://www.thorlabs.de/navigation.cfm?guide_id=2025)

* [Axis Lens Guide](http://classic.www.axis.com/products/video/camera/about_cameras/lens.htm)
* [Edmund Optics Imaging Resource Guide](http://www.edmundoptics.com/capabilities/imaging-optics/imaging-resource-guide)
* Read all this about [lenses](http://www.ptgrey.com/KB/10694) and [here also](http://www.wikihow.com/Choose-a-Lens-Aperture-%28F-Stop%29).
* What to lookout for: 
    * The lens `focal length` and the camera `image sensor` size determine the `field of view` you get. 
    * Also watch out for `aperture size` and `vignetting`. 

* How to calculate [Angle of view](https://en.wikipedia.org/wiki/Angle_of_view): 
    * First find the image sensor dimensions (check link below). 
    * Then find the lens focal length. 
    * Then plug them into this equation:

      ![angle of view](https://upload.wikimedia.org/math/c/9/6/c9652413291248e3eb7413571cadb79c.png)

* Don't worry too much about lens mount types because there's adapters out there. Usually C-mount or CS-mount are what we'll need. (CS cam and C lens can be used with a spacer, but not vice versa)
* [List of image sensor dimensions](https://en.wikipedia.org/wiki/Image_sensor_format#Table_of_sensor_formats_and_sizes).
* Possibly use DSLR cameras: use [Python scripts](http://magiclantern.wikia.com/wiki/Remote_control_with_PTP_and_Python) to remote control cameras.
* [Global vs Rolling shutter](http://www.ptgrey.com/KB/10028)
* [CCD vs CMOS](http://electronics.howstuffworks.com/cameras-photography/digital/question362.htm) sensor types
* [Iris features](http://www.axis.com/products/video/camera/about_cameras/iris.htm) (basically controllable aperture. Auto-iris works best for changing lighting conditions but might suffer diffraction lens flare artifacts under bright light)

# General Overview
**ignore this section for now**

### First Approach
* Stereo camera driver node publishes raw image topics.
* stereo_image_proc subscribes to these images and publishes a pointcloud of everything.
* Some node listens to pointcloud and separates ground points and above-ground points.
* The ground points are thrown into line_detection, which has to figure out which pixels these points came from (reconstruct an image of the ground), and then find the lines in that ground image. Once the lines are found in the image, we pick the points that correspond to these line pixels and publish those points into the costmap
* The above-ground points are thrown into costmap as barrels and obstacles.
![diagram of first method](https://copy.com/WfK0Uam84Ja4)

### Second Approach
* Stereo camera driver node publishes raw image topics. 
* line_detection subscribes to raw image and publishes image with only lines. stereo_image_proc1 then subscribes to the line images and publishes line pointcloud to costmap (line layer).
* in parallel, stereo_image_proc2 **also** subscribes to raw images and publishes pointcloud of everything. A ground_chopper node subscribes to this pointcloud and chops off ground (publishes above ground pointcloud to costmap obstacle layer)
![diagram of second method](https://copy.com/NUfDJBVFNGyG)