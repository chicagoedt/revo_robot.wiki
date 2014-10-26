# ROS and Images and OpenCV
## Useful links
* [Notes on Images in ROS](http://www.cse.sc.edu/~jokane/teaching/574/notes-images.pdf)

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