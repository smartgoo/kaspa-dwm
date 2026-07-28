# Bittensor: architecture and ecosystem overview

Notes compiled 28 July 2026. Reflects the network as of mid-2026 (post-dTAO, post-first-halving).

---

## 1. What Bittensor is

A blockchain-coordinated marketplace for machine-intelligence work. Participants contribute
compute, models, or data and are paid in TAO according to how useful other participants judge
their output to be.

The network is divided into **subnets**, each a focused market for one kind of AI work: text
generation, inference serving, data collection, storage, verification, image tooling, code
generation, financial signals, drug discovery, genomics. As of April 2026 there were 128 active
subnets, with a planned expansion to 256.

Notable production examples:

| Subnet | Name | Purpose |
|---|---|---|
| SN3 | Templar | Decentralised large-model training (trained a 72B model) |
| SN4 | Targon | Deterministic verification, multimodal |
| SN19 | Nineteen / Corcel | Low-latency inference, image generation |
| SN34 | BitMind | Deepfake / AI-content detection |
| SN56 | Gradients | Distributed model training |
| SN64 | Chutes | Serverless inference (largest by revenue and market cap) |

### Token layer

TAO is the base token, used for staking, registration, and as the settlement currency.

**Dynamic TAO (dTAO)**, live since February 2025, replaced validator-council allocation of
emissions with a market mechanism. Every subnet now has its own **alpha token** and its own
liquidity pool. A subnet's share of network emissions is proportional to its EMA alpha price
relative to all other emission-enabled subnets — the market, not a council, decides which
subnets get funded.

---

## 2. The end-user picture

A subnet is not something you connect to directly. Validators act as the gateway.

```
you -> app / API -> validator -> miners
```

Access patterns in practice:

- **Ordinary API key + HTTP endpoint.** Corcel (SN19) exposes an OpenAI-compatible API with
  pay-as-you-go pricing — a drop-in swap for a centralised provider.
- **Web UI.** Chutes offers both an API and a web interface over its GPU miner backend.
- **Invisibly, via an aggregator.** Chutes is a provider on OpenRouter; you can consume subnet
  output without ever touching Bittensor concepts.

You do not need to stake, mine, or hold alpha tokens to *use* the services. Some gateways want a
Bittensor wallet (Chutes authenticates via hotkey signature); others take fiat and hide the crypto
entirely.

**Lowest-friction things to try:** BitMind's free web detector, browser extension, or mobile app;
the Corcel subnet playground; Chutes selected as a backend through OpenRouter.

Caveats: subnet apps churn hard, so 2025-era writeups often point at dead projects. Avoid
connecting or funding a wallet just to evaluate.

---

## 3. Architecture

### The core split

**The blockchain never does the AI work.** It records who exists, who is reachable, whose
opinion counts, and who gets paid. All computation happens off-chain.

```
OFF-CHAIN                      ON-CHAIN (subtensor)
  end user / app                 metagraph + stake
        |                              |
     validator  ---- weights ---->  Yuma consensus
        |                              |
      miners    <---- emissions ----   |
```

### The chain layer

Subtensor is a Substrate-based chain running **Proof of Authority**, with block validation by
nodes under Opentensor Foundation control. Worth noting: the base layer is permissioned, not
trustless.

It stores the **metagraph** — per-subnet state covering every participant's UID, stake, weights,
trust, incentive, dividends, and bonds.

### Participants

Miners and validators both register to UIDs; there is no separate UID class. Differences:

- A validator needs a **vPermit** to participate in validation.
- Slots are finite; poor performers are pruned and deregistered.
- The subnet owner's hotkey has permanent immunity from deregistration.

Keys are split: **coldkey** holds funds (kept offline), **hotkey** does operational signing. Any
coldkey may stake to any hotkey — this is the delegation mechanism.

### Yuma Consensus

Each epoch, validators submit weight vectors scoring every miner. Yuma:

1. computes a stake-weighted median benchmark
2. clips outlier weights
3. allocates miner emissions proportional to the clipped aggregate
4. pays validators via exponentially smoothed **bonds** that penalise deviation from consensus

Resists collusion up to 50% of validator stake. The bonds mechanism rewards backing a good miner
*before* consensus catches up — an incentive to evaluate rather than copy.

Newer subnets can enable **Yuma3**, which uses fixed-point bond computation with per-pair scaling
and computes dividends as the row-sum of bonds x incentive, scaled by each validator's active stake.

### Emissions

Two stages:

1. **Injection** — every block, TAO is minted and split across subnets in proportion to each
   subnet's EMA alpha price; liquidity flows into subnet pools.
2. **Distribution** — every tempo (default ~360 blocks, owner-configurable), accumulated alpha is
   distributed via Yuma Consensus.

Split: **41% miners / 41% validators / 18% subnet owner.**

---

## 4. What a validator does each epoch

Two clocks: the chain's epoch fires once per tempo, but the validator's query loop runs
continuously and much faster, accumulating evidence across many rounds.

1. **Sync the metagraph** — pull UIDs, stake, permits; discard scores for pruned-and-reissued UIDs.
2. **Generate challenges** — synthetic tasks per the subnet's incentive mechanism, sometimes reusing
   real traffic.
3. **Query miners** — usually a random subset per round so miners can't predict testing.
4. **Score** — subnet-specific rubric. Entirely off-chain, entirely the designer's choice.
5. **Update a moving average** — so one lucky round doesn't swing emissions.
6. **Submit weights** — normalise the EMA and call `set_weights`. With commit-reveal enabled,
   weights are Drand time-lock encrypted and auto-decrypt after N tempos.
7. **Serve organic traffic** — the gateway role end users actually touch.

Then the chain writes consensus, incentive, dividends, validator trust, bonds, and permits back to
state; combined emission determines deregistration order.

**Obligation:** a validator that hasn't set weights within `activity_cutoff` is treated as offline.
Idling is exclusion, not neutrality.

### The weight-copying problem

Steps 2–5 are expensive; step 6 is cheap. Because Yuma rewards alignment with the stake-weighted
median, a copier can predict consensus better than any honest validator who holds a genuine
minority view — so **optimised copiers earn higher dividends per stake than honest validators.**

The protocol's own reward function pays more for free-riding than for the work it is buying.

Mitigations (both opt-in owner hyperparameters, both raise the cost rather than eliminating it):

- **Commit-reveal** — hides weights until stale, forcing copiers onto outdated data.
- **Liquid alpha** — slows how fast copiers can adjust weights.

---

## 5. What actually gets submitted on-chain

Only scores. Never the work.

The extrinsic is `SubtensorModule.set_weights` with four parameters:

```
dests        # the UIDs being scored
weights      # the values, u16-normalised so max = 65535
netuid       # which subnet
version_key  # validator software compatibility
```

Sparse — only UIDs you're scoring. Under commit-reveal, the same payload goes up as encrypted
bytes plus a Drand reveal round.

The miner's actual output — generated text, images, trades, model checkpoints — travels from miner
to validator over the network and is then served to a user or discarded. **No hash, no receipt, no
commitment lands on chain.**

### Why this is the whole design

That uniform vector is the narrow waist that lets radically different subnets share one blockchain.
Each subnet is unique and runs independent participants, but the interface to the chain and the use
of Yuma Consensus is common across all of them.

The chain has no idea whether netuid 64 is doing LLM inference or netuid 8 is scoring trading
signals. It sees `[(3, 32767), (17, 16383), ...]` in both cases and runs identical maths. All
domain logic lives in the off-chain codebase the subnet owner wrote.

### The consequence

Because no work reaches the chain, **the chain cannot verify that a score was earned.** It cannot
distinguish an honest evaluation from a fabricated one, or from a validator that queried nobody.

Yuma substitutes *agreement* for *verification*: if you can't check the answer, check whether the
graders agree, and punish those who don't. This is a reasonable engineering trade and also the
direct origin of weight copying — a mechanism that rewards agreement gets gamed by whoever finds
the cheapest route to agreeing.

Some subnets bolt on real verification (Targon's deterministic verification; subnets doing verified
inference with cryptographic proof the paid-for model actually ran, without trusted hardware). But
that is each subnet solving it in its own off-chain code. The base protocol offers nothing.

---

## 6. What the chain is actually for

Not merely scoring and emissions. Four other load-bearing jobs:

- **Identity / Sybil resistance.** UID slots are finite and cost real money — registration is via
  burned TAO at a dynamic cost, or proof-of-work. Disable both and the subnet stops receiving
  emissions. The cost has to be on-chain because it has to be publicly verifiable.
- **Discovery.** Miners publish their network address on-chain via `serve_axon` (ip, port, ip_type,
  protocol). The metagraph is the service registry — without it a validator wouldn't know where to
  send a query. There is no off-chain directory.
- **Stake weighting.** Whose scores count and by how much. Yuma's median is stake-weighted, so the
  chain's ledger is a direct input to the consensus maths.
- **Parameters.** Tempo, immunity period, commit-reveal, liquid alpha bounds, mechanism emission
  splits — all on-chain hyperparameters, rate-limited by a cooldown.

**Framing:** the chain is the coordination and settlement layer; the subnet is the workload. Roughly
a market exchange versus the goods traded — the exchange never touches the goods, but it isn't
merely a payment rail either, since membership, addressing, and voting power all live there.

---

## 7. What a subnet creator does

Four fairly different jobs.

### Design the incentive mechanism

The actual intellectual work. Pick a commodity whose quality is machine-checkable at reasonable
cost and hard to game. The owner is responsible for handling every vector miners or validators might
use to subvert the subnet.

Underrated constraint: **scoring must be reproducible across independent validators.** If validator A
scores 10 and validator B scores 0 for the same work, Yuma fails and the subnet destabilises. Genuinely
subjective commodities are therefore hard to build on — not because the AI can't do them, but because
the consensus layer needs graders to converge.

### Ship and maintain two codebases

Owners provide base miner and validator code. Everyone in the subnet runs it. This makes you a
maintainer with an adversarial user base, half of whom are probing your scoring for exploits —
which is the intended behaviour.

### Buy and hold the slot

Registration requires recycled TAO. The burn cost is dynamic: it decays gradually and doubles each
time a subnet is created. It requires the primary coldkey — losing the coldkey with ownership
rights is catastrophic. After registration, emissions are off for at least 7 days for testing.

Slots are capped (128, expanding to 256) and contested. Creating a subnet isn't enough; you must
outperform competitors to avoid being pruned.

### Operate the economy

Ongoing hyperparameter tuning, recruiting miners and staked validators, and — because dTAO ties your
emissions to your alpha token's market price — a structurally unavoidable promotional and
investor-relations role.

**Pay:** 18% of subnet emissions. **Wrinkle:** ownership does not grant a vote. You must meet the same
validation requirements as anyone else to set weights in your own subnet; one workaround is asking a
root-network validator to parent your hotkey as a childkey.

---

## 8. Open questions and honest caveats

- **PoA base layer.** Block production is permissioned under the Opentensor Foundation. The
  decentralisation claim applies to the market inside subnets, not the chain beneath them.
- **Gateway centralisation.** At the point of actual consumption you depend on one validator
  operator. The decentralisation is largely invisible — and largely irrelevant — to the end user.
- **Agreement is not correctness.** Yuma enforces consensus among graders, not truth. A subnet whose
  incentive mechanism rewards a bad proxy will converge confidently on the wrong behaviour.
- **Verification gap.** Nothing in the base protocol proves work was done. Every solution is
  subnet-local and optional.
- **Speculation share.** A large fraction of network activity is people buying and staking alpha
  tokens as bets. Whether the AI services genuinely compete with centralised providers on quality
  and price is still contested.
- **Revenue claims need scrutiny.** Reported throughput figures have diverged sharply from
  independently observable data (e.g. Chutes' self-reported ~160B tokens/day in March 2026 against
  OpenRouter provider data averaging 8–12B/day over the same period). Treat single-source ARR and
  usage numbers with caution.

---

## Reference links

- Official docs — https://docs.learnbittensor.org
- Block explorer / subnet data — https://taostats.io
- Ecosystem gateway — https://tao.app
- Subnet listings — https://bittensor.ai/subnets
- Critical empirical analysis (arXiv) — https://arxiv.org/pdf/2507.02951