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

## Going from Image coordinates (pixels) to World coordinates (x,y,z relative to camera)
There's two approaches I can think of:

1. [This answer here](http://stackoverflow.com/questions/22389896/finding-the-real-world-coordinates-of-an-image-point). The main idea is that given an intrinsic camera matrix (obtained from calibration), we can multiply the inverse intrinsic matrix by the pixel coordinates to get a normalized x,y,z coordinate (think of this as the 3d Ray coming out from the center of the camera), which we will intersect with the ground plane (fixed known height). We can then solve for actual x and y coordinates.

2. Using a library (image_geometry) function called [projectPixelTo3dRay(uv)](http://docs.ros.org/api/image_geometry/html/python/#image_geometry.PinholeCameraModel.projectPixelTo3dRay), which will give us that 3D ray. Then we intersect it with our ground plane.

# Stuff to look into
* [This guy's thesis](http://scholar.lib.vt.edu/theses/available/etd-05262005-103758/unrestricted/bacha_thesis.pdf)

# TODOs
* Look into clustering.
* Look into ml/statistical-learning methods for lane detection