# KaspaDWM: Digital Work Marketplaces on Kaspa

**v1.0 — Architecture, Component Interactions, Economics, Covenant
Constructions, and Threat Model**

*v1.0, 2026-07-29. Grounded against rusty-kaspa v2.0.1+ (post-Toccata: KIP-16/17/20/21) and
the current opentensor/subtensor tree. Companion notes: `notes/kaspa-l1-facts.md`,
`notes/architecture-mapping.md`, `notes/kaspa-covenant-facts.md`. Normative
companion specs: `spec/wire-format.md` (byte-level message encoding) and
`spec/kernel.md` (state schema, apply() semantics, epoch pipeline, parameter
registry).*

---

## Abstract

KaspaDWM is a protocol for operating decentralized digital-work marketplaces —
markets in which participants sell machine work (inference, training, data,
verification, generic compute) and are paid according to how useful other
participants judge that work to be — using Kaspa as the base coordination and
settlement layer.

The design deliberately parallels Bittensor: finite identity slots, off-chain work,
validator scoring, stake-weighted consensus over scores, and epoch-based reward
distribution. The load-bearing difference is the substrate. Bittensor runs on a
purpose-built Substrate chain (Subtensor) that *executes* the protocol —
registration, weight storage, Yuma consensus, and token minting are on-chain logic
under a proof-of-authority validator set. Kaspa executes no application logic.
KaspaDWM therefore recasts the coordination protocol as a **metaprotocol**: a
deterministic state machine (the *Kernel*) whose inputs are protocol messages carried
in Kaspa transactions, whose clock and ordering come from the Kaspa blockDAG, and
whose value flows are native KAS moved by ordinary UTXO transactions.

Two properties of post-Toccata Kaspa make this more than a Bitcoin-style
"inscriptions" overlay. First, Kaspa's KIP-21 sequencing commitment folds every
transaction in a user-defined *lane* into a per-lane hash chain committed by every
block header — so the protocol's input sequence is consensus-committed, and indexers
are *verifiable*, not trusted. Second, Kaspa script now includes covenant and
introspection opcodes plus native Groth16/RISC-Zero proof verification, so protocol
state roots — including the epoch math itself — can ultimately be *proven* correct
against the committed sequence and verified by L1 script.

What is lost relative to Subtensor: on-chain enforcement of every rule, and
protocol-level token minting. What is gained: a permissionless proof-of-work base
layer (Subtensor's block production is permissioned PoA), 10 blocks per second for
high-frequency coordination and settlement, and payment in a hard-capped, widely
distributed asset rather than a purpose-minted one — which forces, and we argue
justifies, a demand-funded rather than inflation-funded reward model.

---

## 1. Background

### 1.1 What Subtensor actually does

Analysis of the Subtensor implementation shows the chain performs five jobs:

1. **Identity** — finite UID slots per subnet, acquired by burning TAO; the burn
   price decays exponentially and multiplies on each registration. Slots recycle:
   the lowest-emission, non-immune UID is pruned to admit a newcomer.
2. **Discovery** — `serve_axon` publishes each participant's endpoint on-chain; the
   metagraph is the service registry.
3. **Stake weighting** — coldkey/hotkey split; delegated stake determines whose
   scores count in consensus and who holds validator permits.
4. **Score aggregation (Yuma consensus)** — each tempo, validators' weight vectors
   are combined: stake-weighted median per miner, weights clipped at consensus,
   incentive ∝ clipped stake-weighted rank, validator dividends via an EMA bonds
   matrix that rewards early alignment with eventual consensus.
5. **Emission** — TAO is minted each block, split across subnets by (post-dTAO)
   moving alpha-token price, and drained each tempo through the epoch function,
   roughly 41% miners / 41% validators / 18% subnet owner.

The critical implementation fact: **the epoch function is pure, `no_std`,
saturating fixed-point math over previously stored inputs** — no randomness, no I/O,
no floats. Everything from the weight matrix forward to emission allocations is
bit-exact reproducible by any party holding the same inputs. Only three things in
Subtensor genuinely require on-chain *execution* rather than replay:

- **minting** new tokens,
- the **staking AMM** (order-dependent swaps against pool reserves), and
- **token custody** (account balances, atomic all-or-nothing operations).

This seam — replayable math vs. value mechanics — is the foundation of the KaspaDWM
design: the math moves into a deterministic off-chain kernel; the value mechanics
map onto Kaspa's native UTXO, script, and covenant primitives.

### 1.2 What post-Toccata Kaspa provides

Kaspa (10 blocks/second, GHOSTDAG PoW blockDAG) after the Toccata hardfork
(mainnet, June 2026) offers exactly the primitives an overlay needs:

| Primitive | What it gives KaspaDWM |
|---|---|
| **Transaction payload** | Free-form bytes on any transaction, up to ~250 KB, committed in the txid and covered by signatures. No consensus or relay restriction. Carries all protocol messages. |
| **Lanes (subnetworks)** | 20-byte `subnetwork_id` on v1 transactions. KaspaDWM claims a namespace; its transactions form a distinguished lane. |
| **KIP-21 sequencing commitment** | Every block header commits to a recursive per-lane hash chain of accepted transactions in canonical order, plus an SMT over lanes. `GetSeqCommitLaneProof` yields a compact light-client proof of a lane's history tip at any block. **Ordering is consensus-committed, not indexer-asserted.** |
| **Canonical total order** | Selected-parent chain × mergeset ascending (blue_work, hash) × intra-block index, accepted transactions only. Deterministic input sequence for the Kernel. |
| **Covenants + introspection** | Persistent UTXO lineages (`covenant_id`) with script access to amounts, scripts, payloads, lane ids of the spending transaction. Enables script-enforced vaults: stake bonds, marketplace treasuries, slot deposits. |
| **Timelocks** | Absolute (DAA score / timestamp) and relative locktimes for unbonding periods and dispute windows. |
| **ZK precompiles** | `OpZkPrecompile` verifies Groth16 proofs and RISC-Zero succinct receipts in script; `OpChainblockSeqCommit` exposes the sequencing commitment of recent chain blocks to script. Together: L1-verified proofs of correct overlay execution over the committed lane sequence. The `kaspa-seq-commit` crate is `no_std` — it compiles into ZK guest programs. |
| **Attestation ops** | `OpCheckSigFromStack` verifies signatures over arbitrary messages in script — oracle and attestation patterns. |
| **Fast, cheap inclusion** | ~0.002–0.003 KAS per protocol message, sub-second inclusion, 12 h finality depth, ~2,450 TPS ceiling, 2.5 MB/s of payload bandwidth. |

Constraints the design must respect:

- **No minting.** KAS emission belongs to Kaspa miners.
- **Pruning.** Non-archival nodes retain ~30 h of history; the protocol needs an
  explicit data-availability story (archival indexers; the lane hash chain makes
  their honesty checkable).
- **Lane keep-alive.** A lane inactive for 12 h re-anchors its hash chain; the
  protocol must post at least one transaction per 12 h (trivially satisfied by any
  live marketplace).
- **Storage mass.** Many tiny UTXOs are uneconomic by design (KIP-9); settlement
  must be aggregated, not per-microtask.
- **Every message costs a fee.** Subtensor's free (`Pays::No`) weight-setting
  becomes a real, if small, per-epoch cost — which is itself the spam defense.

---

## 2. Design premises

**P1 — The chain never does the work.** All AI/compute work happens off-chain. The
chain records who exists, who is reachable, whose opinion counts, and who gets paid.
Identical to Bittensor's core split.

**P2 — Kaspa is ordering + data + money; nothing else.** Every Subtensor function is
reconstructed from those three primitives or moved off-chain.

**P3 — Determinism substitutes for execution.** The Kernel is a pure function of the
canonical DAG sequence of protocol messages. Any two correct implementations
replaying the same prefix compute bit-identical state. Kaspa guarantees everyone
sees the same inputs in the same order (consensus-committed via KIP-21); the
protocol specification guarantees everyone derives the same outputs. Verification is
layered (§7): replay → committed-sequence audit → ZK proof.

**P4 — Payment is demand-side first.** Rewards are funded by buyers of work flowing
through marketplace treasuries, optionally supplemented by explicitly funded
incentive pools. KaspaDWM cannot pay with base-layer inflation, and treats this as a
feature: emissions follow demand rather than preceding it. (Marketplace-scoped
overlay tokens with Kernel-enforced supply schedules remain possible as a bootstrap
mechanism; they are additive, not load-bearing. §8.)

**P5 — Order-dependence is minimized.** Where Subtensor relies on transaction
ordering for semantics (its staking AMM), KaspaDWM prefers order-independent batch
mechanisms cleared at epoch boundaries, so that the Kernel's state transitions are
robust to micro-reorderings within an epoch and simpler to prove.

---

## 3. Architecture overview

### 3.1 Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│  L4  APPLICATIONS            end users, APIs, aggregators           │
├─────────────────────────────────────────────────────────────────────┤
│  L3  MARKETPLACES            per-market incentive mechanisms,       │
│      (subnet analog)         evaluator/worker codebases,            │
│                              off-chain query & scoring traffic      │
├─────────────────────────────────────────────────────────────────────┤
│  L2  KERNEL                  deterministic state machine:           │
│      (Subtensor-pallet       registry, stake ledger, epoch math,    │
│       analog, off-chain)     reward allocation, parameters          │
│                              — replayed by every indexer            │
├─────────────────────────────────────────────────────────────────────┤
│  L1½ DWM LANE                protocol messages in tx payloads,      │
│      (metaprotocol wire)     canonical order + per-lane hash chain  │
│                              committed by every Kaspa header        │
├─────────────────────────────────────────────────────────────────────┤
│  L1  KASPA                   GHOSTDAG PoW blockDAG, UTXO ledger,    │
│                              covenants, timelocks, ZK precompiles   │
└─────────────────────────────────────────────────────────────────────┘
```

- **Kaspa (L1)** provides ordering, data availability (within the pruning window),
  and native value transfer.
- **The DWM lane (L1½)** is the wire format: versioned protocol messages embedded in
  payloads of transactions tagged with the KaspaDWM subnetwork namespace. KIP-21
  folds this lane into a consensus-committed hash chain.
- **The Kernel (L2)** is the ported Subtensor logic: a specified, deterministic
  state machine mapping the message sequence to marketplace state (the *metagraph*:
  slots, endpoints, stake, weights, consensus, incentive, dividends, allocations).
  It runs inside every indexer. It is the analog of the subtensor pallet — but as a
  specification everyone replays instead of a chain that executes.
- **Marketplaces (L3)** are the subnet analog: each defines a work commodity, an
  incentive mechanism (how evaluators score workers), and ships worker/evaluator
  reference code. To the Kernel, every marketplace is identical — slots, stake,
  weight vectors, parameters — exactly Bittensor's "narrow waist."
- **Applications (L4)** reach work through evaluators acting as gateways, precisely
  as in Bittensor.

### 3.2 Components

```
                                  KASPA  BLOCKDAG
        ┌──────────────────────────────────────────────────────────┐
        │  DWM-lane txs (payload messages)   │   value txs (KAS)   │
        │  REG · ENDPOINT · STAKE · COMMIT   │   bonds, treasuries,│
        │  REVEAL · PARAM · CKPT · SETTLE    │   settlements       │
        └───────────────▲──────────────┬─────────────▲─────────────┘
                        │              │ VirtualChainChanged /      
                 submit txs            │ GetVirtualChainFromBlockV2 
                        │              ▼                            
   ┌────────────┐   ┌───┴────────────────────┐   ┌────────────────┐
   │  WORKERS   │   │       INDEXERS         │   │  CHECKPOINT /  │
   │ (miners)   │   │  ┌──────────────────┐  │   │  PROVER NODES  │
   │            │   │  │      KERNEL      │  │   │ (state roots,  │
   │ do work,   │   │  │  registry·stake  │  │   │  ZK receipts)  │
   │ earn KAS   │   │  │  epoch math      │  │   └───────┬────────┘
   └─────▲──────┘   │  │  allocations     │  │           │ anchor  
         │          │  └──────────────────┘  │           ▼ on-chain
    query│work      │   metagraph API        │                      
         │          └───────────▲────────────┘                      
   ┌─────┴──────┐               │ read state                        
   │ EVALUATORS │───────────────┘                                   
   │(validators)│◄───── stake ─────  STAKERS / DELEGATORS           
   │ score work │                                                   
   │ serve users│◄───── pay KAS ───  BUYERS ◄──── END USERS / APPS  
   └────────────┘                                                   
```

| Component | Bittensor analog | Role |
|---|---|---|
| **Worker** | miner | Registers a slot, announces an endpoint, performs work when queried, earns rewards. |
| **Evaluator** | validator | Holds recognized stake, queries and scores workers per the marketplace mechanism, posts weight commitments each epoch, serves organic demand as a gateway. |
| **Marketplace owner** | subnet owner | Creates the marketplace, defines the incentive mechanism, tunes parameters, maintains reference code, takes an owner share of rewards. |
| **Staker / delegator** | nominator | Bonds KAS behind an evaluator via timelocked/covenant vaults; shares dividends. |
| **Buyer** | (weak analog) | Pays KAS for work; payments flow into the marketplace treasury and fund the reward pool. First-class in KaspaDWM, peripheral in Bittensor. |
| **Indexer** | subtensor node | Ingests the DAG, replays the Kernel, maintains the metagraph, serves read APIs. Anyone can run one; all correct indexers agree bit-for-bit. |
| **Checkpoint/prover node** | (none) | A staked indexer that periodically anchors the Kernel state root on-chain — and, at the highest assurance tier, attaches a ZK receipt proving the state root correct against the consensus-committed lane sequence. |

Key identities follow Bittensor's split: a **coldkey** (a Kaspa address holding
funds and ownership) and a **hotkey** (an operational signing key used inside
protocol messages and for off-chain query authentication). Kaspa's Schnorr keys
serve both roles; hotkey signatures inside payloads bind messages to registered
identities regardless of which UTXOs funded the carrying transaction.

---

## 4. The message vocabulary

All coordination flows through a small set of payload message types — the analog of
Subtensor's extrinsic surface. Each message is carried in a DWM-lane transaction,
signed by the relevant hotkey/coldkey, and enters the Kernel in canonical DAG order.
Malformed or rule-violating messages are skipped deterministically (the analog of
extrinsic failure); each message is applied atomically or not at all.

| Message | Subtensor analog | Payload content (sketch) | Value component |
|---|---|---|---|
| `MKT_CREATE` | `register_network` | marketplace params, owner keys, identity | slot cost locked/burned; cost doubles per recent creation and decays (ported rule) |
| `MKT_PARAM` | ~90 `sudo_set_*` calls | parameter id + value, owner-signed | fee only; Kernel enforces bounds, rate limits, epoch-freeze window |
| `REG` | `burned_register` | marketplace id, hotkey, coldkey | registration cost (dynamic decay/bump schedule ported from Subtensor) burned or locked in a covenant deposit |
| `ENDPOINT` | `serve_axon(_tls)` | URI/ip+port, protocol version, TLS cert hash | fee only; rate-limited |
| `STAKE_BOND` / `STAKE_UNBOND` | `add_stake` / `remove_stake` | evaluator hotkey, marketplace id | KAS moved into/out of a timelocked stake vault (covenant); unbonding delay script-enforced |
| `WEIGHT_COMMIT` | `commit_timelocked_weights` | timelock-encrypted weight vector (Drand round R) or hash commit | fee only (~0.003 KAS); the real spam bound |
| `WEIGHT_REVEAL` | `reveal_weights` | plaintext weights + salt (hash-commit path only; timelocked commits open automatically once round R's pulse is posted in-lane, §7.7) | fee only |
| `CKPT` | (none) | Kernel state root at epoch E, indexer signature | posted by staked checkpoint nodes; optionally accompanied by a ZK receipt |
| `SETTLE` | emission transfer | epoch id, allocation Merkle root | batched KAS payout from marketplace treasury matching the Kernel's allocation for epoch E |

The byte-level encoding — envelope layout, signing digests, canonical-encoding
rules, per-message body layouts, replay protection, and size/fee budgets — is
specified normatively in `spec/wire-format.md`. (The table sketches the core
loop; the normative registry holds 13 types, adding `HOTKEY_SWAP`,
`TOKEN_TRANSFER` for overlay tokens (§8.5), and `BEACON` for in-lane Drand
pulses (§7.7).) Three details worth noting:

- **Signing is Kaspa-native and script-verifiable** (resolving the key-scheme
  question). Coldkeys and hotkeys are both ordinary secp256k1 Schnorr keys
  (BIP-340), exactly the keys Kaspa addresses use; messages are signed over a
  domain-separated keyed-Blake2b digest with per-(signer, marketplace)
  monotonic nonces for replay protection. Because `OpCheckSigFromStack`
  verifies this same scheme in script, every payload signature — a `CKPT` root,
  a weight commitment — doubles as on-chain evidence a Level-2 slashing
  covenant can check directly. Marketplace identity is likewise chain-derived:
  a marketplace's id *is* its treasury's covenant id, computable from the
  `MKT_CREATE` transaction alone.

- **Commit-reveal ports cleanly.** Subtensor's current scheme (CRv3/v4) encrypts
  weight vectors to a future Drand beacon round; the chain decrypts after the round
  publishes. Decryption is deterministic and publicly verifiable given the beacon
  signature — no execution privilege involved — so the Kernel does exactly what the
  pallet does: hold ciphertexts, and at the reveal epoch, decrypt with the pulse —
  posted in-lane as a `BEACON` message (§7.7) — and apply. Weight-copy resistance
  carries over unchanged.
- **Fees replace `Pays::No` + rate-limit extensions.** Every message costs a real
  fee, so spam is economically bounded by construction; the Kernel additionally
  ports Subtensor's per-key rate limits (weights-set rate limit, serving rate limit)
  as deterministic predicates over the canonical order.

---

## 5. The Kernel

The Kernel is the direct port of the replayable majority of Subtensor, specified as
a deterministic state machine. Its state (per marketplace) mirrors the metagraph:
slot table (UID ↔ hotkey, registration block), endpoints, stake ledger (derived from
on-chain vault UTXOs), active flags, permits, weight matrix, bonds matrix, and the
per-epoch outputs (consensus, incentive, dividends, allocations). The normative
definition — input event stream (messages + covenant UTXO facts + epoch boundary
events, one total order), full state schema and state-root construction,
per-message apply/skip rules, the twelve-step epoch pipeline with explicit
iteration orders, and the marketplace parameter registry — is
`spec/kernel.md`.

### 5.1 Epoch mathematics — ported, not reinvented

The scoring pipeline is Yuma consensus as currently implemented (including the
Yuma3 bonds path), which analysis confirms is pure saturating fixed-point
arithmetic:

1. **Activity mask** — evaluators inactive beyond the activity cutoff are excluded.
2. **Stake vector** — per-slot effective stake from bonded vaults (plus delegation),
   thresholded, normalized.
3. **Permits** — top-K stake holds evaluator permits; owner slot always permitted.
4. **Weight masking** — drop non-permitted rows, self-weights, and weights aimed at
   slots re-registered after the row's last update; row-normalize.
5. **Consensus** — per-worker stake-weighted median at quantile κ; clip weights at
   consensus.
6. **Incentive** — normalized stake-weighted rank of clipped weights.
7. **Bonds & dividends** — EMA bonds matrix (with optional liquid-alpha per-pair
   rates); dividends ∝ bonds · incentive, scaled by active stake.
8. **Allocation** — the epoch reward pool (§8) is divided between workers
   (∝ incentive) and evaluators (∝ dividends), with the owner and infra shares
   taken upstream (§8.3).

The specification pins the exact fixed-point formats (I32F32/I64F64), saturation
behavior, and iteration orders — the one subtlety the port must own, since Substrate
hid some iteration orders behind hashed storage keys. All iteration in the Kernel
spec is explicitly ordered (by UID, by canonical message order).

Slot economics port likewise: dynamic registration pricing (exponential decay,
multiplicative bump), immunity periods, and pruning of the lowest-emission non-immune
slot when a full marketplace admits a newcomer.

### 5.2 The epoch clock

Subtensor fires an epoch when `blocks_since_last_step > tempo`. KaspaDWM defines
epochs in **DAA score** along the selected-parent chain: marketplace parameter
`tempo_daa` (e.g. 36,000 ≈ 1 hour; Kaspa's rate makes 5-minute epochs feasible where
a marketplace wants them). The epoch boundary is the first chain block whose DAA
score crosses the threshold — canonical, derivable by every indexer, and staggered
per marketplace exactly as Subtensor staggers `LastEpochBlock`.

### 5.3 What is deliberately *not* ported

- **The staking AMM / dTAO pricing.** Subtensor's stake operations are
  order-dependent swaps against per-subnet liquidity pools, and subnet emissions are
  driven by an EMA of the pool price. This is the one Subtensor component whose
  semantics depend on intra-block ordering and interactive price limits. KaspaDWM
  replaces it (P5): stake is plain bonded KAS, and cross-marketplace reward
  weighting is driven by demand revenue (§8), not by a speculative token price. If
  market-priced marketplace shares prove necessary, they can be added later as an
  order-independent uniform-clearing batch auction settled at epoch boundaries.
- **Free transactions.** Everything costs its Kaspa fee.
- **UID compaction** (Subtensor's `trim_to_max_allowed_uids` re-indexes every
  weight/bond reference in place) — a replay hazard with no protocol necessity;
  KaspaDWM shrinks capacity by attrition instead.

---

## 6. Component interactions

### 6.1 Marketplace lifecycle

```
Owner                    Kaspa                       Kernel (all indexers)
  │  MKT_CREATE + lock     │                            │
  ├───────────────────────►│  canonical order           │
  │                        ├───────────────────────────►│ marketplace registered,
  │  MKT_PARAM (tuning)    │                            │ params set, epoch clock
  ├───────────────────────►│───────────────────────────►│ armed after test period
```

The owner pays the (dynamically priced) creation cost, publishes parameters, ships
worker/evaluator reference code off-chain (repository pointer in the marketplace
identity), and later tunes parameters under Kernel-enforced rate limits and the
pre-epoch freeze window.

### 6.2 Joining: workers and evaluators

```
Worker                       Kaspa                     Kernel
  │ REG (burn/lock cost)       │                         │
  ├───────────────────────────►│────────────────────────►│ slot assigned (or lowest-
  │ ENDPOINT (uri, cert hash)  │                         │ emission slot pruned)
  ├───────────────────────────►│────────────────────────►│ discovery record live
                                                         │
Evaluator                                                │
  │ REG, then STAKE_BOND ──► KAS into timelocked vault ─►│ stake recognized;
  │            (self-stake and/or delegated)             │ permit if top-K
```

Stake is not a Kernel-internal balance: it is real KAS in script-enforced vault
UTXOs (timelocked; covenant-tracked), which the Kernel *observes*. Unbonding is a
script-enforced delay, not a promise. Slashing, if a marketplace enables it, is
implementable as a covenant spend path requiring a checkpoint-quorum authorization.

### 6.3 The epoch loop (the core interaction)

Off-chain, continuously (exactly as in Bittensor):

```
Evaluator ──(challenge/query)──► Workers ──(responses)──► Evaluator
     └─ scores per marketplace rubric; maintains moving average ─┘
```

On-chain / Kernel, once per epoch:

```
 Evaluators              Kaspa DAG                Kernel                Treasury
     │ WEIGHT_COMMIT        │                       │                      │
     ├──(Drand-encrypted)──►│  epoch E messages     │                      │
     │        ...           │  in canonical order   │                      │
     │                      │                       │                      │
     │            ── epoch boundary: DAA ≥ E·tempo ──                      │
     │                      ├──────────────────────►│ decrypt matured      │
     │                      │                       │ commits (Drand round │
     │                      │                       │ published)           │
     │                      │                       │ run Yuma epoch math  │
     │                      │                       │ → incentive, divs,   │
     │                      │                       │   allocation root    │
     │                      │   CKPT (state root)   │                      │
     │   checkpoint node ──►│◄──────────────────────┤                      │
     │                      │   SETTLE (batched KAS payouts per allocation)│
     │                      │◄─────────────────────────────────────────────┤
     ▼                      ▼                       ▼                      ▼
 workers & evaluators receive KAS; emission ledger updates pruning order
```

Notes:

- Weight commitments cost ~0.003 KAS and land in seconds; commit-reveal windows are
  epochs, exactly as in current Subtensor.
- The allocation is a pure Kernel output; `SETTLE` is its on-chain execution — a
  batched payout transaction (or payment-channel netting, §8.3) from the
  marketplace treasury whose outputs must match the Kernel's allocation root.
  Aggregated settlement respects Kaspa's storage-mass economics; sub-threshold
  allocations accrue in the Kernel and roll into a later settlement.
- An evaluator that misses `activity_cutoff` epochs is masked out — idling is
  exclusion, ported unchanged.

### 6.4 Buying work

```
End user ──► App ──► Evaluator gateway ──► Workers
                        │
                        └── KAS payment (per-request channel, subscription,
                            or invoice) ──► marketplace treasury covenant
                                              └── funds epoch reward pool
```

As in Bittensor, users never touch the protocol directly; evaluators are the
gateways. Unlike Bittensor, the buyer's payment is a first-class protocol flow: it
is the origin of the reward pool rather than a side business of validators.

### 6.5 Reading state

Wallets, apps, and marketplace tooling read the metagraph from any indexer, and can
audit it: an indexer's claimed state carries the Kaspa header-committed lane proof
for its input sequence (`GetSeqCommitLaneProof`), the posted `CKPT` roots for
cross-indexer agreement, and — at the top assurance tier — a ZK receipt (§7).

---

## 7. Trust and threat model

Bittensor's state is authoritative because a permissioned chain executed it.
KaspaDWM's state is authoritative because anyone can recompute it. §7.1 gives
the three-level assurance ladder that makes recomputation trustworthy; the rest
of the section is the threat model: what can be attacked, by whom, what bounds
the damage, and what remains honestly open. Three decisions are made here and
propagate to the specs: settlement is **finality-gated** (§7.3), every protocol
covenant spend **rides the DWM lane** so the whole input stream sits under one
consensus commitment (§7.6), and Drand pulses become **in-lane protocol data**
so beacon availability can never fork the Kernel (§7.7).

### 7.1 The verification ladder

**Level 0 — Replay.** Run an indexer. Kernel determinism (P3) guarantees bit-exact
agreement with every other correct indexer. Trust assumption: your own software.
This is the same model as Ordinals/KRC-20 indexers — but strengthened, because:

**Level 1 — Committed sequence + staked checkpoints.** The input sequence itself is
consensus-committed (KIP-21 lane hash chain in every Kaspa header), so an indexer
cannot lie about *what happened or in what order* — only about the state function's
output. Staked checkpoint nodes post `CKPT` state roots each epoch; divergence
between checkpoints is machine-detectable and resolvable by replaying one epoch
from the previous agreed root. Light clients verify lane inclusion proofs against
Kaspa headers without running GHOSTDAG (post-Toccata, the selected chain is walkable
by first parent).

**Level 2 — ZK-proven transitions.** Because the Kernel is deterministic fixed-point
code and Kaspa's `kaspa-seq-commit` crate is `no_std`, the epoch transition can run
inside a RISC-Zero guest: *"applying the Kernel to committed lane sequence S from
state root R yields root R′."* The receipt verifies on-chain via `OpZkPrecompile`,
with the sequence commitment fetched by `OpChainblockSeqCommit` — making a
marketplace treasury covenant that **only releases a `SETTLE` spend when accompanied
by a valid proof of the epoch that authorized it.** At this tier, payouts are
trustless end-to-end: PoW-ordered inputs, proven state transition, script-enforced
settlement. (Level 2 is the roadmap target; Levels 0–1 are the launch posture.
Note `OpChainblockSeqCommit` reaches back 12 h, so proofs must be posted promptly
or anchor to an intermediate checkpoint chain.)

### 7.2 Assets and adversaries

Security statements are per-asset, and deliberately quantified:

| Asset | Protected by | Worst case, and its bound |
|---|---|---|
| Bonded stake (vaults, §9.2) | Staker-key-only spend branches; script-enforced unbond delay | Coldkey theft (full loss after the delay). Where the slash branch is enabled: quorum seizure — but proceeds flow to the treasury, never to the quorum |
| Sponsor stream principal (§9.3) | No cancellation branch; releases spendable only into the treasury covenant | None short of script bugs — not even the sponsor can redirect it |
| Treasury pool + accrued allocations (§9.4) | Settle gate: checkpoint quorum (Levels 0–1) → ZK proof (Level 2) | Colluding quorum signs a false settlement — bounded by the treasury balance at signing ≈ one settlement cadence of pool flow (§7.4); never the sponsor principal |
| Registration deposits (§9.6) | Registrant-only spend after a CLTV horizon | Coldkey theft |
| Metagraph correctness | Yuma median/clipping; parameter bounds, rate limits, freeze window; determinism + CKPT cross-checks | Stake-majority evaluator cartel steers incentive (inherited, §7.8); an owner can degrade but not confiscate |
| Liveness | Fees, rate limits, permissionless PoW inclusion; in-lane beacon data; funded archives | Quorum strike freezes settlement (escape hatch, §7.4); Drand halt drops affected commits, never stalls the Kernel (§7.7) |

Adversary classes considered: rational insiders (evaluator cartels, weight
copiers), a malicious or negligent owner, a colluding checkpoint quorum,
external attackers (spam, censorship, reorgs), key thieves, and infrastructure
failures (beacon outage, archive loss). The recurring pattern: **irreversible
value movement is script-gated; everything else is recomputable and legible;
every trust grant is named, bounded in KAS, and scheduled to shrink.** §7.8
closes with the full residual-trust ledger.

### 7.3 Reorgs and settlement finality

Kaspa's virtual selected chain can reorganize up to the finality depth
(432,000 blocks ≈ 12 h). The Kernel side is settled by construction
(`spec/kernel.md` §2): state is a pure function of the *current* selected
chain, so a reorg means recomputation, never corruption — messages are bound
to their carrying transactions and nonces re-validate deterministically, so no
replay hazard appears. What a reorg *can* change until its window closes:
which messages are accepted and in what order, which block crosses an epoch
boundary — and therefore every provisional epoch output downstream.

The only acts the protocol cannot recompute are on-chain value movements. The
policy question left open in earlier drafts — settle fast with quantified
reorg risk, or wait — is resolved:

**Decision: settlement is finality-gated.** A `SETTLE` for epoch range
`[a, b]` is signed (Levels 0–1) or proven-and-posted (Level 2) only once the
chain block that closed epoch `b` is at least the finality depth below the
virtual tip. The cost is a ≤ 12 h payout lag on allocations the ≥ 1 KAS
accrual threshold already batches across epochs (§8.6) — with hourly epochs,
latency is dominated by accrual, not finality. The benefit is categorical: a
settlement executes only against an allocation root that can no longer change,
so a divergence fact (`spec/kernel.md` §4.10) can never arise innocently —
observed divergence *is* evidence of quorum misbehavior or a software fault,
which is exactly what makes it a usable alarm. Buyers or gateways wanting
instant worker payment can extend off-protocol credit; the protocol's own
settlement does not race finality.

The same logic times checkpoints. A `CKPT` is one-shot per (epoch, hotkey),
and infra-share eligibility requires the posted root to match the root the
settlement executes against — so posting before finality risks a reorg turning
an honest root stale and forfeiting that epoch's infra share. Prudent
operators post after finality; the incentive enforces the policy with no
protocol rule needed. Fast cross-indexer agreement inside the finality window
happens off-chain (API/gossip comparison of provisional roots); the on-chain
`CKPT` is the durable, settlement-grade record.

Reorgs deeper than finality are a Kaspa consensus failure; KaspaDWM inherits
the base layer's security assumption there and adds no machinery of its own.

### 7.4 The checkpoint quorum

At Levels 0–1 the quorum is where trust concentrates, so its powers are worth
stating exactly. A colluding m-of-n **can**: sign a settlement whose outputs
do not match the Kernel's allocation (theft from the treasury); refuse to sign
(freeze the pool); and, where a marketplace enables the slash branch, seize
honest vaults **into the treasury** — griefing, not profit, since the branch
pays the treasury and theft would still require the second step of a false
settlement. It **cannot**: touch vault or deposit principal directly, redirect
or accelerate sponsor-stream releases, alter history (KIP-21), forge state
(replay), or hide any of the above — every quorum action is a public
transaction checked by every indexer within seconds.

**Value at risk.** What a defecting quorum can steal is the treasury balance
at signing: roughly one settlement cadence of pool flow plus sub-threshold
accrual dust. Undisbursed sponsor principal is *not* reachable — streams
release on schedule into the treasury and nowhere else. The exposure is
therefore tunable: settle often, keep the treasury thin.

**Rational security.** Theft is one-shot and detected immediately; honesty
pays the infra share (§8.3) — a perpetuity on the marketplace's entire future
pool flow — plus stake and the operators' named reputations. Security scales
the right way: the more valuable the flow, the more the future income stream
is worth relative to the one-shot. The residual is the endgame case (a dying
marketplace's last pools), which wind-down settlement keeps small.

**Formation at launch.** The quorum is declared in `MKT_CREATE`: named
operator keys, m-of-n with n ≤ 15 (the standardness bound, §9.2). This is
deliberately legible: the Levels 0–1 trust statement is *"a majority of these named
operators will not conspire to steal a bounded, visible amount."* A
marketplace whose declared quorum is opaque or owner-concentrated is
advertising its trust model; the credible-neutrality pitch (§8.4.3) depends on
recognizable independent operators, and the market can price the difference.

**Liveness.** A quorum strike freezes the pool. The escape hatch is a
long-CLTV fallback branch, and its design is a per-marketplace choice with a
named trade-off: an owner-recovery branch means the owner can retrieve a
frozen pool after the delay — and also means accrued-but-unsettled balances
are exposed to the owner at that horizon. Whichever choice is made is visible
in the treasury script before anyone deposits.

**Rotation.** Quorum keys are baked into the treasury script, but covenant
continuation permits a rotation branch (§9.4 branch C): the current quorum
authorizes a successor scriptPubKey carrying new keys, while the covenant id —
the marketplace's identity — survives unchanged.

**Evolution.** As dividends and the infra share attract real stake (§8.4.4),
the declared set gives way to stake-weighted selection from the hotkeys with
matching `CKPT` records — the mechanism is the remaining open part of
problem 2 (§11). At Level 2 the quorum leaves the settlement path entirely and
survives only as the escape hatch.

### 7.5 Slashing

What can be slashed is determined by what can be proven, and the protocol is
strict about the difference:

| Offense | Evidence | Objectively provable |
|---|---|---|
| `CKPT` equivocation — two signed roots for the same (epoch, hotkey) | Two BIP-340 signatures over the wire digest; script-checkable via `OpCheckSigFromStack` | Today (Level 0) |
| Wrong `CKPT` root, post-finality | The signed root plus a ZK proof of the correct one | Level 2 |
| Settlement signature over a non-matching allocation | The settlement transaction itself; attribution = its m signers | Subjective at Levels 0–1 (replay shows the mismatch); moot at Level 2 (the script refuses the spend) |
| Lazy scoring, bad weights, weight-copying | — | Never slashable, by design: subjective quality is priced by Yuma (clipping, bonds, liquid alpha), not policed by slashing |

Execution at Levels 0–1 is the vault's branch C (§9.2): an m-of-n quorum
spend into the treasury, i.e. a governance action by named operators, made
legible by an evidence norm — a slash spend SHOULD carry the evidence bundle
(e.g. the two equivocating signed messages) in its payload, on the same lane
as everything else. Launch slashing is intentionally modest (§8.4.4):
reputational + stake-at-risk, sized to the shallow bonded capital of a young
marketplace. Level 2 upgrades the two provable offenses into proof-gated
spends: the script verifies the evidence itself, and slashing becomes as
objective as settlement. Note the Kernel records only the *first* `CKPT` per
(epoch, hotkey); equivocation evidence is wire-level — the second message is
skipped by the Kernel but its signature exists and convicts.

### 7.6 Data availability

Kaspa prunes at ~30 h, so the protocol must own its history. The Kernel's
inputs are (a) lane messages, (b) value facts on recognized covenants,
(c) beacon pulses, (d) headers to verify against. (a) is KIP-21-committed by
construction. (b) and (c) motivate two design rules adopted here:

**Rule 1 — everything rides the lane.** Every spend branch of every protocol
covenant additionally asserts, via lane introspection, that the spending
transaction carries the DWM lane id — and value-bearing protocol transactions
(deposits, releases, exits, settlements) are lane transactions. The Kernel's
*entire* input stream — messages and value facts alike — then sits under the
single per-lane hash chain in every header: one commitment covers everything,
and the Level-2 guest needs only lane data. (Folded into §9.1 and propagated
to the specs: `spec/kernel.md` §2 lane-membership rule, §4.14.)

**Rule 2 — pulses are protocol data** (§7.7): Drand round signatures enter as
in-lane `BEACON` messages, making decryption inputs part of the committed
sequence too.

The consequence is a clean integrity/liveness split: because the lane chain is
header-committed from the lane's genesis, *any* archive's claimed history is
verifiable against *any* retained header — withholding is a liveness attack,
forgery is impossible, and pruning limits who stores history, not whether it
can be trusted. The liveness side is cheap to defend: a 16-evaluator hourly
marketplace produces tens of KB per epoch — well under 1 GB/year — so even a
hundred active marketplaces fit on hobby hardware, and the infra share (§8.3)
pays for redundant independent archives as a funded line item rather than
volunteer work.

Bootstrapping states the trade honestly: replaying full history is trustless;
bootstrapping from a snapshot trusts the `CKPT` roots the snapshot is verified
against. Archives keep the trustless path alive — which is precisely what the
infra share buys. Finally, the 12 h lane keep-alive re-anchor is a non-issue
for any live marketplace (epoch traffic dwarfs it); a fully idle protocol
needs one heartbeat message per 12 h, from anyone.

### 7.7 The beacon dependency

Safety is unconditional: pulses verify against the pinned Quicknet key
(`spec/kernel.md` §1); a forged pulse fails BLS verification and decrypts
nothing.

The subtle hazard is determinism, not forgery. If "the pulse is available"
were part of the state-transition rule, an indexer running live through a
beacon outage and an indexer replaying later — pulse in hand — would compute
different states: a consistency fork caused by a liveness event. The
resolution adopted (`spec/kernel.md` §4.13 and §5.2 step 0; wire-format
§6.15, `msg_type 0x0D`): **decryption consumes only pulses posted in the
lane.** Anyone may post a `BEACON` message (56-byte body — round number plus
the 48-byte G1 signature — in a standard envelope, a 208-byte payload;
whoever posted a scheme-1 commit has the incentive). A
commit decrypts at a boundary iff its round's pulse was accepted in-lane
before that boundary; a commit whose reveal window expires without an in-lane
pulse is dropped — everywhere, identically. Replay needs no external fetch,
the DA story (§7.6) absorbs the beacon, and a Drand halt degrades to dropped
commits and the scheme-0 hash-commit fallback — never a stall, never a fork.
A Drand key or scheme change is handled as a `KERNEL_VERSION` upgrade
(`spec/kernel.md` §8).

### 7.8 Inherited and residual risks

**Weight-copying.** Yuma substitutes agreement for verification, so KaspaDWM
inherits Bittensor's weight-copying incentive gap and its mitigations —
timelock commit-reveal and liquid alpha — in unchanged form. Two deltas, one
each way: the open lane makes copier-detection analytics easier than on
Bittensor; and the evaluator's income here includes gateway margin (§8.4.2),
which copying cannot earn — that shifts the incentive without solving it.
Open research (§11.7).

**Evaluator cartels.** Moving a worker's consensus score requires coordinating
a κ-quantile (default: majority) of active evaluator stake, and clipping caps
what any minority can do. A genuine stake majority controls scoring — exactly
as in Bittensor. The stake is real KAS, and the attack devalues the
marketplace it first had to buy into; but no pretense: stake majority equals
scoring control.

**The owner.** Bounded by parameter bounds, rate limits, the pre-boundary
freeze window, the immutable token declaration, and — everywhere — no custody:
the owner touches neither treasury, vaults, nor deposits. An owner can degrade
or kill a marketplace; they cannot confiscate. Participants always hold
script-guaranteed exits (unbond, deposit reclaim), which is the load-bearing
protection.

**Key theft.** A stolen hotkey can post weights and redirect the endpoint
until the coldkey issues `HOTKEY_SWAP`; the TLS cert hash in `ENDPOINT` limits
quiet gateway impersonation. A stolen coldkey loses principal — the unbond and
deposit delays give a detection window, not recovery. The coldkey/hotkey split
exists precisely to keep the online key low-value, and is ported deliberately.

**Spam and fees.** Every message pays its Kaspa fee; rate limits and
per-signer nonces bound Kernel work per identity; flooding the lane is just
paying Kaspa's fee market. The 50-lanes-per-block cap matters only if more
than 50 distinct lanes are active network-wide per block — monitored, §11.6.

**Censorship.** Inclusion is permissionless PoW at 10 BPS: targeted exclusion
requires sustained majority hashpower. This is strictly stronger footing than
Subtensor's PoA, where the validator set *is* the potential censor.

**The residual-trust ledger.** What KaspaDWM still asks users to trust, in
full: (1) Kaspa consensus — PoW majority and 12 h finality; (2) the
correctness of covenant/introspection opcodes that have been on mainnet for
about a month, and of our own unaudited scripts (§9.7 — the Phase-1
de-risking spike); (3) Drand liveness for scheme-1 weight privacy, with the
deterministic in-lane fallback of §7.7; (4) at Levels 0–1, a named checkpoint
quorum within the §7.4 bounds. Each item is scheduled to shrink — testnet
drills and audits for (2), Level 2 for (4) — and none is hidden behind the
word "decentralized."

---

## 8. Economic layer

### 8.1 Principles

Kaspa cannot mint KAS for the protocol, so KaspaDWM cannot copy Bittensor's
economics even if it wanted to. The design treats this as its central economic
claim rather than a limitation:

**Every sompi in a reward pool is a sompi someone chose to spend.** Bittensor pays
every role from inflation (~41% miners / 41% validators / 18% subnet owner)
whether or not anyone buys anything; the subsidy manufactures incentive before
demand exists, and alpha-token speculation multiplies it. The cost is that
emissions chase token price rather than usefulness, a large share of network
activity is speculation, and self-reported revenue figures have diverged sharply
from independently observable usage. KaspaDWM inverts the trade: no manufactured
demand, so no zombie marketplaces — but also no subsidy to carry participants
across the cold-start gap. The honest comparison is not "Bittensor with Kaspa
underneath" but a revenue-real work marketplace (closer to a gig-economy or
compute-spot market) that inherits Bittensor's coordination machinery. Growth is
slower by construction; what is earned is real.

The consequence, addressed throughout this section: **the cold-start burden falls
on the marketplace owner**, and the protocol's job is to give owners credible,
well-shaped financing instruments (sponsor streams, overlay tokens) rather than
an inflation firehose.

### 8.2 The reward pool

Per marketplace, per epoch:

```
pool(E) = buyer_revenue(E) + sponsor_release(E) [+ overlay_token_emission(E)]
```

- **Buyer revenue** — KAS paid for work, accumulated in the marketplace treasury
  covenant between settlements (gateway per-request channels and invoices net
  into treasury deposits; §8.7).
- **Sponsor streams** — the protocol's replacement for bootstrap inflation. Anyone
  — typically the owner, but also a protocol fund or a large prospective consumer
  of the commodity — locks KAS into a stream covenant with a script-enforced
  release schedule (e.g. linear over N epochs, cliff + vest, or milestone
  tranches). The Kernel recognizes scheduled releases as pool inflow. Two
  properties matter:
  - **Credibility.** The runway is on-chain and script-locked. A worker deciding
    whether to register can *verify* the subsidy exists and cannot be yanked —
    unlike a Discord promise of future emissions. This is the recruiting tool.
  - **Finiteness.** Streams end. A marketplace that never converts sponsored
    supply into buyer revenue visibly runs out of pool — which is the honest
    signal, surfaced early.
- **Overlay token emission** — optional, owner-declared, Kernel-enforced (§8.5).

### 8.3 Intra-pool split

The split ports Bittensor's structure with one addition:

```
pool(E) →  owner_share      (parameter, capped; reference default 18%)
        →  infra_share      (parameter, capped; reference default 2%)
        →  remainder split evenly:
             worker share    ∝ incentive  (epoch math, §5.1)
             evaluator share ∝ dividends  (epoch math, §5.1)
```

- **Owner share** pays the marketplace operator, as in Bittensor.
- **Infra share** is new: it pays the roles Bittensor gets "for free" from its
  chain validators. It is divided pro rata among staked checkpoint nodes whose
  posted `CKPT` root for epoch E matches the root the settlement executed against
  — so archival indexing and checkpoint attestation are funded line items, not
  volunteer work. (Bittensor has no analog because its PoA chain *is* the
  indexer; KaspaDWM must pay for what it decentralized.)
- **Delegation take.** An evaluator's dividend share is split with its delegators
  pro rata by bonded stake, minus the evaluator's declared take (parameter;
  Bittensor's delegate-take mechanism ported, reference default 18%).

### 8.4 Role-by-role incentive analysis

The table compares each role's income under Bittensor and KaspaDWM, with the
condition under which the KaspaDWM role is economically viable:

| Role | Bittensor income | KaspaDWM income | Viability condition |
|---|---|---|---|
| Worker | 41% of subnet inflation, paid in illiquid subnet alpha | Worker share of real pool, paid in liquid KAS | Visible pool (revenue + locked runway) ≥ compute cost |
| Evaluator | 41% of inflation as near-passive yield on stake | Dividends **plus gateway margin on buyer traffic** | Evaluator can double as the sales channel (§8.4.2) |
| Marketplace owner | 18% of inflation + alpha-token equity upside | Owner share of real revenue + optional overlay-token upside (§8.5) | Real demand exists or is credibly financeable |
| Staker / delegator | Inflation yield via delegation | Share of real dividends | Marketplace revenue matured; early stake is skin-in-the-game, not yield (§8.4.4) |
| Buyer | (peripheral) | Price/capability advantage vs. centralized providers | Commodity where permissionless supply is genuinely cheaper |
| Indexer / checkpoint node | (none — chain does this) | Infra share of every settled pool | Any funded marketplace exists |

#### 8.4.1 Workers

With a funded pool, KaspaDWM worker economics are strictly better than Bittensor
mining: payment in liquid KAS rather than a thin-pooled alpha token that must be
dumped to realize income; no dilution; registration costing a bounded KAS
burn/lock rather than a contested TAO burn into a subnet that may be pruned; and
per-message costs in thousandths of KAS. The weakness is symmetric: with no
funded pool, expected income is exactly zero, and no worker should register. The
protocol's answer is transparency — the pool and its locked runway are on-chain
facts a worker can check before spending a sompi. Registration demand becomes an
honest gauge of whether a marketplace's economics clear.

#### 8.4.2 Evaluators: dividends alone do not close

Evaluation is a cost center: challenge generation, scoring infrastructure,
metagraph sync, per-epoch commits. In Bittensor this is covered by passive
inflation yield; in KaspaDWM, dividends from a young marketplace's modest pool
will not cover it. The design therefore treats the **gateway role as the
evaluator's business model**, not a side effect: evaluators are the parties who
touch buyers (§6.4), so they price work to buyers above the marketplace's
settlement cost and keep the margin, with dividends as the second income stream
and stake as the bond that makes their scoring opinion count.

This yields a design rule used in §8.8: *a marketplace whose evaluators cannot
plausibly double as its sales channel cannot fund honest evaluation, and its
mechanism should be redesigned (or the marketplace not built).* It also aligns
incentives usefully — the parties scoring worker quality are the parties whose
gateway revenue depends on worker quality.

#### 8.4.3 Marketplace owners

Be honest about what motivates Bittensor subnet creators: 18% of emissions plus
equity-like upside in their alpha token — launching a subnet is launching a
token. KaspaDWM's baseline offer is a share of revenue the owner must generate,
minus a sponsor pool the owner typically funds. The fair question is why an
operator would build here rather than run a centralized service with an API. The
real answers:

1. **Permissionless supply elasticity** — an open, competing worker pool without
   hiring or provisioning; the one Bittensor pattern with demonstrated real
   revenue (serverless GPU inference undercutting centralized pricing) is
   precisely a supply-aggregation play.
2. **The machinery is free** — slots, Sybil-resistant registration, scoring
   consensus, stake-weighted trust, settlement: inherited, not built.
3. **Credible neutrality** — workers join a marketplace whose rules and payouts
   are Kernel-enforced and auditable in a way a proprietary platform's are not.
4. **Optional equity-like upside** — via a guarded overlay token (§8.5), for
   owners whose venture needs financing beyond sponsor streams.

These are strongest for commodities where supply aggregation is the bottleneck
(inference, training compute, data collection/labeling, verification) and weak
where a single operator could serve demand alone. §8.8 makes this a launch
filter rather than a disappointment discovered later.

#### 8.4.4 Stakers, and the stake-security interaction

Bittensor stakers earn inflation yield; KaspaDWM stakers earn a share of real
dividends, which at launch rounds toward zero. Stake-as-yield-product only
emerges as marketplace revenue matures. This matters beyond staker happiness,
because Level-1 settlement security (§7) leans on stake behind `CKPT`
attestations — security needs stake, stake needs yield, yield needs revenue.
The design resolves the circularity by *not* assuming deep bonded capital early:
the launch-posture checkpoint quorum is small and reputation-weighted
(named, staked-but-modest operators), with stake-weighting growing as pools —
and therefore the infra share and dividend yields that attract stake — grow.
Slashing economics follow the same ladder: reputational + stake-at-risk at
Levels 0–1, objective and script-enforced at Level 2.

#### 8.4.5 Buyers

The one role with a clean story. Kaspa's rail adds effectively nothing to unit
cost (~0.002 KAS per settlement-relevant transaction, batched); the buyer's
decision reduces to whether permissionless supply beats centralized pricing or
capability for the commodity. Empirically this is Bittensor's one proven
demand pattern. KaspaDWM additionally gives buyers something Bittensor does not:
payments land in the treasury and fund the very incentive pool that disciplines
the workers serving them — buying is participating.

### 8.5 Overlay tokens: supported at launch, guarded

Design decision (resolving the launch-posture question): **overlay tokens are a
first-class, opt-in financing instrument from launch — with Kernel-enforced
guardrails — while KAS-denominated, demand-funded pools remain the default and
the protocol's spine.**

The reasoning is the owner-incentive analysis above: for many operators the
equity-like upside *is* the incentive to do the hard work of mechanism design,
recruiting, and demand generation. Refusing tokens does not make that need
disappear; it pushes operators to bolt tokens on ad hoc, outside the protocol's
determinism and audit surface. Better to offer the instrument inside the Kernel
with honest rules:

- **Declared at creation, immutable after.** Supply cap, emission schedule, and
  any owner pre-allocation are fixed in `MKT_CREATE` and enforced by the Kernel;
  no post-hoc inflation, no hidden mint.
- **Emitted only through the epoch split.** Overlay emission enters `pool(E)`
  and flows through the same incentive/dividend math as KAS — it cannot be
  directed outside the scoring mechanism.
- **Kernel-ledgered, marketplace-scoped.** Balances and transfers are Kernel
  state (KRC-20-style messages in the DWM lane), inheriting the full
  verification ladder.
- **No protocol AMM (P5).** Pricing and liquidity are external. The protocol
  never routes cross-marketplace rewards by token price — the dTAO failure mode
  (income = alpha price, promotion structurally mandatory) is deliberately not
  reproduced.
- **Settlement stays KAS.** Buyer payments, treasuries, stake bonds, and
  `SETTLE` are KAS-native. A marketplace whose only pool inflow is its own token
  is visibly pre-revenue — the state of affairs is legible, not laundered.

### 8.6 Cost floor and settlement mechanics

Protocol overhead, from the measured L1 numbers (`notes/kaspa-l1-facts.md`):

- **Messages.** ~0.002 KAS per simple protocol message; ~0.003 KAS for a
  512-byte `WEIGHT_COMMIT`. An evaluator on hourly epochs spends ~0.07 KAS/day.
- **Settlement.** Compute mass is trivial (~43 bytes/output), but KIP-9 storage
  mass sets the real floor: an output of value `v` KAS contributes ~`10,000/v`
  grams, i.e. a 1 KAS payout costs ~0.01 KAS in fee (1%), 0.1 KAS costs ~10%,
  and 0.01 KAS is unrelayable. The Kernel therefore applies a **settlement
  threshold**: allocations accrue per recipient across epochs and enter a
  `SETTLE` fan-out only at ≥ 1 KAS (fee ≤ 1%), with the accrual ledger part of
  checkpointed state. Fan-outs chunk under mass limits (~80–100 outputs per
  transaction is comfortable).
- **Fixed per-epoch overhead** (evaluator commits + `CKPT` + settlement) for a
  16-evaluator marketplace: on the order of **0.1 KAS per epoch** — noise
  relative to any pool worth running (§8.7). The economics are dominated
  entirely by pool funding, never by chain costs. This is the practical payoff
  of building on a 10 BPS, low-fee L1.

High-frequency buyer→gateway payment (per-request) rides ordinary payment
channels or invoices off the critical path and nets into treasury deposits;
worker payment is always via epoch settlement, never per-microtask on-chain.

### 8.7 Worked example

A deterministic-inference marketplace (the Phase-4 candidate), launch
configuration: 64 worker slots, 16 evaluators, hourly epochs
(`tempo_daa = 36,000`), owner share 18%, infra share 2%.

**Bootstrap phase.** The owner locks a 100,000 KAS sponsor stream vesting
linearly over 90 days → ~46.3 KAS released per epoch. Buyer revenue ≈ 0.

| Flow, per epoch | Amount |
|---|---|
| `pool(E)` | 46.3 KAS |
| Owner share (18%) | 8.3 KAS (round-trips to the sponsoring owner) |
| Infra share (2%) | 0.9 KAS → checkpoint set |
| Worker pool (half the remainder ≈ 40%) | ~18.5 KAS ∝ incentive |
| Evaluator pool (half the remainder ≈ 40%) | ~18.5 KAS ∝ dividends |
| Chain overhead (commits + CKPT + SETTLE) | ~0.1 KAS (0.2%) |

A median worker earns ~0.3 KAS/epoch ≈ 7 KAS/day (top-scored workers a multiple
of that, per incentive curvature); allocations accrue and settle every few
epochs at the 1 KAS threshold. Whether 7 KAS/day clears a worker's GPU cost is a
function of KAS price and the commodity — *and that calculation is exactly the
recruiting pitch the owner must be able to make honestly, against a runway the
worker can verify on-chain.* An evaluator earns ~1.2 KAS/epoch against ~0.07
KAS/day of message costs plus infrastructure — thin, as expected pre-revenue;
the bootstrap-phase evaluator is investing in the gateway position.

**Revenue phase.** Buyers arrive at 5,000 KAS/day through evaluator gateways
(gateways price above settlement cost; their margin is outside the pool).
`pool(E)` ≈ 46.3 sponsor + 208 revenue ≈ 254 KAS: worker median ≈ 39 KAS/day,
evaluator dividends ≈ 6.4 KAS/epoch plus gateway margin, owner ≈ 1,100 KAS/day
against the ~1,111 KAS/day sponsor outlay — the owner approaches breakeven on
subsidy at roughly revenue ≈ sponsor rate, and the stream's expiry converts the
marketplace to fully demand-funded or visibly winds it down.

### 8.8 Launch filters and honest limits

This economic design does not try to make every marketplace viable. It
deliberately fails fast where Bittensor fails slowly. A marketplace should
launch only if it passes:

1. **Demand test** — a nameable buyer class for whom permissionless supply is
   cheaper or more capable than centralized alternatives, or a sponsor with
   independent reasons to subsidize the commodity's existence.
2. **Gateway test** — evaluators can plausibly double as the sales channel
   (§8.4.2); otherwise honest evaluation is unfunded.
3. **Runway test** — sponsor streams sized so that expected worker earnings
   clear compute costs for the full period demand generation is expected to
   take, verifiable on-chain before recruiting.
4. **Reproducibility test** — scoring converges across independent evaluators
   (inherited from Yuma; genuinely subjective commodities remain hard).

What is given up relative to Bittensor is named plainly: no inflation to
manufacture participation before demand, no speculative flywheel recruiting
capital and attention, slower ecosystem growth, and a staker value proposition
that matures late. What is gained: every reward corresponds to demand someone
demonstrated with money; income is liquid and undiluted; claimed traction is
auditable on-chain rather than self-reported; and the protocol's failure mode
is a quiet, legible wind-down instead of a subsidized zombie.

---

## 9. Treasury and vault covenant constructions

This section makes the value-mechanics claims of §6 and §8 concrete: script-level
sketches for the stake vault, the sponsor stream, the marketplace treasury, and the
Level-2 proof-gated settlement path. The sketches are grounded in the actual
post-Toccata opcode semantics (`notes/kaspa-covenant-facts.md`); they are design
sketches, not audited scripts — covenant opcodes have been live on mainnet for
roughly a month and no audited script library yet exists. This is the project's
riskiest dependency and the reason these constructions double as the Phase-1
de-risking spike.

### 9.1 Ground rules the opcodes impose

Five facts about KIP-20 covenants shape every construction below:

1. **Continuation is never forced by consensus.** A covenant output may simply be
   omitted by the spender — dissolution is legal at the consensus layer
   (persistence is purely the script's job). Therefore **every spend branch of
   every vault script must explicitly re-assert its own continuation** (same
   `covenant_id`, same script) or intentionally permit dissolution. A branch that
   forgets is a drain.
2. **A covenant id is not a script hash.** It commits to the genesis funding
   outpoint and the exact ordered tuple of genesis outputs (index, value, script).
   Two consequences: ids cannot be precomputed before the funding transaction is
   fixed, and constructions that bake another covenant's id into their script as a
   constant impose a creation order — **treasury first, then the streams and
   vaults that reference it.**
3. **Logic lives in the redeem script.** Consensus caps the scriptPubKey at 10 KB
   (and charges its bytes 11×) but allows 250 KB signature scripts — so vault SPKs
   are P2SH commitments and the full covenant logic travels in the spending
   transaction. Script length and op count are effectively unlimited post-Toccata
   (1 M each), but the **stack depth limit of 244 was not raised** and is the
   binding constraint on how much state a script can juggle; there are no loops,
   so any per-output check is unrolled at authoring time and bounded by asserting
   `OpTxOutputCount` against a constant.
4. **Arithmetic fails closed.** All script arithmetic is checked 64-bit; overflow
   or division-by-zero is a hard script error — which for a vault means
   **permanently unspendable funds**. Release-schedule math must be written so no
   input can overflow (bake `rate = total/duration` as a constant rather than
   computing `total × elapsed / duration`; sompi amounts leave only ~3,000× of
   i64 multiplier headroom).
5. **There is no "current block height" opcode.** Scripts cannot read the spending
   block's DAA score. The idiom that substitutes for it:

   ```
   OpTxLockTime OpCheckLockTimeVerify OpDrop
   ```

   makes the transaction's own `lock_time` a *consensus-enforced lower bound on
   the current DAA score* (CLTV guarantees the transaction is invalid until the
   chain reaches it), after which the script can use `OpTxLockTime` as a trusted
   clock in arithmetic. All schedule computations below use this idiom.

One economic note that belongs in every capacity plan: a covenant binding adds
32 bytes to a UTXO's storage accounting, which pushes a standard-size UTXO from
storage-plurality 1 to 2 — roughly **4× the KIP-9 storage-mass term of a plain
UTXO** at the same value. Covenant UTXOs should be few and chunky (one treasury,
one stream, one vault per staker), never a fan-out target.

One protocol-wide rule adopted from the threat model (§7.6) applies to every
construction below: each spend branch additionally asserts, via lane
introspection, that the spending transaction carries the DWM lane id. Value
facts thereby land in the same KIP-21-committed sequence as messages — one
per-lane hash chain covers the Kernel's entire input stream.

### 9.2 Stake vault

Purpose (§6.2): stake is real KAS the Kernel *observes*, with unbonding delay and
optional slashing enforced by script rather than promised. Each staker — evaluator
self-stake or delegator — holds their **own** vault UTXO; delegation is expressed
by attribution (the `STAKE_BOND` message names the evaluator hotkey), not by
custody transfer. This keeps the script trivial and means a malicious evaluator
can never touch delegated principal — delegators risk yield, not capital.

The vault covenant has three branches:

```
# Branch A — top-up / roll (owner signature)
#   continuation required: exactly one covenant output, same covenant id,
#   SPK equal to own SPK (OpTxInputSpk == OpTxOutputSpk), amount ≥ own amount.
#   Anyone may add value; none may leave.

# Branch B — begin unbond (owner signature)
#   spend into a single output whose SPK is a *fixed exit template* baked at
#   vault creation:  <unbond_delay_daa> OpCheckSequenceVerify OpDrop
#                    <owner_pubkey> OpCheckSig
#   The covenant ends here (deliberate dissolution); the exit output's relative
#   timelock makes funds claimable only unbond_delay after the exit confirms.

# Branch C — slash (optional, marketplace parameter; Levels 0–1)
#   m-of-n checkpoint-quorum multisig spend into the marketplace treasury
#   covenant (asserted via OpOutputCovenantId == <treasury_id>).
```

Branch B is the two-transaction unbond that ports Subtensor's unbonding delay: the
Kernel derecognizes the stake the moment the exit transaction enters the lane
(that transaction *is* the `STAKE_UNBOND` message — its payload carries the
message, its script effect enforces the delay), and the staker touches funds only
after the script-enforced wait. Kaspa's CSV is denominated in DAA score only,
which is exactly what the Kernel's clock uses — no unit mismatch.

Branch C is honest about its trust level: at Levels 0–1 a slash is a quorum
decision by named, staked checkpoint operators (§8.4.4), standard-relayable only
for quorums of n ≤ 15 (the mempool sigop bound — consistent with the
deliberately small launch quorum). At Level 2 the same branch is replaced by a
proof-gated spend (§9.5): slashing becomes objective.

### 9.3 Sponsor stream

Purpose (§8.2): the bootstrap-inflation replacement. The two load-bearing
properties — a runway workers can *verify* and a schedule sponsors cannot *yank*
— are exactly what the script must deliver. There is deliberately **no
cancellation branch**: revocability would destroy the credibility that is the
instrument's entire point. A sponsor who wants tranched commitment builds several
sequential streams instead.

Constants baked at creation: `start` (DAA score), `rate` (sompi per DAA unit,
precomputed as `total/duration` — no in-script division), `total`, and the
treasury covenant id (creation order per §9.1 rule 2).

```
# Release branch (anyone may execute — releases are permissionless by design)
OpTxLockTime OpCheckLockTimeVerify OpDrop        # trust lock_time as "now"
OpTxLockTime <start> OpSub                       # elapsed  (CLTV ⇒ ≥ 0 if start ≤ lock_time)
<rate> OpMul <total> OpMin                       # vested = min(total, rate·elapsed)
<total> OpSwap OpSub                             # must_retain = total − vested

# Enforce: the continuing stream output (same covenant id, own SPK) holds
# amount ≥ must_retain; every sompi released must appear in an output bound
# to the treasury covenant (OpOutputCovenantId == <treasury_id>).
# If must_retain == 0 (fully vested), continuation is not required — the
# stream may terminate.
```

Because releases are permissionless and the released amount can *only* move into
the treasury covenant, nobody — sponsor included — can redirect or freeze the
subsidy; the worst a hostile sponsor can do is decline to execute releases, which
anyone else (an interested worker, the owner, a checkpoint node) can do instead
for the price of a fee. The Kernel recognizes `sponsor_release(E)` by observing
treasury inflows whose source is a recognized stream covenant — an on-chain fact,
not a message.

The fee for a release spend comes from an ordinary non-covenant input added by
whoever executes it; the covenant arithmetic conserves stream value exactly.

### 9.4 Marketplace treasury

Purpose (§6.4, §8.2): the pool. Created at `MKT_CREATE` (its genesis outpoint is
part of the marketplace's identity), it accepts deposits from anyone and releases
funds only through the settlement gate.

```
# Branch A — deposit (anyone)
#   exactly one covenant output, same id, own SPK, amount ≥ own amount.
#   Buyers, gateways netting channel balances, and sponsor-stream releases
#   all enter here. Deposits batch naturally: one spend can absorb many
#   funding inputs.

# Branch B — settle (gated; the gate is the verification ladder)
#   Levels 0–1: m-of-n checkpoint-quorum multisig (n ≤ 15 for standardness).
#   Level 2:    proof-gated spend (§9.5).
#   Outputs: one covenant continuation carrying the residual pool, plus the
#   payout fan-out (~80–100 outputs per chunk under mass limits; §8.6).

# Branch C — rotate quorum (m-of-n of the current quorum)
#   continuation with the same covenant id but a successor SPK carrying the
#   new quorum keys (§7.4); the covenant id — the marketplace's identity —
#   survives rotation.
```

At Levels 0–1 the honest statement of the trust model is: **the script enforces
custody and quorum, the quorum enforces correctness.** The checkpoint operators
sign a settlement transaction only after confirming its outputs match the
Kernel's allocation for the epoch; a colluding quorum could sign a false
settlement, would be caught immediately (every indexer replays the same
allocation), and stands to lose stake and the infra-share income stream (§8.3).
This is precisely the federated-checkpoint trust documented in §7 — the script
does not add trustlessness at this level, it adds *custody discipline*: no single
operator, including the owner, can touch the pool.

Large settlements chunk across several transactions; each chunk spends the
continuation output of the previous one, so a settlement is a short covenant
chain, each link quorum-signed (or proof-gated) and each carrying the running
residual.

### 9.5 Level 2: the proof-gated settle

The endgame (§7 Level 2): the treasury releases funds **only** against a proof
that the epoch that authorized the payout was computed correctly. Three opcode
facts fix the construction's shape:

- `OpZkPrecompile` verifies a Groth16 (BN254) proof for 14 M script units or a
  RISC-Zero succinct receipt for 25 M — i.e. **at most 3 Groth16 or 2 RISC-Zero
  verifications per Kaspa block, network-wide.** On-chain verification is a
  scarce resource. The practical pattern: prove epochs in a RISC-Zero guest,
  **wrap the receipt in a Groth16 proof** for the cheaper (and more
  block-abundant) on-chain verify, and batch — one proof can attest a *range* of
  epochs, so proving cadence is an economic parameter, not a protocol constant.
- The RISC-Zero path binds the proof to an **image id** (the Kernel guest — a
  protocol constant baked in the treasury script, upgradable only by migrating
  the treasury) and a **journal digest**. The journal carries the statement:
  `(marketplace, epoch range, prev_state_root, new_state_root, allocation_digest,
  lane_anchor)`.
- The opcode is verify-or-abort (it cannot push false), so the settle branch
  either proves or is unspendable through this path — a quorum fallback branch
  with a long CLTV delay is the escape hatch against prover failure.

The settle spend then has to bind that journal to *this specific transaction*:

```
# Signature script supplies: anchor block hash, proof material, journal fields.
<anchor_hash> OpChainblockSeqCommit         # push consensus seq_commit S
                                            # (fails hard if anchor is off-chain,
                                            #  pruned, or beyond the 12 h window)
# Rebuild allocation_digest from the transaction's ACTUAL outputs:
#   unrolled fold over (OpTxOutputAmount ‖ OpTxOutputSpk) with OpCat + hash,
#   OpNum2Bin fixing amount widths; OpTxOutputCount pinned to a constant.
# Rebuild journal = H(mkt ‖ epochs ‖ R ‖ R′ ‖ allocation_digest ‖ S)
#   — S comes from the opcode, R from the covenant's carried state (below).
<journal> <image_id> <control…> <seal…> <0x21> OpZkPrecompile
```

Because the allocation digest is recomputed from the outputs the transaction
actually pays, and the sequence commitment comes from the opcode rather than the
prover, a valid spend *is* a correct settlement: PoW-ordered inputs, proven
transition, script-checked payout list. The lane-inclusion proof itself (walking
the KIP-21 SMT and per-lane hash chain) is verified **inside the guest**, where
the `no_std` `kaspa-seq-commit` crate runs natively — in-script SMT verification
is possible in principle but pointlessly expensive against the 244-slot stack.

Two hazards need engineering around:

- **The 12 h look-back.** `OpChainblockSeqCommit` reaches only `finality_depth`
  back from the spending block's selected parent, and a transaction referencing
  a nearly-expired anchor can validate in the mempool yet fail on rebuild.
  Settlements must therefore post promptly after their anchor — or, for proof
  cadences longer than 12 h, the treasury covenant carries a **rolling anchor**
  in its state: each continuation refreshes a stored recent seq_commit (verified
  by 0xd4 at refresh time), and the proof verifies against the carried anchor
  instead of a live opcode call.
- **Carried state.** `prev_state_root` and the rolling anchor live in the
  covenant lineage itself, using the pattern demonstrated in rusty-kaspa's own
  covenant example: state rides in the transaction payload, and each spend
  reconstructs the parent transaction's id in-script (OpCat + keyed Blake2b)
  against `OpOutpointTxId` to authenticate the previous state before applying
  the transition. The treasury is, quite literally, a state machine whose
  transitions are epochs.

Compute budgets are committed per input in advance on post-Toccata Kaspa;
under-committing is a hard failure, so the settle builder must price the proof
verification plus the unrolled output fold deterministically — one more reason
the output count per chunk is a pinned constant rather than a free variable.

### 9.6 Registration deposits

`REG`'s value component (§4) favors **lock over burn**: the deposit sits in a
one-branch covenant spendable by the registrant only after a long CLTV horizon
(or on deregistration via the settle-gate, if the marketplace recycles slots).
Sybil resistance comes from cost-of-capital rather than destruction, the deposit
remains visible collateral against the slot, and the Kernel treats "deposit
UTXO exists unspent" as the registration-liveness predicate. Marketplaces
wanting Bittensor-style hard burn can use a provably unspendable output instead;
the Kernel accepts either, and the choice is a `MKT_CREATE` parameter.

### 9.7 What must be validated on testnet

These sketches resolve the design shape but leave construction-level questions
that only running scripts answer, in rough order of risk:

1. The **state-carrying treasury** (§9.5) — payload-state plus parent-txid
   reconstruction plus rolling anchor is the most novel composite; no audited
   precedent exists.
2. **Real mass and budget numbers** for each spend path — especially the settle
   chunk (proof verify + unrolled 80–100-output fold) against the committed
   compute budget and the 244-slot stack.
3. **Groth16 wrapping** of the Kernel guest receipt and its proving cost/cadence
   curve (drives the Level-2 economics).
4. Mempool standardness of every branch (quorum sigop bound, non-standard SPK
   surcharges).

The stake vault and sponsor stream, by contrast, compose only pre-existing
primitives (CLTV/CSV, multisig, amount introspection, covenant continuation) and
are the right first scripts to put on testnet — they are Phase-1 work that can
start immediately.

---

## 10. Bittensor ↔ KaspaDWM correspondence

| | Bittensor | KaspaDWM |
|---|---|---|
| Base layer | Subtensor (Substrate, PoA, permissioned block production) | Kaspa (PoW blockDAG, permissionless, 10 BPS) |
| Protocol logic | Executed on-chain (pallet) | Deterministic Kernel replayed by indexers; verifiable via KIP-21, provable via ZK |
| Ordering/clock | Block number, tempo | DAA score on selected-parent chain, `tempo_daa` |
| Work unit | Subnet | Marketplace |
| Identity | UID slots, burned-TAO registration, pruning by emission | Same mechanics; burn/lock in KAS, Kernel-enforced |
| Discovery | `serve_axon` on-chain registry | `ENDPOINT` messages, same function |
| Keys | coldkey / hotkey | Same split on Kaspa Schnorr keys |
| Stake | Chain balances + share pools + AMM | Real KAS in timelocked/covenant vaults, observed by Kernel |
| Scoring | Yuma consensus (on-chain) | Yuma consensus (Kernel; identical math, explicit iteration order) |
| Weight privacy | Drand timelock commit-reveal | Same scheme; ciphertexts in payloads |
| Rewards | Minted TAO, 41/41/18, price-driven subnet shares | Demand revenue + sponsor streams (+ optional overlay tokens), same intra-market split |
| Cross-market allocation | dTAO alpha-price EMA | Revenue-driven; no protocol AMM |
| Settlement asset | TAO / subnet alpha | KAS |
| State verification | Trust the PoA chain | Replay → committed-sequence audit → ZK proof on L1 |
| Message cost | Free (`Pays::No`) + rate limits | ~0.002–0.003 KAS per message + ported rate limits |
| Epoch cadence floor | ~72 min typical (tempo 360 × 12 s) | Minutes practical; sub-second inclusion of messages |

---

## 11. Open problems

1. **Kernel specification rigor.** The epoch math must be specified to the bit
   (fixed-point formats, saturation, explicit iteration order) with a reference
   implementation and cross-implementation conformance vectors.
2. **Checkpoint quorum design.** Launch posture is decided (§7.4: quorum
   declared at `MKT_CREATE` with named keys and n ≤ 15, finality-gated signing,
   rotation via treasury branch C, infra eligibility tied to matching roots).
   Open: the stake-weighted formation mechanism that eventually replaces
   declared sets — how checkpoint operators bond stake attributable to the
   checkpoint role, and the transition rule.
3. **Reorg handling.** Resolved in design: Kernel state is a pure function of
   the current selected chain (`spec/kernel.md` §2) and settlement is
   finality-gated (§7.3). Remaining: engineering (snapshot/undo depth for 12 h
   rollbacks; testnet reorg drills) and, at Level 2, script-enforced settlement
   recency via the rolling anchor (§9.5).
4. **Treasury covenant validation.** The constructions are sketched (§9); what
   remains is empirical: testnet execution of each spend path, real mass/budget
   numbers, Groth16 wrapping of the Kernel guest, and auditing — no audited
   KIP-20 script patterns exist anywhere yet (§9.7).
5. **Sub-epoch payment UX.** Channel constructions for buyer→gateway flows and
   worker microstreaming, netted into epoch settlement.
6. **Lane congestion.** Kaspa caps distinct lanes at 50 per block; one shared DWM
   lane with marketplace ids in messages (vs. lane-per-marketplace) is the default —
   confirm bandwidth math at target marketplace counts.
7. **Weight-copying research.** Inherited from Bittensor; the Kernel's openness
   makes copier detection analytics easier but the incentive gap remains.
8. **Bootstrap economics — mechanics.** The economic design is settled (§8:
   demand-funded pools, sponsor streams, guarded overlay tokens, infra share,
   launch filters); what remains is construction-level: sponsor-stream covenant
   scripts, overlay-token message formats, and validating the §8.7 numbers
   against a real first marketplace (deterministic inference, which pairs
   naturally with the Level-2 roadmap).

---

*v1.0 — ready for circulation to the Kaspa dev community. Normative
companions: `spec/wire-format.md` and `spec/kernel.md` (v0.3, skeletons whose
`TBD(P1)` items freeze in Phase 1).*
