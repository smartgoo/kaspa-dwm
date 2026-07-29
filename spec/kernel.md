# KaspaDWM Kernel Specification (Skeleton)

**Draft v0.3 — normative companion to `whitepaper.md` §5.**

*2026-07-29; v0.2 same day propagates the whitepaper §7 threat-model
decisions: in-lane beacon pulses (`BEACON`, §4.13), lane membership of every
covenant spend (§2, §4.14), finality-gated signing-policy notes (§4.9–4.10),
and treasury quorum rotation (§4.14); v0.3 same day applies the whitepaper
v1.0 review pass (§4.9 checkpoint set aligned to the §7.4 `MKT_CREATE`
declaration, with the encoding `TBD(P1)`; §5.2 step 10 delegate take tied to
the registry's `delegate_take_max_bp`, declaration message `TBD(P1)`).
Defines the Kernel as a deterministic state machine: the input event
stream, the state schema, `apply()` semantics per message type, the epoch
transition pipeline, and the normative parameter registry that
`spec/wire-format.md` delegates here. This is a **skeleton**: the structure,
orderings, and decision points are normative; items marked `TBD(P1)` are pinned
in Phase 1 against the subtensor snapshot and frozen with the schema. Wire-level
parsing, signatures, nonces, and skip steps 1–5 are specified in
`spec/wire-format.md` §7 and are **prerequisites**: the Kernel only ever sees
messages that passed them.*

Conventions: integers little-endian fixed-width as in the wire spec. "Keyed
Blake2b-256" as defined there. `daa` means the DAA score of a selected-parent
chain block.

---

## 0. Determinism requirements

The Kernel MUST be a pure function of the canonical accepted-transaction
sequence (whitepaper P3). Concretely:

1. **No floats.** All epoch math is saturating fixed-point: `I32F32` (signed
   32.32) and `I64F64` (signed 64.64), with the exact semantics of the
   `substrate-fixed` types subtensor uses (two's-complement, saturating add/
   sub/mul, division truncating toward zero). `TBD(P1)`: conformance vectors
   extracted from `subtensor/pallets/subtensor/src/epoch/math.rs`.
2. **No unspecified iteration.** Every loop in this spec names its order. The
   reference orders are: **UIDs ascending**, **marketplaces by `mkt_id` bytes
   ascending**, **map keys by byte-wise ascending key**, **messages and UTXO
   facts in canonical acceptance order**. An implementation using hash maps
   must sort before iterating.
3. **No wall clock, no randomness, no external input.** The only clock is
   chain-block DAA score. Drand pulses are *not* an external input: they enter
   the event stream as in-lane `BEACON` messages (§4.13), verified against the
   pinned beacon key — replay from chain data alone is complete, and beacon
   availability can never fork indexers (whitepaper §7.7).
4. **Checked bookkeeping.** All sompi and token arithmetic is u64 with explicit
   saturation or explicit skip-on-overflow per rule; no silent wrap.

Two conforming implementations replaying the same accepted sequence MUST
produce bit-identical state and state roots after every event.

## 1. Protocol constants

| Constant | Value |
|---|---|
| `KERNEL_VERSION` (u16) | `1` |
| Wire version accepted | `0x01` (wire-format §8) |
| DWM lane id | `"KDWM" ‖ 0x00 × 16` |
| Network ids | as wire-format §2.1 |
| Drand beacon | **Quicknet**: chain hash `52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971`, period 3 s, genesis time 1692803367, scheme `bls-unchained-g1-rfc9380` (TinyBLS381; the beacon subtensor CRv3 pins). One beacon for all marketplaces. |
| Settlement accrual threshold | 100,000,000 sompi (1 KAS; whitepaper §8.6 — protocol constant, not a marketplace parameter, because it encodes KIP-9 relay economics) |
| `pulse_retention_daa` | `TBD(P1)` — deterministic GC horizon for recorded beacon pulses (§4.13); MUST exceed the maximum reveal horizon (`commit_reveal_window_epochs` upper bound × `tempo_daa` upper bound) |
| Max marketplaces | `TBD(P1)` (bounded by lane bandwidth analysis, whitepaper §11.6) |

Marketplace-level knobs are **parameters** (§6); anything here is protocol-wide
and changes only with `KERNEL_VERSION`.

## 2. The input event stream

The Kernel consumes one totally ordered event stream derived from the current
virtual selected chain. For each chain block `b` in selected-chain order:

1. **Epoch boundary events** for every marketplace whose next boundary is
   crossed by `daa(b)` (§5.1) — evaluated **before** `b`'s accepted
   transactions are applied. (A message accepted in the boundary block belongs
   to the *new* epoch — the analog of Substrate hooks running before
   extrinsics.)
2. **Accepted-transaction events**, in canonical order (mergeset ascending
   `(blue_work, hash)`, then intra-block index): each accepted transaction
   yields
   - a **message event** if it is a lane transaction passing wire-format §7
     steps 1–5 (the Kernel applies step 6 here), and/or
   - **UTXO fact events**: creations and spends of Kernel-recognized covenant
     UTXOs — treasury inflows/outflows, stake-vault creations/top-ups/exits,
     registration-deposit creations/spends, sponsor-stream releases. A lane
     transaction that both carries a message and moves recognized value (e.g.
     `REG`, `STAKE_BOND`, `SETTLE`) is **one atomic event**: the message
     semantics and the value facts are validated and applied together, or the
     message is skipped and only the raw UTXO facts (if independently
     recognized) apply.

**Lane membership (whitepaper §7.6 rule 1).** Every spend branch of every
protocol covenant asserts, via lane introspection, that the spending
transaction carries the DWM lane id (whitepaper §9.1) — so every recognized
covenant spend is a lane transaction by construction. The Kernel closes the
remaining gap on the recognition side: covenant **creations** (treasuries via
`MKT_CREATE`, vaults via `STAKE_BOND`, deposits via `REG` — and, message-less,
sponsor streams, §4.14) are recognized **only in lane transactions**.
Consequently the Kernel's entire input stream — messages, value facts, and
beacon pulses alike — originates in lane transactions and sits under the
single KIP-21 per-lane hash chain committed in every header. One commitment
covers everything; the Level-2 guest needs only lane data.

**Reorg rule.** Kernel state is defined over the *current* selected chain. When
the virtual chain reorganizes (possible up to finality depth, ~12 h), state is
recomputed as if the new chain had always been the input; implementations
achieve this with snapshots/undo logs, but the spec's only requirement is the
pure-function property. (Settlement/finality *policy* is decided: `CKPT` and
`SETTLE` signing are finality-gated per whitepaper §7.3 — see the policy notes
in §4.9–4.10. The Kernel itself stays policy-free: a pure function of the
current chain at every depth.)

## 3. State schema

All maps are ordered (iteration per §0.2). `TBD(P1)`: the frozen serialization
layout; until then field order below is the normative order.

### 3.1 Global state

| Field | Type | Notes |
|---|---|---|
| `kernel_version` | u16 | |
| `last_nonce` | map (signer_pubkey ‖ mkt_id) → u64 | wire-format §4; **part of committed state** |
| `mkt_create_price` | u64 sompi | global dynamic creation cost (decay/bump, §4.1) |
| `mkt_create_last_daa` | u64 | |
| `pulses` | map round(u64) → (pulse_sig 48 B ‖ accepted_daa u64) | in-lane beacon pulses (§4.13); protocol-scoped; GC'd deterministically after `pulse_retention_daa` |
| `marketplaces` | map mkt_id → MarketState | |

### 3.2 Per-marketplace state (`MarketState`)

**Immutable at creation:** owner coldkey (the `MKT_CREATE` signer), owner
hotkey, `registration_mode`, `name`, `repo_uri`, token declaration (ticker,
supply cap, emission/epoch, owner prealloc) or none, creation daa
(= epoch-schedule anchor, §5.1).

**Mutable:**

| Group | Fields |
|---|---|
| Params | `params: map u16 → u64` (registry §6; unlisted = default) |
| Slots | `slots: map uid(u16) → Slot`; `hotkey_index: map hotkey → uid` |
| Registration | `reg_price` u64, `reg_last_daa` u64, `regs_this_interval` u64 |
| Stake | `vaults: map outpoint → Vault` |
| Commits | `commits: map hotkey → list<WeightCommit>` (bounded, §4.7) |
| Weights | `weights: map uid → WeightRow` |
| Bonds | `bonds: map (uid_eval, uid_worker) → I32F32` |
| Epoch | `epoch_index` u32, `last_boundary_daa` u64 |
| Epoch outputs | `consensus/incentive/dividends: map uid → I32F32` (last epoch, informational), `emission_ema: map uid → I64F64` (pruning order) |
| Accrual | `accrued: map recipient_spk → u64 sompi` (+ token accrual if declared) |
| Treasury | `treasury_outpoint`, `pool_pending` u64 (inflows since last boundary), `sponsor_streams: map covenant_id → StreamState` |
| Settlement | `last_settled_epoch` u32, `expected_allocation: map epoch → root` |
| Checkpoints | `ckpts: map (epoch, hotkey) → state_root` |
| Token ledger | `token_balances: map pubkey → u64`, `token_emitted` u64 |

`Slot` = { hotkey, coldkey, registered_daa, immune_until_daa,
deposit_outpoint (lock mode), endpoint: {proto_version, uri, tls_cert_hash,
updated_daa} | none, last_weight_daa, active (derived) }.

`Vault` = { staker_coldkey, evaluator_hotkey, amount u64, status:
active | exited(daa) }.

`WeightCommit` = { scheme, drand_round, commit bytes, accepted_daa,
accepted_epoch }.

`WeightRow` = { entries: canonical weights vector (wire §6.13),
set_daa, set_epoch }.

### 3.3 State root

```
state_root = Blake2b-256( key = "KDWM/1/StateRoot",
                          data = canonical serialization of global state )
```

Canonical serialization: fields in schema order, maps as
`count ‖ (key ‖ value)*` in ascending key order, fixed-width integers LE.
`TBD(P1)`: freeze the byte layout and publish vectors; consider a Merkle-ized
schema if light-client state proofs are wanted (not required for CKPT
equality-checking).

## 4. `apply()` — semantic rules per message (skip step 6)

Each message either applies **atomically** or is **skipped** (no state change;
its nonce was already consumed at wire step 4). Preconditions are evaluated in
the listed order; the first failure skips. Common preconditions applied first
for every type: `mkt_id` exists in `marketplaces` (except `MKT_CREATE`), and
the signer-role check from wire-format §5.

### 4.1 `MKT_CREATE`
Preconditions: recomputed treasury covenant id of the carrying tx equals
envelope `mkt_id` (wire §3.1); `mkt_id` not already present; treasury genesis
value ≥ `mkt_create_price` (after decay, §7.1); token declaration, if present,
has `owner_prealloc ≤ supply_cap`; every `param_id` known and every value
within §6 bounds.
Effects: insert `MarketState` (params = defaults overlaid with overrides);
epoch anchor = acceptance daa; `reg_price` = `reg_cost_floor`; credit
`token_owner_prealloc` to owner coldkey and `token_emitted += prealloc`;
apply the global creation-price bump (×2, decaying per §7.1 — ported rule).

### 4.2 `MKT_PARAM`
Preconditions: signer = owner coldkey; `param_id` known; value within bounds;
per-parameter rate limit satisfied; not inside the pre-boundary freeze window
(`param_freeze_daa` before the next epoch boundary).
Effects: `params[param_id] := value`. Parameters take effect immediately
except those §6 marks *epoch-latched* (read only at the boundary snapshot).

### 4.3 `REG`
Preconditions: signer coldkey not already registered with this hotkey; hotkey
not in `hotkey_index`; the tx output at `deposit_output` conforms to the
registration deposit for `registration_mode` (lock covenant template or
provably unspendable burn, whitepaper §9.6) with value ≥ current `reg_price`
(§7.2).
Effects: assign the **lowest free uid**; if slots are full at `max_slots`,
prune first — the pruned uid is the **lowest `emission_ema` among non-immune
slots, ties broken by oldest `registered_daa`, then lowest uid** (its weights
row, bonds rows/columns, and pending commits are cleared; its accrual balance
survives — earned is earned). New slot gets immunity
`immune_until = daa + immunity_period_daa`; `reg_price` bump (×2) and
interval bookkeeping; record `deposit_outpoint` (lock mode). Registration
liveness thereafter = "deposit UTXO unspent": the Kernel deregisters the slot
(as pruning, without replacement) when the deposit outpoint is spent.

### 4.4 `ENDPOINT`
Preconditions: hotkey registered; `daa − endpoint.updated_daa ≥
serving_rate_limit_daa`.
Effects: replace the slot's endpoint record.

### 4.5 `STAKE_BOND`
Preconditions: `evaluator_hotkey` registered; tx output at `vault_output` is a
conforming stake-vault covenant (whitepaper §9.2) owned by the signer coldkey;
resulting per-staker vault count ≤ `max_vaults_per_staker`.
Effects: insert/refresh `Vault { staker, evaluator_hotkey, amount, active }`
keyed by the created outpoint. Top-ups (branch A re-spends) arrive as UTXO
facts: the vault entry is re-keyed to the continuation outpoint with the new
amount. Stake is *read* only at epoch boundaries (§5.2 snapshot — P5
order-independence).

### 4.6 `STAKE_UNBOND`
Preconditions: tx input at `vault_input` spends a tracked vault of the signer
into the exit template.
Effects: `vault.status := exited(daa)` — stake derecognized from the next
boundary snapshot; the script enforces the wait before funds move. A vault
spent *without* a valid `STAKE_UNBOND` message (any non-conforming spend fact)
is derecognized identically — custody is the script's job, recognition is
ours.

### 4.7 `WEIGHT_COMMIT`
Preconditions: hotkey registered; `daa − last commit ≥
weights_rate_limit_daa`; pending commits for this hotkey <
`max_pending_commits`; for scheme 1, no pulse for `drand_round` is recorded
in `pulses` at the acceptance point — the in-lane analog of "the round is in
the future", replacing any round-vs-daa mapping (§4.13; a commit targeting an
already-revealed round would not be a commitment).
Effects: append `WeightCommit` (bounded FIFO — oldest evicted). A scheme-1
commit whose pulse has not been accepted in-lane within
`commit_reveal_window_epochs` of its `accepted_epoch` expires at that
boundary (§5.2 step 0) — everywhere, identically.

### 4.8 `WEIGHT_REVEAL`
Preconditions: a pending scheme-0 commit by this hotkey with
`commit = Blake2b-256(key="KDWM/1/WCommit", salt ‖ weights)`; reveal within
`reveal_window_epochs` of the commit's epoch; `weights` parses per wire §6.13
with every uid < `max_slots`.
Effects: consume the commit; stage the row for boundary application (§5.2
step 0 semantics: rows staged in acceptance order, later stages overwrite
earlier within the epoch).

### 4.9 `CKPT`
Preconditions: signer hotkey is in the marketplace's recognized checkpoint
set — at launch, the named-operator quorum declared at `MKT_CREATE`
(whitepaper §7.4). `TBD(P1)`: the declaration's wire encoding — the treasury
SPK is a P2SH commitment, so quorum keys are not readable from the chain
until first spend; candidate: an explicit key list in the `MKT_CREATE` body
(a wire-format addition). Stake-weighted formation later replaces declared
sets (whitepaper open problem 2). Then: `epoch_index` ≤ current epoch; one
CKPT per (epoch, hotkey).
Effects: record `ckpts[(epoch, hotkey)] = state_root`. Matching the
Kernel's own root for that epoch marks the hotkey **infra-eligible** for that
epoch's settlement split (§5.3).

*Signing-policy note (non-normative; whitepaper §7.3): checkpoint operators
SHOULD post a `CKPT` only once the chain block that closed the epoch is at
least the finality depth below the virtual tip. The Kernel needs no rule
here — a pre-finality root that a reorg invalidates is a one-shot forfeit of
that epoch's infra eligibility, so the incentive enforces the policy.*

### 4.10 `SETTLE`
Preconditions: carried on a treasury settle spend (UTXO fact must be present
in the same tx); `epoch_from = last_settled_epoch + 1`;
`allocation_root` equals the Kernel's expected root for `[epoch_from,
epoch_to]` (wire §6.14 over the accrued-and-thresholded ledger); the chunk's
actual outputs match the corresponding leaves.
Effects: debit `accrued` for the paid recipients; on the final chunk
(`chunk_index = chunk_count − 1`), `last_settled_epoch := epoch_to`. A
treasury spend that does *not* match (possible only if the quorum/proof gate
failed its job) is recorded as a **divergence fact** for the threat-model
layer; the Kernel never blocks on it (it cannot — the value already moved).

*Signing-policy note (non-normative; whitepaper §7.3): settlement is
**finality-gated** — the quorum signs (or a Level-2 prover posts) a `SETTLE`
for `[epoch_from, epoch_to]` only after the chain block that closed
`epoch_to` is finality-deep. Allocation roots are therefore immutable at
signing, so a recorded divergence fact can never arise innocently: it is
unambiguous evidence of quorum misbehavior or a software fault, never a reorg
artifact.*

### 4.11 `HOTKEY_SWAP`
Preconditions: signer coldkey owns a slot bound to `old_hotkey`; `new_hotkey`
unused; `daa − last swap ≥ hotkey_swap_rate_limit_daa`.
Effects: rebind slot, `hotkey_index`, vault attributions
(`evaluator_hotkey` references), and pending commits to `new_hotkey`.

### 4.12 `TOKEN_TRANSFER`
Preconditions: marketplace has a token; `token_balances[signer] ≥ amount`.
Effects: debit/credit (saturating add on the credit side is forbidden —
overflow skips the message).

### 4.13 `BEACON`
Preconditions: envelope `mkt_id` is 32 zero bytes — pulses are
protocol-scoped, so this type is exempt from the common "`mkt_id` exists"
precondition (like `MKT_CREATE`); no pulse recorded for `round`; `pulse_sig`
BLS-verifies against the §1 beacon key for `round` (scheme
`bls-unchained-g1-rfc9380`; message = the round number as an 8-byte
big-endian integer, per the Drand unchained construction subtensor CRv3
pins — `TBD(P1)`: conformance vectors against known Quicknet pulses).
Effects: `pulses[round] := (pulse_sig, daa)`. First valid pulse per round
wins; the envelope signer needs no registration (any key — wire §6.15).
**GC (deterministic, part of state):** while deriving events for chain block
`b`, entries with `accepted_daa < daa(b) − pulse_retention_daa` are dropped
before `b`'s events apply.

### 4.14 UTXO facts without messages
Treasury inflows (any deposit-branch spend increasing treasury value):
`pool_pending += delta`, attributed as `sponsor_release` when the source input
is a recognized stream covenant, else `buyer_revenue`. Stream covenant
creations naming this treasury id register a `StreamState` — recognized only
in lane transactions (§2 lane-membership rule). Treasury **rotation spends**
(branch C, whitepaper §9.4): a continuation spend authorized by the current
quorum that preserves the covenant id while re-keying the quorum script; the
Kernel re-points `treasury_outpoint` to the continuation output — `mkt_id`
(= covenant id) is unchanged, and the quorum keyset itself is script-level,
not Kernel state. These facts carry no signatures and no nonces; they are
trusted because they are consensus facts.

## 5. The epoch transition

### 5.1 Boundary definition

Boundaries for a marketplace are `anchor + k · tempo_daa` (anchor = creation
daa; `tempo_daa` is epoch-latched — a change moves boundaries only after the
next one fires). The transition for epoch `k` runs at the **first chain block
whose DAA score ≥ the boundary**, before that block's transactions (§2). If a
single chain block crosses multiple boundaries (pathological), exactly **one**
transition runs and `epoch_index` advances past the skipped boundaries —
missed epochs emit nothing.

### 5.2 Transition pipeline (normative order)

All vectors are indexed by uid ascending; formats follow subtensor
(`I32F32` weights/bonds/consensus/incentive/dividends, `I64F64` stake and
emission intermediates). `TBD(P1)`: bit-exact vectors per step.

0. **Mature commits.** In acceptance order: a scheme-1 commit matures iff a
   pulse for its `drand_round` was accepted in-lane (§4.13) **before this
   boundary** — decrypt with that pulse (already verified at acceptance;
   undecryptable/garbage ciphertexts are dropped); a scheme-1 commit whose
   `commit_reveal_window_epochs` have elapsed without an in-lane pulse is
   dropped (whitepaper §7.7 — a beacon halt degrades to dropped commits,
   never a stall or fork). Apply staged scheme-0 reveals. Each maturation
   yields a `WeightRow` (later rows overwrite earlier per hotkey). Rows
   violating §4.8 parse rules are dropped.
1. **Stake snapshot.** Per slot: sum of active vault amounts attributed to its
   hotkey (vaults `exited` before this boundary excluded), as `I64F64`;
   apply `min_stake_threshold`; normalize.
2. **Activity mask.** Evaluators whose newest `WeightRow.set_daa` is older
   than `activity_cutoff_epochs · tempo_daa` are inactive.
3. **Permits.** Top-`max_evaluators` by snapshot stake among registered slots
   hold evaluator permits; owner hotkey's slot always permitted (ported).
4. **Weight masking.** Zero rows without permits; zero self-weights; zero
   weights aimed at slots registered after the row's `set_daa`
   (re-registration mask); apply `max_weight_limit` clip and
   `min_allowed_weights` row drop; row-normalize.
5. **Consensus.** Per worker: stake-weighted median at quantile `kappa`.
6. **Clip.** Weights clipped at consensus per worker.
7. **Incentive.** Stake-weighted rank of clipped weights, normalized.
8. **Bonds & dividends.** EMA bonds with `bonds_moving_avg` (liquid-alpha
   per-pair rates when enabled — Yuma3 path); dividends ∝ Σ bonds·incentive,
   normalized.
9. **Pool.** `pool = pool_pending` (buyer + sponsor inflows since last
   boundary) `+ token_emission` (if declared and `token_emitted < cap`;
   emission clamped to cap; token amounts ledgered separately but split
   identically).
10. **Split & accrue.** `owner_share_bp`, then `infra_share_bp` divided
    equally among infra-eligible checkpoint hotkeys of the *previous* settled
    epoch (`TBD` stake-weighting, with open problem 2); remainder 50/50 to
    workers ∝ incentive and evaluators ∝ dividends; evaluator portions split
    with their vaults' stakers pro rata by snapshot stake minus the
    evaluator's declared take (capped by `delegate_take_max_bp`; the take
    declaration message is `TBD(P1)` — until defined, take =
    `delegate_take_max_bp`; whitepaper §8.3). All divisions floor; the epoch's rounding dust
    (≤ a few sompi per recipient) **remains in `pool_pending`** for the next
    epoch. Credits land in `accrued` keyed by recipient scriptPubKey (slot
    coldkey P2PK for participants).
11. **Bookkeeping.** `emission_ema` update per slot (pruning order);
    registration-price decay toward `reg_cost_floor`; `epoch_index += 1`;
    `last_boundary_daa` = boundary; compute `expected_allocation` root for any
    settleable range (recipients with `accrued ≥ 1 KAS`, wire §6.14);
    compute and record own `state_root`.

### 5.3 Settlement expectation

The Kernel's `expected_allocation` root is what §4.10 checks `SETTLE` against
and what checkpoint operators sign settlement transactions from. Sub-threshold
balances roll forward indefinitely; deregistration does not forfeit accrual.

## 6. Parameter registry (normative)

Delegated here by wire-format §6.1. Types are all u64 on the wire; the
**Units** column defines interpretation. `bp` = basis points. Bounds violated ⇒
message skipped. *EL* = epoch-latched (read only at boundary snapshot).
Rate limits are per parameter, in DAA between accepted changes.

| id | name | units | default | bounds | EL | rate limit |
|---|---|---|---|---|---|---|
| 0x0001 | `tempo_daa` | DAA | 36,000 | 3,000–864,000 | EL | 7 d |
| 0x0002 | `max_slots` | count | 64 | 8–1,024 | EL | 7 d (decrease by attrition only, whitepaper §5.3) |
| 0x0003 | `max_evaluators` | count | 16 | 1–128 | EL | 7 d |
| 0x0004 | `owner_share_bp` | bp | 1,800 | 0–2,500 | EL | 7 d |
| 0x0005 | `infra_share_bp` | bp | 200 | 0–500 | EL | 7 d |
| 0x0006 | `unbond_delay_daa` | DAA | 259,200 (~3 d) | informational — baked into vault scripts at creation; Kernel checks conformance | — | 7 d |
| 0x0007 | `reg_cost_floor_sompi` | sompi | 100 KAS | ≥ 1 KAS | — | 1 d |
| 0x0008 | `activity_cutoff_epochs` | epochs | 24 | 2–512 | EL | 1 d |
| 0x0009 | `delegate_take_max_bp` | bp | 1,800 | 0–5,000 | — | 7 d |
| 0x000A | `kappa` | I32F32 raw (u64 reinterpreted) | 0.5 | (0,1) | EL | 1 d |
| 0x000B | `bonds_moving_avg` | I32F32 raw | 0.9 | [0,1) | EL | 1 d |
| 0x000C | `liquid_alpha_enabled` | 0/1 | 0 | — | EL | 1 d |
| 0x000D | `alpha_low` / 0x000E `alpha_high` | I32F32 raw | subtensor defaults | `TBD(P1)` | EL | 1 d |
| 0x000F | `max_weight_limit` | u16 norm | 65,535 | ≥ 1 | EL | 1 d |
| 0x0010 | `min_allowed_weights` | count | 1 | ≥ 1 | EL | 1 d |
| 0x0011 | `min_stake_threshold` | sompi | 1,000 KAS | ≥ 0 | EL | 1 d |
| 0x0012 | `immunity_period_daa` | DAA | 432,000 (~5 d) | ≤ 30 d | — | 7 d |
| 0x0013 | `weights_rate_limit_daa` | DAA | 3,600 | ≥ 0 | — | 1 d |
| 0x0014 | `serving_rate_limit_daa` | DAA | 3,600 | ≥ 0 | — | 1 d |
| 0x0015 | `commit_reveal_window_epochs` | epochs | 1 | 1–16 | — | 1 d |
| 0x0016 | `reveal_window_epochs` | epochs | 1 | 1–16 | — | 1 d |
| 0x0017 | `max_pending_commits` | count | 10 | 1–16 | — | 1 d |
| 0x0018 | `hotkey_swap_rate_limit_daa` | DAA | 864,000 (~10 d) | ≥ 0 | — | 7 d |
| 0x0019 | `max_vaults_per_staker` | count | 4 | 1–16 | — | 7 d |
| 0x001A | `param_freeze_daa` | DAA | 3,600 | ≥ 0 | — | 7 d |

Defaults and bounds are reference values `TBD(P1)`-reviewable against the
subtensor snapshot; ids and semantics are frozen by this table. Unknown id ⇒
skip the whole message (wire §6.1). New ids are `KERNEL_VERSION` upgrades.

## 7. Pricing recurrences

Both port subtensor's shape (multiplicative bump, decay toward a floor);
`TBD(P1)` pins the exact recurrence and constants against the snapshot.

1. **Marketplace creation** (global): on each `MKT_CREATE`,
   `price := 2 × max(price, floor)`; between creations it decays linearly to
   `floor` over `mkt_price_halflife_daa` (protocol constant `TBD(P1)`).
2. **Registration** (per marketplace): same shape on `reg_price` with
   `reg_cost_floor_sompi`, decay over the registration interval.

## 8. Versioning and upgrades

`KERNEL_VERSION` is carried in every `CKPT` (wire §6.9). A version bump (new
message types, new param ids, changed math) activates at a **DAA flag day**
announced in the release; conforming indexers apply old rules strictly before,
new rules at-and-after, so replays from genesis remain bit-exact across the
boundary. Version-skewed indexers diverge detectably at the first
post-activation CKPT. `TBD`: whether flag days are also anchored on-chain via
an owner-independent protocol message (candidate for the reserved
`msg_type 0x00`).

## 9. Conformance

Phase 1 deliverables bound to this spec: (a) the reference `no_std` Kernel
crate; (b) fixed-point vectors per §5.2 step; (c) a replay harness comparing
state roots across implementations after every event of a synthetic log;
(d) wire-format §10 vectors exercising every §4 skip. The state-root
serialization (§3.3) freezes when (a) lands; until then CKPT roots are
reference-implementation-defined.
