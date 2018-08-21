Now that ROS has been installed, OpenCV can be installed. It will be installed in `/opt`, where the SD card is mounted. This allows space to be saved onboard the Rock960.

### Downloading Dependencies
OpenCV uses a lot of image-processing dependencies, so first those need to be downloaded:
```
sudo apt-get install build-essential checkinstall cmake pkg-config yasm  git gfortran libjpeg8-dev libjasper-dev libpng12-dev libtiff5-dev libavcodec-dev libavformat-dev libswscale-dev libdc1394-22-dev libxine2-dev libv4l-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev qt5-default libgtk2.0-dev libtbb-dev libatlas-base-dev libfaac-dev libmp3lame-dev libtheora-dev libvorbis-dev libxvidcore-dev libopencore-amrnb-dev libopencore-amrwb-dev x264 v4l-utils libprotobuf-dev protobuf-compiler libgoogle-glog-dev libgflags-dev
```
Next python and pip need to be installed and updated:
```
sudo apt-get install python-dev python-pip python3-dev python3-pip
sudo -H pip2 install -U pip numpy
sudo -H pip3 install -U pip numpy
```
Now OpenCV can be downloaded.

### Downloading OpenCV
Both OpenCV 3.1.0 and the third-party folders need to be downloaded. To do so:
```
cd /opt
git clone https://github.com/opencv/opencv.git
cd opencv 
git checkout 3.1.0 
cd ..
```
And
```
cd /opt
git clone https://github.com/opencv/opencv_contrib.git
cd opencv_contrib
git checkout 3.1.0
cd ..
```
Next OpenCV will be compiled.

### Building OpenCV
To build OpenCV:
```
cd opencv
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE \
      -D CMAKE_INSTALL_PREFIX=/usr/local \
      -D INSTALL_C_EXAMPLES=ON \
      -D INSTALL_PYTHON_EXAMPLES=ON \
      -D WITH_TBB=ON \
      -D WITH_V4L=ON \
      -D WITH_QT=ON \
      -D WITH_OPENGL=ON \
      -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
      -D BUILD_EXAMPLES=ON ..
```
This will configure OpenCV with CMake. Next it will be built with:
```
make -j4
sudo make install
sudo sh -c 'echo "/usr/local/lib" >> /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig
```
This should build OpenCV.