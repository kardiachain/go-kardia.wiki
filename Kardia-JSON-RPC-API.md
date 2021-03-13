- [JSON RPC API](#json-rpc-api)
    - [JavaScript API](#javascript-api)
    - [JSON-RPC Endpoint](#json-rpc-endpoint)
    - [JSON-RPC support](#json-rpc-support)
    - [Curl Examples Explained](#curl-examples-explained)
    - [JSON-RPC methods](#json-rpc-methods)
    - [JSON RPC API Reference](#json-rpc-api-reference)

# JSON RPC API

## JavaScript API

To talk to an Kardia node from inside a JavaScript application use the [kardiaTool](https://github.com/kardiachain/kardiaTool) library, which gives a convenient interface for the RPC methods.

## JSON-RPC Endpoint

Default JSON-RPC endpoints:

| Client | URL |
|-------|:------------:|
| Go |http://0.0.0.0:8545 |
| Go |https://rpc.kardiachain.io |


### Go

Start Kardia network [README] (https://github.com/kardiachain/go-kardiamain/tree/master/README.md)

change the default port (8545) and listing address (0.0.0.0) with:

## JSON-RPC support

Currently, the Go client of Kardia node supports JSON-RPC 2.0 via HTTP.  
Additional protocols such as IPC and WS will be supported in the future.

## Curl Examples Explained

The curl options below might return a response where the node complains about the content type, this is because the `--data` option sets the content type to `application/x-www-form-urlencoded` . If your node does complain, manually set the header by placing `-H "Content-Type: application/json"` at the start of the call.

The examples also do not include the URL/IP & port combination which must be the last argument given to curl e.x. `0.0.0.0:8545`

## JSON-RPC methods

* [node_nodeInfo](#node_nodeInfo)
* [node_peers](#node_peers)
* [node_datadir](#node_datadir)
* [kai_blockNumber](#kai_blockNumber)
* [kai_getBlockByHash](#kai_getBlockByHash)
* [kai_getBlockByNumber](#kai_getBlockByNumber)
* [kai_getBlockHeaderByNumber](#kai_getBlockHeaderByNumber)
* [kai_getBlockHeaderByHash](#kai_getBlockHeaderByHash)
* [kai_kardiaCall](#kai_kardiaCall)
* [kai_newFilter](#kai_newFilter)
* [kai_newBlockFilter](#kai_newBlockFilter)
* [kai_uninstallFilter](#kai_uninstallFilter)
* [kai_getFilterChanges](#kai_getFilterChanges)
* [kai_getFilterLogs](#kai_getFilterLogs)
* [kai_getLogs](#kai_getLogs)
* [kai_validator](#kai_validator)
* [kai_validators](#kai_validators)
* [tx_sendRawTransaction](#tx_sendRawTransaction)
* [tx_pendingTransactions](#tx_pendingTransactions)
* [tx_getTransaction](#tx_getTransaction)
* [tx_getTransactionReceipt](#tx_getTransactionReceipt)
* [account_balance](#account_balance)
* [account_nonce](#account_nonce)
* [account_getCode](#account_getCode)
* [account_getStorageAt](#account_getStorageAt)

## JSON RPC API Reference

***

#### node_nodeInfo
Returns information of current node which provide JSON-RPC endpoint.

##### Parameters
none

##### Returns
`Object` - information of current node.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "node_nodeInfo",
    "params": [],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result": {
        "protocol_version":{
            "p2p":1,
            "block":1,
            "app":1
        },
        "id":"fbd5e2afb7c0a7862b06964e29e676bf02183256",
        "listen_addr":"tcp://0.0.0.0:3000",
        "network":"",
        "version":"1.0.0",
        "channels":"20212223383000",
        "moniker":"KAI-Validator-1",
        "other":{
            "tx_index":"on",
            "rpc_address":""
        }
    }
}
```

***

#### node_peers
Returns a list of peers which current node connects to.

##### Parameters
none

##### Returns
`Object` - list of peers which current node connects to.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "node_peers",
    "params": [],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result":[
        {
            "node_info":{
                "protocol_version":{
                    "p2p":1,
                    "block":1,
                    "app":1
                },
                "id":"c60de907fd861b0f9936b74bff9d1c7f693da099",
                "listen_addr":"tcp://0.0.0.0:3000",
                "network":"",
                "version":"1.0.0",
                "channels":"20212223383000",
                "moniker":"KAI-Validator-3",
                "other":{
                    "tx_index":"on",
                    "rpc_address":""
                }
            },
            "is_outbound":true,
            "connection_status":{
                "Duration":863087178122147,
                "SendMonitor":{
                    "Start":"2020-11-30T10:04:05.3Z",
                    "Bytes":1994547550,
                    "Samples":1135242,
                    "InstRate":961,
                    "CurRate":4797,
                    "AvgRate":2311,
                    "PeakRate":293070,
                    "BytesRem":0,
                    "Duration":863087180000000,
                    "Idle":640000000,
                    "TimeRem":0,
                    "Progress":0,
                    "Active":true
                },
                "RecvMonitor":{
                    "Start":"2020-11-30T10:04:05.3Z",
                    "Bytes":0,
                    "Samples":1045790,
                    "InstRate":0,
                    "CurRate":0,
                    "AvgRate":0,
                    "PeakRate":0,
                    "BytesRem":0,
                    "Duration":863087180000000,
                    "Idle":863087180000000,
                    "TimeRem":0,
                    "Progress":0,
                    "Active":true
                },
                "Channels":[
                    {
                        "ID":0,
                        "SendQueueCapacity":10,
                        "SendQueueSize":0,
                        "Priority":1,
                        "RecentlySent":0
                    },
                    {
                        "ID":32,
                        "SendQueueCapacity":100,
                        "SendQueueSize":0,
                        "Priority":5,
                        "RecentlySent":2235
                    },
                    ...
                ]
            },
            "remote_ip":"13.212.86.71"
        },
        ...
    ]
}
```

***

#### node_datadir
Returns the data directory of current node.

##### Parameters
none

##### Returns
`String` - data directory of current node.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "node_datadir",
    "params": [],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result":"/home/.kardia"
}
```

***

#### kai_blockNumber
Returns the number of the most recent block.

##### Parameters
none

##### Returns
`QUANTITY` - integer of the current block number the client is on.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_blockNumber",
    "params": [],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result":20500
}
```

***

#### kai_getBlockByHash

Returns information of a block by hash.

##### Parameters
1. `DATA`, 32 Bytes - Hash of a block.

```js
params: [
   '0xe376ec64341771606e5546b4ca35a1a6b75ee3d5145a99d05071826d1527331'
]
```
##### Returns
`Object` - A block object, or `null` when no block was found:

- `hash`: `DATA`, 32 Bytes - hash of the block. `null` when its pending block.
- `height`: `QUANTITY` - the block height. `null` when its pending block.
- `lastBlock`: `DATA` - the last block ID. `null` when its pending block.
- `commitHash`: `DATA` - hash of last commit. `null` when its pending block.
- `time`: `QUANTITY` - the unix timestamp for when the block was collated.
- `numTxs`: `QUANTITY` - the number of transactions in the block.
- `gasLimit`: `QUANTITY` - the maximum gas allowed in this block.
- `gasUsed`: `QUANTITY` - the total used gas by all transactions in this block.
- `rewards`: `QUANTITY` - the reward for chosen proposer for finalizing this block.
- `proposerAddress`: `DATA`, 20 Bytes - address of the chosen proposer who finalizing this block.
- `dataHash`: `DATA`, 32 Bytes - hash of block data.
- `receiptsRoot`: `DATA`, 32 Bytes - hash of the transactions.
- `logsBloom`: `DATA`, 256 Bytes - the bloom filter for the logs of the block. `null` when its pending block.
- `validatorsHash`:  `DATA`, 32 Bytes - hash of current validators set.
- `nextValidatorHash`:  `DATA`, 32 Bytes - hash of next validators set.
- `consensusHash`: `DATA`, 32 Bytes - hash of the block consensus.
- `appHash`: `DATA`, 32 Bytes - hash of current state.
- `evidenceHash`: `DATA`, 32 Bytes - hash evidences list.
- `txs`: `Array` - Array of transaction objects in this block.
- `receipts`: `Array` - Array of receipt objects in this block.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_getBlockByHash",
    "params": [
        "0xd2f1676793dd04d21d8839db810b074376c2f492e0b97ab03135288403016ae5"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result":{
        "hash":"0xd2f1676793dd04d21d8839db810b074376c2f492e0b97ab03135288403016ae5",
        "height":468106,
        "lastBlock":"0xf93ed1ef25e65dffe69b38713b65c78fde393aa7eb4d49d12e7bcf92c4a4bc1f",
        "commitHash":"0x798f0312a9db18c52f9a7961cd5cf8b2ecca1fdf8176f8f93b08bf243d3a5041",
        "time":"2020-12-10T10:12:55.594643535Z",
        "numTxs":0,
        "gasLimit":150000000,
        "gasUsed":0,
        "rewards":"15021079522649060320",
        "proposerAddress":"0x2923391187B3cc2c0453501D2c6b793982DB66A3",
        "dataHash":"0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421",
        "receiptsRoot":"",
        "logsBloom":"",
        "validatorHash":"0xa0d049f496064b5c57fb7d49f7bcca1d4718a549b42b840b3a9baf533636cb0f",
        "nextValidatorHash":"0xa0d049f496064b5c57fb7d49f7bcca1d4718a549b42b840b3a9baf533636cb0f",
        "consensusHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
        "appHash":"0x2ff200f591e893f288414abae2c7b1322b686de8b76f6d30e02bac10696ac449",
        "evidenceHash":"0x0000000000000000000000000000000000000000000000000000000000000000",
        "txs":[],
        "receipts":[]
    }
}
```

***

#### kai_getBlockByNumber
Returns information about a block by block number.

##### Parameters
1. `QUANTITY|TAG` - integer of a block number, or the string `"earliest"`, `"latest"` or `"pending"`, as in the [default block parameter](#the-default-block-parameter).

```js
params: [
    468106 // block number 436
]
```

##### Returns
See [kai_getBlockByHash](#kai_getblockbyhash)

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_getBlockByNumber",
    "params": [
        468106
    ],
    "id": 1
}'
```
Result see [kai_getBlockByHash](#kai_getBlockByHash)

***

#### kai_getBlockHeaderByNumber
Returns header fields of a block by block number.

##### Parameters
1. `QUANTITY|TAG` - integer of a block number, or the string `"earliest"`, `"latest"` or `"pending"`, as in the [default block parameter](#the-default-block-parameter).

```js
params: [
    468106 // block number 436
]
```

##### Returns
See [kai_getBlockByHash](#kai_getblockbyhash)

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_getBlockHeaderByNumber",
    "params": [
        468106
    ],
    "id": 1
}'
```
Result see [kai_getBlockByHash](#kai_getBlockByHash)

***

#### kai_getBlockHeaderByHash
Returns header fields of a block by block hash.

##### Parameters
1. `DATA`, 32 Bytes - Hash of a block.

```js
params: [
    "0xe376ec64341771606e5546b4ca35a1a6b75ee3d5145a99d05071826d1527331"
]
```

##### Returns
See [kai_getBlockByHash](#kai_getblockbyhash)

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_getBlockHeaderByHash",
    "params": [
        "0xe376ec64341771606e5546b4ca35a1a6b75ee3d5145a99d05071826d1527331"
    ],
    "id": 1
}'
```
Result see [kai_getBlockByHash](#kai_getBlockByHash)

***

#### kai_kardiaCall
Make a static call (not creating a transaction) for interacting with blockchain.

##### Parameters
1. `Object` - Needed parameters to make a call.

```js
"params": [
    {
        "data": "0x1904bb2e000000000000000000000000FBD5e2aFB7C0a7862b06964e29E676bf02183256",
        "from": "0x",
        "gas": 900000,
        "gasPrice": 1,
        "to": "0x0000000000000000000000000000000000001337",
        "value": 0
    },
    "latest"
],
```

##### Returns
`DATA` - the call result.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_kardiaCall",
    "params": [
        {
            "data": "0x1904bb2e000000000000000000000000FBD5e2aFB7C0a7862b06964e29E676bf02183256",
            "from": "0x",
            "gas": 900000,
            "gasPrice": 1,
            "to": "0x0000000000000000000000000000000000001337",
            "value": 0
        },
        "latest"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "error": {
        "code": -32000,
        "message": "execution reverted"
    }
}
```

***

#### kai_newFilter
Creates a filter object, based on filter options, to notify when the state changes (logs).
To check if the state has changed, call [kai_getFilterChanges](#kai_getFilterChanges).

A note on specifying topic filters:
Topics are order-dependent. A transaction with a log with topics [A, B] will be matched by the following topic filters:

- `[]` “anything”
- `[A]` “A in first position (and anything after)”
- `[null, B]` “anything in first position AND B in second position (and anything after)”
- `[A, B]` “A in first position AND B in second position (and anything after)”
- `[[A, B], [A, B]]` “(A OR B) in first position AND (A OR B) in second position (and anything after)”

##### Parameters
1. `Object` - The filter options:
- `fromBlock`: `QUANTITY|TAG` - (optional, default: `"latest"`) Integer block number, or `"latest"` for the last mined block or `"pending"`, `"earliest"` for not yet mined transactions.
- `toBlock`: `QUANTITY|TAG` - (optional, default: `"latest"`) Integer block number, or "latest" for the last mined block or `"pending"`, `"earliest"` for not yet mined transactions.
- `address`: `DATA|Array`, 20 Bytes - (optional) Contract address, or a list of addresses from which logs should originate.
- `topics`: `Array of DATA`, - (optional) Array of 32 Bytes `DATA` topics. Topics are order-dependent. Each topic can also be an array of DATA with “or” options.

```js
"params": [
    "fromBlock": 1,
    "toBlock": 2,
    "address": "0x8888f1f195afa192cfee860698584c030f4c9db1",
    "topics": ["0xb0d234274aef7a61aa5a2eb44c23881ebf46a068cccbd413c978bcbd555fe17f"]
],
```

##### Returns
`QUANTITY` - A filter id.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \\
--header "Content-Type: application/json" \\
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_newFilter",
    "params": [
        {
            "fromBlock": 1,
            "toBlock": 2,
            "address": "0x8888f1f195afa192cfee860698584c030f4c9db1",
            "topics": [
                "0xb0d234274aef7a61aa5a2eb44c23881ebf46a068cccbd413c978bcbd555fe17f"
            ]
        }
    ],
    "id": 1
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0xd4d6cab8e6de13d09eec61c681f3039f"
}
```

***

#### kai_newBlockFilter
Creates a filter in the node, to notify when a new block arrives.
To check if the state has changed, call [kai_getFilterChanges](#kai_getFilterChanges).

##### Parameters
None

##### Returns
`QUANTITY` - A filter id.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \\
--header "Content-Type: application/json" \\
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_newBlockFilter",
    "params": [],
    "id": 1
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0xd4d6cab8e6de13d09eec61c681f3039f"
}
```

***

#### kai_uninstallFilter
Uninstalls a filter with given id. Should always be called when watch is no longer needed.
Additonally Filters timeout when they aren’t requested with [kai_getFilterChanges](#kai_getFilterChanges) for a period of time.

##### Parameters
1. `QUANTITY` - A filter id.

```js
"params": [
    "0xd4d6cab8e6de13d09eec61c681f3039f"
],
```

##### Returns
`Boolean` - `true` if the filter was successfully uninstalled, otherwise `false`.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \\
--header "Content-Type: application/json" \\
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_uninstallFilter",
    "params": [
        "0xd4d6cab8e6de13d09eec61c681f3039f"
    ],
    "id": 1
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": true
}
```

***

#### kai_getFilterChanges
Polling method for a filter, which returns an array of logs which occurred since last poll.

##### Parameters
1. `QUANTITY` - the filter id.

```js
"params": [
    "0xd4d6cab8e6de13d09eec61c681f3039f"
],
```

##### Returns
[kai_getFilterChanges](#kai_getFilterChanges)
`Array` - Array of log objects, or an empty array if nothing has changed since last poll.

- For filters created with `kai_newBlockFilter` the return are block hashes (`DATA`, 32 Bytes), e.g. `["0x3454645634534..."]`.
- For filters created with `kai_newFilter` logs are objects with following params:
  * `logIndex`: `QUANTITY` - integer of the log index position in the block. `null` when its pending log.
  * `transactionIndex`: `QUANTITY` - integer of the transactions index position log was created from. `null` when its pending log.
  * `transactionHash`: `DATA`, 32 Bytes - hash of the transactions this log was created from. `null` when its pending log.
  * `blockHash`: `DATA`, 32 Bytes - hash of the block where this log was in. null when its pending. `null` when its pending log.
  * `blockNumber`: `QUANTITY` - the block number where this log was in. null when its pending. `null` when its pending log.
  * `address`: `DATA`, 20 Bytes - address from which this log originated.
  * `data`: `DATA` - contains one or more 32 Bytes non-indexed arguments of the log.
  * `topics`: `Array of DATA` - Array of 0 to 4 32 Bytes `DATA` of indexed log arguments. (In solidity: The first topic is the hash of the signature of the event (e.g. `Deposit(address,bytes32,uint256)`), except you declared the event with the `anonymous` specifier.)
  * `removed`: `TAG` - `true` when the log was removed, due to a chain reorganization. `false` if its a valid log.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \\
--header "Content-Type: application/json" \\
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_getFilterChanges",
    "params": [
        "0xd4d6cab8e6de13d09eec61c681f3039f"
    ],
    "id": 1
}

// Response
{
    "jsonrpc": "2.0",
    "id": 1,
    "result":  [
        {
            "address": "0xf35a869a0f96dfd6bce6d57ecf9ef5a883b59c61",
            "topics": [
                "0xb0d234274aef7a61aa5a2eb44c23881ebf46a068cccbd413c978bcbd555fe17f"
            ],
            "data": "0x000000000000000000000000c1fe56e3f58d3244f606306611a5d10c8333f1f600000000000000000000000000000000000000000000054b40b1f852bda00000",
            "blockHeight": 5,
            "transactionHash": "0x8d8d38bf099ec1a3b5bcc4dbc091dc62020236023863f7afb6f852a9d4828a0b",
            "transactionIndex": 0,
            "blockHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
            "logIndex": 1,
            "removed": false
        }, {
            ...
        }]
}
```

***

#### kai_getFilterLogs
Returns an array of all logs matching filter with given id.

##### Parameters
1. `QUANTITY` - The filter id.
```js
"params": [
    "0xd4d6cab8e6de13d09eec61c681f3039f"
],
```

##### Returns
See [kai_getFilterChanges](#kai_getFilterChanges)

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \\
--header "Content-Type: application/json" \\
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_getFilterLogs",
    "params": [
        "0xd4d6cab8e6de13d09eec61c681f3039f"
    ],
    "id": 1
}
```
Result see [kai_getFilterChanges](#kai_getFilterChanges)
***

#### kai_getLogs
Returns an array of all logs matching a given filter object.
##### Parameters
1. `Object` - The filter options:
- `fromBlock`: `QUANTITY|TAG` - (optional, default: `latest`) Integer block number, or "latest" for the last mined block or `pending`, `earliest` for not yet mined transactions.
- `toBlock`: `QUANTITY|TAG` - (optional, default: `latest`) Integer block number, or "latest" for the last mined block or `"pending"`, `"earliest"` for not yet mined transactions.
- `address`: `DATA|Array`, 20 Bytes - (optional) Contract address or a list of addresses from which logs should originate.
- `topics`: `Array of DATA`, - (optional) Array of 32 Bytes `DATA` topics. Topics are order-dependent. Each topic can also be an array of DATA with “or” options.
- `blockhash`: `DATA`, 32 Bytes - (optional) block hash which restricts the logs returned to the single block with the 32-byte hash `blockHash`. Using `blockHash` is equivalent to `fromBlock` = `toBlock` = the block number with hash `blockHash`. If `blockHash` is present in in the filter criteria, then neither `fromBlock` nor `toBlock` are allowed.
##### Returns
See [kai_getFilterChanges](#kai_getFilterChanges)
##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \\
--header "Content-Type: application/json" \\
--data-raw '{
    "jsonrpc": "2.0",
        "method": "kai_newFilter",
        "params": [
            {
                "fromBlock": 544,
                "toBlock": 585,
                "blockHash": "0xb46f7cda96e4ee6e042f726f243ac9d8bd88f3fff5830b8f9bcfcb26df65accf",
                "topics": [
                    "0xb0d234274aef7a61aa5a2eb44c23881ebf46a068cccbd413c978bcbd555fe17f"
                ]
            }
        ],
        "id": 1
}
```
Result see [kai_getFilterChanges](#kai_getFilterChanges)
***

#### kai_validator
Returns validator info by their address.

##### Parameters
1. `DATA`, 20 bytes - address of a validator.
2. `Boolean` - `true` will return a detailed list of delegators who delegate to this validator, otherwise `false`.
```js
params: [
    "0xfbd5e2afb7c0a7862b06964e29e676bf02183256",
    true
]
```

##### Returns
`Object` - The details information of validator. `null` if address is not a validator.
- `name`: `DATA` - name of this validator.
- `address`: `DATA`, 20 bytes - address of this validator.
- `stakedAmount`: `DATA` - total staked amount (in HYDRO) of this validator and all of his delegators.
- `commissionRate`: `DATA` - commission rate of this validator, multiplied by 10**18.
- `totalDelegators`: `QUANTITY` - number of delegators who delegated to this validator.
- `maxRate`: `DATA` - max commission rate of this validator, multiplied by 10**18.
- `maxChangeRate`: `DATA` - max commission rate of this validator per one time change, multiplied by 10**18.
- `jailed`: `Boolean` - is `true` if  this validator is jailed, otherwise is `false`.
- `minSelfDelegation`: `DATA` - minimum stake amount (in HYDRO) that a validator is required to register.
- `delegationShares`: `DATA` - total shares of delegators.
- `accumulatedCommission`: `DATA` - current accumulated commission (in HYDRO) for delegators.
- `ubdEntryCount`: `DATA` - information of an unbonding entry.
- `updateTime`: `DATA` - latest updated time.
- `status`: `QUANTITY` - current status of this validator, included `Unbonding`, `Unbonded`, `Bonded`.
- `unbondingTime`: `DATA` - minimum waiting time required to withdraw unbonding amount.
- `unbondingHeight`: `DATA` - minimum block height required to withdraw unbonding amount.
- `delegators`: `Array` - list of delegators' information.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_validator",
    "params": [
        "0xfbd5e2afb7c0a7862b06964e29e676bf02183256",
        true
    ],
    "id": 1
}'

// Result
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "name": "val1",
    "address": "0xFBD5e2aFB7C0a7862b06964e29E676bf02183256",
    "stakedAmount": "15000000000000000000000000",
    "commissionRate": "100000000000000000",
    "totalDelegators": 1,
    "maxRate": "250000000000000000",
    "maxChangeRate": "50000000000000000",
    "jailed": false,
    "minSelfDelegation": "10000000000000000000000000",
    "delegationShares": "1000000000000000000",
    "accumulatedCommission": "10469927972264942290634",
    "ubdEntryCount": "0",
    "updateTime": "1605524400",
    "status": 2,
    "unbondingTime": "0",
    "unbondingHeight": "0",
    "delegators": [
      {
        "address": "0xFBD5e2aFB7C0a7862b06964e29E676bf02183256",
        "stakedAmount": "15000000000000000000000000",
        "reward": "94229351750384475000000"
      }
    ]
  }
}
```

***

#### kai_validators
Returns detailed information of all validators.

##### Parameters
1. `Boolean` - `true` will return a detailed list of delegators who delegate to this validator, otherwise `false`.

##### Returns
See [kai_validator](#kai_validator)

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "kai_validators",
    "params": [
        true
    ],
    "id": 1
}'

// Result
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "name": "val1",
      "address": "0xFBD5e2aFB7C0a7862b06964e29E676bf02183256",
      "stakedAmount": "15000000000000000000000000",
      "commissionRate": "100000000000000000",
      "totalDelegators": 1,
      "maxRate": "250000000000000000",
      "maxChangeRate": "50000000000000000",
      "jailed": false,
      "minSelfDelegation": "10000000000000000000000000",
      "delegationShares": "1000000000000000000",
      "accumulatedCommission": "10469927972264942290634",
      "ubdEntryCount": "0",
      "updateTime": "1605524400",
      "status": 2,
      "unbondingTime": "0",
      "unbondingHeight": "0",
      "delegators": [
        {
          "address": "0xFBD5e2aFB7C0a7862b06964e29E676bf02183256",
          "stakedAmount": "15000000000000000000000000",
          "reward": "94229351750384475000000"
        }
      ]
    },
    ...
  ]
}
```

***

#### <a name="tx_sendRawTransaction"></a> tx_sendRawTransaction

Creates new message call transaction, or a contract creation for signed transactions.

##### Parameters
1. `DATA`, The signed transaction data.

```js
params: ["0xf8908001832dc6c09400000000000000000000000000000000000013378c01f04ef12cb04cf158000000a45c19a95c000000000000000000000000c1fe56e3f58d3244f606306611a5d10c8333f1f61ba09cf19e5f53a27d1ceeb5fdd9f77fab629f9b233db4f4740ecdd0c06c6d56e72ca043597f65c741779728be8e4a96f0518fee73c24228304fd06f027c42cc33c3df"]
```

##### Returns
`DATA`, 32 Bytes - the transaction hash, or the zero hash if the transaction is not yet available, or error returned.

Use [kai_getTransactionReceipt](#kai_gettransactionreceipt) to get the contract address, after the transaction was mined, when you created a contract.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "tx_sendRawTransaction",
    "params": [
        "0xf8908001832dc6c09400000000000000000000000000000000000013378c01f04ef12cb04cf158000000a45c19a95c000000000000000000000000c1fe56e3f58d3244f606306611a5d10c8333f1f61ba09cf19e5f53a27d1ceeb5fdd9f77fab629f9b233db4f4740ecdd0c06c6d56e72ca043597f65c741779728be8e4a96f0518fee73c24228304fd06f027c42cc33c3df"
    ],
    "id": 1
}'

// Result
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0xe547ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"
}
```

***


#### <a name="tx_pendingTransactions"></a> tx_pendingTransactions
Returns the transactions that are in the transaction pool and have a from address that is one of the accounts this node manages.

##### Parameters
none

##### Returns
`Array` - The list of all pending transactions.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "tx_pendingTransactions",
    "params": [],
    "id": 1
}'

// Result
{
  "id":1,
  "jsonrpc":"2.0",
  "result": [{Pending transactions list}]
}
```

***

#### <a name="tx_getTransaction"></a> tx_getTransaction

Returns the information about a transaction requested by transaction hash.

##### Parameters
1. `DATA`, 32 Bytes - hash of a transaction.

```js
params: [
   "0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101"
]
```

##### Returns
`Object` - A transaction object, or `null` when no transaction with this hash was found.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "tx_getTransaction",
    "params": [
        "0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result":{
        "blockHash":"0x4f37589e67772830773c32f543e9334c3c9cf17c317c297a68739e5f192f855a",
        "blockNumber":469321,
        "time":"2020-12-10T11:42:36.106211438Z",
        "from":"0xE38a833DF97e01838C7fb09Ce1eC1ea27C5FB6e8",
        "gas":3000000,
        "gasPrice":1,
        "hash":"0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101",
        "input":"0x5c19a95c000000000000000000000000b7cb37d1d77a15a524ee62f8ef4a7fb7747c2e79",
        "nonce":15,
        "to":"0x0000000000000000000000000000000000001337",
        "transactionIndex":0,
        "value":"100000000000000000000000",
        "logsBloom":[...],
        "status":0
    }
}
```

***

#### <a name="tx_getTransactionReceipt"></a> tx_getTransactionReceipt

Returns the receipt of a transaction by transaction hash.

**Note** That the receipt is not available for pending transactions.

##### Parameters
1. `DATA`, 32 Bytes - hash of a transaction.

```js
params: [
   '0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101'
]
```

##### Returns
`Object` - A transaction receipt object, or `null` when no receipt was found.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "tx_getTransactionReceipt",
    "params": [
        "0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "blockHash": "0x4f37589e67772830773c32f543e9334c3c9cf17c317c297a68739e5f192f855a",
        "blockHeight": 469321,
        "transactionHash": "0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101",
        "transactionIndex": 0,
        "from": "0xE38a833DF97e01838C7fb09Ce1eC1ea27C5FB6e8",
        "to": "0x0000000000000000000000000000000000001337",
        "gasUsed": 308439,
        "cumulativeGasUsed": 308439,
        "contractAddress": "0x",
        "logs": [
            {
                "address": "0x0000000000000000000000000000000000001337",
                "topics": [
                    "0x510b11bb3f3c799b11307c01ab7db0d335683ef5b2da98f7697de744f465eacc"
                ],
                "data": "000000000000000000000000b7cb37d1d77a15a524ee62f8ef4a7fb7747c2e79000000000000000000000000e38a833df97e01838c7fb09ce1ec1ea27c5fb6e800000000000000000000000000000000000000000000152d02c7e14af6800000",
                "blockHeight": 469321,
                "transactionHash": "0xf5ade9d9d30f5da689443524175b2c4285ad8bd8e93c9b0c1161bb21b314e101",
                "transactionIndex": 0,
                "blockHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
                "logIndex": 6,
                "removed": false
            }
        ],
        "logsBloom": [...],
        "root": "0x",
        "status": 1
    }
}
```

***

#### account_balance
Returns the balance of the account of given address.

##### Parameters
1. `DATA`, 20 Bytes - address to check for balance.
2. `DATA` - hash of the block. (optional)
3. `QUANTITY` - the block height. (optional)

```js
"params": [
    "0xf64C35a3d5340B8493cE4CD988B3c1e890B2bD68",
    "latest"
],

```
**Note:** The node will use the balance at the block retrieved by the hash and/or height. If both are not given, the current block will be used.

##### Returns
`QUANTITY` - integer of the current balance.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "account_balance",
    "params": [
        "0xf64C35a3d5340B8493cE4CD988B3c1e890B2bD68",
        "latest"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "998999999999999999999979000"
}
```

***

#### account_nonce
Return the address's nonce.

##### Parameters
1. `DATA`, 20 Bytes - address to check for balance.

```js
params: [
   "0xf64C35a3d5340B8493cE4CD988B3c1e890B2bD68",
]
```

##### Returns
`QUANTITY` - Return the address's nonce.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "account_nonce",
    "params": [
      "0xf64C35a3d5340B8493cE4CD988B3c1e890B2bD68"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 3390
}
```

***

#### account_getCode
Returns code at a given address.

##### Parameters
1. `DATA`, 20 Bytes - address.
2. `QUANTITY|TAG` - integer of a block number, or the string `"earliest"`, `"latest"` or `"pending"`, as in the [default block parameter](#the-default-block-parameter).

```js
params: [
    "0x0000000000000000000000000000000000001337",
    "latest"
]
```

##### Returns
`DATA` - the code from the given address.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "account_getCode",
    "params": [
        "0x0000000000000000000000000000000000001337",
        "latest"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0x6080604052600436106102935760003560e01c80635e5a3cb61161015a578063c4e41b22116100c1578063e0a8ed521161007a578063e0a8ed52146..."
}
```

***

#### account_getStorageAt
Returns the value from a storage position at a given address.

##### Parameters
1. `DATA`, 20 Bytes - address of the storage.
2. `QUANTITY` - integer of the position in the storage.
3. `QUANTITY|TAG` - integer block number, or the string "latest", "earliest" or "pending", see the default block parameter

```js
"params": [
    "0x0000000000000000000000000000000000001337",
    "0x1",
    "latest"
],
```

##### Returns
`DATA` - the code from the given address.

##### Example
```js
// Request
curl --location --request POST 'https://rpc.kardiachain.io/' \
--header "Content-Type: application/json" \
--data-raw '{
    "jsonrpc": "2.0",
    "method": "account_getStorageAt", 
    "params": [
        "0x0000000000000000000000000000000000001337",
        "0x1",
        "latest"
    ],
    "id": 1
}'

// Result
{
    "jsonrpc":"2.0",
    "id":1,
    "result":"0x0000000000000000000000000000000000000000000000000de0b6b3a7640000"
}
```

***