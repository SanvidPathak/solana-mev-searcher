# Solana MEV Searcher

![Rust](https://img.shields.io/badge/Rust-2021-orange)
![Solana](https://img.shields.io/badge/Solana-mainnet-14F195)
![Routing](https://img.shields.io/badge/routing-OFA%20%2B%20shreds-0ca678)
![Strategy](https://img.shields.io/badge/arbitrage%20%2B%20backrun-no%20sandwiching-blue)
![Status](https://img.shields.io/badge/status-research-lightgrey)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-project%20write--up-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/feed/update/urn:li:activity:7531237862915346432/)

A low-latency, cross-DEX **arbitrage searcher for Solana**, built in **Rust**. Two routes
feed one engine: **orderflow auctions (OFA)**, where position is won by a bid instead of a
speed race, and, as the **current focus, raw shreds**, read while a block is still being
produced. The engine works out what a trade does to the pools it touches by **running the
venues' own programs locally**, prices routes with **exact, on-chain-equivalent quoters**,
and builds **revert-protected, flashloan-capable** transactions. **Backruns and plain
arbitrage only: no front-running, no sandwiching.**

This repository is the **public architecture overview**. It shows the systems engineering;
the strategy core and all tuning parameters are **deliberately left out** (see
[below](#deliberately-omitted)). Independent research infrastructure; **no profit, revenue,
or landing-rate figures are claimed**.

## What it does

1. **Sees** trades early: from shreds before the block is complete, or as orders offered in an auction.
2. **Predicts** the state each trade leaves behind, by executing it over live account state.
3. **Searches** the pools that moved for routes that end with more than they started with.
4. **Builds** one atomic transaction that either makes its minimum or fails, and runs it whole in the local SVM before sending.
5. **Sends** it by the route that suits the builder of the next block, or as a bid in the auction.
6. **Confirms** the result on chain, by signature, and feeds it back into the risk limits.

## Architecture

Six subsystems, from order intake to confirmed P&L. The **low-level design** (ingestion,
detection and execution internals) is in **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)**.

```mermaid
flowchart TB
  subgraph SRC["① Order &amp; Market Sources"]
    OFA["Orderflow auction (OFA)<br/>order intake"]
    SH["Shred feeds, merged<br/>raw Turbine packets"]
    GY["Account stream<br/>Geyser gRPC · WebSocket fallback"]
  end
  subgraph ING["② Ingestion &amp; Live State"]
    FEC["Shred decoder<br/>Reed–Solomon recovery"]
    MUX["Multiplexer<br/>dedup · per-account order · coverage"]
    PG["Live state<br/>pools · vaults · reserves"]
    DS["Deep-state cache<br/>exact tick / bin arrays"]
  end
  subgraph DET["③ Opportunity Engine"]
    SVM["Local execution<br/>venues' own programs, in-process SVM"]
    SRCH["Pair &amp; multi-hop search"]
    QQ["Exact quoters<br/>CLMM / DLMM, on-chain-equivalent"]
    SC{{"Strategy core<br/>(abstracted)"}}
    BR["Revert-protected<br/>transaction build"]
  end
  subgraph EXE["④ Execution"]
    LC["Leader clock &amp; schedule<br/>who builds the next block"]
    SEND["Builder-aware send<br/>bundles · multi-region"]
    BID["OFA bid<br/>position won in the auction"]
  end
  CB["⑤ Risk &amp; safety<br/>breakers · P&amp;L limits · kill switch"]
  MEAS["⑥ Measurement · offline<br/>replay · census · race audit"]

  SH --> FEC
  GY --> MUX --> PG --> DS
  FEC ==>|pending trade| SVM
  OFA -->|auctioned order| SVM
  PG -->|state before| SVM
  SVM ==>|state after| SRCH
  PG --> SRCH
  DS --> QQ
  SRCH --> SC
  QQ --> SC
  SC --> BR
  BR ==> SEND
  BR --> BID
  LC --> SEND

  CB -. gates .-> EXE
  EXE -. outcomes .-> CB
  EXE -. records .-> MEAS
  MEAS -. calibrates .-> DET

  classDef src fill:#e8eefc,stroke:#3b5bdb,color:#0b1b4d;
  classDef ing fill:#e7f5ff,stroke:#1c7ed6,color:#062a4d;
  classDef det fill:#e9f7ef,stroke:#2f9e44,color:#0b2e1a;
  classDef prim fill:#e6fcf5,stroke:#0ca678,color:#063b2e,stroke-width:2px;
  classDef abs fill:#f3f0ff,stroke:#7048e8,color:#1f1033;
  classDef meta fill:#fff4e6,stroke:#e8590c,color:#3d1a05;
  class OFA,SH,GY src;
  class FEC,MUX,PG,DS ing;
  class SVM,SEND prim;
  class SRCH,QQ,BR,LC,BID det;
  class SC abs;
  class CB,MEAS meta;
```

The bold path is the one that matters for speed: a trade seen in shreds is executed locally,
and the search starts from the state it will leave, without waiting for that state to arrive
on an account stream. The orderflow-auction route enters the same engine: an auctioned order
is a pending trade like any other, and the resulting backrun goes out as a **bid**, where
latency matters far less.

## On-chain correctness

- **The venue's own code is the reference.** In the shred-search engine, trades and candidate routes run through the deployed on-chain programs inside a local SVM, so a venue's rules, fees and rounding come from its program rather than from a re-implementation.
- **Exact CLMM/DLMM quoters** for the hot path: ports of the Orca Whirlpool and Meteora DLMM swap loops (tick- and bin-array traversal, adaptive and variable fees, oracle-aware), checked against Orca's own core library and against mainnet simulations of the same swap on the same state.
- A leg that can't be quoted exactly is **dropped, never approximated**: there is no x·y=k fallback on a concentrated-liquidity pool. This is how phantom profit is engineered out.
- Zero-copy decoders; byte layouts pinned to canonical IDLs and cross-checked against real mainnet account dumps and a golden-fixture corpus.

## Low-latency architecture

- **Merged shred feeds:** shreds from more than one source are combined, and the first copy of each is used, so a block fills in as early as any feed allows and one feed's gaps are filled by another.
- **Early decoding:** a transaction is read as soon as its bytes are contiguous, and missing shreds are rebuilt from erasure codes instead of being waited for.
- **Small critical sections:** a sharded concurrent price graph with copy-on-write pool states, strict per-account ordering, bounded back-pressured channels, and a single sequential update consumer. Readers keep an unchanged snapshot while writers move on.
- **Tiered detection:** a pair scan on the pair that changed, plus a periodic negative-cycle search run off-thread, with per-pair memoization and a pruning rule that is proven not to drop routes.
- **Frankfurt co-location**, warm connections, and send timing aware of the leader and the slot boundary.
- Every pipeline stage is instrumented with **p50 / p90 / p99 latency percentiles**.

## Transactions & execution

- **Builder-aware sending.** Solana blocks are now assembled by several competing builders and schedulers that rank transactions by different rules. The sender works out who will build the next block and chooses the route, timing and payment form accordingly.
- **Legacy, v0 + lookup tables, and hand-encoded v1 (SIMD-0385)** transactions, with the v1 encoder golden-tested against real mainnet transactions; self-managed address-lookup tables; an account-budget bound computed before every build.
- **Flashloan-funded** (Kamino, MarginFi) with exact on-chain fee accounting.
- Compute limits sized from simulation, from recent measurements or from a cost model; **atomic bundles** guarded by an on-chain minimum-profit check, so a missed opportunity is dropped rather than executed at a loss.

## Robustness & safety

- **Fail-closed:** landing is confirmed by on-chain signature, submission pauses if the chain can't be read, stale or lagging data blocks sending, and lost subscriptions trigger targeted repair reads.
- **Safety rails:** per-DEX and global circuit breakers, a kill switch, and hourly, daily and lifetime realized-P&L loss limits that survive restarts.
- Secrets are kept out of logs, captures and error text by central redaction; overflow-checked arithmetic on money paths; typed, classified error handling.

## Engineering discipline

- **Deterministic capture and replay.** The production pipeline replays a recorded mainnet stream *byte-identically per build*, so a change can be compared offline against real data.
- **Pre-registered measurement.** Pass bars are written down and frozen before the data is read, and failed results are recorded like passed ones.
- **Explaining the misses.** Offline tools rebuild who won each opportunity, how they paid and where they sat in the block, and compare that with what this system found.
- **Two clocks.** How far each shred feed runs behind the leader is measured against the leader's own block timestamps, and our own time from reading a trade to sending is measured stage by stage, so each delay is known and can be worked on separately.
- **Small, capped live tests**, each approved separately with a fixed loss limit.

## Supported venues & integrations

| Layer | Integrations |
|---|---|
| Order flow | Orderflow-auction intake (record-only client); shred-reactive detection as the current focus |
| Market data | Raw Turbine shreds from more than one feed, Geyser gRPC, WebSocket RPC (fallback) |
| DEX venues, native quoters | Raydium AMM v4, Orca Whirlpool, Meteora DLMM, Pump / PumpSwap; Meteora DAMM v2 (built, off) |
| DEX venues, local execution | Further venues, through their own on-chain programs |
| Landing | Jito bundles across regions; other builders' bundle routes and direct sends; OFA bid (designed) |
| Capital | Kamino flashloans, MarginFi flashloans |
| Transactions | Legacy, v0 + address lookup tables, v1 (SIMD-0385) |

## Performance

Measured in live operation on mainnet, not in a benchmark harness: one 49-minute run on 30
December 2026, with two shred feeds merged, on a single 8-core rented server in Frankfurt.

| What was measured | Result |
|---|---|
| Blocks received complete | **99.7%** of about 13,800 |
| Last part of a nearby leader's block here, after the leader's own timestamp | **7.6 ms** median, 14.6 ms slowest tenth (4,577 blocks) |
| Executing a block's transaction locally, in the SVM | **0.26 ms** median (5.1 million) |
| Pricing a market by running its own on-chain program | **0.22 ms** median, 0.48 ms slowest hundredth (19.2 million) |
| Sizing a loop and testing its finished transaction whole, before sending | **0.9 ms** median (222,000) |
| Program executions, sustained | about **8,000 a second** on five cores, roughly 60% busy |
| Local execution agrees with the chain on whether a trade moved a market | **98.5%** of 2.6 million |
| Markets watched | about **40,000**, in 31,500 pools across more than 50 venues |
| Trading loops evaluated | about **3.0 million** in the 49 minutes |

These describe the software, not trading results: no landing rate or profit is claimed.

## Progress in December 2026

**The shred route holds up under real conditions.** In small, capped live tests it has won dozens of small arbitrages on mainnet, in competition with established searchers, while working within clear limits:

- one small rented server, with no stake behind it;
- shreds received through data providers, not directly from leaders;
- no access to the auctions that a large share of leaders now run, so it could compete for only part of the blocks.

The tests are small by design, and no landing rate or profitability is claimed. The next steps are aimed at those limits.

What changed in the engine:

- Shreds from more than one feed are merged, first copy first.
- Every finished transaction is executed whole in the local SVM before it is sent, because venues can pay or refuse differently when several trades share one transaction.
- Delay is now measured from the leader's block to our send, stage by stage, and that measurement decides what gets worked on next.

## Where each part stands

_As of 31 December 2026._

| Part | State |
|---|---|
| Live state, exact quoters, transaction builder, safety rails | Built and tested |
| Shred search with local execution | Research engine; in small, capped live tests, first arbitrages landed |
| Builder-aware sending | Research; in small, capped live tests |
| Meteora DAMM v2, PumpSwap multi-hop swaps | Built, switched off |
| Liquidation detector (Kamino klend + Scope) | Built, record-only, not running |
| Orderflow-auction route | Intake client built and measured, record-only; bidding not connected yet |

## Deliberately omitted

This is an architecture overview, not an alpha drop. These are **left out on purpose**:

- the **opportunity scoring and route-selection logic** (the "strategy core"),
- all **thresholds, sizing, bid/tip, and timing parameters**,
- the **specific market-structure edges** the searcher targets,
- private keys, endpoints, and operational configuration.

The hard parts of a competitive Solana searcher are **state correctness, exact pricing,
transaction encoding, and landing**, and those are what this repository documents.

## Status

Independent research and engineering project. _Source is private; a scoped technical
walkthrough is available to partners under NDA._ No profit, revenue, or landing-rate figures
are claimed here; the figures under Performance measure the software, not its results.

---

<sub>**Topics:** solana · mev · mev-bot · mev-searcher · arbitrage · backrun ·
orderflow-auction · ofa · shreds · turbine · svm · defi · jito · rust · dex · amm · clmm · dlmm · flashloan ·
trading-infrastructure · low-latency · raydium · orca · meteora</sub>
