# ROS and Images and OpenCV
## Useful links and nodes and stuff to know
* [image_pipeline](http://wiki.ros.org/image_pipeline) is the stack for dealing with ROS Image messages. The packages below are part of `image_pipeline`:
  1. [`image_view`](http://wiki.ros.org/image_view) is a package used to view ROS Image messages.
  2. [`image_proc`](http://wiki.ros.org/image_proc?distro=indigo) is a package used to process images (often takes input from camera driver or rosbag) and undistorts it. See [`stereo_image_proc`](http://wiki.ros.org/stereo_image_proc) for the stereo equivalent.
  3. [`camera_calibration`](http://wiki.ros.org/camera_calibration?distro=indigo) is used to calibrate the camera (to get intrinsic parameters).
    * After calibrating the camera, you basically save the intrinsic parameters to a YAML file that is read by the camera driver or `image_proc`, which then sends it as CameraInfo messages.
    * [Intrinsic camera parameters](http://en.wikipedia.org/wiki/Camera_resectioning#Intrinsic_parameters) are those that are independent of the camera position or orientation. They are essentially focal length and the distortion coefficients.
    * [Extrinsic camera parameters](http://en.wikipedia.org/wiki/Camera_resectioning#Extrinsic_parameters) are those that describe the "coordinate system transformations from 3D world coordinates to 3D camera coordinates." In other words, how to turn the pixels in an image to points in 3D space.
* ROS `Image` messages can be in RAW format (not encoded or compressed), or they can be compressed (in JPEG format mostly), in which case they would be `CompressedImage` ROS message types. In order to take care of all this nonsense compression magic, `image_transport` is used as a hidden layer underneath nodes that use ROS `Image` messages (such as `image_view` or `image_proc`).
* [`image_transport`](http://wiki.ros.org/image_transport) is the hidden layer underneath nodes that use ROS messages. Essentially, it takes care of publishing all the extra "topics" for the different compression formats (`image_transport` doesn't use ROS topics, but something very similar and transparent for the user).
* [Notes on Images in ROS](http://www.cse.sc.edu/~jokane/teaching/574/notes-images.pdf)
* Besides the image_resizer we have, you can also compress/decompress images in rosbags by playing them and recording them at the same time using the different transport (compressed or not). Also, check out [this](https://github.com/ros/rosbag_image_compressor) image_compressor node (this one uses PNG compression).

# Line Detection ROS nodes
## image_resizer
This node takes in CompressedImage messages, resizes them (using input from dynamic_reconfigure), then publishes them to `/resized_image/compressed` topic as CompressedImage messages. This node is currently used to convert 1080p rosbag image files to lower resolutions (by running this node and rosbagging its output). Note that this changes the topic of the images. You can just [remap the topics](http://answers.ros.org/question/9248/how-do-you-remap-a-topic/) from the rosbag to fix that.
### Node requirements:
1. OpenCV needs to be installed.
2. Uses `dynamic_reconfigure` (just run `rqt_reconfigure` node to change its parameters).

### Subscribed Topics:
* `/camera/image_raw/compressed`, which is of type `sensor_msgs/CompressedImage`. This is basically the input image.

### Published Topics:
* `/resized_image`, which is of type `sensor_msgs/CompressedImage`. This is the output.

### Important launch files:
* `image_resizer.launch` to just run the node and `rqt_reconfigure`.
* `image_resizer_view.launch` to run the node, `rqt_reconfigure`, and two `image_view` nodes (one for input image and one for output image).

## 2014 line_detector (still under development and being changed)
This is the current line_detection node that was used for 2014 IGVC. The algorithm is described in [this wiki page as #1 and called BackprojectGrass-Skeletonize](https://github.com/chicagoedt/Software_IGVC/wiki/Line-Detection-Algorithms#list-of-comprehensive-fleshed-out-algorithms-to-be-prototyped-and-tested). 

### Node requirements:
1. you must have a [training .png file](https://drive.google.com/file/d/0B1Ba5iax8CW8aEYtVWh0Q1Z6NU0/view?usp=sharing) placed in `<line_detection_package>/misc/training_images/` and called `training_for_backprojection_1.png`.
2. OpenCV needs to be installed (cv_bridge is no longer required).
3. Uses `dynamic_reconfigure` (just run `rqt_reconfigure` node to change its parameters).

### Subscribed Topics:
* `/camera/image_raw/compressed`, which is of type `sensor_msgs/CompressedImage`. This is basically the input image.

### Published Topics:
* `/line_image`, which is of type `sensor_msgs/CompressedImage`. This is an optional output image (used for debugging and checking the algorithm for finding lines). It's just a black image with white pixels where the lines are found.
* `/line_data`, which is of type `sensor_msgs/PointCloud2`. This is the actual output intended to be thrown into the map as pointcloud data.

### Important launch files:
* For running the node and viewing both input and output images, run the `only_line_detection_and_image_view.launch` file. This is the most useful launch file to run for testing and debugging. It also launches the `rqt_reconfigure` to change the parameters using `dynamic_reconfigure`. This should help you figure out what parameter values to use for the algorithm.

### TODO's
* ~~Use ROS parameters to change the parameters (dynamic reconfigure would be epic).~~ Correction: dynamic_reconfigure **is** epic! I know because I tried it... It's done! :)
* Look for [open issues with "vision" label](https://github.com/chicagoedt/Software_IGVC/issues?q=is%3Aopen+is%3Aissue+label%3Avision)

## Backproject-noskel
Modified version of Backprojection-skeletonize, except it skips the adaptive-threshold (for intensity) + skeletonize filter at the end. This effectively lets it output an image with different intensity values instead of having a binary single-pixel width lines. This should be considered as a good starting point to run more line detection algorithms on (such as Hough, RANSAC, etc.) Refer to the [wiki page on line detection algorithms](https://github.com/chicagoedt/Software_IGVC/wiki/Line-Detection-Algorithms).

### Node requirements:
1. you must have a [training .png file](https://drive.google.com/file/d/0B1Ba5iax8CW8aEYtVWh0Q1Z6NU0/view?usp=sharing) placed in `<line_detection_package>/misc/training_images/` and called `training_for_backprojection_1.png`.
2. OpenCV needs to be installed (cv_bridge is no longer required).
3. Uses `dynamic_reconfigure` (just run `rqt_reconfigure` node to change its parameters).

### Subscribed Topics:
* `/camera/image_raw/compressed`, which is of type `sensor_msgs/CompressedImage`. This is basically the input image.

### Published Topics:
* `/line_image`, which is of type `sensor_msgs/CompressedImage`. This is an optional output image (used for debugging and checking the algorithm for finding lines). It's essentially a black image with white pixels, whose intensity values indicate probability of belonging to a line.
* `/line_data`, which is of type `sensor_msgs/PointCloud2`. This is the actual output intended to be thrown into the map as pointcloud data.

### Important launch files:
* `backprojectgrass_noskel_image_view_reconfig.launch` basically runs the entire thing with `rqt_reconfigure` and two `image_view` nodes (one for input image and one for output image).

# General Overview
**ignore this section for now**

## First Approach
* Stereo camera driver node publishes raw image topics.
* stereo_image_proc subscribes to these images and publishes a pointcloud of everything.
* Some node listens to pointcloud and separates ground points and above-ground points.
* The ground points are thrown into line_detection, which has to figure out which pixels these points came from (reconstruct an image of the ground), and then find the lines in that ground image. Once the lines are found in the image, we pick the points that correspond to these line pixels and publish those points into the costmap
* The above-ground points are thrown into costmap as barrels and obstacles.
![diagram of first method](https://copy.com/WfK0Uam84Ja4)

## Second Approach
* Stereo camera driver node publishes raw image topics. 
* line_detection subscribes to raw image and publishes image with only lines. stereo_image_proc1 then subscribes to the line images and publishes line pointcloud to costmap (line layer).
* in parallel, stereo_image_proc2 **also** subscribes to raw images and publishes pointcloud of everything. A ground_chopper node subscribes to this pointcloud and chops off ground (publishes above ground pointcloud to costmap obstacle layer)
![diagram of second method](https://copy.com/NUfDJBVFNGyG)