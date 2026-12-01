# 03 — BlockchainStarter

**Path:** `D:\BlockchainStarter` · **Type:** blockchain node from scratch (education /
ledger patterns) · **Ports:** API `:5090`, UI `:5091` · **Infra:** none (SQLite)

Use it to learn or demonstrate how a chain actually works — hashing, Merkle proofs,
signatures, PoW, consensus — or as a reference for tamper-evident, append-only ledgers.
**It is not audited cryptography and not a production chain.**

---

## 1. Solution map

```
src/
  SharedKernel/     Result/Error, Entity, IDateTimeProvider
  Domain/           Cryptography/  Hash256 (double SHA-256), MerkleTree + MerkleProof (SPV),
                                   WalletCrypto (ECDSA P-256, address derivation, sign/verify)
                    Transactions/  Transaction (canonical payload, id, coinbase, nonce)
                    Blocks/        Block (header hash, merkle root, genesis), ProofOfWork,
                                   BlockchainValidator (full state transition), BlockchainErrors
  Application/      Wallets/{Create,Sign} · Accounts/GetAccount
                    Transactions/{Submit,ListPending}
                    Blocks/{Mine,List,GetByIndex,VerifyChain,GetMerkleProof}
                    Peers/{Register,Sync}
                    Abstractions: IBlockchainNode, IPeerClient
  Infrastructure/   Blockchain (MempoolState, PersistentBlockchainNode, HttpPeerClient)
                    Database (EF Core 10 + SQLite, InitialCreate migration)
  Api/              all endpoints, /health, Scalar
  Web/              Blazor: Explorer.razor, Wallet.razor
```

All cryptographic code uses **BCL primitives only** (`System.Security.Cryptography`,
`SHA256`, `ECDsa`) — no third-party crypto packages.

---

## 2. Trace one transaction end to end

```
POST /api/wallets            → WalletCrypto.GenerateKeyPair()
                               address = "0x" + SHA256(SPKI pubkey)[12..32]

POST /api/blocks/mine        → PersistentBlockchainNode.MinePendingBlockAsync
                                 ├─ load chain, next index, difficulty
                                 ├─ coinbase = 50 + sum(fees)
                                 ├─ assign PositionInBlock (Merkle order!)
                                 ├─ MerkleRoot = MerkleTree.ComputeRoot(tx ids)
                                 ├─ ProofOfWork.Mine (leading zero hex digits)
                                 ├─ BlockchainValidator.ValidateChainAndBuildState(candidate)
                                 └─ persist block + txs, drop them from mempool

POST /api/wallets/sign       → SignAndSubmitTransactionCommand
                                 ├─ derive sender from private key
                                 ├─ resolve nonce (confirmed + pending from same sender)
                                 ├─ sign SHA256(canonical payload), id = SHA256(payload|sig)
                                 └─ mempool submit

GET  /api/transactions/{id}/merkle-proof
                             → MerkleTree.BuildProof + VerifyProof against block.MerkleRoot

GET  /api/chain/verify       → validate EVERY block from genesis:
                               index links, previous-hash links, merkle roots,
                               PoW, signatures, address↔pubkey match, coinbase cap,
                               nonces, non-negative balances
```

### The security properties that are actually implemented

| Property | Where |
|---|---|
| Signature can't be reused for a different amount | canonical payload is signed; any field change invalidates it |
| Attacker can't claim someone else's address | `DeriveAddress(SenderPublicKey) == SenderAddress` is checked |
| Transaction can't be replayed | account `Nonce` must equal confirmed + pending count |
| No double-spend in the mempool | pending spends are subtracted before accepting a new tx |
| Coinbase can't inflate | `amount ≤ BaseBlockReward + sum(fees)`, exactly one per block |
| History can't be silently rewritten | header hash chains to `PreviousHash`; validator re-checks from genesis |
| Light-client verification | SPV Merkle inclusion proof |

---

## 3. Configuration

| Key | Default | Notes |
|---|---|---|
| `Blockchain:GenesisAddress` | `0x…0001` | receives the genesis coinbase |
| `Blockchain:DefaultDifficulty` | `3` | leading hex zeros; 1–5 clamped |
| `Blockchain:MaxTransactionsPerBlock` | `100` | |
| `ConnectionStrings:Database` | `Data Source=blockchain.db` | delete to reset the chain |

Difficulty is exponential: each extra digit is ~16× more work. `3` is fine to start;
the test suite uses `2`.

---

## 4. Run

```powershell
cd D:\BlockchainStarter
& 'D:\dotnet\dotnet.exe' run --project src/Api    # :5090, Scalar at /scalar/v1
& 'D:\dotnet\dotnet.exe' run --project src/Web    # :5091
```

In the UI: **Wallet Studio** → generate wallet → mine to fund it → sign & broadcast;
**Block Explorer** → watch the mempool, mine a block, verify any transaction's Merkle proof.

Two nodes on one machine (P2P demo):

```powershell
$env:ASPNETCORE_URLS='http://localhost:5090'; $env:ConnectionStrings__Database='Data Source=nodeA.db'
& 'D:\dotnet\dotnet.exe' run --project src/Api --no-launch-profile
# second shell
$env:ASPNETCORE_URLS='http://localhost:5092'; $env:ConnectionStrings__Database='Data Source=nodeB.db'
& 'D:\dotnet\dotnet.exe' run --project src/Api --no-launch-profile
```

Then `POST /api/peers {"peerUrl":"http://localhost:5092"}` on node A and
`POST /api/peers/sync` to adopt the heavier chain.

---

## 5. Extending it

**New transaction type** — add a `Type` discriminator to `Transaction`, include it in
`BuildCanonicalSigningPayload()`, and handle it in `BlockchainValidator`.

**New consensus rule** — change `ProofOfWork.MeetsDifficulty` (e.g. target-based) and
`ComputeCumulativeWork`; the validator picks it up automatically.

**Persist more state** — today state is recomputed from scratch by
`ValidateChainAndBuildState`. For long chains, cache a UTXO/account snapshot per block.

**P2P broadcast** — `IPeerClient` only pulls chains. Add a push endpoint
(`POST /api/blocks/announce`) and call it from mining.

**Merkle proofs for account state** — reuse `MerkleTree` over a state snapshot root.

---

## 6. Tests

```powershell
& 'D:\dotnet\dotnet.exe' test          # 16 tests, no Docker, no network
```

- **Architecture (4):** layer rules (Domain must not know EF Core or ASP.NET).
- **Unit (10):** Merkle proofs (odd leaf counts, tampering), ECDSA sign/verify,
  tampered amount rejection, **address spoofing rejection**, PoW difficulty,
  chain validation with balances/nonces, replay-nonce rejection, broken parent hash.
- **Integration (2):** health, and a full lifecycle —
  wallets → mine → sign → overspend rejection → mine → balance assertions →
  SPV proof verification → `chain/verify`.

---

## 7. Known limits — read before using for anything real

1. **Not audited, not constant-time in all paths, not a real blockchain.**
   `ECDsa` from the BCL is sound, but the surrounding protocol is a teaching model.
2. **No consensus finality, no fork choice beyond "heaviest cumulative work"**, no
   difficulty retargeting, no block-time rules, no peer authentication/encryption.
3. **Double-spend analysis is single-node**: the mempool is per-process. Two mining nodes
   can produce conflicting blocks; only the heaviest chain survives after sync.
4. **`ValidateChainAndBuildState` recomputes the whole chain** on every account query —
   `O(chain length)` per request. Fine for demos, not for growth.
5. **Private keys are returned by the API and shown in the UI.** That is a *demo*
   affordance for local learning; never do it in a real wallet.
6. **No mempool eviction policy** (no fee market, no TTL). Unmined transactions stay
   forever until mined or the DB is reset.
7. **SQLite is single-writer** — concurrent mining requests serialize on `MempoolState.Gate`.
