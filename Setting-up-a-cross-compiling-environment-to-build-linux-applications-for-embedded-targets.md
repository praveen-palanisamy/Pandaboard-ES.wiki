## **Setting up a cross compiling environment for developing linux applications for embedded targets.**
This wiki will walk you through the process of setting up a cross compiling environment on a Linux machine (Ubuntu 12.04,x64) for developing linux applications for the Pandaboard ES. The same procedure should work on other linux platforms too.

**NOTE:** _This wiki assumes you have the basic knowledge required to understand the overall process. This wiki will just help you with the process. In case you encounter terms/tools you are not familiar with, feel free to open a new tab, google it, understand it and comeback!_

###**REQUIREMENTS:**
* A cross compiling toolchain for the pandaboard ES.
* Standard Libraries (libc,libstdc++ (for C/C++ development) ) compiled for the Pandaboard ES.
* Scratchbox2
* Qemu

#### **Obtaining a cross compiling toolchain:**
The ubuntu repositories have a compiler for the ARM targets.You can install it by typing the following in a terminal:

`sudo ap-get install gcc-arm-linux-gnueabihf`



Note that it compiles for ARM cores with VFP units. > gnuabihf> indicates GNU embedded application binary interface hard float.
This comes with GCC 4.7 . In case you want a recent version of GCC to have an improved auto vectorization support for utilizing the NEON co-processor for SIMD, you can download the pre-built toolchain binaries from [LInaro's website ( link to bz2 archive to be used on a linux machine)](http://releases.linaro.org/13.05/components/toolchain/binaries/gcc-linaro-arm-linux-gnueabihf-4.8-2013.05_linux.tar.bz2).
# to be continued