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
First, [download the tarball](https://www.96boards.org/documentation/consumer/rock/downloads/ubuntu.md.html) from the RK-group website.

Path to the tarball and extract it:
```
cd /path/to/tarball
tar -xvzf rock960_ubuntu_server_16.04_arm64_20180115.tar.gz
cd rock960_ubuntu_server_16.04_arm64_20180115
```
This directory should contain `rk3399_loader_v1.08.106.bin`, a Readme, and `system.img`.

#### Step 3: Boot into MaskRom mode
Next, it is important to boot into MaskROM mode on the Rock960. To do so:

1. Plug in the Rock960 to an appropriate power source
2. Plug in the USB C-type to A-type cable to your host machine and the Rock960
3. Press and hold the 'MaskROM' button
4. While holding the 'MaskROM' button, quickly press the 'RESET' button
5. Release the 'MaskROM' button

Now we can check to see if the Rock960 appears on the host PC. Type `system_profiler SPUSBDataType` into the terminal on the host PC. A listing of all USB-connected devices should appear. Find one whose vendor ID shows `Rockchip`. If it doesn't appear, try repeating the above steps while holding the MaskROM button for longer before resetting.

#### Step 4: Prepare flash environment
From your current working directory, run the following command to download and run the mini-loader to initialize the DRAM on the Rock960.
```
rkdeveloptool db rk3399_loader_v1.08.106.bin
```
#### Step 5: Flash images onto ROCK960 eMMC and reboot
Write the `system.img` file to the Rock960's eMMC with:
```
rkdeveloptool wl 0 system.img
```
After it finishes, reboot with:
```
rkdeveloptool rd
```
Now disconnect the host PC, plug in a keyboard, and HDMI display. A login screen should greet you. To setup the OS and install the necessary software, please see [[OS Initialization]].