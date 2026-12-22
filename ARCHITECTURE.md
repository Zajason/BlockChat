# BlockChat architecture

This describes the planned design. The code is not implemented yet.

## Overview

```
  client (CLI)            experiment runner
       | HTTP/JSON               | starts nodes, collects metrics
       v                         v
+----------------- one node (process) -----------------+
| internal/node    API, transaction pool, minting,     |
|                  bootstrap and joining               |
|        |                             |               |
|        v                             v               |
| internal/chain                 internal/p2p          |
| wallet, transactions,          messages, peers,      |
| blocks + signatures,           broadcast, TLS        |
| state, Proof-of-Stake                |               |
+--------------------------------------+---------------+
                                       | TCP, optionally with mutual TLS
                                       v
                                  other nodes
```

| Package | Responsibility |
|---|---|
| `internal/chain` | Blockchain rules and account state. No networking. |
| `internal/p2p` | Moves messages between nodes. No blockchain logic. |
| `internal/node` | Connects the two: transaction pool, minting, joining, client API. |

`chain` and `p2p` do not import each other, so each can be built and tested separately.

## Networking

**Node to node:** persistent TCP connections.

- Each message is a 4-byte big-endian length followed by JSON with a type and payload.
- Each pair of nodes shares one connection. The node with the higher id dials the lower one.
- Each connection has one goroutine that reads and one that writes from a queue.
- Nodes never broadcast while holding the lock that protects the chain or pool.
- A peer whose queue fills up is disconnected. After reconnecting, it requests the blocks it missed.

**Client to node:** HTTP/JSON.

## Startup

1. The bootstrap node (id 0) creates the genesis block, which gives it `1000 * n` BCC.
2. Each new node sends its public key to the bootstrap node, receives its id and the current chain, and validates the chain.
3. Once all nodes have joined, the bootstrap node broadcasts every node's address and public key.
4. The bootstrap node transfers 1000 BCC to each other node, without fees.
5. The initial stakes are recorded on the chain, with the bootstrap node as validator.
6. Proof-of-Stake starts and normal operation begins.

Blocks may hold fewer than `capacity` transactions during this phase.

## Life of a transaction

1. The client sends a command to its node over HTTP.
2. The node creates the transaction, signs it and broadcasts it.
3. Every node validates it and adds it to its pool.
4. Once `capacity` transactions are pending, each node runs the validator lottery.
5. The selected node builds the block and broadcasts it.
6. The other nodes validate the block, add it to their chain, update balances, and remove its transactions from their pool.

## Consensus

The validator is chosen by a lottery weighted by stake. All nodes get the same result because they use:

- the previous block's hash as the seed
- the stakes recorded up to the previous block
- the same candidate order, by node id

A block is valid if the validator is the one selected, `previous_hash` matches the previous block, `current_hash` matches the contents, and every transaction is valid when checked in order.

## Coin amounts

All amounts are stored as integers (`int64`) in hundredths of a BCC, so 1 BCC = 100 units. Floats are never used: rounding errors could make nodes disagree on balances or hashes.

- Transfers and stakes must be whole BCC, so the 3% fee is always exact: `fee = amount * 3 / 100`.
- Messages cost 100 units per character.
- Each whole staked BCC is one lottery ticket.
- The client takes amounts in BCC and shows balances with two decimals.

Example: sending 9 BCC is stored as 900 units with a fee of 27, so the sender pays 927 units (9.27 BCC).

## State and transaction pool

- Each account has a balance, a stake and a nonce. Staked coins cannot be spent.
- State changes become final only when a validated block is added.
- The nonce prevents a transaction from being executed twice.
- Transactions can arrive out of order, so the pool holds those with a future nonce instead of rejecting them.
- Nodes accept valid blocks containing transactions they have not seen yet.

## Security extensions

These go beyond the assignment. Each is a startup option, and both are off for the required experiments.

### Signed blocks

Validator selection is deterministic, so without a signature any node could send a block in the selected validator's name.

- The validator signs `current_hash` with its wallet key.
- Nodes reject a block whose signature does not match the selected validator.
- The signature is not part of the hash, and the genesis block is not signed.

### Mutual TLS

Node-to-node connections use TLS 1.3. Each node presents a self-signed certificate made from its wallet key.

- Joining nodes are configured with the bootstrap node's public key and refuse any other.
- The bootstrap node accepts new keys only while nodes are joining, and records each one.
- After the node list is broadcast, nodes accept connections only from keys on it.

### Limits

- Anyone who can reach the bootstrap node during the joining phase can join.
- A selected validator can still sign two different blocks. Preventing that would need a voting protocol such as BFT, which is outside the scope of this project.
- Messages are stored unencrypted on the chain, so every node can read them.
