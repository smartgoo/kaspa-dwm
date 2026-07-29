# KaspaDWM Wire Format Specification

**Draft v0.3 — normative companion to `whitepaper.md` §4.**

*2026-07-28; v0.2 2026-07-29 adds the `BEACON` message type (0x0D), propagating
the whitepaper §7.7 decision that Drand pulses are in-lane protocol data; v0.3
same day applies the whitepaper v1.0 review pass (§6.7 decryption trigger
restated as in-lane pulse acceptance).
Defines the byte-level encoding of every DWM-lane protocol message:
the envelope, signing rules and digests, canonical-encoding rules, per-message
body layouts, and size/fee budgets. Grounded against post-Toccata rusty-kaspa
(`notes/kaspa-l1-facts.md`, `notes/kaspa-covenant-facts.md`). The semantic rules
a parsed message is subject to (bounds, rate limits, slot logic) belong to the
Kernel state-transition spec, not this document.*

Conventions: all integers are **little-endian, fixed-width** (Kaspa convention).
`u8/u16/u32/u64` denote unsigned widths. "Keyed Blake2b-256" means BLAKE2b with
32-byte output and the stated ASCII key, the same domain-separation mechanism
rusty-kaspa uses for its own hashes (e.g. `"TransactionID"`).

---

## 1. Carriage: the DWM lane

- Protocol messages travel in the **payload** of Kaspa v1 transactions tagged
  with the DWM subnetwork id (the lane):

  ```
  subnetwork_id = "KDWM" ‖ 0x00 × 16        (4-byte namespace + 16 zero bytes)
                = 4B44574D 00000000 00000000 00000000 00000000
  ```

- **Exactly one message per transaction.** The envelope starts at payload byte 0
  and the payload length must equal the envelope length exactly. Trailing bytes
  make the payload *not a protocol message* (skipped). Batching is not part of
  v1; Kaspa's fee floor (~0.002 KAS/tx) makes per-message transactions cheap and
  keeps message identity = transaction identity (one txid per message, one
  acceptance point in the canonical order).

- Transactions **outside the lane are invisible to the message layer**. Value
  flows without messages — buyer deposits into the treasury covenant, sponsor
  stream releases — are observed by the Kernel as UTXO facts (covenant inflows),
  not parsed as messages. Value transactions that *do* carry a message (vault
  creation, unbond exit, registration deposit, settlement) are lane transactions
  like any other.

- Message order is the canonical acceptance order (selected-parent chain ×
  mergeset × intra-block index; accepted transactions only), which KIP-21
  commits per-lane in every header. This spec never relies on mempool or
  broadcast order.

## 2. Keys and signatures (DECIDED)

Resolves the whitepaper's open hotkey/coldkey question:

**Both coldkeys and hotkeys are ordinary secp256k1 Schnorr keys (BIP-340:
32-byte x-only public key, 64-byte signature) — the same keys Kaspa addresses
use. No protocol-specific curve or signature scheme.**

Rationale:

1. **Script verifiability.** `OpCheckSigFromStack (0xd7)` verifies exactly this
   scheme (x-only 32 B key, 64 B sig, raw 32-byte digest). Every payload
   signature defined here is therefore checkable *in script*: a signed `CKPT`
   root or weight commitment is self-contained on-chain evidence, usable by
   Level-2 slashing covenants without any format conversion.
2. **Wallet and SDK reuse.** Existing Kaspa keystores, signers, and hardware
   wallets already produce these signatures.
3. **One keyring for custody and identity.** The coldkey that signs messages is
   the same key that owns vault covenants and registration deposits (§9 of the
   whitepaper), so value facts and message facts attribute to one identity.

Derivation is a wallet concern, not consensus: wallets SHOULD derive hotkeys on
a dedicated BIP-32 path so a hotkey compromise never exposes fund keys, but the
Kernel treats every key as an opaque 32-byte x-only point.

**Roles.** The coldkey is the ownership/custody key: it signs messages that move
value, bind identities, or exercise ownership. The hotkey is the operational
key: it signs the high-frequency messages an online machine must produce. The
signer column in §5 is normative. A hotkey is bound to a coldkey by a
coldkey-signed `REG` (and rebound by `HOTKEY_SWAP`); the hotkey never needs to
hold funds.

### 2.1 Signing digest

Because `0xd7` applies **no domain separation of its own** (it signs the raw
32-byte digest), domain separation MUST live in the pre-image. The message
signing digest is:

```
digest = Blake2b-256( key = "KDWM/1/MsgSig",
                      data = network_id ‖ envelope[0 .. end of signer_pubkey] )
```

- `network_id` (1 byte): 0x01 mainnet, 0x02 testnet, 0x03 devnet, 0x04 simnet.
  It is *not carried* in the envelope (it is implied by the chain the
  transaction is on) but *is signed*, so no signature can be replayed across
  networks.
- The digest covers every envelope byte up to and including `signer_pubkey` —
  i.e. everything except the signature itself.
- The signature is BIP-340 Schnorr over `digest`.

This construction guarantees DWM signatures can never collide with Kaspa
transaction sighashes (which use their own domain-keyed hashes) or with any
other protocol's use of `0xd7`. The domain key `"KDWM/1/QueryAuth"` is reserved
for off-chain gateway/query authentication (out of scope here); further
`"KDWM/1/*"` keys are defined where used (§6, §7).

## 3. The envelope

Every message is one envelope:

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 4 | `magic` | ASCII `"KDWM"` = `4B 44 57 4D` |
| 4 | 1 | `version` | `0x01` |
| 5 | 1 | `msg_type` | registry in §5 |
| 6 | 2 | `body_len` (u16) | length of `body`; per-type caps in §6 |
| 8 | 32 | `mkt_id` | marketplace id (§3.1) |
| 40 | 8 | `nonce` (u64) | per-(signer, marketplace), strictly increasing (§4) |
| 48 | 8 | `not_after` (u64) | DAA-score expiry; `0` = no expiry (§4) |
| 56 | `body_len` | `body` | per-type layout (§6) |
| 56+L | 32 | `signer_pubkey` | x-only |
| 88+L | 64 | `signature` | BIP-340 over the §2.1 digest |

Fixed overhead: **152 bytes** + body.

### 3.1 Marketplace identity

```
mkt_id = the covenant id of the marketplace's treasury covenant
```

The treasury is created in the `MKT_CREATE` transaction itself, and a covenant
id is a hash of the genesis funding outpoint plus the ordered genesis output
tuple (`notes/kaspa-covenant-facts.md` §1) — so `mkt_id` is computable from the
`MKT_CREATE` transaction alone, verifiable by every indexer, globally unique,
and permanently bound to the treasury's UTXO lineage. There is no separate
marketplace registry or numbering to maintain, and every message's envelope
names the treasury its economics flow through. `MKT_CREATE`'s own envelope
carries the id of the treasury it creates; the Kernel recomputes it from the
carrying transaction and skips the message on mismatch.

## 4. Replay protection and validity window

The carrying transaction's sighash covers the payload, so a payload cannot be
altered in flight — but any third party can copy a public envelope into a fresh
transaction of their own. Three mechanisms make this useless:

1. **Nonces.** Each envelope carries a u64 nonce, scoped **per (signer_pubkey,
   mkt_id)** and strictly increasing. The Kernel tracks `last_nonce` per scope;
   a message with `nonce ≤ last_nonce` is skipped. When a message passes
   signature verification and its nonce exceeds `last_nonce`, the Kernel
   updates `last_nonce := nonce` **even if the message is later skipped for
   semantic reasons** — a semantically failed message can never be replayed
   into success when conditions change. Gaps are legal (senders may burn
   nonces); per-marketplace scoping keeps an evaluator active on many
   marketplaces from serializing across them.
2. **Transaction binding.** Messages whose meaning depends on the carrying
   transaction (`REG`, `STAKE_BOND`, `STAKE_UNBOND`, `SETTLE`, `MKT_CREATE`)
   are validated against that transaction's actual inputs/outputs (§6). A
   copied envelope in a transaction lacking the required value structure is
   skipped. (The envelope cannot embed its own txid — the payload is *inside*
   the txid — so binding is structural, not by reference.)
3. **Expiry.** `not_after`, when nonzero, is a DAA score: the Kernel skips the
   message if the accepting chain block's DAA score exceeds it. This bounds
   mempool limbo — e.g. a weight commit meant for the current epoch can be made
   to die with the epoch boundary rather than land one epoch late.

## 5. Message type registry

| `msg_type` | Message | Signer | Tx-bound |
|---|---|---|---|
| `0x01` | `MKT_CREATE` | owner coldkey | yes — creates treasury covenant |
| `0x02` | `MKT_PARAM` | owner coldkey | no |
| `0x03` | `REG` | coldkey | yes — creates deposit output |
| `0x04` | `ENDPOINT` | hotkey | no |
| `0x05` | `STAKE_BOND` | staker coldkey | yes — creates/tops vault |
| `0x06` | `STAKE_UNBOND` | staker coldkey | yes — spends vault (exit tx) |
| `0x07` | `WEIGHT_COMMIT` | hotkey | no |
| `0x08` | `WEIGHT_REVEAL` | hotkey | no |
| `0x09` | `CKPT` | checkpoint hotkey | no |
| `0x0A` | `SETTLE` | builder hotkey | yes — the treasury settle spend |
| `0x0B` | `HOTKEY_SWAP` | coldkey | no |
| `0x0C` | `TOKEN_TRANSFER` | holder coldkey | no |
| `0x0D` | `BEACON` | any key | no |

`0x00` and `0x80–0xFF` are reserved. Adding a message type is a Kernel-version
upgrade (§8); an unknown `msg_type` is skipped.

## 6. Message bodies

Rules common to all bodies: fields appear in the exact order listed; strings
are `u8` length-prefixed UTF-8; conditional blocks are present exactly when
their controlling flag says so; any parse that ends before or after `body_len`
bytes invalidates the message. There is exactly one valid encoding of any
message.

### 6.1 `MKT_CREATE` (0x01) — body ≤ 1,024 B

| Field | Size |
|---|---|
| `owner_hotkey` | 32 |
| `registration_mode` (u8: 0 = lock, 1 = burn) | 1 |
| `name` (string, ≤ 64 B) | 1 + n |
| `repo_uri` (string, ≤ 128 B) | 1 + n |
| `token_flag` (u8: 0/1) | 1 |
| if 1: `token_ticker` (string, ≤ 8 B) | 1 + n |
| if 1: `token_supply_cap` (u64, base units) | 8 |
| if 1: `token_emission_per_epoch` (u64) | 8 |
| if 1: `token_owner_prealloc` (u64) | 8 |
| `param_count` (u8) | 1 |
| `param_count` × (`param_id` u16 ‖ `value` u64) | 10 each |

Marketplace hyperparameters are a **(u16 id, u64 value) table**: `MKT_CREATE`
lists overrides, unlisted parameters take Kernel reference defaults, and
`MKT_PARAM` later changes one entry at a time. The normative parameter registry
(ids, meanings, bounds, rate limits, freeze windows) lives in the Kernel spec;
illustrative ids: `0x0001 tempo_daa`, `0x0002 max_slots`,
`0x0003 max_evaluators`, `0x0004 owner_share_bp`, `0x0005 infra_share_bp`,
`0x0006 unbond_delay_daa`, `0x0007 reg_cost_floor_sompi`,
`0x0008 activity_cutoff_epochs`, `0x0009 delegate_take_max_bp`. A `param_id`
unknown to the pinned Kernel version skips the whole message (deterministic
across conforming implementations). Values wider than u64 (none currently
required) would demand a registry redesign, not ad-hoc encoding.

The Drand beacon (chain hash, period, genesis) is a **protocol constant** in
the Kernel spec — one beacon for all marketplaces, as in Subtensor — so no
per-marketplace beacon config appears on the wire.

Tx binding: the carrying transaction creates the treasury covenant; the token
declaration, if present, is immutable forever after (whitepaper §8.5).

### 6.2 `MKT_PARAM` (0x02) — body = 10 B

| Field | Size |
|---|---|
| `param_id` (u16) | 2 |
| `value` (u64) | 8 |

Owner-signed; the Kernel enforces bounds, per-parameter rate limits, and the
pre-epoch freeze window.

### 6.3 `REG` (0x03) — body = 34 B

| Field | Size |
|---|---|
| `hotkey` | 32 |
| `deposit_output` (u16) | 2 |

Coldkey-signed; binds `hotkey` to the signing coldkey for this marketplace.
Tx binding: output `deposit_output` of the carrying transaction must be a
conforming registration deposit — a lock covenant per whitepaper §9.6 (or a
provably unspendable burn output if `registration_mode = 1`) — whose value
meets the current dynamic registration price. The Kernel treats "deposit UTXO
exists unspent" as the registration-liveness predicate.

### 6.4 `ENDPOINT` (0x04) — body ≤ 168 B

| Field | Size |
|---|---|
| `proto_version` (u16) | 2 |
| `addr_kind` (u8: 0 = URI) | 1 |
| `uri` (string, ≤ 128 B) | 1 + n |
| `tls_cert_hash` | 32 |

Hotkey-signed; rate-limited by the Kernel (ported serving rate limit).

### 6.5 `STAKE_BOND` (0x05) — body = 34 B

| Field | Size |
|---|---|
| `evaluator_hotkey` | 32 |
| `vault_output` (u16) | 2 |

Coldkey-signed by the staker (self-stake: the evaluator's own coldkey;
delegation: the delegator's). Tx binding: output `vault_output` must be a
conforming stake-vault covenant (whitepaper §9.2) owned by the signer. The
message supplies *attribution* — which evaluator the stake backs — while the
vault UTXO supplies the amount and the custody; delegation never transfers
custody.

### 6.6 `STAKE_UNBOND` (0x06) — body = 2 B

| Field | Size |
|---|---|
| `vault_input` (u16) | 2 |

Carried on the vault's exit transaction (whitepaper §9.2 branch B); input
`vault_input` must spend the signer's vault into the timelocked exit template.
The Kernel derecognizes the stake at this message's acceptance point; the
script enforces the wait before funds move.

### 6.7 `WEIGHT_COMMIT` (0x07) — body ≤ 4,096 B

| Field | Size |
|---|---|
| `scheme` (u8: 0 = hash commit, 1 = Drand timelock) | 1 |
| `drand_round` (u64; 0 when `scheme` = 0) | 8 |
| `commit` (u16 length ‖ bytes) | 2 + n |

Hotkey-signed. For `scheme = 1`, `commit` is the tlock ciphertext (TinyBLS381
against the protocol Drand beacon, Subtensor CRv3 construction) of the §6.13
canonical weights encoding; the Kernel decrypts deterministically once round
`drand_round`'s pulse is accepted in-lane (`BEACON`, §6.15). For `scheme = 0`,
`commit = Blake2b-256(key = "KDWM/1/WCommit", data = salt ‖ weights)` and a
matching `WEIGHT_REVEAL` must follow within the marketplace's reveal window.

### 6.8 `WEIGHT_REVEAL` (0x08) — body ≤ 4,096 B

| Field | Size |
|---|---|
| `salt` | 32 |
| `weights` (§6.13) | 2 + 4·n |

Hotkey-signed; hash-commit path only.

### 6.9 `CKPT` (0x09) — body = 38 B

| Field | Size |
|---|---|
| `epoch_index` (u32) | 4 |
| `state_root` | 32 |
| `kernel_version` (u16) | 2 |

Signed by a checkpoint node's registered hotkey. Note the deliberate synergy
with §2: the signed digest is exactly what a Level-2 slashing covenant would
feed `OpCheckSigFromStack` — a `CKPT` whose `state_root` a ZK receipt proves
wrong is self-contained, script-verifiable slash evidence.

### 6.10 `SETTLE` (0x0A) — body = 42 B

| Field | Size |
|---|---|
| `epoch_from` (u32) | 4 |
| `epoch_to` (u32) | 4 |
| `allocation_root` | 32 |
| `chunk_index` (u8) | 1 |
| `chunk_count` (u8) | 1 |

Carried on the treasury settle spend itself (one envelope per chunk).
**Authority comes from the covenant gate** (quorum or proof — whitepaper
§9.4–9.5), not from this envelope; the signature merely attributes the builder.
The Kernel checks the chunk's actual outputs against `allocation_root` (§6.14)
and its own computed allocation for the epoch range.

### 6.11 `HOTKEY_SWAP` (0x0B) — body = 64 B

| Field | Size |
|---|---|
| `old_hotkey` | 32 |
| `new_hotkey` | 32 |

Coldkey-signed; atomically rebinds the slot's hotkey (ports Subtensor's
`swap_hotkey`; Kernel rate-limited). Nonce scopes for the old hotkey's message
stream are unaffected — nonces attach to keys, not slots.

### 6.12 `TOKEN_TRANSFER` (0x0C) — body = 40 B

| Field | Size |
|---|---|
| `to_pubkey` (x-only) | 32 |
| `amount` (u64, base units) | 8 |

Coldkey-signed by the holder; moves overlay-token balance (whitepaper §8.5)
within the marketplace named by `mkt_id`. Kernel-ledgered; no L1 value moves.

### 6.13 Canonical weights encoding

Used inside commits, ciphertexts, and reveals:

```
count (u16) ‖ count × ( uid (u16) ‖ weight (u16) )
```

Entries strictly ascending by `uid`, no duplicates, at least one entry,
`weight` values as u16 fixed-point (normalized by the Kernel exactly as
Subtensor normalizes `set_weights` u16 vectors).

### 6.14 Allocation root

`allocation_root` is the root of a binary Merkle tree over the epoch range's
payable allocations in canonical order (ascending UID; accrual-threshold rules
per whitepaper §8.6):

```
leaf   = Blake2b-256( key = "KDWM/1/AllocLeaf",
                      data = uid (u16) ‖ spk_len (u8) ‖ recipient_spk ‖ amount (u64) )
node   = Blake2b-256( key = "KDWM/1/AllocNode", data = left ‖ right )
```

An odd node at any level is **promoted unchanged** (no duplication — avoids the
Bitcoin CVE-2012-2459 ambiguity class). `recipient_spk` is the full versioned
scriptPubKey the settlement output must pay.

### 6.15 `BEACON` (0x0D) — body = 56 B

| Field | Size |
|---|---|
| `round` (u64) | 8 |
| `pulse_sig` (BLS12-381 G1 signature) | 48 |

Carries one Drand pulse into the lane (whitepaper §7.7): scheme-1 commit
decryption consumes *only* pulses accepted in-lane, so beacon availability is
a consensus fact rather than a per-indexer observation, and replay never
fetches anything off-chain.

- `mkt_id` MUST be **32 zero bytes** — pulses are protocol-scoped (one beacon
  for all marketplaces, §6.1); a nonzero `mkt_id` skips the message. This is
  the one message type whose `mkt_id` names no marketplace; the signer's nonce
  scope is (signer, zero-mkt) per §4, unchanged.
- **Any key may sign the envelope**, registered or not — the envelope
  signature only attributes the poster and anchors replay protection.
  Authenticity lives in the body: the Kernel verifies `pulse_sig` against the
  pinned Quicknet beacon key for `round` (Kernel spec §1) and records the
  first valid pulse per round; duplicates and invalid signatures are skipped.
- Whoever posted a scheme-1 `WEIGHT_COMMIT` has the natural incentive to post
  the pulse its maturation needs; anyone else may do so too.

## 7. Validation pipeline (deterministic skip semantics)

For each accepted lane transaction, in canonical order:

1. **Not-a-message:** payload < 152 B, wrong `magic`, unknown `version`, or
   `payload_len ≠ 152 + body_len` → ignore silently (never an error; the lane
   is a public namespace and may carry foreign traffic).
2. **Structural skip:** unknown `msg_type`, body parse failure, body over the
   per-type cap, or string over its cap → skip.
3. **Signature skip:** BIP-340 verification of `signature` by `signer_pubkey`
   over the §2.1 digest fails → skip. *(Nothing below runs — an unauthenticated
   message can never consume a nonce.)*
4. **Nonce skip:** `nonce ≤ last_nonce[signer, mkt_id]` → skip. Otherwise
   update `last_nonce` now, regardless of what follows.
5. **Expiry skip:** `not_after ≠ 0` and accepting chain block's DAA score
   `> not_after` → skip.
6. **Semantic skip (Kernel layer):** signer-role check against the §5 table
   (e.g. `MKT_PARAM` not signed by the owner coldkey), tx-binding checks,
   bounds, rate limits, slot rules → skip per the Kernel spec.

Every step is a pure function of (message bytes, carrying transaction,
acceptance point, prior Kernel state) — two conforming implementations skip
identically. A skipped message has no effect except the step-4 nonce update.

## 8. Versioning

- `version` (envelope byte 4) is the **wire epoch**. An unknown value is
  ignored at step 1; incrementing it is a coordinated protocol upgrade.
- Message-type and parameter-registry additions are **Kernel-version** changes:
  indexers pin a Kernel version; `CKPT` carries it (§6.9); conforming
  implementations at the same version skip identically. Upgrade activation
  rules (a DAA-score flag day named by an owner- or protocol-level parameter)
  belong to the Kernel spec.
- Reserved fields/ranges (`msg_type 0x00, 0x80–0xFF`; `addr_kind ≥ 1`) MUST be
  rejected (skip), not ignored, so their later assignment is not a silent
  semantic change for old parsers.

## 9. Size and fee budgets

Envelope overhead 152 B; carrying-transaction overhead ~317 B (1-in/1-out,
schnorr). Fee estimates use the measured post-Toccata calibration
(`notes/kaspa-l1-facts.md`): compute mass ≈ tx bytes + payload transient mass
4 g/byte, min relay 100 sompi/gram.

| Message | Typical body | Payload | Est. fee (KAS) |
|---|---|---|---|
| `MKT_CREATE` (8 params, token decl) | ~310 B | ~460 B | ~0.003 |
| `MKT_PARAM` | 10 B | 162 B | ~0.002 |
| `REG` | 34 B | 186 B | ~0.002 |
| `ENDPOINT` | ~110 B | ~260 B | ~0.002 |
| `STAKE_BOND` / `STAKE_UNBOND` | 34 / 2 B | ≤ 186 B | ~0.002 |
| `WEIGHT_COMMIT` (256 slots, tlock) | ~1.3 KB | ~1.5 KB | ~0.004 |
| `WEIGHT_REVEAL` (256 slots) | ~1.1 KB | ~1.2 KB | ~0.003 |
| `CKPT` | 38 B | 190 B | ~0.002 |
| `SETTLE` (per chunk) | 42 B | +194 B on settle tx | marginal |
| `HOTKEY_SWAP` | 64 B | 216 B | ~0.002 |
| `TOKEN_TRANSFER` | 40 B | 192 B | ~0.002 |
| `BEACON` | 56 B | 208 B | ~0.002 |

Worst case (4 KB weight commit at the body cap): ~0.006 KAS. The whitepaper's
§8.6 estimate of ~0.1 KAS fixed per-epoch overhead for a 16-evaluator
marketplace stands. At the 50-lanes-per-block cap and one shared DWM lane,
per-marketplace bandwidth is bounded by lane throughput, not fees — the
single-lane-vs-per-marketplace decision (whitepaper §11.6) is unaffected by
this spec, which works identically in either case (the lane id is carriage,
`mkt_id` is addressing).

## 10. Test vectors

*(To be generated alongside the reference Kernel parser — Phase 1. Each vector:
raw payload hex, network id, expected parse or skip step, expected digest and
signature validity. The vector set must cover every skip step in §7 and both
commit schemes.)*
