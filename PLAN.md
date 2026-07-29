# KaspaDWM — Project Plan & Roadmap

Living document. Update status markers as work progresses.
Companion docs: `whitepaper.md` (architecture), `spec/` (normative byte-level
specs), `notes/` (research grounding).

**Status legend:** `[ ]` todo · `[~]` in progress · `[x]` done · `[?]` needs decision

---

## Phase 0 — Research & Whitepaper (current)

Goal: a complete, reviewable whitepaper and the design decisions locked.

### Done

- [x] Bittensor architecture study (`bittensor-overview.md`)
- [x] rusty-kaspa primitive survey — post-Toccata capabilities, payload rules,
      KIP-21 lanes/seq-commit, covenants, ZK precompiles, pruning/finality
      (`notes/kaspa-l1-facts.md`)
- [x] Subtensor implementation survey — extrinsic surface, metagraph storage,
      epoch function, emission flow, replayable-vs-execution seam
      (`notes/architecture-mapping.md`)
- [x] Whitepaper v0.2 — high-level architecture + component interactions
      (`whitepaper.md`)
- [x] Feasibility & incentive review — technical verdict (buildable; pre-ZK
      settlement is checkpoint-quorum trust) and role-by-role economics verdict
      (viable for supply-aggregation commodities; cold-start on the owner) —
      folded into whitepaper v0.3 §8
- [x] Covenant opcode survey — implementation-level semantics of KIP-20 covenants,
      introspection suite, OpChainblockSeqCommit, OpZkPrecompile, timelocks,
      script limits, checked arithmetic (`notes/kaspa-covenant-facts.md`)

### Whitepaper sections remaining

- [x] **Message wire format** — `spec/wire-format.md` v0.1 (normative): 152-byte
      envelope (magic/version/type/mkt_id/nonce/expiry), keyed-Blake2b signing
      digest with network-id binding, per-(signer, mkt) monotonic nonces +
      structural tx-binding for replay protection, 12-type registry (incl.
      HOTKEY_SWAP, TOKEN_TRANSFER), per-message body layouts, (u16 id, u64 value)
      hyperparameter table, canonical weights encoding, allocation Merkle root,
      6-step deterministic skip pipeline, size/fee budgets. mkt_id = treasury
      covenant id (chain-derived, no registry)
- [x] **Kernel state-transition spec skeleton** — `spec/kernel.md` v0.1
      (normative skeleton): determinism rules (fixed-point I32F32/I64F64,
      explicit iteration orders, no wall clock); single total-order input
      stream (epoch boundaries fire before the boundary block's txs; message +
      value = one atomic event); full state schema incl. nonce table in
      committed state and "KDWM/1/StateRoot" root; per-message apply/skip
      rules for all 12 types (incl. pruning tie-breaks, deposit-UTXO-spent =
      deregistration, unmatched treasury spends recorded as divergence facts);
      12-step epoch pipeline (commit maturation → stake snapshot → mask →
      permits → Yuma → split/accrue → bookkeeping, rounding dust rolls
      forward); **normative parameter registry** (26 ids with units, defaults,
      bounds, epoch-latching, rate limits) + Drand Quicknet pinned as the
      protocol beacon — the two items wire-format.md delegated here. TBD(P1)
      markers pin exact recurrences/vectors to the subtensor snapshot
- [x] **Economics section in full** — v0.3 §8: pool composition, sponsor-stream
      credibility/finiteness, intra-pool split incl. new infra share (2% ref
      default funding checkpoint/archival nodes), role-by-role viability,
      evaluator=gateway design rule, overlay-token guardrails, KIP-9 settlement
      threshold (≥1 KAS, accrual ledger), worked example, launch filters
- [x] **Treasury & vault covenant constructions** — v0.4 §9: ground rules
      (continuation never consensus-forced; CLTV lock_time-as-clock idiom;
      fail-closed arithmetic; 244-slot stack), stake vault (3 branches, custody-
      free delegation), sponsor stream (irrevocable, permissionless release,
      treasury-bound), treasury (deposit + gated settle), Level-2 proof-gated
      settle (Groth16-wrapped R0, rolling anchor for the 12 h look-back,
      payload-state treasury), registration lock-over-burn, §9.7 testnet
      validation list
- [x] **Threat model section** — v0.7 §7 restructured as trust + threat model:
      §7.2 per-asset table (custodian, worst case, KAS bound); §7.3 reorgs —
      DECIDED finality-gated settlement + self-penalizing CKPT timing
      (divergence facts become unambiguous misbehavior evidence); §7.4 quorum —
      exact powers/non-powers, value-at-risk ≈ one settlement cadence (sponsor
      principal unreachable), rational-security perpetuity argument, launch
      formation via MKT_CREATE-declared named keys, rotation branch C, L2
      demotion to escape hatch; §7.5 slashing — provability table (CKPT
      equivocation provable at L0 via OpCheckSigFromStack; wrong root at L2;
      weights never slashable); §7.6 DA — NEW RULE: all covenant spends assert
      the DWM lane id, whole input stream under one KIP-21 commitment; §7.7
      beacon — NEW RULE: in-lane BEACON pulse messages make decryption fully
      deterministic (halt ⇒ dropped commits + scheme-0 fallback, never a fork);
      §7.8 inherited risks + residual-trust ledger
- [x] **Propagate threat-model decisions into specs** — DONE (wire-format v0.2,
      kernel v0.2): `BEACON` = 0x0D (wire §6.15: 56 B body, zero mkt_id,
      any-key envelope, body self-authenticating vs pinned beacon key); kernel
      §4.13 BEACON apply rule + global `pulses` map + `pulse_retention_daa` GC
      constant; §4.7 round-vs-daa TBD replaced by "no pulse yet recorded";
      §5.2 step 0 rewritten (mature iff pulse in-lane before boundary; window
      expiry drops); lane-membership rule in §2 (incl. creations recognized
      only in lane txs) — Kernel now has NO external input at all (§0.3);
      finality-gated signing-policy notes in §4.9/§4.10; UTXO facts now §4.14
      with treasury rotation-spend recognition (branch C, covenant id
      preserved)
- [x] **Review pass → whitepaper v1.0** (2026-07-29; specs → v0.3). Terminology
      verified clean (miner/validator/subnet appear only as explicit Bittensor
      analogs; no stray "DWP" in any doc). Fixes: epoch pipeline is
      twelve-step (§5, was "eleven"); §5.1 allocation notes infra share taken
      upstream too; ladder shorthand "L0–1/L2" spelled out as "Levels 0–1 /
      Level 2" (avoids collision with the §3.1 layer diagram's L2 = Kernel);
      §8.7 split label corrected ("half the remainder ≈ 40%", not "41%");
      BEACON payload stated exactly (208 B); three stale "when the round
      publishes" phrasings restated as in-lane pulse acceptance (whitepaper §4
      ×2, wire §6.7); §4 now notes the full 13-type registry. Kernel
      alignment: §4.9 checkpoint set = the §7.4 MKT_CREATE-declared quorum
      (new `TBD(P1)`: declaration wire encoding — treasury SPK is P2SH, keys
      unreadable until first spend); §5.2 step 10 referenced unregistered
      `delegate_take_bp` → declared take capped by `delegate_take_max_bp`
      (new `TBD(P1)`: take-declaration message)

### Open design decisions

- [?] **Single shared DWM lane vs lane-per-marketplace** — current draft: single
      lane (50-lane/block cap, 12 h lane keep-alive argue for it). Confirm
      bandwidth math at target marketplace counts.
- [x] **Demand-funded only vs optional overlay token at launch** — DECIDED
      (v0.3 §8.5): overlay tokens are first-class at launch, opt-in, with
      Kernel-enforced guardrails (immutable schedule declared at MKT_CREATE,
      emission only via epoch split, KAS-only settlement, no protocol AMM).
      Rationale: owner incentive analysis — equity-like upside is load-bearing
      for operator motivation; better guarded inside the protocol than ad hoc.
- [x] **Slashing at launch?** — DECIDED (v0.3 §8.4.4): reputational +
      stake-at-risk at Levels 0–1 with a small reputation-weighted checkpoint
      quorum (don't assume deep bonded capital pre-revenue); objective
      script-enforced slashing arrives with Level 2 proofs.
- [x] **Settlement finality policy** — DECIDED (v0.7 §7.3): settlement is
      finality-gated — SETTLE is signed/proven only once the settled range's
      closing boundary block is ≥ finality depth (12 h) below virtual. The lag
      is absorbed by the ≥1 KAS accrual batching; in exchange, allocation roots
      are immutable at signing and any on-chain divergence is unambiguous
      misbehavior evidence. Faster payout is off-protocol gateway credit, not a
      protocol mode.
- [x] **Hotkey/coldkey signature scheme details** — DECIDED (`spec/wire-format.md`
      §2): both keys are ordinary secp256k1 Schnorr (BIP-340), same as Kaspa
      addresses — no protocol-specific crypto. Rationale: OpCheckSigFromStack
      (0xd7) verifies exactly this scheme, so payload signatures double as
      script-checkable slash evidence at Level 2; wallet/keystore reuse; one
      keyring for custody + identity. Domain separation baked into the signing
      pre-image (keyed Blake2b "KDWM/1/MsgSig" over network_id ‖ envelope) since
      0xd7 signs raw digests. Hotkey derivation path is a wallet concern.

---

## Phase 1 — Kernel Specification & Reference Implementation

Goal: a bit-exact spec + reference Kernel that two independent implementations can
conform to.

- [ ] Port Yuma epoch math (incl. Yuma3 bonds path, liquid alpha) to a standalone
      Rust crate — `no_std`-compatible from day one (keeps the Level-2 ZK path open)
- [ ] Fixed-point conformance vectors — extract test vectors from subtensor's
      `epoch/run_epoch.rs` + `epoch/math.rs`; verify bit-exact agreement
- [ ] Slot economics: registration pricing (decay/bump), immunity, pruning selection
- [ ] Rate-limit predicates ported as deterministic rules over canonical order
- [ ] Commit-reveal: Drand pulse verification + timelock decryption
      (tlock/TinyBLS381, same construction subtensor uses)
- [ ] Message parser: envelope validation, signature checks, deterministic
      skip-on-invalid semantics
- [ ] State schema + serialization; state-root definition (for CKPT messages)
- [ ] Reorg support: rollback to any point within finality depth (12 h)
- [ ] Conformance test harness: replay a synthetic message log, compare state roots
      across implementations

## Phase 2 — Indexer Node

Goal: a runnable node that turns a Kaspa connection into a live metagraph API.

- [ ] DAG ingestion: `VirtualChainChanged` subscription +
      `GetVirtualChainFromBlockV2` backfill (full tx bodies, batch ~2,480 blocks)
- [ ] Lane filtering + canonical ordering (selected-parent chain, mergeset
      ascending blue_work/hash, index_within_block, accepted only)
- [ ] Persistence: acceptance data + payloads beyond the 30 h pruning window
      (or document archival-node requirement); storage sizing
- [ ] Lane-proof audit mode: verify own input sequence against KIP-21
      `GetSeqCommitLaneProof` / header commitments
- [ ] Metagraph read API (slots, stake, weights, consensus, incentive, dividends,
      allocations, endpoints) — gRPC/JSON, pagination
- [ ] CKPT publishing: state-root attestation transactions from staked indexers
- [ ] Operational: snapshots/fast-sync from a checkpoint, metrics, reorg alarms

## Phase 3 — Value Layer

Goal: real KAS mechanics for stake, treasuries, settlement.

- [ ] Stake vault construction: timelocked bond/unbond; delegation support
      (design: whitepaper §9.2 — flagged as the right *first* testnet script)
- [ ] Sponsor stream covenant (design: §9.3)
- [ ] Registration burn/lock transaction construction (design: §9.6)
- [ ] Marketplace treasury covenant: deposit path (buyer revenue, sponsor streams),
      settlement path (allocation-matching fan-out) (design: §9.4–9.5; the
      state-carrying treasury is the riskiest construction — see §9.7)
- [ ] SETTLE builder: batched payouts under mass limits, sub-dust accrual logic,
      chunking
- [ ] Wallet/SDK integration: message-building library (likely start from
      kaspa-python-sdk / WASM SDK payload support)
- [ ] Fee estimation integration (`GetFeeEstimate`; never hardcode)

## Phase 4 — Marketplace SDK & First Marketplace

Goal: everything a marketplace owner needs; one live marketplace proving the loop.

- [ ] Owner SDK: MKT_CREATE / MKT_PARAM flows, identity, reference-code pointers
- [ ] Evaluator SDK: metagraph sync, challenge loop scaffolding, scoring EMA,
      weight commit (Drand encryption), gateway serving
- [ ] Worker SDK: registration, ENDPOINT announcement, query serving scaffold
- [ ] **First marketplace**: pick a verification-friendly commodity (deterministic
      inference is the natural candidate — pairs with the Level-2 ZK roadmap)
- [ ] Testnet campaign: run full epoch loops on Kaspa testnet; measure costs,
      latency, reorg behavior
- [ ] Explorer/dashboard: metagraph browser (kaspalytics-style)

## Phase 5 — Verification Ladder Level 2 (ZK)

Goal: proof-gated settlement; trustless end-to-end payouts.

- [ ] Compile Kernel epoch transition into a RISC-Zero guest (depends on Phase 1
      `no_std` discipline; reuse `kaspa-seq-commit` crate)
- [ ] Proof statement: "Kernel(S_committed, R) = R′" against KIP-21 lane sequence
- [ ] On-chain verifier script: `OpZkPrecompile` + `OpChainblockSeqCommit`
      (mind the 12 h look-back — prompt posting or intermediate checkpoint chain)
- [ ] Proof-gated treasury spend path; checkpoint slashing becomes objective
- [ ] Proving-cost benchmarks; decide proving cadence (per epoch? per N epochs?)

---

## Cross-cutting / ongoing

- [ ] **Track Kaspa upstream** — design is grounded in rusty-kaspa master
      (v2.0.1+, Toccata active ~2026-06-30); watch for consensus changes affecting
      lanes, seq-commit, mass rules
- [ ] **Track subtensor upstream** — epoch math evolves (this tree already differs
      from public docs: PoW registration gutted, Rank/Trust removed, epoch-counter
      commit-reveal); decide which snapshot the Kernel pins to
- [ ] Community/review: circulate whitepaper v1.0 to Kaspa dev community
- [?] Naming: docs are unified on "KaspaDWM" (v1.0 review verified no "DWP"
      anywhere in prose); the only remainder is the repo directory name
      `kaspa-dwp` — renaming it (e.g. to `kaspa-dwm`) is the user's call

## Known risks

| Risk | Notes / mitigation |
|---|---|
| Weight-copying (inherited) | Commit-reveal + liquid alpha port over; open research area |
| Reorg vs settlement | Resolved: finality-gated settlement (§7.3); remaining engineering is 12 h rollback support + testnet reorg drills |
| Data availability | 30 h pruning; requires archival indexers — verifiable via lane hash chain; funded via the infra share (§8.3) |
| Lane congestion | 50 lanes/block global cap; single-lane design mitigates, monitor |
| Kernel spec drift | Bit-exactness across implementations; conformance vectors are the defense |
| Bootstrap cold-start | No inflation subsidy; addressed in §8 via script-locked sponsor streams (verifiable runway as the recruiting tool), guarded overlay tokens, and the §8.8 launch filters — but the burden on the first marketplace owner remains the project's biggest non-technical risk |
