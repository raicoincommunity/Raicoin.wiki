It's a python script, work as wallet server and load balancer. The load balance feature is still in developing.
# Hardware recommendations
*  2GB RAM 
*  Dual-Core CPU
*  100 Mbps bandwidth (1TB or more of available monthly bandwidth)
*  SSD-based hard drive with 10GB+ of free space

# Software requirements
* linux: Ubuntu 18.04+, Debian 9+, Centos 8+
* python: 3.6+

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
## 2. python libs  
```
sudo pip3 install -U pip
sudo pip3 install -U python-dotenv
sudo pip3 install -U uvloop
sudo pip3 install -U aiohttp
```
