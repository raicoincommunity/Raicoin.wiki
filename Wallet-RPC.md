# Overview
* Only POST requests are allowed.
* The data format should be JSON object.
* All requests should contain a 'rai_api_key' field for authorization. You can set it in the http header or put it directly in JSON object.
* The value of 'rai_api_key' can be found in wallet_rpc_config.json
* You can add any extra fields in the request, the wallet will ignore them, but pass back in callback message.

# RPC interfaces of raicoin_wallet_rpc

## 1. account_info
Get account information.  
**Request:**
```
{
    "action":"account_info",  
    "account":"rai_1ikz4dmpt8m63hnt69b81977nsdozzsfgd7nd67oknnbsunkhmffm1sdox9m"  
}
```
**Response:**
```
```
## 2. account_send
Send coins to other.  
**Request:**
```
{  
    "action": "account_send",  
    "amount": "100000000000000",  
    "to": "rai_1ikz4dmpt8m63hnt69b81977nsdozzsfgd7nd67oknnbsunkhmffm1sdox9m",  
    "note": "will be wrote into block, optional"  
}
```
**Response:**
```
{
    "success": "",
    "ack": "account_send"
}
```
or
```
{
    "error": "error reason",
    "ack": "account_send"
}
```
## 3. block_query


## 4. current_account
Get the working account in the wallet, in current version only one account is allowed.  
**Request:**
```
{"action": "current_account"}
```
**Response:**
```
{
    "account": "rai_3bkdfk9id6acbqfma7iah4gahk6irhufaw4pkceitwe9ttgemubixqc7iemu",
    "ack": "current_account"
}
```

## 4. status

# Reference:
https://github.com/raicoincommunity/Raicoin/blob/master/rai/rai_wallet_rpc/wallet_rpc.cpp#L178