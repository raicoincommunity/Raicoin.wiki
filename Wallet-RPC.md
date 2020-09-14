# Overview
* Only POST requests are allowed.
* The data format should be JSON object.
* All requests should contain a 'rai_api_key' field for authorization. You can set it in the http header or put it directly in JSON object.
* The value of 'rai_api_key' can be found in wallet_rpc_config.json

# RPC interfaces of raicoin_wallet_rpc
## 1. current_account
Get the working account in the wallet, in current version only one account is allowed.  
**Request:**
```
{"action": "current_account"}
```
**Response:**


# Reference:
https://github.com/raicoincommunity/Raicoin/blob/master/rai/rai_wallet_rpc/wallet_rpc.cpp#L178