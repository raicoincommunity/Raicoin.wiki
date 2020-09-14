It's a Raicoin wallet client with rpc apis enabled, the interface to integrate Raicoin to your system.  

# Hardware recommendations
*  2GB RAM 
*  Dual-Core CPU
*  100 Mbps bandwidth (1TB or more of available monthly bandwidth)
*  SSD-based hard drive with 20GB+ of free space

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
# Installation and Usage
## 1. Create key pair
```
./rai_wallet_rpc --key_create --file=seed.dat
#Input password
#Retype passowrd
```
_**Important===> backup the seed.dat and remember the password, you may need it to restore your wallet**_  

