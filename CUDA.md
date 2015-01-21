Currently we aren't using any custom-written CUDA code, but this tutorial was ported over from the old wiki.

# Introduction (from Wikipedia)
CUDA (formerly Compute Unified Device Architecture) is a parallel computing platform and programming model created by NVIDIA and implemented by the graphics processing units (GPUs) that they produce. Using CUDA, the latest Nvidia GPUs become accessible for computation like CPUs. Unlike CPUs, however, GPUs have a parallel throughput architecture that emphasizes executing many concurrent threads slowly, rather than executing a single thread very quickly.

Quick Installation Guide (Linux)

* Make sure the Linux distro is supported (check [CUDA toolkit release notes](http://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html)).
* Make sure gcc is installed.
* Download and install the [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-downloads). Refer to the [Linux Getting Started Guide](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/index.html) for installation instructions.
* **Note: **Steps needed not mentioned in above guide (using Ubuntu 10.04 and 12.04) include making symbolic links to libglut.so and libcuda.so (because of a difference in file names). It's usually solved by linking your libglut.so file (just apt-get install freeglut3 if you don't have it) to /usr/lib/ directory. Sometimes, the file name has to be changed from libglut.so.3 to libglut.so. Use this [link](http://stackoverflow.com/questions/13081854/cannot-install-cuda-5-samples-on-ubuntu-12-04) for help. Also, use the nvidia driver that comes with the toolkit instead of whatever Ubuntu offers to install as proprietary driver.