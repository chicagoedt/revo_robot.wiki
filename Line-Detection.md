# General Overview
* Stereo camera driver node publishes raw image topics.
* Line detection node subscribes to raw images and publishes images with only lines in them.
* stereo_image_proc subscribes to these line images and publishes a pointcloud of them.
* that gets plugged into costmap...