# Work split

Three people, three parts that can be built at the same time. See [ARCHITECTURE.md](ARCHITECTURE.md) for the design.

| Part | Owner | Builds first | Then | Highlight |
|---|---|---|---|---|
| **A: Blockchain** | _name_ | `internal/chain` | Signed blocks, experiment runner, plots | Consensus and fairness results |
| **B: Network** | _name_ | `internal/p2p` | Joining, mutual TLS | Rogue node demo |
| **C: Node and client** | _name_ | Transaction pool, minting, client API | Command-line client, then a fancier one | Concurrency and the live demo |

If the load turns out uneven, `bootstrap.go` and the experiments are the easiest pieces to hand over.

## Before splitting up

Agree on these together and merge them to `main` as Go types and function signatures. Later changes need everyone's agreement.

- [ ] `Transaction` and `Block` fields, and exactly how each is hashed
- [ ] Whether `stake <amount>` replaces the current stake (suggested) or adds to it
- [ ] Message types: join, node list, transaction, block, request for missed blocks
- [ ] Functions other parts call, such as:
  - from `chain`: `CreateTransaction`, `ValidateTransaction`, `ValidateBlock`, `ValidateChain`, `SelectValidator`
  - from `p2p`: `Broadcast`, `Send`, and a callback for incoming messages

Coin amounts are already decided: integers in hundredths of a BCC.

## Part A: Blockchain

**Files:** `internal/chain/`, `cmd/experiment/`, `experiments/`

**Steps**
1. `wallet.go`: generate, save and load RSA keys; sign and verify.
2. `transaction.go`: fields, hashing, cost and fee.
3. `block.go`: fields, hashing, genesis block.
4. `state.go`: balances, stakes and nonces; validate and apply transactions.
5. `consensus.go`: validator lottery.
6. `blockchain.go`: validate blocks and whole chains.
7. Experiment runner and plots, once five nodes work together.
8. Block signatures.

**Working alone:** needs only unit tests; no network or running nodes.

**Watch out for**
- Hashing must give the same bytes on every node. Use a fixed field order and never loop over a map.
- Check a block's transactions in order against a copy of the state. Replace the real state only if all of them pass.
- The lottery uses stakes up to the previous block, not the one being built.

**Done when** tests cover valid and tampered transactions and blocks, overspending, reused nonces, and lottery results that are repeatable and match the stakes over many draws.

## Part B: Network

**Files:** `internal/p2p/`, `internal/node/bootstrap.go`

**Steps**
1. `message.go`: write and read length-prefixed messages, with a maximum size.
2. `peer.go`: one reading and one writing goroutine per connection.
3. `network.go`: listen, dial, broadcast, reconnect.
4. `bootstrap.go`: joining, ids, node list, initial transfers and stakes.
5. Requesting missed blocks after a reconnect.
6. `tls.go`: mutual TLS.
7. Rogue node demo: a node that forges a block and is rejected by the others.

**Working alone:** connect a few processes and exchange "hello" messages. Use placeholder data for blocks and keys until Part A is merged.

**Watch out for**
- One read may return part of a message or several at once. `io.ReadFull` handles this.
- A slow or dead peer must never block a broadcast to the others.
- `p2p` must not import `chain`. It carries messages without looking inside them.

**Done when** several processes stay connected, survive one of them restarting its connection, and exchange thousands of messages with no loss or corruption under `go test -race`.

## Part C: Node and client

**Files:** `internal/node/` except `bootstrap.go`, `cmd/node/`, `cmd/client/`

**Steps**
1. `config.go`: startup options.
2. `node.go`: transaction pool, handling incoming transactions and blocks, minting.
3. `api.go`: HTTP/JSON endpoints for the client.
4. Client commands: `ct`, `mt`, `stake`, `view`, `balance`, `help`.
5. Reading `transX.txt` and sending its messages.
6. A fancier client, as a terminal or web interface.

**Working alone:** use a fake in-memory network that passes messages between nodes in one process, and simple stand-ins for Part A's functions.

**Watch out for**
- Protect the chain, state and pool with one lock, and never broadcast while holding it.
- Hold transactions whose nonce is too high; do not reject them.
- Check the balance, including the node's own pending transactions, before assigning a nonce. A nonce used by a rejected transaction would leave all the sender's later ones stuck.
- A block may contain transactions this node has not seen yet.
- After adding a block, check whether enough transactions are pending for the next one.

**Done when** several in-memory nodes given the same transactions in different orders finish with identical chains and balances under `go test -race`.

## Milestones

1. Shared types merged to `main`.
2. Two real nodes exchange one transaction.
3. Five nodes finish `performance_5` with identical chains.
4. `insufficient_balance` passes: overspending is rejected and no balance goes negative.
5. All required experiments done with the extensions off.
6. Signed blocks and mutual TLS working, with a performance comparison.
7. Report and demo ready.

## Working together

- One branch per piece of work, with small pull requests reviewed by someone else.
- Before opening a pull request, run `gofmt -l .`, `go vet ./...` and `go test -race ./...`.
- `main` must always build.
- Each person writes the report section for their part, but everyone should be able to explain the whole system in the demo.
