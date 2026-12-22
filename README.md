# BlockChat

A messaging and coin transfer platform built on a simple blockchain with Proof-of-Stake consensus. Semester project for the Distributed Systems course, ECE NTUA, 2026-2027.

**Status:** skeleton only. The Go files are placeholders and the commands only report that they are not implemented.

## How it works

- Each node is a separate process with an RSA wallet. The public key is the wallet address.
- Node 0 (bootstrap) creates the genesis block with `1000 * n` BCC, assigns ids to joining nodes, and sends each one 1000 BCC.
- Transactions are signed, broadcast, validated by every node, and held in a transaction pool.
- When `capacity` transactions are pending, a stake-weighted lottery seeded with the previous block's hash picks the validator, which mints and broadcasts the block.
- Balances, stakes and nonces follow the account model and are finalised only when a validated block is added.

| Transaction | Cost to sender |
|---|---|
| Coins | amount + 3% fee |
| Message | 1 BCC per character |
| Stake | no fee; the staked amount cannot be spent |

The block's validator receives the fees and message charges. Initialisation transactions are free.

Nodes talk to each other over TCP, and the client uses HTTP/JSON. Signed blocks and mutual TLS are planned as optional extensions. See [ARCHITECTURE.md](ARCHITECTURE.md) for the full design and [WORK_SPLIT.md](WORK_SPLIT.md) for who builds what.

## Structure

```
cmd/
  node/               Runs a single node
  client/             Command-line client
  experiment/         Launches nodes, replays input files, records metrics
internal/
  chain/              Blockchain logic, independent of networking
    wallet.go         RSA keys, signing, signature verification
    transaction.go    Transaction fields, hashing, cost
    block.go          Block fields, hashing, validator signature
    blockchain.go     Block and chain validation
    state.go          Balances, stakes, nonces, transaction validation
    consensus.go      Proof-of-Stake validator selection
  node/               A running node
    config.go         Startup parameters (nodes, capacity, stake, bootstrap, extensions)
    node.go           Transaction pool and minting
    bootstrap.go      Genesis block, joining, initial transfers and stakes
    api.go            HTTP/JSON API for the client
  p2p/                Node-to-node messaging over TCP
    message.go        Message types and length-prefixed framing
    peer.go           One connection: read loop, write loop, send queue
    network.go        Listening, dialing, broadcasting
    tls.go            Mutual TLS with wallet-based certificates
data/                 Input files (transX.txt is sent by node X)
  performance_5/      5 nodes, 20 messages each; also used for fairness
  performance_10/     10 nodes, 10 messages each
  insufficient_balance/  5 nodes, 20 messages each; correctness only
experiments/          Python plotting script and results
report/               Report source and PDF
```

Tests go next to the code they cover, as `*_test.go`.

## Build and test

Requires Go 1.22 or later.

```bash
go build -o bin/ ./cmd/...
go test -race ./...
```

## Client commands

| Command | Action |
|---|---|
| `ct <recipient_address> <amount>` | Send coins |
| `mt <recipient_address> <message>` | Send a message |
| `stake <amount>` | Set the node's stake |
| `view` | Show the last block's transactions and validator |
| `balance` | Show the wallet balance |
| `help` | Explain the commands |

## Experiments

| Experiment | Nodes | Capacity | Stake (BCC) | Measure |
|---|---|---|---|---|
| Performance | 5 | 5, 10, 20 | 10 each | Throughput, block time |
| Scalability | 10 | 5, 10, 20 | 10 each | Same, compared with 5 nodes |
| Fairness | 5 | 5 | 100 for one node, 10 for the rest | Blocks per validator vs. theoretical probability |

Run each at least three times and report the mean, excluding initialisation transactions. Use `insufficient_balance` to check that overspending is rejected, no balance goes negative, and all nodes reach the same state.

## Deliverables

- Source code tarball
- PDF report covering the design (including how pending transactions are handled) and the experiment results

Due two weeks after the end of the exam period.
