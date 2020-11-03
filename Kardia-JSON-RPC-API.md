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

* [node_peersCount](#node_peersCount)
* [node_peers](#node_peers)
* [node_nodeName](#node_nodeName)
* [kai_blockNumber](#kai_blockNumber)
* [kai_getBlockByHash](#kai_getBlockByHash)
* [kai_getBlockByNumber](#kai_getBlockByNumber)
* [kai_validator](#kai_validator)
* [kai_validators](#kai_validators)
* [tx_sendRawTransaction](#tx_sendRawTransaction)
* [tx_pendingTransactions](#tx_pendingTransactions)
* [tx_getTransaction](#tx_getTransaction)
* [tx_getTransactionReceipt](#tx_getTransactionReceipt)
* [account_balance](#account_balance)
* [account_nonce](#account_nonce)


## JSON RPC API Reference

***

#### node_peersCount

Returns number of peers currently connected to the client.

##### Parameters
none

##### Returns

`QUANTITY` - integer of the number of connected peers.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":74}'

// Result
{
  "id":74,
  "jsonrpc": "2.0",
  "result": "2" // 2 peers
}
```

***

#### node_peers

Returns returns a list of peers.

##### Parameters

none

##### Returns

`Object` - The map of all peers to their remote addresses.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"node_peers","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": {
    "node1": "127.0.0.1:3000",
    "node2": "127.0.0.1:3001"
  }
}
```

***

#### node_nodeName

Returns the name of current node

##### Parameters

none

##### Returns

`String` - the name of the current node

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"node_nodeName","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": "node1"
}
```

***

#### kai_blockNumber

Returns the number of most recent block.

##### Parameters

1. `DATA` - the data to convert into a SHA3 hash

none

##### Returns

`QUANTITY` - integer of the current block number the client is on.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"kai_blockNumber","params":[],"id":83}'

// Result
{
  "id":83,
  "jsonrpc":"2.0",
  "result": 1207 // block 1207
}
```

***

#### kai_getBlockByHash

Returns information about a block by hash.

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
  - `validator`: `DATA` - the block number. `null` when its pending block.
  - `txHash`: `DATA`, 32 Bytes - hash of the transaction.
  - `root`: `DATA`, 32 Bytes - the root of the transaction trie of the block.
  - `receiptHash`: `DATA`, 32 Bytes - the receipt hash. `null` when its pending block.
  - `bloom`: `QUANTITY`, 256 Bytes - the bloom filter for the logs of the block. `null` when its pending block.
  - `validatorsHash`:  `DATA`, 32 Bytes - the validator hash. `null` when its pending block.
  - `consensusHash`: `DATA`, 32 Bytes - hash of the block consensus. `null` when its pending block.
  - `txs`: `Array` - Array of transaction objects, or 32 Bytes transaction hashes depending on the last given parameter.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"kai_getBlockByHash","params":['0xe376ec64341771606e5546b4ca35a1a6b75ee3d5145a99d05071826d1527331'],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": {Block Object}
}
```

***

#### kai_getBlockByNumber

Returns block by block number.

##### Parameters


1. `QUANTITY|TAG` - integer of a block number, or the string `"earliest"`, `"latest"` or `"pending"`, as in the [default block parameter](#the-default-block-parameter).

```js
params: [
   '436' // block number 436
]
```

##### Returns

See [kai_getBlockByHash](#kai_getblockbyhash)

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"kai_getBlockByNumber","params":['436'],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": {Block Object}
}
```

***

#### kai_validator

Returns node's validator, nil if current node is not a validator

##### Parameters

none

##### Returns

`Object` - The validator with address and voting power. Nil if current node is not a validator

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"kai_validator","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": {
    "address": '0xc94770007dda54cF92009BFF0dE90c06F603a09f',
    "votingPower": '100'
  }
}
```

***

#### kai_validators

Returns a list of validators

##### Parameters

none

##### Returns

`Object` - list of validators with their address and voting power

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"kai_validators","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": [{validators list}]
}
```

***

#### <a name="tx_sendRawTransaction"></a> tx_sendRawTransaction

Creates new message call transaction or a contract creation for signed transactions.

##### Parameters

1. `DATA`, The signed transaction data.

```js
params: ["0xd46e8dd67c5d32be8d46e8dd67c5d32be8058bb8eb970870f072445675058bb8eb970870f072445675"]
```

##### Returns

`DATA`, 32 Bytes - the transaction hash, or the zero hash if the transaction is not yet available.

Use [kai_getTransactionReceipt](#kai_gettransactionreceipt) to get the contract address, after the transaction was mined, when you created a contract.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tx_sendRawTransaction","params":[{see above}],"id":1}'

// Result
{
  "id":1,
  "jsonrpc": "2.0",
  "result": "0xe547ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331"
}
```

***


#### <a name="tx_pendingTransactions"></a> tx_pendingTransactions

Returns the transactions that are in the transaction pool and have a from address that is one of the accounts this node manages.

##### Parameters

none

##### Returns

`Array` - The list of all pending transactions

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tx_pendingTransactions","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": [{Transaction list}]
}
```

***

#### <a name="tx_getTransaction"></a> tx_getTransaction

Returns the information about a transaction requested by transaction hash.

##### Parameters

1. `DATA`, 32 Bytes - hash of a transaction

```js
params: [
   "0x88df016429689c079f3b2f6ad39fa052532c56795b733da78a91ebe6a713944b"
]
```

##### Returns

`Object` - A transaction object, or `null` when no transaction was found:

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tx_getTransaction","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": {Transaction Object}
}
```

***

#### <a name="tx_getTransactionReceipt"></a> tx_getTransactionReceipt

Returns the receipt of a transaction by transaction hash.

**Note** That the receipt is not available for pending transactions.

##### Parameters

1. `DATA`, 32 Bytes - hash of a transaction

```js
params: [
   '0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238'
]
```

##### Returns

`Object` - A transaction receipt object, or `null` when no receipt was found:

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"tx_getTransactionReceipt","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": {Receipt Object}:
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
params: [
  '0xc94770007dda54cF92009BFF0dE90c06F603a09f',
  '0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331'
  '0x102'
]

```
**Note:** The node will use the balance at the block retrieved by the hash and/or height. If both are not given, the current block will be used.

##### Returns

`QUANTITY` - integer of the current balance.

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"account_balance","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": "0x0234c8a3397aab58" // 158972490234375000
}
```

***

#### account_nonce

Return the address's nonce

##### Parameters

1. `DATA`, 20 Bytes - address to check for balance.

```js
params: [
   '0xc94770007dda54cF92009BFF0dE90c06F603a09f',
]
```

##### Returns

`QUANTITY` - Return the address's nonce

##### Example
```js
// Request
curl -X POST --data '{"jsonrpc":"2.0","method":"account_nonce","params":[],"id":67}'

// Result
{
  "id":67,
  "jsonrpc":"2.0",
  "result": 0x15, // 21
}
```

***