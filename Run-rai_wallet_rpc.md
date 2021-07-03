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

## 2. Create Config
```
./rai_wallet_rpc --config_create --callback_url=https://YOUR-APP-DOMAIN.COM/A-LONG-ENOUGH-SECURE-TOKEN --representative=#rai_***#

#--callback_url=Your APP's access point for processing wallet events such as receive/send/credit
#--representative=it's recommended to use your own node account as representative to achieve node reward,
#which is shown when the rai_node starts. Or you can use any of the official nodes below:
#rai_391mam7h9gxedh3bg9ge44tmbt3c5mutott7ug99u6eqdouwgftzed1tz9i5
#rai_3fbshbikq9w5pz8hpm4bcp1ugzamkqq8sqpch6qd4oy1bwrwdzjpj6fyhbio
#rai_1pypba9m6biy44zhdw8csa5imd3aaw6w6nbhh58zijf4hrgfres44ate77ug
#rai_11nfiez6ubhgstcro88t8i3ucu9qze156tue5qg71fo3ghnoc1r8djbpnmqb
```
## 2. Change wallet server [optional]
If you have [rai_wallet_server.py](https://github.com/raicoincommunity/Raicoin/wiki/Run-rai_wallet_server.py) running, please change the wallet server to your own.
```
vi wallet_rpc_config.json 

{
    "version": "1",
    "rpc": {
        "address": "0.0.0.0",
        "port": "7177",
        "enable_control": "true",
        "whitelist": [
            "127.0.0.1"
        ]
    },
    "wallet": {
        "version": "1",
        "server": "wss://YOUR-OWN-RAI-WALLET-SERVER.COM",  ###CHANGE TO YOUR OWN WALLET SERVER###
        "preconfigured_representatives": [
            "rai_391mam7h9gxedh3bg9ge44tmbt3c5mutott7ug99u6eqdouwgftzed1tz9i5"
        ]
    },
    "callback_url": "http:\/\/127.0.0.1\/callback",
    "auto_credit": "true",
    "auto_receive": "true",
    "receive_minimum": "1RAI",
    "rai_api_key": "C7E8857F7D88B5FFEF611C4D100CCC5B"
}
```
## 3. Start rai_wallet_rpc
In first run, you must specify a seed.dat to create the wallet and set up password for it: 
```
screen -S rai_wallet_rpc
./rai_wallet_rpc --key=seed.dat
#Input the seed.dat's password you set in step 1
#Set up password for the new wallet
#Retype the wallet password

#ctrl+a+d to leave screen, let rai_wallet_rpc running in the background
screen -r rai_wallet_rpc #to resume the screen
```
Otherwise, just run without any parameters and enter the wallet password:
```
./rai_wallet_rpc
#Input the wallet password
```

## 4. Send rpc requests to control wallet
* Only POST requests are allowed.
* The data format should be JSON object.
* All requests should contain a 'rai_api_key' field for authorization. You can set it in the http header or put it directly in JSON object.
* The value of 'rai_api_key' can be found in wallet_rpc_config.json  
[See details for wallet rpc APIs](https://github.com/raicoincommunity/Raicoin/wiki/Wallet-RPC)

## 5. Process wallet events from rai_wallet_rpc
When rai_wallet_rpc finish any action on the account, it will POST the event message to the callback_url you provide in the wallet_rpc_config.json. 

* Send event
```
{   'amount': '10000000000',
    'amount_in_rai': '10 RAI',
    'block': {   'account': 'rai_3bkdfk9id6acbqfma7iah4gahk6irhufaw4pkceitwe9ttgemubixqc7iemu',
                 'balance': '797500000000',
                 'counter': '1',
                 'credit': '2',
                 'extensions': [{'length': '10', 'type': 'note', 'value': '1392968668'}],
                 'extensions_length': '14',
                 'height': '57',
                 'link': 'rai_1ikz4dmpt8m63hnt69b81977nsdozzsfgd7nd67oknnbsunkhmffm1sdox9m',
                 'opcode': 'send',
                 'previous': 'B8E5A17F7BFAA00D507EF81927AC2F658711DF7587A657263B1F207452BA3540',
                 'representative': 'rai_1nwbq4dzmo7oe8kzz6ox3bdp75n6chhfrd344yforc8bo4n9mbi66oswoac9',
                 'signature': 'F7693A320F53CF7570E1B50BB01A4F2F38AAE1EB9CD9A4DABBF80CAE26DEB0FA97' 
                              'FFF452C27A47DA979B08C6FD54F999D53E2A2E3099A2509AF41CCB912BD309',
                 'timestamp': '1600070356',
                 'type': 'transaction'},
    'hash': 'A29E0E532A6D0AC7784DE3075B27013603872A8FC01C3A5C46AC0C3E4C5D7AFB',
    'notify': 'account_send',
    'request': {   'action': 'account_send',
                   'amount': '10000000000',
                   'note': '1392968668',
                   'timestamp': '1600070352',
                   'to': 'rai_1ikz4dmpt8m63hnt69b81977nsdozzsfgd7nd67oknnbsunkhmffm1sdox9m'},
    'success': ''}
```
 (1) **notify**: identifies the event name.  
 (2) **request**: contains the original rpc request you sent previously.  
 (3) **amount**: specifies how many raw coins sent in decimal string, 1RAI = 10^9 raw.  
 (4) **hash**: the hash of the block.  
 (5) **block**: block details.

* Receive event
```
    {   'amount': '30000000000',
    'amount_in_rai': '30 RAI',
    'block': {   'account': 'rai_3bkdfk9id6acbqfma7iah4gahk6irhufaw4pkceitwe9ttgemubixqc7iemu',
                 'balance': '847500000000',
                 'counter': '3',
                 'credit': '2',
                 'extensions': '',
                 'extensions_length': '0',
                 'height': '59',
                 'link': '0E527BA98FD30923396A40266494CE1BE984F6BDA41C4D022DB37CDA747B5A03',
                 'opcode': 'receive',
                 'previous': '02357F23DD2244F6B55CAC7AC9C117347A43ECFAC35E8909F51B8DDFF34D90E6',
                 'representative': 'rai_1nwbq4dzmo7oe8kzz6ox3bdp75n6chhfrd344yforc8bo4n9mbi66oswoac9',
                 'signature': '16B4ADEF878163FA8200CAB8C12819435257091E3853193EA01ECA4F0BBC023A30ED4ECCCED0F126BF04853BB5D79447D52151FD26CC6B018B42B7FCDB930500',
                 'timestamp': '1600071141',
                 'type': 'transaction'},
    'hash': 'EE664793FE5D660A28585AC0F84232F435AE9BA94F7C0B215FBE14BD5F88E83F',
    'notify': 'account_receive',
    'source_block': {   'account': 'rai_3wiuzumk8nkgknkaze1grhrcid33xr4g85p6d91pjurq1es3cz3qbq3znr4c',
                        'balance': '2934105527252094',
                        'counter': '9',
                        'credit': '25',
                        'extensions': [{'length': '16', 'type': 'sub_account', 'value': 'your_app_user_id'}],
                        'extensions_length': '20',
                        'height': '1542',
                        'link': 'rai_3bkdfk9id6acbqfma7iah4gahk6irhufaw4pkceitwe9ttgemubixqc7iemu',
                        'opcode': 'send',
                        'previous': '71ED8566AED79B32E3D86FBCB5170831AEBF2C67729A452F1AC38CFE2D1EF99D',
                        'representative': 'rai_16zh585frh9umq1ts4kzfs3uxiyynt5pheyg8frnjou9n8566fsw8ro3bwpb',
                        'signature': '00C848AB8F4685E1E4DACE6463090D0F485687B25E418329B2F5814721829009C9871CAA9BD2BF1AA8B7A03CD290BB05CC21C077686735A57D4CC1AE9DACFA06',
                        'timestamp': '1600071135',
                        'type': 'transaction'},
    'success': ''}

```
 (1) **notify**: identifies the event name.  
 (2) **amount**: specifies how many raw coins received in decimal string, 1RAI = 10^9 raw.  
 (3) **hash**: the hash of the block.  
 (4) **block**: details of the receive block.  
 (5) **source_block**: the source block is where the block is receiving coins from, it's a block of the sender's account. It's recommended to use 'sub_account' extension field to carry the user id in your app. In this case, you don’t need to manage a lot of Raicoin accounts for your users. Users send coins to you in the address format: rai_*your-only-raicoin-account*_*user-id-in-your-system*.  

* Error event
```
{   'error': 'Not enough balance',
    'notify': 'account_send',
    'request': {   'action': 'account_send',
                   'amount': '100000000000000',
                   'to': 'rai_1ikz4dmpt8m63hnt69b81977nsdozzsfgd7nd67oknnbsunkhmffm1sdox9m'}}
```
 (1) **notify**: identifies the event name.  
 (2) **request**: contains the original rpc request you sent previously.  
 (3) **error**: the failure reason.
