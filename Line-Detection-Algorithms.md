This page will contain a list of line detection algorithms (specific step-by-step algorithms for taking camera images and extracting lines from them).

1. 2014 IGVC line detection: Refer to the [2014 Design Report](https://www.dropbox.com/s/gggppojoen45e1s/EDT%202014%20IGVC%20Design%20Report.pdf?dl=0).
The basic idea is to filter out the grass based on its hue (using HSV color scheme) using histogram backprojection, and then (assuming all that remains is the white lines and some random small noise lines from the grass) run a Gaussian Blur on it, then apply a global threshold based on normalized image brightness (from the ROI only), equalize Histogram, apply adaptive threshold, and then skeletonize it (erode and dilate until only it's only a single pixel thick). These remaining pixels were assumed to be the lines and were sent as a pointcloud.

2. [Robust Eigenvalue Analysis](http://www.sciencedirect.com/science/article/pii/S0167865503001880)