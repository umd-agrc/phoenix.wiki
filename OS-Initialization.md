After the [[OS Installation]] of Ubuntu Server 16.04, the operating system (OS) needs to be setup. This process is described below.

### First login
When you boot the Rock960, you should be greeted by a login screen. The default login information is given below:
```
login: rock
password: rock
```
You may change the password with `passwd` after logging in.

### Establish Root Privileges
The `sudo` command does not work at this stage of setup, and will return the error,
```
sudo: unable to resolve host rock960
```
Fortunately this is easily fixed. First, path where your hostname is stored:
```
cd /etc
hostname
```
this will return the hostname of the current machine (usually rock960).

Second, the localhost needs to be modified. To do this, we'll use VIM (n.b., nano and emacs are not available at this point). To edit the appropriate file, enter:
```
vim /etc/hosts
```
Once in VIM, you'll see an empty file. Add the following (keeping tab-alignment in place for readability).
```
127.0.0.1    localhost.localdomain localhost
127.0.1.1    rock960
```
Note: if your hostname is different than `rock960`, enter that for the 127.0.1.1 IP Address.

Now sudo should run.

### Connecting to a wifi connection
The Rock960 does not have ethernet, but does have an onboard wifi interface. Ubuntu server uses the Network Manger to manage its networks; so while there are other ways of setting up the network in Linux, the Network Manager will be the one used in this guide.

#### Enable wifi management
First, enable the wifi network by editing the `NetworkManager.conf` file. To do so, enter the following:
```
cd /etc/NetworkManager
sudo vim NetworkManager.conf
```
Then change the last line from `false` to `true`. This will enable the wifi card on the Rock960.

#### Connect to wifi network
First, determine the name of the wifi interface:
```
nmcli d
```
Then turn on the wifi radio
```
nmcli r wifi on
```
Then list the available networks
```
nmcli d wifi list
```
And finally connect to the network of choice,
```
nmcli d wifi connect <SSID> password <password>
```
where `<SSID>` is the name of the network and `<password>` is the password.

### Using a secure shell
Now that the Rock960 is connected to the same network, it is far easier to work on from the host PC used to set it up. To do so, use a secure shell to connect to the Rock960. Assuming the same MacOSX/Linux computer will be used here as was used before, please enter the following into the host PC's terminal:
```
ssh rock@rock960
```
A message will be printed to the console:
```
The authenticity of host 'sample.ssh.com' cannot be established.
DSA key fingerprint is 04:48:30:31:b0:f3:5a:9b:01:9d:b3:a7:38:e2:b1:0c.
Are you sure you want to continue connecting (yes/no)?
```
Enter `yes` and connect. The login screen will be shown in the host PC's terminal. From here on, all commands are issued through this secure shell.

### Mounting the SD card
To be able to install ROS Kinetic Kame on the Rock in the next step, additional storage is needed. Insert the microSD card into the Rock960's SD card-holder. Then, over SSH, format it with the following commands. **WARNING**: This will erase all data on the SD card!
```
lsblk -l
```
This returns information about the various partitions. If unsure of which partition is the SD card, remove the SD card and run the above command again. Take note of the path variable associated with the SD card.

Then run
```
sudo umount /dev/mmcblk0
sudo parted /dev/mmcblk0
# It will now enter the parted utility
(parted) mklabel gpt
(parted) quit
# This exits the parted utility
fdisk /dev/mmcblk0
p
n
   p
   <sector>
   <size>
p
t
w
mkfs.ext3 /dev/mmcblk0p1
e2label /dev/mmcblk0p1 opt
```
Replace `<sector>` and `<size>` with the sectors allocated to the partition and the size of the partition, respectively (it should be all of the SD card). Additionally, make sure to select the `ext4` filesystem when pressing `t`. The above process formats the SD card as an ext4 file system in a GUID partition table, which matches the installed OS on the eMMC flash memory.

#### Mounting the SD card
After formatting it, mount it to the Rock960's filesystem. This will be done manually to establish the mounting point, but afterwards the process will be automated, as explained in the following section.

Using the path-id found from `lsblk -l`, mount the SD card with the following,
```
mkdir /media/extsd
mount </path/id> /media/extsd
```
This will create a directory for the mounting point, and then mount the SD card there.

#### Automated mounting
Once the mount point has been created, the `/etc/fstab` file must be properly configured. This will enable automatic mounting of the SD-card. **NOTE**: it is important that this is done properly, as failure to do so may brick the Rock960!

First, determine the UUID values of the mounted drives with `blkid`. They should be the two mounted partitions under `/` and `/opt`.

At this point, using a preferred command line editor, edit `/etc/fstab` and replace the commented line with the following:
```
# /etc/fstab
# static file system information
#
# This file is not used by the kernel, but rather by mount(8) and umount(8)
# (and by some day fsck(8)). Comment lines have "#" in the first column.
#
# For more information see fstab(5) man page.
#
# device                                  directory     type   options         freq pass
UUID=b921b045-1df0-41c3-af44-4c6f280d3fae /             ext4   defaults        1    1
UUID=832C-1F0F                            /opt          ext4   defaults        0    0
UUID=4EBC-EC28                            /boot         vfat   umask=000       0    2
```
replacing the UUID's of the `/` directory and the SD card (mounted at `/opt`) with their appropriate values. This completes the OS setup and initialization.

After completing the OS setup, [[ROS can be downloaded, installed, | ROS Installation]]  and a [[catkin workspace can be set up | Workspace Creation]].