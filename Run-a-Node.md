# Hardware recommendations
*  2GB RAM 
*  Dual-Core CPU
*  100 Mbps bandwidth (2TB or more of available monthly bandwidth)
*  SSD-based hard drive with 40GB+ of free space

# OS requirements
* linux: Ubuntu 18.04+, Debian 9+, Centos 8+

# Prerequisites
## 1. screen
* Ubuntu/Debian:  
``` 
sudo apt install screen  
```
* CentOS
```
dnf install screen
```
## 2.UDP Tuning
Increase OS UDP buffers to improve performance.
* Ubuntu/Debian/CentOS
```
vi /etc/sysctl.conf

#append the following lines at the end of sysctl.conf
net.core.rmem_max=33554432
net.core.rmem_default=33554432
net.core.netdev_max_backlog=100000
net.ipv4.udp_rmem_min=8388608

#make the changes effective
sysctl -p
```
# Installation and Usage
## 1. Create key pair
```
./rai_node --key_create --file=key.dat
cd ~/Raicoin
pwd #print where key.dat is stored
```
_**Important===> backup the key.dat and remember the password.**_  
## 2. Start Node
```
screen -S node
./rai_node --daemon --key=key.dat
#input password of the key.dat
#press CTRL+a+d to leave screen and let the daemon running
#use 'screen -r node' command to resume screen
```
## 3. Configure your account to receive node reward:
```
cd ~/Raicoin
vi config.json
# change 'reward_to' field to your own account which is created by rai_wallet.
# stop rai_node and start it again to make the change effective.
```
## 4. Change your wallet account's representative to the node account:
In the rai_wallet app, click "Settings", enter the node account(shown when node start) and click "Change representative", done!