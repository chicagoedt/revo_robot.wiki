# General Overview
* Stereo camera driver node publishes raw image topics.
* stereo_image_proc subscribes to these images and publishes a pointcloud of everything.
* Some node listens to pointcloud and separates ground points and above-ground points.
* The ground points are thrown into line_detection, which has to figure out which pixels these points came from (reconstruct an image of the ground), and then find the lines in that ground image.
* The above-ground points are thrown into costmap as barrels and obstacles.