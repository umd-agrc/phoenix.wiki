Following the [[setup of the OS | OS Initialization]], ROS can be installed. ROS-Kinetic Kame is the version of ROS used here, as it supports Ubuntu-server Xenial. First, ROS is installed through the package manager, then a catkin workspace for ROS development is setup.

### ROS Installation
To install ROS-Kinetic Kame (or `ros-kinetic` as it is referred to in this guide) please follow [this guide from ROS's documentation](http://wiki.ros.org/kinetic/Installation/Ubuntu). There are some points worth noting about the installation process before beginning:

* ROS needs space. Check your `/` storage space with `df -h` and make sure there is enough space. If there is not (e.g., there are only 2GB of space on the root partition), it is most likely an installation issue caused by the `rkdeveloptool` software. Reinstall and setup Ubuntu again. This should fix the issue and leave you with 16GB of space.
* When following ROS's guide, please note that `lsb_release -sc` is not installed. This utility returns the variable name for Ubuntu, which is `xenial`. You may substitute `xenial` for `$(lsb_release -sc)` throughout the guide.
* Additionally, install the `ros-kinetic-ros-base` packages as outlined in the installation tutorial. This lacks GUI tools like rviz. Since ubuntu server lacks a GUI, this is not a problem and will save space for the installation.

This should allow you to install ROS with ease. One ros-kinetic has been installed, proceed to following section to set up the catkin workspace.
