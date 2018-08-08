The Rock960 supports [Ubuntu server 16.04](http://releases.ubuntu.com/16.04/), which the RK-group has released as a [pre-packaged binary](https://www.96boards.org/documentation/consumer/rock/downloads/ubuntu.md.html). For the Rotocrawler project, the OS needs to flashed to the eMMC storage onboard the Rock960 Pro. To do so, please follow the appropriate guide for your host PC's operating system.

### Linux (Debian)
Please use [this guide](https://www.96boards.org/documentation/consumer/rock/installation/linux-mac-rkdeveloptool.md.html), posted by the RK-group.

### MacOSX
This process is similar to the Linux flashing, but it differs slightly. While there is a guide posted by the RK-group for use, it has errors in it.

#### Step 1: RKdeveloptool
Please install [homebrew](https://brew.sh/).

A few packages are necessary for `rkdeveloptool` to install properly. Please `brew` the following:

```
brew install autoconf automake pkg-config libusb libusb-compat
```
Clone the `rkdeveloptool` source and build:
```
git clone https://github.com/rockchip-linux/rkdeveloptool
cd rkdeveloptool
autoreconf -i
./configure
make
```
And copy the built files into `/usr/local/lib`:
```
sudo cp rkdeveloptool /usr/local/lib
```
#### Step 2: Download the OS Image
