# Architecture — Solana MEV Searcher

High-level design (HLD) and low-level design (LLD) for a low-latency **Solana MEV /
cross-DEX arbitrage** engine in **Rust**, fed by two routes: **orderflow auctions (OFA)** and,
as the current focus, **raw shreds**. The strategy core and all tuning parameters are **abstracted** on purpose (see
[Abstraction boundary](#abstraction-boundary)); everything shown is the systems engineering
that makes a **Solana searcher** correct and fast.

- [1. High-level design](#1-high-level-design)
- [2. Low-level design](#2-low-level-design)
  - [2.1 Ingestion &amp; live state](#21-ingestion--live-state)
  - [2.2 Shred search: executing the trade before it lands](#22-shred-search-executing-the-trade-before-it-lands)
  - [2.3 Native detection](#23-native-detection)
  - [2.4 Execution &amp; landing](#24-execution--landing)
  - [2.5 Measurement](#25-measurement)
- [3. What is running and what is not](#3-what-is-running-and-what-is-not)
- [Abstraction boundary](#abstraction-boundary)

---

## 1. High-level design

Six subsystems on one data path. Two feeds arrive with different strengths: **shreds** show
which transactions are in the block being produced, but not their effect; the **account
stream** shows exact state, but later. The engine combines them: it keeps exact state from
the account stream and **executes** each relevant shred transaction over it, so the search
starts from the state that trade will leave behind.

The **orderflow-auction** route shares all of this. An auctioned order is a pending trade that
arrives from an auction instead of from shreds; it is executed, searched and priced the same
way, and the backrun goes out as a bid, with position decided by the auction rather than by
arrival time.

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
    QQ["Exact quoters<br/>CLMM / DLMM"]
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

| # | Subsystem | Responsibility |
|---|---|---|
| ① | Order &amp; market sources | Orderflow-auction order intake; raw Turbine shreds, merged from more than one feed, for what is happening now; Geyser gRPC for exact account state, with WebSocket RPC as the fallback path. |
| ② | Ingestion &amp; state | Erasure recovery, dedup, strict per-account ordering, coverage and repair, into concurrent live state and an exact deep-state cache. |
| ③ | Opportunity engine | Local execution of pending trades, pairwise and multi-hop search, exact pricing, scoring by the abstracted strategy core, revert-protected build. |
| ④ | Execution | Works out who builds the next block and sends by the route, timing and payment form that builder's rules call for, or bids in the orderflow auction. |
| ⑤ | Risk &amp; safety | Pre- and post-send gates: breakers, realized-P&amp;L limits, persisted kill switch. |
| ⑥ | Measurement | Deterministic replay, market census, race and landing audits, latency analysis. |

---

## 2. Low-level design

### 2.1 Ingestion &amp; live state

The correctness-critical layer. The design rule is **never discard live data for being
late**: ordering is enforced per account, not by a global clock.

```mermaid
flowchart LR
  SH["UDP shreds<br/>feeds merged, first copy used"] --> FA["Erasure-set assembly<br/>32:32 Reed–Solomon<br/>checked against the set's Merkle root"]
  FA --> DEC["Transaction decode<br/>as bytes go contiguous"]
  DEC --> OUT["Pending trades<br/>to the shred search"]
  GR["gRPC updates<br/>account · slot"] --> REL["Relevance filter<br/>dataSize + discriminator"]
  REL --> DED["Dedup table<br/>content-hashed"]
  DED --> CONS["Single-writer consumer<br/>per-account ordering"]
  CONS --> UPS["Live-state upsert<br/>copy-on-write · sharded"]
  UPS --> COV["Coverage tracker<br/>first looks · repairs · backstop"]
  COV -->|gap detected| REP["Targeted re-reads<br/>lane-scheduled"]
  REP --> CONS
  GR --> CLK["Slot &amp; leader clock<br/>from block footers"]

  classDef hot fill:#e7f5ff,stroke:#1c7ed6,color:#062a4d;
  classDef edge fill:#fff4e6,stroke:#e8590c,color:#3d1a05;
  class FA,DEC,OUT,DED,CONS,UPS hot;
  class COV,REP,CLK edge;
```

**What's hard here:**

- Combining shred feeds so that each shred counts once, from whichever feed delivered it first, and one feed's losses are covered by another.
- Reading transactions out of a lossy packet feed early enough to matter: each one is decoded once its own bytes are contiguous, and any 32 of an erasure set's 64 shreds rebuild the missing ones.
- Handling slots that may carry more than one candidate block since Alpenglow, where an `(account, slot)` pair no longer names a single state. Updates are deduplicated by content, and a separate ledger flags accounts seen in more than one bank.
- Making sure a late arrival never overwrites newer state, without one global lock on the hot path.

### 2.2 Shred search: executing the trade before it lands

A shred transaction says what a trader asked for, not what it did. Instead of modelling every
venue, the shred-search engine runs the transaction through the **deployed programs
themselves** in an in-process SVM, over account state held current by the account stream.

```mermaid
flowchart LR
  TX["Pending trade<br/>from shreds or an auction"] --> KEY{Touches a<br/>known market?}
  KEY -->|no| SKIP["Skip"]
  KEY -->|yes| ST["Assemble its accounts<br/>from live state"]
  ST --> RUN["Execute locally<br/>venues' own programs"]
  RUN -->|fails| REC["Recorded<br/>with its cause"]
  RUN -->|succeeds| NEW["Pool states<br/>after the trade"]
  NEW --> CAND["Candidate routes<br/>through the pools that moved"]
  CAND --> SIZE["Size search<br/>over the same programs"]
  SIZE --> SC{{"Strategy scoring<br/>(abstracted)"}}
  SC --> OPP["Verified opportunity"]
  STR["Account stream<br/>real result"] -.->|reconcile| NEW

  classDef hot fill:#e6fcf5,stroke:#0ca678,color:#063b2e;
  classDef edge fill:#fff4e6,stroke:#e8590c,color:#3d1a05;
  classDef abs fill:#f3f0ff,stroke:#7048e8,color:#1f1033;
  class RUN,NEW,CAND,SIZE hot;
  class REC,STR edge;
  class SC abs;
```

**What's hard here:**

- **State:** one stale or missing account changes the answer, so every account a program reads has to be streamed, or known to be constant.
- **Order:** several trades can hit one pool in a slot, and each must be executed on the state the previous one left.
- **Speed:** execution, candidate selection and sizing share a budget of milliseconds, so work is split across cores and ordered by what is most likely to pay.
- **Whole-transaction test:** venues can charge or refuse differently when several trades share one transaction, so the finished transaction is executed once more, as a whole, before anything is sent.
- **Honesty:** a local result is only a prediction. It is reconciled with the state that arrives on the account stream, and mismatches are recorded with their cause.

The benefit is reach. A venue is supported once its accounts are understood; its pricing
doesn't have to be ported first.

### 2.3 Native detection

The main engine also detects on every relevant state change, with native quoters. The
expensive work sits behind cheap screens: a per-pair memo short-circuits unchanged pairs, a
prune discards hopeless pairs before any exact quote, and only survivors reach the
**on-chain-equivalent** quoters.

```mermaid
flowchart TB
  IN["State change"] --> MEMO{Pair memo<br/>unchanged?}
  MEMO -->|hit| RE["Re-emit last result"]
  MEMO -->|miss| SCR["Screen quote<br/>concave · per leg"]
  SCR --> PR{Prune<br/>hopeless?}
  PR -->|yes| DROP["Skip"]
  PR -->|no| SZ["Size search<br/>+ exact re-quote"]
  SZ --> EX["Exact deep quote<br/>DLMM bin walk /<br/>Orca tick-array loop"]
  EX --> BUD{Account-key<br/>budget ≤ 64?}
  BUD -->|no| DROP
  BUD -->|yes| NET["Net-SOL model<br/>fees · tip · flashloan · rent"]
  NET --> SC{{"Strategy scoring<br/>(abstracted)"}}
  SC --> OPP["Verified opportunity"]

  subgraph T2["Multi-hop · timer"]
    BFS["Layered negative-cycle search<br/>from WSOL + anchors"]
  end
  BFS --> BUD

  classDef det fill:#e9f7ef,stroke:#2f9e44,color:#0b2e1a;
  classDef abs fill:#f3f0ff,stroke:#7048e8,color:#1f1033;
  class SCR,SZ,EX,NET,BFS det;
  class SC abs;
```

**What's hard here:**

- The quoters are full ports of the DEX programs' swap math (tick arrays, bin arrays, adaptive fees, oracle timing), so that a route quoted as profitable is profitable when executed on the same state.
- The prune must be sound. It is only valid while every screen is concave and non-decreasing; otherwise it would silently drop real routes. A sample of pruned pairs is searched anyway as a standing self-check.
- The account-key budget bounds the compiled transaction's unique keys *before* building, so no work goes into a route that can't fit in one transaction.

### 2.4 Execution &amp; landing

From verified opportunity to confirmed P&amp;L. Gated twice (before building, and again right
before the irreversible send), confirmed by **signature**, and every outcome classified so
the breakers and limits see the truth.

```mermaid
flowchart TB
  OPP["Verified opportunity"] --> G1{Pre-submit gate<br/>age · breakers · pause · in flight}
  G1 -->|block| STOP["Refuse"]
  G1 -->|pass| VER["Route re-verify<br/>on current state"]
  VER --> BLD["Build transaction<br/>floors · on-chain profit guard<br/>legacy / v0 + tables / v1"]
  BLD --> CU["Compute sizing<br/>simulated · measured · modelled"]
  CU --> SIM{Simulate<br/>before submit?}
  SIM -->|fail| CL["Error classifier<br/>market moved vs our fault"]
  SIM -->|clean| G2{Gate again}
  G2 -->|auctioned order| BID["OFA bid<br/>position won in the auction"]
  BID --> CFM
  G2 -->|pass| WHO["Who builds the next block?<br/>leader clock · schedule · builder"]
  WHO --> BUN["Bundle routes<br/>a miss is dropped, not executed"]
  WHO --> DIR["Direct routes<br/>separate paid-failure budget"]
  BUN --> CFM["Landing by signature<br/>confirmed on chain"]
  DIR --> CFM
  CFM --> PNL["Realized P&amp;L<br/>native + WSOL delta"]
  PNL --> LIM["P&amp;L limits · kill switch"]
  CL --> BRK["Circuit breakers"]

  classDef exe fill:#fff4e6,stroke:#e8590c,color:#3d1a05;
  classDef saf fill:#ffe9ec,stroke:#e03131,color:#4d0a12;
  classDef prim fill:#e6fcf5,stroke:#0ca678,color:#063b2e,stroke-width:2px;
  class VER,BLD,CU,DIR,BID,CFM,PNL exe;
  class WHO,BUN prim;
  class CL,BRK,LIM saf;
```

**What's hard here:**

- **Block building is plural.** Different leaders run different builders and schedulers. Some hold short auction rounds, some rank by payment per unit of compute, some mostly by arrival. The same transaction can be first at one leader and last at the next, so the route is chosen per leader.
- **Time to the boundary.** Sends are timed against a leader clock reconstructed from block footers, since a transaction that misses one leader's window lands in front of a different one.
- **Encoding.** Three transaction versions are supported. v1 (SIMD-0385) has no support in the SDK version used, so it is encoded by hand, with instruction indices kept stable so flashloan checks still pass.
- **Failing closed.** A landing or P&amp;L that can't be read pauses the engine instead of being guessed.

### 2.5 Measurement

Most of the engineering effort goes into knowing what is true.

- **Deterministic replay:** a recorded mainnet stream goes through the production pipeline and gives byte-identical output per build, so two versions can be compared on the same market.
- **Market census and race audit:** from full blocks, who took each arbitrage, what triggered it, how it paid and where it sat in the block, set against what this system saw at that moment.
- **Arrival analysis:** kernel-timestamped shreds, joined with the account stream and with block footers, separate network delay from our own. Each feed's delay is measured against the leader's own block timestamps, and our own time from reading a trade to sending it is measured stage by stage. The README's Performance section holds the latest figures.
- **Pre-registration:** pass bars are frozen before the data is read. A window that breaks its own rules is void, and a failed bar is recorded as failed.

---

## 3. What is running and what is not

_As of 31 December 2026._

| Part | State |
|---|---|
| Live state, exact quoters, transaction builder, safety rails | Built and tested |
| Shred search with local execution | Research engine; in small, capped live tests, first arbitrages landed |
| Builder-aware sending | Research; in small, capped live tests |
| Meteora DAMM v2 quoter and builder, PumpSwap multi-hop swaps | Built, switched off |
| Liquidation detector (Kamino klend + Scope) | Built, record-only, not running |
| Orderflow-auction route | Intake client built and measured, record-only; bidding not connected yet |

Shreds are the current focus. In small, capped live tests the route has won arbitrages on
mainnet against established searchers, despite one small rented server, no stake and no access
to the auctions many leaders now run. The orderflow-auction route is kept because it removes
the speed race altogether: the same engine serves it, and what remains is connecting the bid.

---

## Abstraction boundary

Everything above is the *mechanism*. The *policy* is intentionally not published:

- the **strategy core** (how opportunities are scored, ranked, and selected),
- **sizing, bid/tip, timing, and risk parameters**,
- the **specific market-structure edges** the engine targets,
- keys, endpoints, and deployment configuration.
