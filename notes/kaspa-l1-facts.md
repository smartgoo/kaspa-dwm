# Kaspa L1 grounded facts (rusty-kaspa @ master, post-Toccata, verified 2026-07-28)

Source: exploration of ../rusty-kaspa (v2.0.1+, Toccata/KIP-16/17/20/21 active on
mainnet since ~2026-06-30).

## Headline capabilities relevant to KaspaDWM

1. **User lanes (subnetworks).** TxV1 allows non-native `subnetwork_id` (20 bytes;
   namespace form = 4-byte ns + 16 zero bytes). Claim one lane per protocol (or per
   marketplace).
2. **KIP-21 sequencing commitment.** Header field `accepted_id_merkle_root` now holds
   `seq_commit`: a recursive commitment folding every accepted tx, per lane, in
   canonical order, into a per-lane hash chain + SMT over lanes. Overlay ordering is
   consensus-committed — indexers are verifiable, not trusted.
   - `GetSeqCommitLaneProof(block_hash, lane_key)` → self-contained light-client
     witness of a lane's tip at block B.
   - `OpChainblockSeqCommit (0xd4)`: script can access seq_commit of any selected-
     chain block within finality depth (12 h).
   - Lane inactivity window = finality depth (12 h): post ≥1 tx/lane/12h to keep the
     hash chain contiguous, else re-anchor.
3. **Payload: unrestricted for regular txs.** No consensus or standardness size rule;
   bounded only by mass. ~250 KB max per tx (transient mass binds). Committed in txid,
   covered by signatures, lane-bound. Readable in script via OpTxPayloadSubstr/Len.
4. **Covenants.** `CovenantBinding{authorizing_input, covenant_id}` on outputs;
   covenant_id = lineage id from genesis outpoint. Full introspection opcode suite
   (amounts, spks, payload, lane id, other covenant members). Persistent stateful
   on-chain objects → registries/staking vaults can be script-enforced, not
   convention-only.
5. **ZK precompiles.** `OpZkPrecompile (0xa6)`: Groth16 and RISC Zero succinct
   receipts verified in script. `kaspa-seq-commit` crate is no_std (compiles into ZK
   guests). → can prove correct overlay execution (e.g., epoch math) against the
   consensus-committed lane sequence, verified on L1.
6. **Oracle/attestation ops.** OpCheckSigFromStack (0xd7 Schnorr, 0xd8 ECDSA) =
   arbitrary-message sig verification in script — NOTE: raw 32-byte digest, no
   domain separation (see `kaspa-covenant-facts.md`). OpCat/OpSubstr/mul/div
   re-enabled. Blake3 added.
7. **Timelocks.** OP_CHECKLOCKTIMEVERIFY (DAA score or ms timestamp) +
   OP_CHECKSEQUENCEVERIFY (relative). → stake lockups, unbonding periods in script.

## Key constants (mainnet, 10 BPS)

| Item | Value |
|---|---|
| Block rate | 10 BPS (100 ms target) |
| GHOSTDAG K / mergeset limit | 124 / 248 |
| Finality depth | 432,000 blocks ≈ 12 h |
| Pruning depth | 1,080,000 blocks ≈ 30 h |
| Coinbase maturity | 1,000 blocks ≈ 100 s |
| Precision | 1 KAS = 1e8 sompi |
| Min relay fee | 100 sompi/gram → ~0.002 KAS for simple tx |
| Payload cost | 1 gram/byte compute, 4 grams/byte transient |
| Block data budget | 250 KB/block → 2.5 MB/s overlay bandwidth |
| Standard tx throughput ceiling | ~2,450 TPS (compute-bound) |
| Lanes per block | 50 distinct lanes max ("500 lane-updates/s") |
| Max sig script len | 250 KB (raised for STARK proofs) |
| Tx malleability | none — payload in txid; sighash commits lane+gas+payload |
| Sighash flags | ALL/NONE/SINGLE ± ANYONECANPAY (SINGLE|ACP → offer/bounty patterns) |

## Ordering (canonical total order — trustless)

For each selected-parent-chain block (ascending): mergeset iterated as
[selected_parent, then blocks by ascending (blue_work, hash)]; within each block, txs
by index_within_block, accepted only. `global_merge_idx` per chain block is hashed
into the header (KIP-21). Post-Toccata rule: parents[0] == selected parent, so light
clients can walk the chain by first parent without GHOSTDAG.

## Indexer requirements

- Subscribe `VirtualChainChanged`; use **GetVirtualChainFromBlockV2** (returns full tx
  bodies incl. payloads with acceptance, verbosity levels; batch ~2,480 blocks).
- Reorgs surface as removed_chain_block_hashes — state machine must support rollback
  to finality depth.
- Pruning: non-archival nodes keep ~30 h. Indexer must run `kaspad --archival`
  (~10–20 GB/month) or persist acceptance data itself.

## Micropayment reality check

- No dust rule, but KIP-9 storage mass makes many tiny UTXOs uneconomic
  (output of 0.01 KAS → 1e6 storage mass > 500k block limit). **Settle in aggregate;
  don't pay per-microtask on-chain.** Payment channels / batched epoch settlement.

## Cost calibration for protocol messages

- ~317-byte 1-in/2-out tx ≈ 2,037 grams → min fee ~0.002 KAS.
- A weights commitment tx with, say, 512-byte payload ≈ (317+512) bytes → ~2,900
  grams compute, transient 2×829=1,658 → fee ≈ 0.003 KAS. Cheap enough for per-epoch
  per-evaluator posting.
