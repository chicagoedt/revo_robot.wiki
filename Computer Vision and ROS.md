# ROS and Images and OpenCV
## Useful links
* [Notes on Images in ROS](http://www.cse.sc.edu/~jokane/teaching/574/notes-images.pdf)

# Line Detection ROS nodes
## image_resizer
This node takes in CompressedImage messages, resizes them (using input from dynamic_reconfigure), then publishes them to `/resized_image/compressed` topic as CompressedImage messages.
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