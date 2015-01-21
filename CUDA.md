Currently we aren't using any custom-written CUDA code, but this tutorial was ported over from the old wiki.

# Introduction (from Wikipedia)
CUDA (formerly Compute Unified Device Architecture) is a parallel computing platform and programming model created by NVIDIA and implemented by the graphics processing units (GPUs) that they produce. Using CUDA, the latest Nvidia GPUs become accessible for computation like CPUs. Unlike CPUs, however, GPUs have a parallel throughput architecture that emphasizes executing many concurrent threads slowly, rather than executing a single thread very quickly.

# Quick Installation Guide (Linux)

* Make sure the Linux distro is supported (check [CUDA toolkit release notes](http://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html)).
* Make sure gcc is installed.
* Download and install the [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-downloads). Refer to the [Linux Getting Started Guide](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/index.html) for installation instructions.
* **Note: **Steps needed not mentioned in above guide (using Ubuntu 10.04 and 12.04) include making symbolic links to libglut.so and libcuda.so (because of a difference in file names). It's usually solved by linking your libglut.so file (just apt-get install freeglut3 if you don't have it) to /usr/lib/ directory. Sometimes, the file name has to be changed from libglut.so.3 to libglut.so. Use this [link](http://stackoverflow.com/questions/13081854/cannot-install-cuda-5-samples-on-ubuntu-12-04) for help. Also, use the nvidia driver that comes with the toolkit instead of whatever Ubuntu offers to install as proprietary driver.


# Getting a Basic Understanding of CUDA
CUDA code can be saved as a .cu file, and is compiled by the nvcc (from the installed CUDA toolchain). Obviously, the GPU runs the CUDA code (not the CPU). The terminology used is **"host" (for the CPU) and "device" (for the GPU).**
Refer to the general procedure below.

## Kernels
Functions in CUDA are called "kernels" (will be used interchangeably here). Kernels are basically all the actual CUDA code. Note: some restrictions apply to what kernels can do (they can't be recursive or return any values or use variable number of arguments or use system memory).
Kernel qualifiers are special keywords that indicate what type of kernel is being defined. They can be one of three types:
* __global__ (these kernels are called by the host, and are run on the device; the basic kind of kernel that the host will invoke the device to run)
* __device__ (these kernels are called by the device and run on the device; think of them as helper methods that are called within __global__ kernels)
* __host__ (normal host function; doesn't run on device. Basically normal C function that the host runs. Same if no qualifier is included)
Furthermore, whenever the host calls a kernel, it has to specify certain launch configurations in triple brackets **\<\<\<numberOfBlocks, numberOfThreadsPerBlock\>\>\>**.

## Memory Handling
The device cannot access the host memory (RAM) directly, and in the same way, the host cannot access the device memory (GPU RAM). The solution around this is to copy the data back and forth from the host memory to the device memory (and vice versa). The method called to copy the data back and forth is:
* **cudaMemcpy(void* dest, void* src, size_t sizeInBytes, enum direction);**

dest is the destination pointer, src is the source pointer, and direction is (usually) either cudaMemcpyHostToDevice or cudaMemcpyDeviceToHost
To allocate memory on the device, you use the cudaMalloc method (analogous to plain ol' C). The syntax is:
* **cudaMalloc( void \*\* devPtr, size_t sizeInBytes);**

This function basically reserves memory for a pointer and gives it a specific size in bytes.
To deallocate memory on the device, you use the cudaFree method (again, same as plain C). The syntax is:
* **cudaFree( vid \*\* devPtr);**

This function releases memory previously allocated by cudaMalloc().

## Blocks and Threads (TODO)
This concept is the final piece in the puzzle. Once I understand this, coding CUDA will be a breeze.

## General Procedure
The basic procedure is to first Malloc the needed pointers (or data structures) on the device memory. Then, we copy the required data (the stuff that will go into the kernel) from the host memory to the device memory. We then call the kernel with the Malloc'ed pointers as arguments (there are also the blocks and threads configuration parameters). Afterwards, we copy the data back from the device memory to the host memory. Finally, we free the Malloc'ed pointers we made on the device memory.

## Example Code (TODO)
Fill this in later on...