The objective is to detected marked lanes (sprayed white lines) on grass. The major steps are:

1. Filter the image
2. Identify Lines
3. Transform the image to a pointcloud

This page will contain a list of line detection algorithms (specific step-by-step algorithms for taking camera images and extracting lines from them).

# Flowcharts for possible implementations of the three stages
## Stage 1: Filtering
![filtering stage flowchart](https://api.genmymodel.com/projects/_zhAv4JMzEeS5h4H2KE1sXg/diagrams/_AVFzIXVjEDKNyMv249e-sg/svg)
## Stage 2: Line Detection
* [Line Segment Detection](http://marcosnietoblog.wordpress.com/2012/04/28/line-segment-detection-opencv-c-source-code/). Result: doesn't work well with the broken-up lines we get. Results in sporadic short lines (not full long lines like in Hough).
* RANSAC (not implemented yet, check [here](https://github.com/canderegg/cfg_obj/pull/1) occasionally to see if the package is fixed).
* Hough Transform + some form of clustering. Currently hough is implemented in its own node, but the results are multiple lines on top of each other. We can either cluster them (average each bundle of lines into one proper line) or just dilate the lines and use those as pixels and send them out to costmap).
* OpenCV's fitLine. Implemented into its own node. Outliers drastically reduce accuracy, no way this will work unless we use some sort of clustering method to remove outliers or something.
* Why not use Blob detection to rule out noise? We look at the two most well-connected blobs of pixels and filter everything else out (anything that's not a big enough blob is ruled out)

## Stage 3: Transforming to Pointcloud
* Running two instances of lane detection using stereo, with stereo_image_proc outputting pointcloud.
* Given a pointcloud before and running lane detection on the recontsructed image, we can choose pixels and get back the pointcloud with which those pixels were reconstructed from.
* Just perform an [inverse-perspective mapping](http://marcosnietoblog.wordpress.com/2014/02/22/source-code-inverse-perspective-mapping-c-opencv/) (basically converting from pixel space to real-world space).


# List of comprehensive (fleshed-out) algorithms to be prototyped and tested
1. 2014 IGVC line detection (official name: BackprojectGrass-Skeletonize): Refer to the [2014 Design Report](https://www.dropbox.com/s/gggppojoen45e1s/EDT%202014%20IGVC%20Design%20Report.pdf?dl=0).
![IGVC 2014 Line Detection](https://api.genmymodel.com/projects/_zhAv4JMzEeS5h4H2KE1sXg/diagrams/_zhB-BJMzEeS5h4H2KE1sXg/svg)
The basic idea is to filter out the grass based on its hue (using HSV color scheme) using histogram backprojection (using the training [image here](https://drive.google.com/file/d/0B1Ba5iax8CW8aEYtVWh0Q1Z6NU0/view?usp=sharing)), and then (assuming all that remains is the white lines and some random small noise lines from the grass) run a Gaussian Blur on it, then apply a global threshold based on normalized image brightness (from the ROI only), equalize Histogram, apply adaptive threshold, and then skeletonize it (erode and dilate until only it's only a single pixel thick). These remaining pixels were assumed to be the lines and were sent as a pointcloud.

2. Modification of #1 (official name: BackprojectGrass-Hough-Skeletonize). Basically, after filtering the grass out (histogram backprojection), we run a Hough transform, and select all the pixels around those Hough lines (you can dilate the lines themselves and binary AND the original pixels to get these pixels). This should eliminate all the remaining noise that was left out by stupid histogram backprojection. Now we proceed with the rest (check if we have to use blur, either before Hough, after Hough, or not at all)...

3. Backproject, blur, then Gabor filter. Very good results. Only issue: we can't use backprojection (because we don't have RGB data on our new camera) to filter out most of the noise to make Gabor filter useful. Otherwise, it thinks all the grass blades are lines. Check out the Python code I wrote for it (super easy).

4. Some sort of contrast/brightness control if the hardware (camera) supports it.

# List of line detection steps or tools that could be used as part of a line detection algorithm
1. [Robust Eigenvalue Analysis](http://www.sciencedirect.com/science/article/pii/S0167865503001880)
2. Hough Transforms (in many forms)
3. Skeletonizing (erosion and dilation)
4. Histogram backprojection to extract colors
5. RANSAC and other related interpolation(?) methods
6. Reconstructing a disparity image from pointcloud (to remove pixels from the image which are not on the ground e.g. barrels or sawhorses with white stripes on them)
7. Edge detection/Canny/Contours
8. Gabor filter
9. Dynamic/Directional Brightest pixel threshold (per row or column). Here's how Brightest pixel threshold normally works: for every row of pixels in the image, you find the brightest pixel and zero out all other pixels (like a binary threshold). Do that for every row. This works great but only if the lanes are vertical in the image. So my idea is to change the direction at which you take brightest pixel (instead of looking at every row, you could look at every column, or look diagonally). I will try doing all 3 at the same time (row, column, diagonal) and use the three images to find lines (maybe average the lines or take the best one or merge the images).
10. Subtraction filter for bright top of image (similar to histogram equalization?)
11. Look at [Hough transform + clustering](http://www.biblioteca.uma.es/bbldoc/tesisuma/16603667.pdf) in order to get the actual line (instead of the many overlayed but not colinear lines). Also consider just straight up line-segment clustering on Hough results like using [Eigenclustering](http://pdf.aminer.org/000/067/494/grouping_line_segments_using_eigenclustering.pdf).
12. Adaptive Histogram Equalization (CLAHE), which is only available in OpenCV 3.0.
13. Since the direction of the lanes doesn't change too drastically, we should look for lanes that are similar in slope to current ones. Based on current slope of the lanes, set the direction of the kernels when filtering (like in Gabor) to be similar.
14. Applying histogram equalization AFTER initial thresholding (such as with backprojection) will spread the values around so a second thresholding stage will be less sensitive. **Maybe not, apparently. It seems that equalizing the histogram after backprojection might lead to making the bright lines a bit faded**
15. In order to solve the problem of lineFit not working for multiple lines, we can use clustering (think PCA) to cluster lines into separate clusters. This could even work great to remove noise (by only grabbing largest 1 or 2 clusters and throwing away small ones)

# Stuff to look into
* [This guy's thesis](http://scholar.lib.vt.edu/theses/available/etd-05262005-103758/unrestricted/bacha_thesis.pdf)
* Inverse perspective mapping in OpenCV to transform from image coordinates to world coordinates (not necessary with stereo images because it's already taken care of).

# TODOs
* Improve backprojection training (write a node that reads a bag, and saves the normalized histogram into a csv which is later read when backprojection training is performed).
* Look into clustering.
* Look into ml/statistical-learning methods for lane detection
* Determine whether monochrome (black and white) images are sufficient enough to perform line detection algorithms

* If they are not, use build on Basheer’s code from last year

* Research how to implement a RANSAC algorithm (create a “line of best fit” through the points we come up with)

* Point Cloud Ground Plane Extraction (we don’t want the point clouds of the ground, just the barrels)

* Filter out grass of image

* Good place to start http://en.wikipedia.org/wiki/Edge_detection#See_also