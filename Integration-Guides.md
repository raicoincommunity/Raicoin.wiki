# 1. Solutions
There are 3 solutions to integrate Raicoin to your applications. Correspond to the number of your users: small, medium or large.  

## 1.1 Solution 1
![option 1](https://raicoin.org/assets/img/integration/o1.png)

## 1.2 Solution 2
![option 2](https://raicoin.org/assets/img/integration/o2.png)

## 1.3 Solution 3
![option 3](https://raicoin.org/assets/img/integration/o3.png)

# 2. Components
## 2.1 Nginx
It works as a reverse proxy, processes all SSL related things, then forward requests to other **LOCAL** Raicoin's components. You can find more details here:[Nginx docs](https://nginx.org/en/docs/)  
## 2.2 rai_node
It's Raicoin network's core application. These nodes implement raicoin protocol. See [How to run a node](https://github.com/raicoincommunity/Raicoin/wiki/Run-a-Node)
## 2.2 rai_wallet_rpc
It's a Raicoin wallet client with rpc apis to control it. See [How to run rai_wallet_rpc](https://github.com/raicoincommunity/Raicoin/wiki/Run-rai_wallet_rpc)
## 2.3 rai_wallet_server.py
It's a python script, work as wallet server and load balancer. See [How to run rai_wallet_server.py](https://github.com/raicoincommunity/Raicoin/wiki/Run-rai_wallet_server.py)

