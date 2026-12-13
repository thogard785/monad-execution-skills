# Monad Execution Skills (HFT & Quant Trading Guide)

Use this guide when designing, writing, reviewing, optimizing, or debugging
smart contracts, execution pipelines, and node infrastructure for high-frequency
and quantitative trading on Monad.

Monad is EVM-compatible, but it is **not** Ethereum with a faster block time.
Many execution bugs, missed fills, and negative-EV leaks come from silently
importing Ethereum assumptions about block ordering, gas billing, storage
pricing, transaction propagation, RPC latency, and reorgs.

---

## 1. Quick Facts & Protocol Constants

| Property | Monad Mainnet Value | Trading Implication |
| --- | --- | --- |
| Chain ID | `143` | Never reuse Ethereum or testnet chain IDs or token addresses. |
| Native token | `MON` | Verify chain-specific wrapped-native (`WMON`) and protocol addresses. |
| Block time (vote pace) | `~300 ms` | Short block deadlines leave minimal compute and network budget; avoid slow polling loops. |
| Finality | `~600 ms` | Fast finality, but speculative heads can still reorg before finalization. |
| Max reorg depth | `2` blocks | Gate submissions on fork switches and pin recovery reads to a single block hash. |
| Per-transaction gas limit | `30,000,000` | Reverify after consensus upgrades; deployment gas can bind before byte-size limits. |
| Block gas limit | `150,000,000` | High capacity; inclusion floor tips are typically low (`1–2 gwei`) outside contention. |
| Max transactions per block | `3,750` | High throughput; standard RPC/WS log polling bottlenecks quickly. |
| Runtime code size limit | `128 KB` (`131,072` bytes) | Compile hot lookup tables and logic inline instead of cold storage mappings or extra linked libraries. |
| Init code size limit | `256 KB` | Watch the `30M` tx gas limit when deploying large contracts. |
| Minimum base fee | `100 MON-gwei` | Factor into minimum gas hurdle calculations. |
| Gas billing basis | Full submitted `gas_limit` | Unused gas is **not** refunded; `receipt.gasUsed` equals charged `gas_limit`. |
| Storage page size (MIP-8 / `MONAD_TEN`) | `128` consecutive slots (`4 KB`) | `page_index = slot >> 7`; warming one slot warms all 128 slots on that page. |
| Memory expansion | Linear, `8 MB` tx cap | No quadratic blowup, but exceeding `8 MB` peak memory reverts the frame. |
| Reserve balance | `10 MON` | Protects async execution; delegated (EIP-7702) EOAs revert if balance drops below `10 MON`. |
| Supported tx types | `0`, `1`, `2`, `4` | Type `3` (EIP-4844 blobs) is **not** supported. Prefer Type `2` (EIP-1559) for trading. |

Do not substitute Ethereum constants, gas models, access-list breakevens, or
polling assumptions unless explicitly verified against Monad mainnet.

---

## 2. How Monad Orders Transactions: PGAs vs. FastLane

Before tuning contracts, gas limits, or submission pipelines, you must understand
the **two distinct ordering mechanisms** on Monad: **Priority Gas Auctions
(PGAs)** and the **FastLane MEV Auction**.

### Priority Gas Auctions (PGAs)

By default, Monad validators order pending transactions by descending effective
priority fee per unit of gas (`maxPriorityFeePerGas`, or legacy `gasPrice` above
the base fee). This is a **Priority Gas Auction (PGA)**:

- Every **non-FastLane validator** orders its entire block via PGA.
- Every **FastLane validator** also uses PGA ordering for the remainder of its
  block after its top-of-block auction section (see below).
- Because Monad bills transactions on their **full `gas_limit`** (Section 3), a
  PGA on Monad is an **all-pay auction scaled by `gas_limit`**: your priority
  cost is `priority_fee * gas_limit`, paid whether your trade wins, gets
  front-run, or reverts.

### What FastLane Is

**FastLane** is a decentralized, on-chain MEV auction protocol native to Monad.
Unlike Ethereum's PBS relay ecosystem, FastLane requires **no centralized block
builders, no private relays, and no special private mempool**:

- Opt-in validators run a lightweight **FastLane sidecar** directly alongside
  their consensus client (`monad-bft`) over local IPC.
- Searchers submit normal Monad transactions (via `eth_sendRawTransaction`)
  targeting the canonical **FastLane Auction Handler** contract, typically
  calling `flashExecutionBid(...)`.
- The validator's sidecar inspects calldata to read the declared `bidAmount`
  (and optional backrun `txHashes`) without needing to simulate EVM execution,
  and places those auction calls at the **top of the block**, sorted highest bid
  first.
- During block execution, the Auction Handler invokes your searcher contract via
  a `fastLaneCall(...)` callback and enforces bid payment on-chain. When
  configured with `payBidOnFail = false`, the auction is **first-price and
  pay-on-settlement**: you pay the bid only if your trade succeeds (though
  Monad's base `gas_limit` fee is still all-pay).

| Dimension | Priority Gas Auction (PGA) | FastLane Auction |
| --- | --- | --- |
| Where it applies | Whole block on non-FastLane validators; post-auction remainder on FastLane validators | Top-of-block auction section on FastLane-enabled validators |
| Ordering key | `effectiveGasTip` (`MON-gwei / gas`) | Declared `bidAmount` (absolute `MON`) |
| Auction economics | **All-pay** on full `gas_limit` | **First-price, pay-on-settlement** (when `payBidOnFail = false`) |
| Cost on revert / outbid | Base gas **plus** `tip * gas_limit` | Base gas (`gas_limit * price_per_gas`) only |
| Effect of larger `gas_limit` | Linearly increases cost per gwei of priority | No effect on bid ordering (only increases base gas) |
| Recommended priority tip | Competitive PGA tip | Minimal inclusion floor (`1–2 gwei`) |

Do not classify all Monad blocks as FastLane blocks, and do not mix FastLane and
PGA auction observations into a single bidding model.

### FastLane Block Anatomy & The Last-8 ms Priority Cutoff

A critical execution quirk on Monad is that a FastLane validator does **not**
sort every `flashExecutionBid` transaction in its block by bid. Its block has a
strict two-section layout after Monad's index-`0` system transaction:

```text
Index 0        : Monad system transaction
Indices 1..k   : [ BID-ORDERED AUCTION SECTION ]
                   FastLane flashExecutionBid calls that finished the local
                   sidecar round trip in time, ordered highest bidAmount first
                   (respecting per-sender nonce order).
Indices k+1..N : [ PRIORITY-FEE-SORTED SECTION (PGA) ]
                   Everything else — plain transactions AND late-arriving
                   FastLane flashExecutionBid calls — ordered strictly by
                   effective priority fee.
```

**Why transactions landing in the last ~8 ms get priority-sorted instead of
FastLane-sorted:**

To enter the top-of-block bid-ordered section, a FastLane transaction must
complete an extra local loop inside the leader validator before block sealing:

1. Your transaction arrives at the leader's local txpool.
2. The leader passes pending auction calls to its colocated FastLane sidecar
   over local IPC.
3. The sidecar reads the declared `bidAmount` and returns the sort value back
   through the validator's txpool IPC intake.
4. Monad's txpool IPC intake server (`monad-eth-txpool-executor`, default
   compile-time `BATCH_TIMER_INTERVAL_MS = 8`, `MAX_BATCH_LEN = 128`) batches
   IPC intake on an **8 ms timer tick**.

Because of that sidecar round trip and the **8 ms IPC intake batching window**
inside the remote leader validator, the cutoff for the bid-ordered section
closes **earlier than the cutoff to be included in the block**:

- A FastLane transaction arriving in roughly the **last ~8 ms** of a FastLane
  validator's block-building window still gets included in the block, **but it
  lands behind the bid-ordered section in the PGA / priority-sorted section**.
- Once behind the section:
  1. Your declared FastLane `bidAmount` **orders nothing**. Your transaction is
     ordered purely by its priority tip (which on FastLane calls is normally
     just a minimal `1–2 gwei` floor).
  2. Every sorted auction rival ahead in the section **and** every plain
     transaction tipping above your floor executes before you.
  3. **Worst-case bleed:** If your callback still succeeds (for instance, on
     leftover liquidity), the on-chain Auction Handler **still charges 100% of
     your declared `bidAmount`**, even though the bid provided zero ordering.

Practical implications for HFT teams:

- **Account for the earlier FastLane cutoff:** FastLane submissions must reach
  the leader earlier than plain PGA submissions to clear the ~8 ms sidecar and
  IPC intake window.
- **Verify placement from finalized blocks, not receipts:** A transaction
  receipt confirms inclusion and status, never whether you were inside or behind
  the bid-ordered section. To verify placement, inspect the finalized block's
  transaction list: look for the contiguous run of `flashExecutionBid` calls
  starting at index `1` with non-increasing bids (allowing same-sender nonce
  dependencies), and confirm it is genuinely bid-sorted rather than coincidental
  PGA order by checking that at least one call in the run paid a strictly lower
  effective priority fee than a sender's first transaction behind it.
- **Audit validator sorting behavior empirically:** Leader schedule listings are
  a starting point, not an infallible guarantee. A validator listed as
  FastLane-enabled can temporarily stop sorting (e.g., sidecar offline) and fall
  back to pure PGA ordering, while an unlisted validator can run an active
  sidecar. Track observed block layouts so you do not send FastLane bids to
  validators that are not sorting them.

### Using FastLane `flashExecutionBid` Effectively

```solidity
flashExecutionBid(
    uint256 bidAmount,          // Bid in native MON wei; determines ordering in auction section
    bytes32[] txHashes,         // Target tx hashes to backrun; pass [bytes32(0)] for Top-of-Block (TOB)
    uint256 targetBlockNumber,  // Target/expiry block enforced by Auction Handler
    bool executeOnLoss,         // Whether handler still invokes searcher callback if outbid
    bool payBidOnFail,          // Whether bid is still charged if searcher callback fails/reverts
    address searcherToAddress,  // Your searcher contract implementing fastLaneCall(...)
    bytes searcherCallData      // Encoded payload forwarded to fastLaneCall(...)
)
```

Key guidelines:

- **Target the Auction Handler:** Always send the outer transaction to the
  canonical FastLane Auction Handler, never directly to your searcher contract,
  when participating in the auction.
- **Keep `payBidOnFail = false`** for conditional arbitrage and taking so a
  reverted execution costs only Monad gas, not the bid.
- **Keep priority tips minimal on FastLane calls:** Include only a small
  inclusion-floor tip (e.g., `1–2 gwei`). Inside the bid-ordered section, extra
  tip buys zero ordering.
- **Protect settlement on-chain:** Always enforce strict `minOut` or rate floors
  inside your callback so a stale or partially preempted execution reverts
  instead of paying 100% of your bid for a dust fill.
- **Set `targetBlockNumber` deliberately:** Targeting the exact `expectedBlock`
  prevents late-block execution when stale; adding `+1` block of slack is only
  safe if your on-chain rate floor strictly protects against stale fills.

---

## 3. Gas Accounting, Dynamic Fees & Tight Limit Sizing

### Full `gas_limit` Billing (No Unused-Gas Refund)

Because Monad executes asynchronously after consensus ordering, transactions pay
for their **declared `gas_limit`**, not EVM work consumed during execution:

```text
gas_paid = gas_limit * price_per_gas
```

Monad's `compute_gas_refund` returns `0`, and receipt construction sets
`receipt.gasUsed = tx.gas_limit - gas_refund` (see Category Labs'
[receipt construction](https://github.com/category-labs/monad/blob/fd0faba2537e18a57266c0dad84c31acb08e37fa/category/execution/ethereum/execute_transaction.cpp#L381-L420)
and
[Monad refunds](https://github.com/category-labs/monad/blob/fd0faba2537e18a57266c0dad84c31acb08e37fa/category/execution/monad/monad_transaction_gas.cpp#L22-L33)).

Consequently:

- `receipt.gasUsed * receipt.effectiveGasPrice` is the exact on-chain fee paid
  and **already charges the full submitted `gas_limit`**.
- `receipt.gasUsed` must **never** be interpreted as EVM work consumed. Use
  `debug_traceTransaction` or `debug_traceCall` to measure actual frame-level
  gas consumption and calibrate future gas limits.
- Every unused unit of `gas_limit` is burned on both successful trades and
  reverts.

### Dynamic Fees (Type 2) vs. Legacy (Type 0)

Always submit HFT transactions as **Type 2 (EIP-1559)** dynamic-fee
transactions:

```text
price_per_gas = min(base_fee_per_gas + max_priority_fee_per_gas, max_fee_per_gas)
```

Set `max_fee_per_gas` to cover base-fee compounding across the blocks between
signing and landing (plus late-block headroom) plus your priority tip. A legacy
(Type 0) transaction forces you to pad `gasPrice` directly for base-fee
movement—and on Monad you pay that entire padded `gasPrice * gas_limit` even
when the base fee does not rise.

### Tight Limit Sizing & PGA Leverage

- **Avoid flat safety multipliers (e.g., `1.5×`) and `eth_estimateGas`
  fallbacks.** Falling back to a huge gas limit after an estimation failure is
  directly expensive on Monad. Pre-model per-venue cold/warm base gas and
  volume-dependent marginal gas (ticks crossed, bitmap words traversed, resting
  orders matched) off the hot path so submissions set tight, explicit limits.
- **Account for the EVM `63/64` gas forwarding rule.** Every external call holds
  back `1/64` of remaining gas in the caller frame until return. Wrapping a call
  through the FastLane Auction Handler adds multiple call frames (typically ~4
  frames, plus proxy delegation), so inner execution logic can see ~10% less gas
  than the outer signed limit. Model forwarding multiplicatively
  (`needed / (63/64)^depth`), not as a tiny flat constant.
- **Gas efficiency directly drives PGA competitiveness.** In priority-sorted
  blocks, priority cost is `tip_per_gas * gas_limit`. A `6,000,000`-gas
  transaction pays **10× more per gwei of tip** than a `600,000`-gas direct
  swapper. Cutting your contract's required `gas_limit` lets the same dollar
  budget buy proportionally higher priority in PGAs.

Common mistakes:

- Treating `receipt.gasUsed == tx.gasLimit` or a large balance debit as proof of
  out-of-gas (early reverts still pay the full `gas_limit`).
- Relying on Ethereum-style storage clearing refunds to offset high limits.
- Sizing FastLane transactions from a bare local estimate without adding Auction
  Handler overhead and `63/64` frame forwarding.

---

## 4. Smart Contract Engineering For Monad HFT (MIP-8 & EVM Quirks)

### MIP-8 (`MONAD_TEN`) Page-ified Storage Pricing

Under **MIP-8** (activated in `MONAD_TEN`), Monad aligns EVM storage pricing
with 4 KB SSD disk pages. Storage slots are grouped into **pages of 128
consecutive 32-byte slots**:

```text
page_index = slot >> 7    // slots 0..127 = page 0, slots 128..255 = page 1, ...
```

The first access to **any** slot on a cold page loads and warms all 128 slots on
that page for the remainder of the transaction (unless rolled back by a revert).

| Operation / Access Type | Ethereum | Monad (MIP-8 / `MONAD_TEN`) | Notes |
| --- | ---: | ---: | --- |
| Cold account access | `2,600` | `10,100` | `BALANCE`, `EXTCODESIZE`, `EXTCODECOPY`, `EXTCODEHASH`, `CALL`, `CALLCODE`, `DELEGATECALL`, `STATICCALL`, `SELFDESTRUCT`. |
| Warm account access | `100` | `100` | Applies to any subsequent call/read to that account in surviving frames. |
| Cold storage read (`SLOAD`) | `2,100` / slot | `8,100` / **128-slot page** | `8,000` page load + `100` base. |
| Warm storage read (`SLOAD`) | `100` | `100` | **Any** slot in an already-loaded 128-slot page costs `100` gas (~98% cheaper). |
| `SSTORE` base | `100` | `100` | Charged on every `SSTORE`. |
| `SSTORE` cold page load | `2,100` / slot | `+8,000` / page | Paid once on first read or write to the page. |
| `SSTORE` page write | `+2,800` / slot | **`+2,800` / page** | Paid **once per page** on the first modifying `SSTORE`. Subsequent modified writes to other nonzero slots on the **same page** cost only **`100` gas** (not `2,900`). |
| `SSTORE` state growth (`0 -> nonzero`) | `+17,100` / slot (`20,000` warm total) | **`+17,000` per page high-water mark** | Charged only when net nonzero slot count on that page exceeds its prior tx high-water mark (`100` base + `8,000` load + `2,800` write + `17,000` growth = `27,900` cold first write). |
| EIP-2930 access list address | `2,400` | `2,400` | **Net saving: `7,600` gas** (`10,000 - 2,400`) per cold account actually accessed. |
| EIP-2930 access list storage key | `1,900` | `1,900` | **Net saving: `6,100` gas** (`8,000 - 1,900`) per cold 128-slot page (1 key warms the whole page). |

### How To Exploit MIP-8 In Trading Contracts

1. **Pack all hot contract state into Page 0 (slots `0..127`).**
   - One 128-slot page holds **4,096 bytes** of hot state—enough for global
     controls, packed prices, risk parameters, token configs, caps, and an
     internal inventory ledger.
   - Touching slot `1` warms slots `0..127` simultaneously: every remaining read
     costs `100` gas, and every remaining nonzero-to-nonzero write on Page 0
     costs **`100` gas** after the single `2,800`-gas page-write fee.
2. **Eliminate Solidity `mapping`s and dynamic arrays on the hot path.**
   - Solidity hashes mapping keys (`keccak256(key, baseSlot)`), scattering
     entries across random 256-bit slots. Every hot mapping lookup hits a
     **different cold MIP-8 page (`8,100` gas each)**.
   - Replace `mapping(address => Config)` with compact integer IDs (`0..N-1`)
     stored in fixed-size contiguous arrays (`uint256[K]`) inside Page 0, and
     resolve `address -> id` in bytecode.
3. **Pre-initialize hot pages with nonzero sentinel values.**
   - Writing `0 -> nonzero` incurs `17,000` gas of state growth and creates
     data-dependent gas variance—forcing you to pad `gas_limit` (which Monad
     bills in full even when unused).
   - Initialize every slot in your hot page to a nonzero sentinel (for example,
     reserving `1 << 255` as logical zero, or pairing full-width packed slots
     with a single zero-encoding bitmap slot). Logical clears write the sentinel
     instead of physical `0`, keeping every runtime update at deterministic
     nonzero-to-nonzero cost (`100` gas per extra slot on the page).
4. **Use Monad's `128 KB` bytecode limit to avoid cold accounts and cold pages.**
   - Store static registries (token addresses, vault pairs, approved searcher
     EOAs, fixed decimals/flags) directly in bytecode using `constant`,
     `immutable`, or compiled balanced `pure`/`view` decision trees instead of
     storage slots.
   - Keep hot execution and quoting logic **inline** in the main contract rather
     than splitting it across external linked libraries: each distinct external
     library `DELEGATECALL` costs `10,100` gas cold. Reserve linked libraries
     for cold admin, migration, and setup paths.
   - Test deployment gas against the `30M` per-tx limit; large contracts can hit
     deployment gas before reaching the `128 KB` runtime / `256 KB` init byte
     limits.
5. **Use EIP-2930 access lists with MIP-8 discipline.**
   - On Ethereum, EIP-2930 saves only `100–200` gas per item. On Monad, it saves
     **`7,600` gas per cold account** and **`6,100` gas per cold 128-slot
     page**.
   - Include **exactly one representative slot per MIP-8 page** you touch (e.g.,
     slot `1` for Page 0, plus the EIP-1967 implementation slot for a proxy).
     Never list multiple slots from the same 128-slot page—every extra key in an
     already-listed page wastes `1,900` gas for zero additional warming.
   - **Tradeoff:** EIP-2930 intrinsic gas is paid upfront even if a FastLane
     transaction skips execution (`executeOnLoss = false`) or reverts early.
     Only list accounts and pages reliably touched by the call.
6. **Preheat external venues in the parent frame before reverting probes.**
   - Adaptive executors often test live pool rates or retry smaller sizes via
     reverting self-calls (`try this.probeRoute(...)`). Under EIP-2929, a
     reverted inner frame **rolls back all account and page warmth** acquired
     inside it. On Monad, repeating cold probes burns `10,100` / `8,100`
     penalties on every attempt and inflates the billed `gas_limit`.
   - Before entering a reverting probe/retry loop, run lightweight non-reverting
     `STATICCALL` getters (with bounded gas) in the **surviving parent frame**
     to warm the pool contract, token contracts, custody/output balance slots,
     pool header (`slot0` / `getReserves` / `marketState`), and first tick
     bitmap word. Every subsequent probe and retry inherits those warm accounts
     and warm 128-slot pages, commonly cutting required `gas_limit` by
     `200,000–1,000,000+` gas on multi-attempt orderbook or split-route trades.
7. **Use transient storage (`TSTORE` / `TLOAD`) for all ephemeral execution state.**
   - Reentrancy guards (`ReentrancyGuardTransient`), callback context,
     cross-attempt accumulators, and per-transaction caches belong in transient
     storage (`100` gas, zero state growth, automatic cleanup).
8. **Avoid the `2,300`-gas stipend trap in `receive()` (especially `WMON.withdraw`).**
   - Because cold `SLOAD` costs `8,100` gas on Monad (`> 2,300`), **any contract
     whose `receive()` or `fallback()` touches a cold storage slot or makes an
     external call will revert when paid via Solidity `.transfer()` or
     `.send()`**—including production `WMON.withdraw()`.
   - Keep `receive() external payable` strictly free of persistent storage reads
     and external calls (emitting a simple event with `address(this).balance` is
     safe). When sending native `MON` out of your own contracts, always use
     low-level `call{value: amount}("")`.
9. **Respect linear memory and the `8 MB` cap.**
   - Memory expansion is linear (cheaper than Ethereum for large in-memory
     buffers), but any transaction exceeding `8 MB` peak memory reverts its
     frame. Bound return-data copying (`returndatacopy`) on untrusted or
     optional external `staticcall`s.
10. **Design clean FastLane callbacks (`fastLaneCall`).**
    - Restrict `fastLaneCall(address _sender, uint256 _bidAmount, bytes calldata _searcherCallData)`
      to `msg.sender == CANONICAL_AUCTION_HANDLER` and verify `_sender` against
      your bytecode-compiled set of approved EOAs.
    - Prefer **contract-funded native `MON` bids** (`msg.value == 0` on the
      outer tx; your contract pays `_bidAmount` to the Auction Handler from its
      own native `MON` balance—with optional `WMON` unwrap fallback—only when
      the inner trade succeeds). This avoids holding large bid balances across
      every EOA in your sender pool and eliminates EOA refund paths on reverts.
11. **Benchmark only on a MIP-8 (`MONAD_TEN`) toolchain.**
    - Default Ethereum simulators and older pre-MIP-8 Monad Foundry toolchains
      misprice both cold page reuse (`8,100` vs `100`) and same-page secondary
      writes (`2,900` vs `100`). Run isolated gas measurements with a
      `MONAD_TEN`-capable Foundry release (`forge test --network monad --isolate`)
      or `debug_traceCall` on a live Monad node.

Common mistakes:

- Putting hot per-token or per-pool state in Solidity `mapping`s on Monad.
- Listing multiple slots from the same 128-slot page in an EIP-2930 access list.
- Letting `receive()` read a storage variable (breaks `WMON.withdraw`).
- Warming venues only inside a reverting probe frame.
- Benchmarking gas with default Ethereum gas tables.

### CLMM Hot-Path Execution & Storage Seeding Under MIP-8

Active concentrated-liquidity market makers (Uniswap v3 and v4 on Monad) face two
Monad-specific amplification effects under MIP-8 and full-`gas_limit` billing:

1. **Seed and verify pool state with `extsload` / batched `eth_getStorageAt`, never per-tick `eth_call` loops:**
   - Walking `[MIN_TICK, MAX_TICK]` through per-tick view calls (`ticks()` /
     `tickBitmap()`) burns hundreds of RPC round trips. Instead, read raw
     storage pinned to a single confirmed block hash:
     - **Uniswap v4 (`PoolManager`):** Call `extsload(bytes32[])` (batching
       up to `1,000` slots inside a single `eth_call`) to fetch `Slot0`,
       `liquidity`, the active `tickBitmap` words, and then only the initialized
       tick `liquidityNet`/`liquidityGross` slots in a couple of RPC round trips.
     - **Uniswap v3:** Batch `eth_getStorageAt` directly on slots `(0, 4, 5, 6)`,
       keeping JSON-RPC batches capped at **`<= 100` calls per HTTP batch**
       (Monad RPC endpoints reject `1,000`-item JSON-RPC batches).
   - Reserve full-range tick sweeps for cold startup or state-mismatch repair;
     restrict periodic boundary checks to a narrow window around spot (e.g.,
     `tick ± 500` ticks).
2. **Replace separate cancel + place transactions with atomic single-`unlock()` delta netting:**
   - Canceling a resting range position (`burn` + `collect`) and submitting a
     replacement (`mint`) as two separate transactions pays two base transaction
     fees, doubles token transfer overhead, exposes your quote to mid-update
     adverse selection, and pays **`10,100` cold account + `8,100` cold MIP-8
     page loads** twice across `PoolManager`/pool/token storage.
   - Inside a single Uniswap v4 `PoolManager.unlock()` callback, execute the
     burn and new mint sequentially so ERC-20 and native `MON` deltas net to a
     single `settle()` / `take()` per currency before exiting. `PoolManager`,
     pool state, token contracts, and executor Page 0 stay warm across both
     operations, sharply lowering `gas_limit` under Monad's no-refund model.
3. **Use non-reverting post-only guards and custody-isolated auto-burn:**
   - Check `slot0` tick inside the unlock/mint path (respecting straight vs.
     inverted token orientation) and emit a lightweight rejection event on a
     confirmed receipt when a replacement would cross instead of reverting. This
     keeps the existing parent position resting and avoids opaque revert
     debugging while still paying bounded, deterministic `gas_limit`.
   - Hold token inventory and native `MON` quoting capital inside a pre-funded
     executor contract while keeping only gas `MON` on hot EOAs (preventing
     inventory flows from colliding with `10 MON` reserve-balance checks). On
     every observed pool `Swap` log, compare the post-swap tick against active
     ranges and immediately submit an urgent burn/cancel (`auto-burn`) as soon
     as a swap moves strictly past a resting position's far edge, locking in
     the fill and accrued LP fees before mean reversion unwinds it.

---

## 5. Validator Topology & Determining The Block Inclusion Deadline

### Global Validator Distribution & Network Architecture

Monad mainnet validators are geographically distributed across three major
global infrastructure hubs rather than colocated in a single data center:

- **Europe:** e.g., Frankfurt, Dublin, Paris, Amsterdam.
- **North America (US-East):** e.g., Northern Virginia (Ashburn) and surrounding
  hubs.
- **Asia:** e.g., Tokyo, Singapore.

Inter-hub fiber RTTs (~`55–70 ms` transatlantic, ~`130–160 ms` US-East ↔ Tokyo)
are a meaningful fraction of a `300 ms` block. Two core Monad networking
mechanisms shape how blocks and transactions traverse this topology:

1. **Local Mempools & Directed Transaction Forwarding (No Global Gossip):**
   - Monad does **not** gossip pending transactions across all network peers.
   - Instead, RPC and full nodes read the deterministic MonadBFT leader schedule
     and **forward incoming transactions directly to the next few upcoming
     scheduled leaders**.
2. **RaptorCast Block Propagation:**
   - Leaders erasure-code each block proposal (Raptor codes) and distribute it
     over a **two-level, stake-weighted broadcast tree** rather than flat P2P
     gossip or direct `1-to-N` fanout, keeping global block propagation tightly
     bounded without saturating the leader's upload bandwidth.

### Determining The Block Inclusion Deadline

A common mistake when moving from Ethereum to Monad is assuming a block's
inclusion deadline is a fixed offset from when the previous block arrived at
your node. In MonadBFT, consensus timing works differently:

- Every validator holds its consensus vote until **one vote pace (`~300 ms`)**
  after it sent its previous vote. Consensus votes therefore advance on a
  **free-running network clock**, one tick per round.
- The leader of round `r` seals and proposes its block **the instant it holds
  votes from `2/3` of stake** on the previous block, drawing from whatever is in
  its local txpool at that moment.
- Consequently, each block's inclusion deadline depends primarily on **that
  round's leader** (its network distance to `2/3` of voting stake and the wire
  latency from your submission point to that leader)—**not** on who proposed the
  previous block or how long the previous block took to propagate back to you.
- **Failed rounds restart the clock and shift proposers:** When a consensus
  round times out (`round != prev_round + 1`), validators vote immediately on
  the subsequent proposal rather than waiting a full `300 ms` pace. Because
  leader schedules map **rounds** to leaders (assuming no round fails), a failed
  round shifts block height `h` to a later round proposed by a *different*
  validator. Always verify both `block_number` and `round` when attributing a
  proposal to its leader.

### Leader Schedule & Validator Metadata APIs

Use the FastLane leader API to inspect the near-future leader schedule and
FastLane eligibility:

```text
https://monad-leader.fastlane.xyz/v1/leaderinfo
```

Key response fields (keyed by hex `block_number`):

```json
{
  "block_number": "0x4b4563a",
  "round": "0x4b5d01b",
  "epoch": "0x62b",
  "leader_secp_pubkey": "02...",
  "leader_coinbase": "0x...",
  "leader_id": 97,
  "fastlane_enabled": true
}
```

- Refresh frequently (TTL `<= 1 s`; shorter refreshes are appropriate for
  latency-sensitive systems). If the cache is stale or missing, **fail
  conservatively** and do not treat the block as confidently FastLane-enabled.
- For validator geography and metadata diagnostics, join `leader_id` or
  `leader_secp_pubkey` against the public gmonads validator APIs:

```text
https://www.gmonads.com/api/v1/public/validators/metadata?network=mainnet
https://www.gmonads.com/api/v1/public/validators/geolocations?network=mainnet
```

These gmonads endpoints provide metadata and geolocation only; they are **not**
the source of truth for per-block `fastlane_enabled`.

---

## 6. If You Aren't Running A Node (Moose API & FastLane RPC)

Running a dedicated, tuned Monad full node (Section 7) gives you shared-memory
execution events and maximum control, but **you do not need your own node to
trade effectively on Monad**. Two FastLane-built pieces of infrastructure cover
the two biggest pain points for node-less traders: **stale off-chain routing
data** and **slow public RPC broadcast latency**.

### Execution-Time On-Chain Routing With Moose (`https://api.moose.trade`)

Traditional DEX aggregators compute a fixed route split *off-chain* before you
sign. On Monad's `300 ms` blocks—especially without a colocated node—by the time
your transaction reaches a validator, off-chain snapshots are often stale,
Prop AMM quotes have shifted, and a fixed split either leaves output on the
table or reverts.

**Moose** inverts this hot path by performing **on-chain adaptive routing at
execution time**:

- Candidate routes are signed with capacities and expiries rather than locked
  into a single brittle split.
- At execution time, the on-chain Moose aggregator probes live venues, solves an
  optimal **waterfill marginal-rate allocation** across active routes using the
  block's actual live state, commits fills in isolation, and automatically
  reassigns remaining input if a venue's rate worsens or reverts.
- Settlement is strictly atomic: either 100% of `amountIn` fills at or above
  your signed `minAmountOut`, or the entire swap reverts with no partial fill.
- Because routing adapts on-chain when your transaction actually executes,
  **stale off-chain pool state does not break your route selection**—making
  Moose ideal for bots and trading desks that do not maintain a local node or
  real-time pool indexer.

#### Moose Spot API Reference

- **Documentation:** `https://moose.trade/docs/#api`
- **OpenAPI specification:** `https://moose.trade/api/spot-openapi.json`
- **Base URL:** `https://api.moose.trade` (Monad mainnet, chain ID `143`)
- **Authentication:** None required for quotes—no API key, sign-in, wallet
  address, or smart-account deployment is needed. Funds stay in your own wallet
  between swaps.

The Spot API exposes three public endpoints:

1. **`GET /v1/config`** — Discover live contracts, fee parameters, and the
   shared ERC-20 approval target (`spender`, equal to `aggregator.address` and
   each quote's `transaction.to`). Always read `spender` dynamically rather than
   hardcoding it.
   ```sh
   curl --fail-with-body https://api.moose.trade/v1/config
   ```
   Key fields: `chainId` (`143`), `spender`, `nativeToken`
   (`0x0000000000000000000000000000000000000000`), `wrappedNative`,
   `aggregator`, `quoteSigner`, `surplusFeeBps`, `surplusFeeCapBps`,
   `feeCollector`, `maxTransactionGas`.

2. **`GET /v1/tokens`** — Browse or search supported tokens (`tier=premium` for
   reviewed tokens, `tier=catalog` for other discovered tokens, `q` to search by
   symbol/name/address, cursor pagination via `nextCursor`, `limit` `1–500`
   default `250`).
   ```sh
   curl --fail-with-body 'https://api.moose.trade/v1/tokens?tier=premium'
   ```
   Use the returned `address` and `decimals` to convert amounts to integer base
   units. Note that native `MON` and `WMON` normalize to the same routing asset,
   so `MON <-> WMON` is not a supported swap.

3. **`POST /v1/quote`** — Request an exact-input swap quote and ready-to-sign
   transaction payload. Send `Content-Type: application/json` with **strictly
   these four fields** (unknown fields such as `owner`, `from`, or `recipient`
   are rejected):
   ```sh
   curl --fail-with-body \
     https://api.moose.trade/v1/quote \
     -H 'Content-Type: application/json' \
     --data '{
       "tokenIn": "0x0000000000000000000000000000000000000000",
       "tokenOut": "0x754704bc059f8c67012fed69bc8a327a5aafb603",
       "amountIn": "1000000000000000000",
       "slippageBps": 50
     }'
   ```
   - `amountIn`: decimal integer string in input-token base units (`20` to
     `2^256 - 1`).
   - `slippageBps`: integer `0` to `5000` (`50` = `0.5%`), setting the signed
     minimum net output.
   - **Response fields:**
     - `quote`: `amountIn`, simulated net `amountOut`, signed `minAmountOut`,
       `protocolFee`, slippage, and token metadata (use base-unit strings for
       math, not `*Formatted` display fields).
     - `transaction`: `{ chainId, to, data, value, gas, gasPrice }` in hex RPC
       quantities. `transaction.data` already embeds the complete signed trade,
       candidate routes, and backend signature—**preserve `to`, `data`, and
       `value` unchanged**.
     - `spender`, `trade`, `signature`, `simulationBlock` (block number, hash,
       Unix-ms timestamp), `observed` (per-route/pool gross amounts),
       `materialId`, `routesHash`.

#### Operational Details For Moose API Integrations

- **Quote streams & freshness:** Moose's regional routing infrastructure
  continuously builds and streams signed candidate route data (public
  market-data streams plus private/result streams in the Moose app), while the
  public Spot API (`https://api.moose.trade`) serves `no-store` simulated quotes
  and executable calldata on demand. Each signed quote expires **20 seconds**
  after `simulationBlock`'s timestamp (and its block anchor can expire earlier),
  so always request a fresh quote after approvals or delays.
- **Approve, sign locally & broadcast yourself:** For ERC-20 inputs, call
  `approve(spender, amountIn)` from the sending wallet first (native `MON` needs
  no approval; `transaction.value` is `"0x0"` for ERC-20 and equals `amountIn`
  for native `MON`). Attach your wallet's nonce, sign locally, and broadcast
  through your RPC (such as FastLane RPC below). Moose's Spot API does **not**
  relay transactions or track receipts; output is sent directly to the
  transaction sender (contract callers requesting native `MON` must accept
  native transfers).
- **Surplus-only protocol fee:** Moose does not charge a flat fee on swap size.
  It charges a configured share (`surplusFeeBps`, capped by `surplusFeeCapBps`)
  only on positive output surplus above the signed route baseline, never
  reducing output below `minAmountOut`. Actual fees appear in the
  `DirectSwapExecuted` log.
- **Gas limit on Monad:** `transaction.gas` is a conservative limit sized for
  on-chain probes and adaptive retries, and Monad charges against the full
  `gas_limit`. Keep enough native `MON` for `gas * gasPrice` (plus native input
  `value` when selling `MON`), and do not blindly strip `transaction.gas` down
  below what adaptive routing requires.
- **Rate limits & errors:** Edge limits are **10 req/s per IP** (burst `20`,
  max `20` concurrent per IP), with shared regional limits of **40 req/s**
  (burst `40`, `64` concurrent) and up to **4 concurrent quote simulations**
  (`30 s` timeout). Match structured `error.code` (not message strings), honor
  `Retry-After` on HTTP `429`, and treat `retryable: true` as permission to
  request a new quote—never to blindly resend a timed-out signed transaction
  without checking its nonce/hash first.

### Fastest Hosted RPC: FastLane RPC Via Staking & Committing `shMON`

If you are not running your own colocated node, your RPC choice directly
determines broadcast and read latency. **FastLane RPC (`https://shmonad.xyz/rpc`)
is the fastest hosted Monad RPC—roughly `20 ms` faster than the second-fastest
hosted provider (Alchemy).**

Instead of traditional monthly API-key tiers, FastLane RPC uses **stake-weighted
access unlocked by `shMON`**: your staked `MON` continues earning native staking
and MEV yield while powering your RPC rate limit.

#### How To Set Up FastLane RPC

1. **Stake `MON` into `shMON`:**
   - Go to `https://shmonad.xyz` and stake native `MON` to receive `shMON`
     (FastLane's liquid staking token on Monad).
2. **Commit (bond) `shMON` to the FastLane RPC policy:**
   - Open `https://shmonad.xyz/rpc`, connect your wallet, and **commit `shMON`
     to the FastLane RPC / Custom RPC policy**.
   - **Lockup note:** Committed `shMON` is bonded to the RPC policy vault and
     cannot be transferred or deployed elsewhere in DeFi until you explicitly
     uncommit/unbond it.
3. **Generate your personalized HTTP & WebSocket RPC endpoints:**
   - On `https://shmonad.xyz/rpc`, sign the wallet ownership message
     (`<walletAddress><unixTimestampSeconds>`) to create your unique endpoints:
     - **HTTPS:** `https://rpc.monad.fastlane.xyz/<base64-token>`
     - **WSS:** `wss://rpc.monad.fastlane.xyz/ws/<base64-token>`
   - Keep these URLs private; they encode your signed commitment token.
4. **Scale throughput by adjusting your `shMON` commitment:**
   - Your rate limit scales proportionally with your share of the total `shMON`
     committed to the FastLane RPC policy pool
     (`your_committed_shMON / total_policy_stake`). Committing more `shMON`
     increases your allowable RPS/RPM; uncommitting lowers or revokes access.

### Low-RTT Submission & Proposed-Block Ingestion Over RPC

Even without a colocated full node's shared-memory ring, two RPC-level patterns
cut significant round-trip latency from order entry and state ingestion:

1. **Single-RTT receipt delivery via EIP-7966 (`eth_sendRawTransactionSync`):**
   - Instead of calling `eth_sendRawTransaction` and polling
     `eth_getTransactionReceipt` across multiple HTTP round trips, submit
     signed RLP transactions via **`eth_sendRawTransactionSync`** on supporting
     Monad RPC endpoints. The node holds the connection open and returns the
     final receipt as soon as the block executes (bounded by a ~`5 s` node
     timeout on Monad).
   - **Isolation & fallback discipline:** Dispatch every synchronous send on
     its own async task or dedicated worker thread/HTTP connection so one
     in-flight 300–600 ms hold never head-of-line blocks concurrent EOAs or
     subsequent nonces. If an endpoint answers `-32601` (`Method not found`),
     switch that endpoint cleanly to async `eth_sendRawTransaction` +
     `eth_getTransactionReceipt` polling; on a sync timeout (`error.code == 4`)
     or connection drop, resend the identical signed raw bytes once via
     `eth_sendRawTransaction` (`"already known"` idempotently confirms mempool
     admission) and poll by the precomputed `keccak256(raw_tx)` hash.
2. **Speculative proposed-block logs via `eth_getBlockReceipts` + `logsBloom` (never `eth_getLogs`):**
   - Subscribing to `monadNewHeads` surfaces `Proposed` headers **`~560–570 ms`
     p50** ahead of `Finalized`, with receipts available **`~21 ms` p50 (`~49 ms`
     p99)** after header arrival.
   - **Never call `eth_getLogs` on newly proposed blocks over load-balanced
     RPCs.** On Monad mainnet, a backend node behind a load balancer that has
     not yet executed the proposal silently answers `eth_getLogs` (even by
     `blockHash`) with **`[]` and no error** on **6–17% of proposed blocks**,
     including blocks containing **20–180 logs**—indistinguishable from a quiet
     block. Instead, fetch **`eth_getBlockReceipts(blockHash)`** (which returns
     `null` on unexecuted nodes), verify completeness against the header's
     `logsBloom` (Section 8), and filter logs locally.

### Recommended Node-Less Stack

Pair **Moose (`https://api.moose.trade`)** with **FastLane RPC
(`https://shmonad.xyz/rpc`)**:

1. Pull execution-time adaptive swap calldata from Moose (so stale off-chain
   pool data does not hurt your execution).
2. Sign the transaction locally with your own nonce and Type 2 fee caps.
3. Broadcast immediately via `eth_sendRawTransactionSync` (on isolated per-tx
   tasks/connections, with `eth_sendRawTransaction` fallback) over your
   personalized FastLane RPC endpoint for the lowest hosted submission and
   receipt latency on Monad.

When your strategy grows to require shared-memory execution events, custom
low-level DEX/CLOB indexing, or direct FastLane top-of-block auction
integration, move to a dedicated colocated full node (Section 7).

---

## 7. Running Your Own Colocated Full Node & Optimizations

### Why Serious HFT Desks Graduate To A Colocated Full Node

For ultra-low-latency market making, custom arbitrage contracts, and direct
FastLane auction participation, a self-hosted colocated full node unlocks four
structural advantages that no remote RPC can match:

- **Shared-memory execution events:** Monad's execution-event ring lives in
  `hugetlbfs` shared memory on the execution host and cannot be streamed
  remotely.
- **Zero extra WAN hops before leader forwarding:** Your local node admits
  transactions directly into its txpool and forwards them straight to upcoming
  MonadBFT leaders.
- **Dedicated read capacity & single-fork consistency:** No noisy-neighbor
  `eth_call` queueing and no load-balancer fork skew within the 2-block reorg
  window.
- **Control over node-level compile-time latencies:** Stock Monad nodes include
  hardcoded batching and polling waits (`~8 ms` on local submit, `1–4+ ms` on
  state reads) that you can eliminate on a dedicated non-validating full node.

### Node-Level Configuration & Service Flags

1. **`monad-execution`:**
   - Enable the shared-memory execution-event ring on 2 MiB `hugetlbfs`:
     ```text
     --exec-event-ring /var/lib/hugetlbfs/user/monad/pagesize-2MB/event-rings/monad-exec-events
     ```
   - **Do NOT enable `--trace-calls`** unless call-frame events are strictly
     required: enabling call tracing disables native EVM compilation in the
     execution daemon, slowing block execution and widening state lag.
2. **`monad-rpc`:**
   - Attach the execution ring, enable WebSocket for `monadNewHeads`, and
     **provision the high-gas `eth_call` pool**:
     ```text
     --exec-event-path /var/lib/hugetlbfs/user/monad/pagesize-2MB/event-rings/monad-exec-events
     --ws-enabled
     --eth-call-high-executor-fibers 32
     --eth-call-high-executor-threads 2
     --eth-call-high-max-concurrent-requests 64
     ```
   - **Why the high-gas flags matter:** `monad-rpc` routes every `eth_call`
     above **`8,100,000` gas** to a separate high-gas pool whose stock default
     is only **1 thread / 2 fibers**. Heavy simulations or CLOB quotes above
     `8.1M` gas queue severely inside the node unless this pool is sized up.
     Keep routine light quotes below `8.1M` gas (e.g., `<= 4M`) so they stay in
     the regular pool.
   - **Set systemd `TimerSlackNSec=1ns` on `monad-rpc.service`:** When an
     `eth_call` waits on a state read, its pool thread parks in a `10 µs` sleep.
     Linux pads sleeps by the process timer slack (`50 µs` default), turning
     each `10 µs` wait into `~60 µs`. Across 40–50 storage reads in one quote,
     that padding alone adds `>4 ms` (empirically `8.3 ms -> 3.9 ms`). Setting
     `TimerSlackNSec=1ns` removes the padding (higher idle polling CPU on
     `monad-rpc`'s pinned cores is expected and healthy).
3. **`monad-bft` (`monad-node`):**
   - Set `RUST_LOG=info` instead of the packaged `debug` level. The consensus
     client logs **synchronously on the thread that forwards transactions**, so
     debug logging directly adds submission jitter.

### High-Impact Source Patches (Dedicated Non-Validating Full Nodes)

As of `monad-bft` `v0.16.x`, two major local-node waits are compile-time
constants with no CLI or `node.toml` knob. Always inspect the upstream diff for
your target release tag before porting, and drop any patch once upstream fixes
it:

| Target Binary & File | Stock Behavior | Optimization | Empirical Impact (Local Median) |
| --- | --- | --- | --- |
| `monad-node` (`monad-eth-txpool-executor/src/ipc/mod.rs`) | `EthTxPoolIpcServer` buffers local IPC submissions until `MAX_BATCH_LEN = 128` txs arrive or `BATCH_TIMER_INTERVAL_MS = 8` expires (`ipc_tx_batch_size` in `node.toml` may be parsed and ignored). A lone tx always waits **8 ms** before pool entry & forwarding. | Set `BATCH_TIMER_INTERVAL_MS = 0` and bypass the timer gate so queued frames drain immediately on the poll that reads them. | `eth_sendRawTransaction` round trip: **`9.4 ms -> 0.26 ms`** |
| `monad-rpc` (`monad-triedb-utils/src/triedb_env.rs`) | Single TrieDB poller thread executes `std::thread::sleep(1ms)` when idle (adding up to `1 ms` per lookup, twice for block-hash `eth_call`s) and refreshes latest proposed/voted/finalized block keys only every `META_POLL_INTERVAL = 5ms`. | Block on the request channel with `recv_timeout` (`1 ms` idle, `50 µs` while async reads are in flight) so requests wake it immediately; lower `META_POLL_INTERVAL` to `1 ms`. | `eth_getBalance`: **`1.6 ms -> 0.09 ms`**; block-hash `eth_call`: **`2.1 ms -> 0.19 ms`** |

Safe patching rules for production trading nodes:

- **Rebuild only the Rust binaries**, linking dynamically against the stock C++
  execution libraries (`libtriedb_driver.so`, `libmonad_execution.so`) from the
  installed `monad` package so EVM execution and TrieDB semantics stay
  byte-for-byte identical to upstream.
- **Never compile on a live trading host.** Build on a separate Linux box
  matching production OS/glibc and package version.
- **Use a version-checked launcher** (e.g., via `dpkg-divert`) that runs patched
  binaries only when the installed `monad` package matches the exact built
  version and library hashes, automatically falling back to stock binaries on
  package upgrades.
- Validate before/after parity with fixed-block `eth_call` digests and wire RPC
  probes.

### OS, CPU Pinning & Host Tuning

HFT workloads on Monad are **bursty** (hundreds of microseconds of compute per
block or CEX tick, separated by idle intervals). A host that looks fine on
sustained benchmarks can run `2×` slower on live trading bursts.

1. **Lock CPU clocks and disable deep C-states:**
   - Set every core's `cpufreq` governor to `performance` (never `schedutil` or
     `ondemand`).
   - Disable `cpuidle` states with slow exit latency (e.g., disable states above
     `~10–20 µs`; deep C2 states can cost `~800 µs` per wake).
2. **Disable automatic NUMA balancing:**
   - Set `kernel.numa_balancing = 0` via sysctl. On multi-NUMA hosts, automatic
     NUMA sampling unmaps pages to probe locality, causing `1,500+` page
     faults/sec inside latency-critical threads.
3. **Design a strict, non-overlapping CPU layout:**
   - **`monad-execution`:** Allocate at least **one extra core beyond its
     spinning threads**. The execution daemon runs ~6 never-sleeping threads
     (`io_uring` poll thread, state-I/O worker, 4 transaction workers) plus a
     run loop, logger, and compiler thread. Packing all of them onto 7 cores
     causes preemption stalls; giving it 8 dedicated cores drops stalls to
     ~`0.00%`. (When re-pinning live, preserve the `io_uring` poll thread's
     single-core pin.)
   - **Execution-event ring reader:** Pin to **2 dedicated cores outside all
     Monad sets**—one for the busy-spinning ring reader thread and one for the
     downstream socket writer. Sharing one core forces the writer to wait for
     spinner preemption; sharing execution cores starves both daemons.
   - **Trading bot processes:** Keep strictly off execution and ring-reader
     spinning cores.
   - **NIC queue IRQs:** Move NIC interrupt queues off `monad-rpc` and
     `monad-execution` cores (default drivers often spread NIC IRQs directly
     across the NUMA node running `monad-rpc`).
   - **Housekeeping cgroups:** Confine unpinned system daemons (monitoring
     agents, systemd, Docker, SSH) to dedicated housekeeping cores.
4. **Eliminate proxy hops & GC stalls:**
   - When running in containers, dial direct bridge IPs (or use host networking
     / Unix sockets) instead of Docker's `127.0.0.1` userland proxy.
   - For garbage-collected runtimes (e.g., Go), raise GC thresholds (`GOGC` +
     `GOMEMLIMIT`) so stop-the-world pauses do not collide with `300 ms` block
     deadlines.

### Choosing Node Geography

Place your node according to your strategy's critical path:

- **CEX-DEX arbitrage / market making:** Colocating near your primary CEX
  matching engines (e.g., Tokyo for Binance/OKX/Bybit) minimizes CEX signal
  latency while your local node forwards transactions directly to upcoming
  leaders worldwide.
- **Purely on-chain arbitrage / liquidations:** Colocating in a high-stake
  validator hub (e.g., Europe or US-East) minimizes block arrival latency and
  forwarding RTT to the largest share of leaders.

---

## 8. Real-Time State Ingestion: Execution Events Over RPC/WebSockets

Monad does **not** expose a Geth IPC endpoint. On a colocated node, separate
transports strictly by role:

| Role | Transport | Why |
| --- | --- | --- |
| Authoritative real-time state (logs, storage writes, tracked EOA nonces/balances, consensus lifecycle) | **Execution-Event Shared-Memory Ring** (official C/C++/Rust SDK) | Zero JSON/hex serialization, zero HTTP/WS framing, transaction-granular streaming directly from `monad-execution`. |
| Proposal head metadata (`baseFeePerGas`, block hash/number, `BlockID`, `logsBloom`) | **Local or Hosted WebSocket (`monadNewHeads`)** | Lightweight metadata stream only; when ingesting proposed logs over RPC without shared memory, pair with `eth_getBlockReceipts` (below) rather than `eth_getLogs`. |
| Cold-start snapshots, fork-pinned recovery, CLMM storage seeding (`extsload` / `eth_getStorageAt`) | **Dedicated Read HTTP JSON-RPC pool** | Separate high-gas (`> 8.1M`) pool; batch `extsload` up to `1,000` slots per `eth_call` or `eth_getStorageAt` at `<= 100` items per HTTP batch pinned to one block hash. |
| Transaction submission (`eth_sendRawTransactionSync` / `eth_sendRawTransaction`) | **Isolated Per-Tx Async / Pooled HTTP Submit Clients** | Give each in-flight EIP-7966 sync send its own async task/connection (and never share with `eth_call` bursts) so awaiting one block's receipt never head-of-line blocks concurrent EOAs or later nonces. |

### Critical Execution-Event Mechanics & Quirks

1. **Transactions can arrive interleaved / out of `tx_index` order.**
   - Monad's parallel execution daemon may publish committed transactions in an
     interleaved order before `BLOCK_END`.
   - Never assume monotonic `tx_index` arrival. Buffer each transaction's
     records privately until its `TXN_END` completion proof, sort records by
     transaction-local log index, and key canonical chain position as:
     ```text
     execution_pos = (tx_index << 32) | tx_local_log_index
     ```
   - Track the highest applied `tx_index` per state-dependent pool within each
     `BlockID`. If a later arrival for the same pool has
     `tx_index < last_tx_index` and mutations do not commute, rebuild that pool
     via a block-pinned `eth_call` at `BLOCK_END` before opening search.
2. **Handle reverted transactions carefully at `TXN_END`.**
   - When `TXN_END` reports a reverted transaction, discard all staged
     application logs and state deltas from that transaction—**but always retain
     the sender's real post-transaction nonce and native `MON` balance**, since
     gas limit and nonce were still consumed.
3. **Eliminate receipt polling and nonce RPCs via tracked-EOA events.**
   - Pass your exact set of trading EOA public addresses to the ring consumer at
     startup. At `TXN_END`, the consumer publishes each EOA's exact
     post-transaction nonce, post-transaction native balance, and success/revert
     status directly from execution state—completely removing receipt and
     account-state RPC polling from the landing path.
4. **Track eventless protocols with storage-write filtering.**
   - Unlike JSON-RPC log subscriptions, execution events expose committed,
     non-transient **storage writes** (`account`, `slot`, `start_value`,
     `end_value`). Filter by exact account address first, then exact storage
     key, to follow eventless oracle updates, sPMM reserves, rebasing
     multipliers, and proxy/epoch slots with zero recurring `eth_getStorageAt`
     polls.
   - Reject unrelated descriptors before payload decoding so the ring reader
     stays zero-copy and never falls behind the ring buffer.
5. **Watch `WMON` wrap/unwrap accounting.**
   - `WMON` emits `Deposit` and `Withdrawal` rather than ERC-20 `Transfer` when
     wrapping or unwrapping native `MON`. Track both alongside ERC-20 `Transfer`
     to keep local inventory balances exact.
6. **Isolate speculative proposals by `BlockID` and act on consensus events.**
   - Execution events are emitted speculatively as proposals execute—before a
     block is voted or finalized. Every record carries a permanent Monad
     `BlockID` (even before the final Ethereum block hash is known at
     `BLOCK_END`).
   - Mutate live trading state along **only one parent-consistent lineage**.
     Stage competing sibling proposals independently by `BlockID`; never apply a
     sibling's mutations on top of the active lineage.
   - Consume consensus events (`BLOCK_QC`, `BLOCK_FINALIZED`, `BLOCK_VERIFIED`,
     rejections) on a priority path:
     - If `BLOCK_QC` or `BLOCK_FINALIZED` selects a held sibling, **atomically
       close the submission gate immediately** and run fork-pinned recovery at
       the winner's Ethereum block hash.
     - Treat `BLOCK_FINALIZED` at height `h` as **implicit abandonment** of
       every other sibling lineage at height `h`.
7. **Rewind-to-anchor startup and fail-closed continuity.**
   - At startup, take one block-pinned HTTP snapshot, pass that exact
     `(block_number, block_hash)` anchor to the ring consumer, and rewind the
     ring cursor to a retained `BLOCK_START` at or before that anchor so no
     post-snapshot block is missed.
   - Treat ring gaps, expired payloads, incomplete `TXN_END`/`BLOCK_END` proofs,
     queue saturation, or post-handshake disconnects as **fatal** (halt trading
     and rebuild from a pinned snapshot). Never silently drop events and keep
     trading on corrupted local state.
   - Conversely, an **idle ring** during a brief consensus pause is **not** a
     continuity failure: keep the cursor and connection open without skipping
     ahead until events resume.

### RPC Fallback: Proposed-Block Receipts, `logsBloom`, & Batched Seeding

When running without a colocated shared-memory execution-event ring (consuming
`monadNewHeads` over RPC/WS):

1. **Fetch `eth_getBlockReceipts` and verify `logsBloom` instead of `eth_getLogs`:**
   - `Proposed` heads arrive **`~560–570 ms` p50** ahead of `Finalized`, and
     complete receipts are typically readable **`~21 ms` p50 (`~49 ms` p99)**
     after the proposal header.
   - Behind load-balanced RPCs, querying `eth_getLogs` (even by `blockHash`) on
     a newly proposed block silently returns `[]` with no error on **6–17% of
     proposed blocks** (including blocks containing `20–180` logs) whenever a
     backend node has not executed that proposal yet.
   - Instead, call **`eth_getBlockReceipts(blockHash)`**, which returns `null`
     from unexecuted nodes so your reader knows to retry (e.g., every `~25 ms`
     up to a `~300 ms` proposal deadline before falling back to `Finalized`).
   - Before accepting a receipt array, verify every receipt's `blockHash`,
     compute the **bitwise OR of all receipt `logsBloom` fields**, and require
     exact equality with `header.logsBloom`. Partial or stale answers fail the
     bloom equality check and trigger a retry; once verified, filter locally by
     contract address and indexed topics in `(transactionIndex, logIndex)` order.
   - Always reconcile speculative proposed updates against the canonical
     `Finalized` block once it arrives: a bloom collision can mask a missing
     receipt whose addresses/topics overlap another transaction, and abandoned
     proposals (empirically `~1` per `~2.4` days on mainnet) require snapshotting
     and resyncing back to finalized state.
2. **Batch CLMM storage seeding pinned to a single block hash:**
   - Read Uniswap v4 `PoolManager` state via batched `extsload(bytes32[])` (`<= 1,000`
     slots per `eth_call`) and Uniswap v3 state via batched `eth_getStorageAt`
     (`<= 100` calls per JSON-RPC batch, respecting Monad RPC batch caps)
     instead of per-tick `eth_call` loops. Pass the exact same `blockHash` /
     `blockNumber` across every batch so concurrent blocks never split a seed.

---

## 9. Additional High-Frequency Trading Concepts & Footguns

### Multi-EOA Sender Pools, Nonce Serialization & Replacement Rules

- **Do not trade high-frequency strategies from a single EOA.** At `300 ms`
  blocks, one slow or unconfirmed transaction stalls every subsequent nonce
  behind it. Maintain a pool of pre-approved execution EOAs (separating
  high-balance taker lanes from routine maker/update lanes, with a dedicated
  owner/maintenance EOA).
- **Nonce ordering overrides FastLane bid ordering.** Even inside a FastLane
  validator's bid-ordered section, nonce `k+1` from the same EOA cannot execute
  before nonce `k`—a higher bid on `k+1` is held behind `k`. Use distinct EOAs
  for independent concurrent bids in the same block.
- **Mempool replacement rules:** Replacing an unmined transaction at the same
  nonce requires **both** a strictly higher `maxFeePerGas` (typically `>= 10%`
  bump) **and** a `maxPriorityFeePerGas` at least as high as the pending
  transaction's tip. Never sign a replacement with a lower tip just because the
  new trade needs less priority—the pool will reject it.
- **Local nonce allocation with hole reuse:** When dispatching concurrent sends
  on an isolated per-tx async task/thread (such as blocking EIP-7966
  `eth_sendRawTransactionSync` calls), fetch `eth_getTransactionCount(eoa, "pending")`
  once at startup and allocate nonces locally. If nonce `k` fails pre-inclusion
  (non-nonce refusal) while `k+1` is already live in flight, **reuse hole `k`**
  instead of refetching `"pending"` (which would collide with `k+1`). Only wait
  for in-flight sends to quiesce and refetch from chain on an explicit nonce
  error.

### Reorgs (Up To 2 Blocks) & Fork-Pinned Recovery

- Monad finalizes in `~600 ms`, but speculative proposals can reorg up to **2
  blocks** deep.
- Atomically halt new submissions when a parent-hash break or sibling fork
  selection occurs.
- Pin every recovery RPC read (`eth_call`, `eth_getBalance`, `eth_getStorageAt`,
  `eth_getTransactionCount`) to a **single confirmed block hash on the same
  node**. Never rebuild state from one RPC endpoint while checking receipts or
  events from another.

### Reserve Balance (`10 MON`) & EIP-7702 Constraints

To keep asynchronous execution safe against accounts draining gas funds before
execution completes, Monad enforces a **`10 MON` reserve balance**:

- Keep every trading EOA funded comfortably above
  `10 MON + max_gas_limit * maxFeePerGas` (plus any EOA-funded FastLane bid) so
  reserve-balance checks never trigger unexpected rejections or reverts.
- For **EIP-7702 delegated EOAs**:
  - Any transaction that decrements the delegated EOA's native balance below
    `10 MON` **reverts** (delegated EOAs do not get the undelegated EOA
    "emptying transaction" exception).
  - Transactions that leave the balance unchanged, increase it, or keep it
    `>= 10 MON` succeed.
  - Delegated code called as a contract **cannot execute `CREATE` or
    `CREATE2`**; those frames revert.
- Do not misclassify reserve-balance reverts as RPC or consensus failures.

### Historical State Retention Limits & Local Replay Archives

Full nodes have a hard data-retention split:

- **Retained historically:** blocks, transactions, receipts, logs, and traces.
- **Recent lookback only:** arbitrary historical **state** (`eth_call`,
  `eth_getBalance`, `eth_getCode`, `eth_getStorageAt`,
  `eth_getTransactionCount`, `eth_estimateGas`, `debug_traceCall`). Even a
  non-archive "full node" may only retain a few hours of queryable state
  depending on TrieDB configuration.

Never assume `eth_call` at an old block works just because its receipt exists,
and never assume "archive node" implies Ethereum-style arbitrary historical
state unless explicitly verified. Persist your own continuous execution events,
order-book snapshots, and trade logs for backtesting and post-trade forensics.

### Zero-RPC Hot Path

- Avoid calling `eth_estimateGas`, on-the-fly quote RPCs, or synchronous disk
  flushes on your critical submission path. Pre-compile local pool curves and
  deterministic gas models asynchronously off the hot path so submission only
  finalizes parameters, signs locally, and fires on a dedicated HTTP submit
  client—preferring EIP-7966 `eth_sendRawTransactionSync` (isolated per-tx
  task/connection, with `-32601` fallback to async `eth_sendRawTransaction` and
  idempotent resend + receipt polling on code-`4` timeouts).

### Transaction Types & Chain IDs

- Supported types: `0` (legacy), `1` (EIP-2930), `2` (EIP-1559), `4` (EIP-7702).
- Type `3` (EIP-4844 blob) is **not** supported.
- Always sign with mainnet chain ID `143`. Pre-EIP-155 transactions are
  permitted at the protocol level for replay-deployment compatibility, but HFT
  infrastructure must never send unprotected pre-EIP-155 transactions.

---

## 10. HFT Agent Pre-Flight & Code Review Checklist

Before proposing, shipping, or debugging Monad trading code, verify every item:

- **Protocol, Ordering & Gas Accounting**
  - [ ] Chain ID is `143`, native token is `MON`, min base fee `100 MON-gwei`,
        no Type `3` blob transactions.
  - [ ] Gas cost models charge **full submitted `gas_limit * effectiveGasPrice`**,
        not `gasUsed` estimates or refunds; actual EVM work is measured via
        `debug_traceTransaction` / `debug_traceCall`.
  - [ ] Transactions use **Type 2 (EIP-1559)** with base-fee headroom in
        `maxFeePerGas`, not padded legacy `gasPrice`.
  - [ ] Gas limits include `63/64` frame-forwarding overhead across Auction
        Handler / proxy frames and avoid lazy `1.5×` multipliers.
  - [ ] FastLane (first-price, pay-on-settlement, floor tip) and PGA (all-pay on
        `gas_limit`) auction observations are strictly separated.
  - [ ] FastLane submissions target the canonical Auction Handler, keep
        `payBidOnFail = false` for conditional arbs, account for the earlier
        ~`8 ms` sidecar/IPC intake cutoff so they do not fall into the PGA tail,
        and verify bid-section placement from finalized blocks (not receipts).
- **Smart Contracts & MIP-8**
  - [ ] Hot contract state fits inside contiguous Page 0 (`slots 0..127`) with
        no hot-path `mapping`s or dynamic storage arrays.
  - [ ] Hot storage slots are pre-initialized nonzero (sentinel encoding) to
        avoid `17,000`-gas runtime state-growth spikes.
  - [ ] Static catalogs, addresses, and authorized EOAs live in bytecode (up to
        `128 KB` runtime), not storage.
  - [ ] EIP-2930 access lists include at most **one slot per 128-slot page** and
        only reliably touched accounts/pages.
  - [ ] Reverting probe/retry loops preheat target pools/tokens in the surviving
        parent frame first.
  - [ ] Ephemeral state uses transient storage (`TSTORE`/`TLOAD`).
  - [ ] `receive()` touches zero cold storage slots and makes zero external
        calls (survives `WMON.withdraw`'s `2,300`-gas stipend).
  - [ ] Active CLMM executors use single-`unlock()` delta netting for quote
        replacements (saving cold `10,100`/`8,100` MIP-8 loads vs. separate burn
        + mint txs), non-reverting post-only guards, pre-funded inventory custody
        isolated from EOA `10 MON` reserve gas, and swap-triggered `auto-burn`
        on full range crossings.
  - [ ] Gas benchmarks run on a **MIP-8 (`MONAD_TEN`)** Foundry release or live
        Monad fork, never default Ethereum gas tables.
- **Node-Less Stack (Moose, FastLane RPC & Speculative RPC Ingestion)**
  - [ ] Moose integrations read `spender` dynamically from `GET /v1/config`,
        send strictly the four allowed fields to `POST /v1/quote`, preserve
        `to`/`data`/`value`/`gas`, respect the `20 s` quote expiry and edge rate
        limits, and sign/broadcast locally.
  - [ ] FastLane RPC endpoints are backed by active `shMON` committed to the
        FastLane RPC policy at `https://shmonad.xyz/rpc`, with token URLs kept
        private.
  - [ ] Order submission uses isolated per-tx EIP-7966
        `eth_sendRawTransactionSync` clients (never head-of-line blocking
        concurrent EOAs or nonces), handles `-32601` fallback and code-`4`
        idempotent resend + receipt polling, and reuses local nonce holes on
        non-nonce refusals.
  - [ ] Proposed-block RPC ingestion (`monadNewHeads`) uses
        `eth_getBlockReceipts(blockHash)` with bitwise-OR `logsBloom` equality
        checks and `Finalized` reconciliation—never `eth_getLogs` on proposed
        blocks—and CLMM seeding batches `extsload` (`<= 1,000` slots) or
        `eth_getStorageAt` (`<= 100` calls/HTTP batch) pinned to one block hash.
- **Self-Hosted Node, OS & Execution Events**
  - [ ] Leader schedule is refreshed frequently (`<= 1 s` TTL) from the FastLane
        leader API, failing conservatively if stale, and matched on
        `(block_number, round)`.
  - [ ] Colocated node enables `--exec-event-ring`, omits `--trace-calls`, sets
        `RUST_LOG=info` on `monad-bft`, sets `TimerSlackNSec=1ns` on
        `monad-rpc`, and scales the high-gas `eth_call` pool (`> 8.1M` gas).
  - [ ] Stock node compile-time waits (`8 ms` txpool IPC batch timer and `1 ms`
        TrieDB poller sleep) are audited/patched and verified on the wire.
  - [ ] Host locks `performance` governor, disables deep C-states and
        `kernel.numa_balancing`, isolates `monad-execution` spinning threads,
        gives the ring reader 2 dedicated cores, and moves NIC IRQs off RPC
        cores.
  - [ ] State ingestion uses the shared-memory execution-event SDK (not
        `eth_getLogs` polling), handles interleaved `tx_index` emission,
        retains reverted-tx sender nonce/balance, tracks `WMON`
        `Deposit`/`Withdrawal`, isolates speculative proposals by `BlockID`,
        acts immediately on `BLOCK_QC`/`BLOCK_FINALIZED`, and fails closed on
        ring gaps.
  - [ ] Multi-EOA sender pools enforce reserve-balance buffers (`> 10 MON` + max
        fee spend), proper replacement fee/tip bumps, and fork-pinned recovery
        across up to `2` blocks of reorgs.

---

## 11. References

- Monad changelog (`MONAD_TEN` / MIP releases): https://docs.monad.xyz/developer-essentials/changelog
- Differences between Monad and Ethereum: https://docs.monad.xyz/developer-essentials/differences
- Monad gas pricing: https://docs.monad.xyz/developer-essentials/gas-pricing
- Monad opcode pricing (MIP-8 page pricing): https://docs.monad.xyz/developer-essentials/opcode-pricing
- MIP-8 specification (Page-ified Storage State): https://github.com/monad-crypto/MIPs/blob/main/MIPs/MIP-8.md
- Monad reserve balance: https://docs.monad.xyz/developer-essentials/reserve-balance
- EIP-7702 on Monad: https://docs.monad.xyz/developer-essentials/eip-7702
- EIP-7966 (`eth_sendRawTransactionSync`): https://eips.ethereum.org/EIPS/eip-7966
- Monad historical data retention: https://docs.monad.xyz/developer-essentials/historical-data
- Monad real-time data sources: https://docs.monad.xyz/monad-arch/realtime-data/data-sources
- Monad execution events overview: https://docs.monad.xyz/execution-events
- Monad execution-event Rust API: https://docs.monad.xyz/execution-events/rust-api
- Monad execution-event ordering notes: https://docs.monad.xyz/execution-events/advanced
- Monad consensus events: https://docs.monad.xyz/execution-events/consensus-events
- FastLane MEV protocol overview: https://www.fastlane.xyz/blog/fastlane-mev-protocol
- FastLane leader schedule API: https://monad-leader.fastlane.xyz/v1/leaderinfo
- FastLane RPC (shMonad staking & RPC commitment): https://shmonad.xyz/rpc
- Moose Spot API documentation: https://moose.trade/docs/#api
- Moose Spot OpenAPI specification: https://moose.trade/api/spot-openapi.json
- Public validator metadata API (gmonads): https://www.gmonads.com/api/v1/public/validators/metadata?network=mainnet
- Public validator geolocation API (gmonads): https://www.gmonads.com/api/v1/public/validators/geolocations?network=mainnet
