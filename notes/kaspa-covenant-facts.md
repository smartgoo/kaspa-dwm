# Kaspa covenant & script facts (rusty-kaspa @ master `7de0d4ac4`, verified 2026-07-28)

Grounding for whitepaper §9 (covenant constructions). All facts from implementation
exploration of ../rusty-kaspa; file:line cites included. Everything below is gated on
Toccata activation (`covenants_enabled`) unless noted.

## 1. CovenantBinding mechanics

- `TransactionOutput.covenant: Option<CovenantBinding { authorizing_input: u16, covenant_id: Hash }>`
  (`consensus/core/src/tx.rs:193-196`). UTXO set keeps only `covenant_id`
  (`utxo_entry.rs:30`) — `authorizing_input` is a per-tx claim, not persisted.
- Requires tx version 1 (`TX_VERSION_TOCCATA`); covenant on v0 tx rejected.
- **covenant_id derivation** (`hashing/covenant_id.rs:16-30`, domain `"CovenantID"`):
  `H(genesis_outpoint.txid ‖ u32(index) ‖ len ‖ for each genesis output: u32(idx) ‖ u64(value) ‖ spk)`.
  - Anchor = the authorizing input's previous outpoint (lineage root, globally unique).
  - Commits to the **entire ordered genesis output group** (index, value, script).
  - **NOT a hash of the script alone** — cannot precompute an id without fixing the
    funding outpoint and exact initial output tuple. Ordering consequence: create
    covenant A first if covenant B's script must reference A's id as a constant.
- **Continue** = pure equality check `input.covenant_id == output.covenant_id`
  (`covenants.rs:125-136`); no re-derivation. What may continue is entirely the
  script's job.
- **Create** = grouped by `(auth_input, covenant_id)`; id recomputed and must match
  (`WrongGenesisCovenantId`). **Genesis outputs do NOT populate the script-engine
  contexts** (`covenants.rs:140`): `OpAuthOutputCount`/`OpCovOutputCount` see 0 for
  freshly created covenants in the creating tx. Only `OpOutputCovenantId` (raw field
  read) sees them. Real constraint on covenant-spawns-covenant constructions.
- **Dissolve**: consensus never forces continuation (`test_no_covenant_outputs`,
  `covenants.rs:420-451`). **Every script branch must re-assert persistence** or the
  covenant can be dissolved through that branch.
- No covenant-specific count limits; generic 1000 inputs / 1000 outputs.
- **Mass**: +34 bytes compute mass per covenant output. Storage side: covenant id
  adds 32 bytes to `utxo_plurality` → a standard 33-byte-SPK UTXO goes plurality
  1 → 2, and storage mass scales C·P² — **a covenant UTXO ~4× the storage-mass term
  of a plain UTXO at the same value** (`mass/mod.rs:83-100`).

## 2. Introspection opcodes (all error outside tx-input context; indices are i32, negative = error)

Tx-level: `OpTxVersion 0xb2`, `OpTxInputCount 0xb3`, `OpTxOutputCount 0xb4`,
`OpTxLockTime 0xb5` (raw u64 as number), `OpTxSubnetId 0xb6` (**20 raw bytes — the
lane pin**), `OpTxGas 0xb7`, `OpTxPayloadSubstr 0xb8` (start,end half-open),
`OpTxPayloadLen 0xc4`.

Input/outpoint: `OpTxInputIndex 0xb9` (own index), `OpOutpointTxId 0xba`,
`OpOutpointIndex 0xbb`, `OpTxInputScriptSigSubstr 0xbc`, `OpTxInputScriptSigLen 0xc9`,
`OpTxInputSeq 0xbd` (8 raw LE bytes, bitflags).

UTXO: `OpTxInputAmount 0xbe` (i64 sompi), `OpTxInputSpk 0xbf` (versioned
serialization — equality compares version too), `OpTxInputSpkLen 0xc5`,
`OpTxInputSpkSubstr 0xc6`, `OpTxInputDaaScore 0xc0` (**the UTXO's score, NOT the
spending block's**), `OpTxInputIsCoinbase 0xc1`.

Output: `OpTxOutputAmount 0xc2`, `OpTxOutputSpk 0xc3`, `OpTxOutputSpkLen 0xc7`,
`OpTxOutputSpkSubstr 0xc8`.

Covenant views (`covenants.rs:9-45` — two deliberately distinct views):
- `auth_*` = *my direct children*: `OpAuthOutputCount 0xcb`, `OpAuthOutputIdx 0xcc`.
- `cov_*` = *all members tx-wide*: `OpCovInputCount 0xd0`, `OpCovInputIdx 0xd1`,
  `OpCovOutputCount 0xd2`, `OpCovOutputIdx 0xd3`.
- Raw field reads: `OpInputCovenantId 0xcf` / `OpOutputCovenantId 0xd5` (ZERO_HASH if
  none), `OpOutputAuthorizingInput 0xd6` (−1 if none).
- **No direct "read member's amount" op** — two-step indirection:
  `<cov_id> <k> OpCovOutputIdx OpTxOutputAmount`. O(1) at runtime (precomputed
  HashMap), but iteration must be **unrolled** (no loops/jumps in script).

Notable absences: no tx fee / txid / mass / own-compute-budget opcodes; no spending
block DAA score; no loops. WASM SDK enum is stale at 0xd6 (`wasm/opcodes.rs:253`).

## 3. OpChainblockSeqCommit (0xd4)

- Pops one 32-byte block hash; pushes that block's `accepted_id_merkle_root`
  (= seq_commit post-Toccata). Three **hard failure** modes (not false-push):
  pruned / not on selected chain / too deep.
- Look-back: block must be a selected-chain ancestor **from the POV of the spending
  block's selected parent**, within `finality_depth` = 432,000 blue score ≈ 12 h,
  and past Toccata activation (`seq_commit_accessor.rs:34-50`).
- **Sharp edge**: validity window effectively expires at the boundary — a tx valid
  at inclusion is not re-executed in children (consensus handles it), but a mempool
  tx referencing a ~12h-old block can fail on rebuild. Scripts using 0xd4 need
  prompt posting or an anchor refreshed in covenant state.
- 0xd4 yields the root only. Lane-level verification requires reproducing the
  keyed-Blake2b/Blake3 domain-separated hashing in `consensus/seq-commit/src/hashing.rs`
  (lane_key, lane_tip chain, SMT leaf, activity root, seq state root). No in-tree
  example walks the SMT in-script; intended pattern appears to be: verify the lane
  proof **inside the ZK guest** (`kaspa-seq-commit` is no_std), anchor via 0xd4.

## 4. OpZkPrecompile (0xa6)

- Pops a 1-byte tag first: `0x20` Groth16 (BN254), `0x21` RISC-Zero succinct.
  Charges cost BEFORE verifying. **On failure the script errors — pushes only
  `true`; you cannot branch on a failed proof** (VERIFY-style).
- Groth16 stack (top→down): vk (ark compressed; G1=32B, G2=64B), proof, public input
  count (i32), inputs (Fr each). Arity strictly checked; trailing bytes rejected.
- R0 succinct stack (top→down): hashfn id (Poseidon2 ONLY), control id (32B),
  image id (32B), **journal digest (32B — a digest, not raw journal)**, seal
  (u32 LE list), control inclusion digests (depth 8), control index (u32 LE),
  claim (32B). Second verification stage binds proof to image id + journal.
- Costs: Groth16 **14,000,000 script units** (+250,000/gamma_abc element);
  R0 succinct **25,000,000**. At 100 units/gram and 500k block compute mass:
  **3 Groth16 or 2 R0-succinct proofs per block, network-wide** (`tags.rs:75-89`).
- Compute budget is committed per input in advance (`compute_commit`); budget unit =
  10,000 script units; u16 budget → max ~655M units/input. Under-commit = hard
  validation failure; over-commit wastes mass.

## 5. Timelocks & sig-from-stack

- **CLTV 0xb0** (pre-Toccata, ungated): pops ≤8 bytes, u64 LE, no minimal check.
  Type discrimination: both stack value and tx.lock_time must be on the same side of
  `LOCK_TIME_THRESHOLD = 500_000_000_000` (below = DAA score; ≥ = ms timestamp).
  Fails if stack > tx.lock_time, or if executing input's sequence == u64::MAX.
  - **The clock idiom**: `OpTxLockTime OpCheckLockTimeVerify OpDrop` makes
    tx.lock_time a consensus-enforced lower bound on "now" usable in arithmetic.
- **CSV 0xb1**: u64 LE; stack disabled-bit (1<<63) → NOP; input disabled-bit → fail;
  compare masked to 32 bits. **Relative locks are DAA-score units ONLY** (no
  time-based CSV). Range 0..2³²−1 DAA (~13.6 y at 10 BPS).
- **OpCheckSigFromStack 0xd7 = Schnorr (x-only 32B key, 64B sig);
  OpCheckSigFromStackECDSA 0xd8**. Both pop sig / msg_hash (exactly 32B) / pubkey.
  **The 32 bytes are used directly as the secp256k1 digest — no sighash, no
  domain separation, no re-hashing.** Signatures are context-free: any attestation
  scheme MUST bake domain separation into the pre-image or sigs are replayable.
  Both push a bool (branchable, unlike 0xa6). 1 sigop each.
- Multisig (`OpCheckMultiSig` etc.): max 20 keys; adds num_keys to sigop count.
  Mempool standardness: `MAX_STANDARD_P2SH_SIG_OPS = 15` — an m-of-n quorum spend
  is standard only for n ≤ 15.

## 6. Script limits (post-Toccata)

| Limit | Value |
|---|---|
| Max script size / stack element / ops per script | 1,000,000 each (engine) |
| **Max stack depth (data+alt)** | **244 — NOT raised by Toccata; the binding constraint** |
| Max signature script len (consensus) | 250,000 |
| **Max SPK len (consensus)** | **10,000 — logic must live in P2SH redeem script** |
| SPK byte cost | 11× (1 tx byte + 10 SPK); redeem script bytes 1× |
| Tx inputs / outputs | 1,000 / 1,000 |
| Sig script | push-only |

Runtime metering: pushed bytes charged 1:1 as script units **except** literal pushes
from the script body (unmetered — already paid in size); introspection pushes ARE
metered. Free allowance 9,999 units/input. Hash opcodes charge by data length.

## 7. Arithmetic (i64, checked, fail-closed)

- Re-enabled by Toccata: `OpMul 0x95`, `OpDiv 0x96`, `OpMod 0x97`, `OpCat`,
  `OpSubstr`, `OpInvert/And/Or/Xor` (bitwise ops need equal-length operands).
- Still disabled: shifts (`OpLShift/OpRShift`), `Op2Mul/2Div`, `OpLeft/OpRight`.
- **Every op is checked_* → hard script error on overflow / div-by-zero.** For a
  vesting covenant an overflowing formula = permanently unspendable funds.
  Headroom: max supply ≈ 2.9e15 sompi vs i64::MAX ≈ 9.2e18 → only ~3,000×
  multiplier room. Bake `rate = total/duration` as a script constant, or order as
  `(total/duration)*elapsed` — never `total*elapsed/duration`.
- `OpNum2Bin 0xcd` / `OpBin2Num 0xce` bridge numbers ↔ fixed-width bytes (≤8) —
  needed to build hash pre-images from computed values.
- Numbers: LE sign-magnitude, >8 bytes always rejected; index args are i32
  (4-byte minimal). `OpWithin` is half-open `[l, u)`.

## 8. Working in-tree examples

- `crypto/txscript/examples/covenants.rs` — **the canonical "state machine in the
  payload" pattern**: reconstructs previous txid in-script (OpCat +
  OpBlake2bWithKey domain `"TransactionID"`), verifies via
  OpTxInputIndex/OpOutpointTxId, enforces `payload == prev_payload + 1`, pins
  output SPK == input SPK, single-output constraint.
- `examples/covenant_id.rs`, `examples/kip-10.rs`,
  `test-data/script_tests_covenants.json` (0xd4 vector at line 4074).

## Corrections to earlier notes

- `kaspa-l1-facts.md` listed OpCheckSigFromStack as ECDSA-only — wrong: 0xd7 is
  Schnorr, 0xd8 is ECDSA (fixed there).
