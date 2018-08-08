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

After completing the OS setup, [[ROS can be downloaded, installed, and a catkin workspace can be set up | ROS Installation]].