**Jpeg turbo**  
[libjpeg-turbo](http://libjpeg-turbo.virtualgl.org/) is a fork of the original IJG libjpeg which uses SIMD to accelerate baseline JPEG compression and decompression. libjpeg is a library that implements JPEG image encoding, decoding and transcoding.
libjpeg-turbo is generally 2-4x as fast as [libjpeg](http://www.ijg.org/).  

`mkdir jpeg-turbo`  
**Download libjpeg-turbo**
`http://sourceforge.net/projects/libjpeg-turbo/files/1.3.0/libjpeg-turbo-1.3.0.tar.gz/download`  
or `svn checkout svn://svn.code.sf.net/p/libjpeg-turbo/code/trunk libjpeg-turbo-code`  
Or from : `https://github.com/aumuell/libjpeg-turbo/archive/master.zip`  


Extract the source files.  
`tar xvzf libjpeg-turbo-1.3.0.tar.gz` OR `unzip libjpeg-turbo-master.zip`  depending on your archive.  
`cd libjpeg-turbo-1.3.0`  
`mkdir build`  
`cd build`  
`../configure --enable-static`  
Open the Makefile (in the build directory) to add the compiler flags.  
`gedit Makefile`  
Find "CFLAGS" in the Makefile to add the C compiler flags. (Ctrl+F).  
Replace that line with:   
`CFLAGS =-O3 -mfpu=neon -mcpu=cortex-a9 -mfloat-abi=hard -ftree-vectorize -ftree-vectorizer-verbose=9 -fPIC`  
Similarly Find the "CXXFLAGS" and replace it to :  
`CXXFLAGS = -g -O2 -mcpu=cortex-a9 -mfloat-abi=hard -ftree-vectorize -ftree-vectorizer-verbose=9 -fPIC`  
`sudo make`  
`sudo make install`  

**DOne**  
libjpeg-turbo is now installed at /opt/libjpeg-turbo  



========================================================================
Visit <http://praveenpalanisamy.com> for related projects and wikis on Robotics and Computer Vision.
