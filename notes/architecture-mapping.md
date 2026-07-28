# KaspaDWM — Subtensor-to-Kaspa function mapping (working notes)

Working notes for the whitepaper. Maps each load-bearing on-chain job of Bittensor's
Subtensor onto what Kaspa can actually provide. Kaspa executes no application logic,
so each function must resolve to one of:

- **A: Anchored data** — protocol messages carried in transaction payloads; meaning
  assigned by a deterministic off-chain state machine that every indexer replays.
- **B: Native value mechanics** — real KAS moved/locked via UTXO + script
  (payments, bonds, registration burns/locks, timelocks, multisig).
- **C: Off-chain with on-chain commitment** — bulky or fast-path data kept off-chain,
  with hashes/commitments anchored for auditability.

| Subtensor function | Where it runs in Bittensor | KaspaDWM resolution |
|---|---|---|
| Identity / UID registration | on-chain extrinsic, burned TAO or PoW | B + A: registration tx locks/burns KAS, payload carries hotkey + marketplace id |
| Discovery (serve_axon) | on-chain registry | A: endpoint announcement message in payload (or C: URI + cert hash) |
| Stake ledger | on-chain balances | B: stake = KAS locked in protocol-recognized UTXOs (timelocked); indexer reads amounts |
| Weight submission | set_weights extrinsic | A: weights message in payload; commit-reveal = two messages (hash, then preimage) |
| Yuma consensus computation | on-chain pallet code, per tempo | **Off-chain deterministic replay**: every indexer runs identical epoch math over the same DAG-ordered inputs → same state root |
| Emissions (mint + distribute) | chain mints TAO per block | **Cannot mint KAS.** Fork in the design: (1) demand-side revenue split via payment channels/settlement txs, and/or (2) overlay token (KRC-20-style) with emissions defined by the metaprotocol |
| Hyperparameters | on-chain storage, sudo/owner | A: owner-signed parameter messages, rate-limited by state machine rules |
| Epoch clock (tempo) | block number | DAA score / chain-block score intervals on the selected-parent chain |

## Key asymmetries to address in the paper

1. **No execution → consensus on state must come from determinism, not from the chain.**
   Kaspa gives total order of payload txs (VSPC accepted-tx ordering); the DWM state
   machine must be a pure function of that sequence. Disagreement between indexers is a
   software bug, not a consensus failure — same trust model as Ordinals/KRC-20 indexers.
   Mitigation: periodic state-root checkpoints anchored on-chain by staked parties.

2. **No minting → the emissions question is THE economic design decision.**
   Bittensor pays for work with inflation. Kaspa's emission goes to miners of Kaspa.
   Options: buyer-funded (marketplace fees stream to workers — "real revenue" framing),
   overlay token emissions, or hybrid. Demand-driven framing is a differentiator, not
   just a limitation.

3. **Pruning → the chain forgets.** Kaspa prunes at ~30 h (1,080,000 blocks); finality 12 h.
   Overlay state must be reconstructible from genesis via archival nodes or via
   checkpoint + recent window. Whitepaper needs an explicit data-availability story.

4. **10 BPS / fast confirmation is the upside.** Weight commits, endpoint updates,
   micro-settlements land in seconds. Enables higher-frequency epochs and streaming
   payment settlement that Substrate's 12s blocks can't do.

5. **PoA → PoW upgrade of the trust story.** Subtensor is permissioned at the base.
   Anchoring to Kaspa makes the coordination layer's history secured by open PoW.
