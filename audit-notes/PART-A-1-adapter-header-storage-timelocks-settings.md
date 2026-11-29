# PART A-1: `MidnightAdapter.sol` L1-352: header, storage, constructor, timelocks, settings

File: `src/adapters/midnight/MidnightAdapter.sol` (864 lines, 612 nSLOC). Line numbers below are from that file.

## What the adapter *is*, in one paragraph

One adapter instance = one VaultV2 + one Midnight + one loan token (`asset`). The adapter is the **Midnight account**
that holds the vault's credit. It buys credit (lends) in many markets (≤ 250), sells credit, withdraws repaid
assets back to the vault, and lets any shareholder **buy credit out of it at face value** (in-kind redemption, "IKR").
For each market it stores the **net credit** (face value after Midnight's pending fee) and a **simple rate**
`netRate`, and values the position as `netCredit / (1 + netRate·ttm)` (simple-interest discounting).

---

## L1-88: header NatSpec (this is the spec; read it as requirements)

| Lines | Meaning | Why an auditor cares |
|---|---|---|
| 19-26 VALUATION | Value = net credit discounted at a constant per-market rate until maturity. Amortized values round **down**. Rates round **down** on buys and sales, which recognizes interest *slightly early*. Shortfall targets round **up**. Expensive-unit tokens (WBTC, 2-decimal) are unsupported. Losses show up immediately in `realAssets`. Markets with `lossFactor == 0` use stored net credit; otherwise `realAssets` reads Midnight. | Rounding direction claims. Any path that rounds *in favour of an extractor by more than dust* contradicts this. |
| 28-33 ROLES | The adapter needs the **allocator role** on the vault to buy (it calls `vault.allocate` itself). It needs allocator **or** sentinel to sell, to `forceRemove`, and to self-fund (it calls `vault.deallocate` itself). It must not be the liquidity adapter. | A path that buys or sells *without* these roles, or a forceDeallocate that *needs* them, would be a bug. |
| 35-38 BUYING | Buy-offer `callbackData` = `abi.encode(fundingAdapter, fundingData)`. `(address(0), "")` = use vault idle. `(address(this), abi.encode(market))` = self-fund from another Midnight market. | Encodes who pays. Check for decoding mismatches. |
| 40-46 SELLING | Shortfall = proceeds < amortized value. A non-forceSellable shortfall is **absorbed by lowering rates of all markets**, so book value falls only by what was received. ForceSellable sales realize the loss. A sale with a shortfall reverts while another market's sale is in progress (stale storage). Bad debt seen in `onSell` is applied first. | The most complex math in the contract (PART A-2). |
| 48-51 FORCE DEALLOCATE | Caller = taker, or authorized by the taker on Midnight. The taker holds ≥ 1 vault share. **The taker must authorize the adapter on Midnight** (the adapter takes its own offer *as* the taker). | PART A-3. |
| 53-57 GUARDRAILS | `minNetBuyRate`, `maxNetSellRate`, `shortfallAllowance`, `minForceSellPrice`. Relaxing them is timelocked, but these are "**not hard guarantees**" and are "not needed for non-custodiality". | A finding that says "allocator bypasses a guardrail" is likely valid *only* if the guardrail check itself is wrong. |
| 59-62 CAPS | Caps are filled by **stored net credit (face value)**, not book value. Relative caps compare face with book total assets (known L-3). Trading between two adapters of the same vault can transiently exceed caps. | Known items, don't resubmit. |
| 64-71 DURATION CAPS | Id = `keccak256(abi.encode("this/duration", adapter, d))`. A position counts toward every duration ≤ its *current* ttm. The **adapter** stores and enforces these, not the vault. | PART A-4. |
| 73-77 ENTER GATE | With `enterGateFactory` set, the adapter only enters gated markets whose gate came from that factory, has `admitEnabled`, and lists the adapter's factory. If the factory is not the IKR factory (or is 0), IKR can be blocked. **This cannot be timelocked** (it's an immutable choice). | PART B. |
| 79-82 TIMELOCKS | Same system as VaultV2. `increaseMaxTtm`, `setForceSellable`, `forceRemove` **must** be timelocked long enough for depositors to exit. | Non-custodial guarantee. |
| 84-85 TOKEN | Loan token = vault asset; it must not re-enter the adapter. | Excludes ERC-777-style findings. |
| 87-88 MISC | Two Midnight adapters of the same vault (or nested vaults) may not be able to trade with each other. | Known. |

---

## L89-148: declarations and storage

```solidity
89  contract MidnightAdapter is IMidnightAdapterStaticTyping {
90      using MathLib for uint256;   // mulDivDown/Up, zeroFloorSub, toUint128/64/40, min
91      using MathLib for uint40;    // so `maturity.zeroFloorSub(block.timestamp)` works on uint40
92      using PackedDurationsLib for bytes32;
97      uint256 public constant MAX_MARKETS = 250;  // "Fillable with dust takes" (L96): known griefing surface
98      uint256 public constant MAX_DURATIONS = 8;  // 8 × 32 bits = one bytes32
```

Immutables (L102-110): `factory` (= msg.sender at deploy), `asset` (= vault asset), `parentVault`, `midnight`,
`enterGateFactory`, `adapterId = keccak256(abi.encode("this", address(this)))` (the adapter-wide cap id, same scheme
as other adapters), `packedDurations`, `durationsLength`.

Transient storage (L115-121). It resets at the end of each **transaction**, not each call:

| Var | Set | Cleared | Purpose |
|---|---|---|---|
| `inForceDeallocate` | L465, before the IKR take | L522 in `onBuy` | Makes `isRatified` return SUCCESS for the adapter's own IKR offer (L493), and routes `onBuy` to the IKR branch |
| `admitting` | L463, after `gate.admit` | L524 in `onBuy` | Remembers to call `gate.unadmit()` |
| `inProgressBuyMarketId / NetCredit / NetRate` | L561 in `onBuy` | L576 | During `vault.accrueInterest()` inside `onBuy`, `realAssets` must value the bought market at its **pre-buy** state because the vault has not paid yet |

Timelock storage (L125-127): `timelock[selector]`, `abdicated[selector]`, `executableAt[calldata]`.

Adapter storage (L131-148):
- `skimRecipient`, `isSubRatifier[addr]`
- `marketIds[]`: active markets (stored netCredit > 0). Max 250.
- `marketData[id]` is a `MarketData` struct (defined in `IMidnightAdapter.sol` L10-23):
  ```
  uint128 netCredit;     // stored (last reported to vault caps) credit - pendingFee
  uint64  netRate;       // WAD-scaled simple rate per second, net of Midnight fees
  uint40  maturity;      // set on first entry, zeroed on removal
  uint8   index;         // position in marketIds
  bool    forceSellable; // set by timelock, unset by curator/sentinel
  bool    forceRemoved;  // permanent
  uint256 minForceSellPrice; // WAD, per unit of sold net credit
  ```
  The first six fields pack into one slot: 128+64+40+8+8+8 = 256 bits.
- `maxTtm` (uint128), `minNetBuyRate`, `maxNetSellRate`, `shortfallAllowance`. All **start at 0**:
  - `maxTtm = 0` → **no buys are possible** until the curator increases it (timelocked).
  - `minNetBuyRate = 0` → any buy at ≤ par is allowed.
  - `maxNetSellRate = 0` → sales must get ≥ face value (`sellerAssets ≥ soldNetCredit`).
  - `shortfallAllowance = 0` → no below-book sales.

**Rate units example.** 5% APR simple → `netRate = 0.05e18 / 31,536,000 ≈ 1,585,489,599` (WAD per second).
The uint64 max ≈ 1.8e19 ≈ 18.4/second (≈ 58 billion % APR), so overflow happens only on absurdly cheap or very short buys (known, TrustSec R-2).

---

## L152-171: constructor

```solidity
153  factory = msg.sender;                              // the factory that deployed it
154  asset = IVaultV2(_parentVault).asset();            // external call to an arbitrary address!
157  enterGateFactory = _enterGateFactory;
158  IMidnight(_midnight).setIsAuthorized(address(this), true, address(this));
     // The adapter authorizes ITSELF on Midnight. Needed because Midnight requires
     // isAuthorized[offer.maker][offer.ratifier]; the adapter's maker offers use ratifier = adapter.
     // The adapter is the root ratifier and delegates to sub-ratifiers.
159  adapterId = keccak256(abi.encode("this", address(this)));
161  require(_durations.length <= 8);
163-167  strictly increasing (so > 0, since previousDuration starts at 0) and ≤ uint32.max
168  packedDurations = PackedDurationsLib.pack(_durations);
```

**Auditor note:** the factory lets *anyone* deploy an adapter for *any* `parentVault`, including a **fake vault contract**.
Such an adapter is still `factory.isCreated(adapter) == true`, which is exactly what `IKRCompatibleEnterGate.admit` trusts.
I traced this in PART B and in `90-leads` (lead L-4): I did not find an exploit, but it is a real trust edge.

---

## L177-186: `multicall`

`delegatecall` to `address(this)` for each item. `msg.sender` and `msg.data` (inside the delegatecall) are preserved, so `timelocked()` reading `msg.data` works per item. Bubbles up reverts. No `payable`, so there are no `msg.value` reuse issues.

---

## L191-254: the timelock system (a copy of VaultV2's)

```solidity
191 function submit(bytes calldata data) external {
192   require(isCurator(msg.sender));
194   require(data.length <= 68);       // 4 + 32 + 32: the longest legit call is (in|de)creaseTimelock(bytes4,uint256)
195   require(executableAt[data] == 0); // can't double-submit identical bytes
198   bytes4 selector = bytes4(data);
200   uint256 _timelock = selector == decreaseTimelock.selector
201         ? timelock[bytes4(data[4:8])]  // decreasing X's timelock waits X's own timelock
202         : timelock[selector];
203   executableAt[data] = block.timestamp + _timelock;
```

```solidity
208 function timelocked() internal {      // first line of every timelocked function
210   bytes4 selector = bytes4(msg.data);
211   uint256 _executableAt = executableAt[msg.data];   // keyed by EXACT calldata bytes
212   require(_executableAt != 0);
213   require(block.timestamp >= _executableAt);
214   require(!abdicated[selector]);
215   executableAt[msg.data] = 0;         // one-shot
```

- **Anyone** can execute a matured timelocked call. There is no `msg.sender` check.
- `revoke(data)` (L219): curator or sentinel. It reverts if not pending (known no-op issue).
- `increaseTimelock(selector, d)` (L230): timelocked via `timelock[increaseTimelock]`. `d ≥ current`. It cannot target `decreaseTimelock`.
- `decreaseTimelock(selector, d)` (L239): timelocked via `timelock[selector]` (see L200-201). `d ≤ current`.
- `abdicate(selector)` (L250): permanently disables execution of that selector, **including already-pending ones** (L214 is checked at execution).

**Example.** `timelock[increaseMaxTtm] = 3 days`.
Day 0: curator `submit(abi.encodeCall(IMidnightAdapter.increaseMaxTtm, (365 days)))` → executableAt = day 3.
Day 3+: anyone calls `adapter.increaseMaxTtm(365 days)`; the calldata bytes must be identical.

Things to keep in mind when auditing timelocks:
- Keying by **exact bytes** means non-canonical encodings (e.g., `forceRemove(bytes32)` + 32 junk bytes, still ≤ 68) are *different* pending entries. Solidity ignores extra calldata, so both execute. The sentinel must revoke each one. VaultV2 shares this pattern (its NatSpec mentions padding). Impact is low, since each variant still waits the full timelock.
- The NatSpec at L80 says the curator must not have unsafe pending items when the adapter is added. Submitting while `timelock = 0` and executing later is a known pattern (TrustSec R-11).

---

## L258-338: curator settings (directional)

| Function | Lines | Who | Timelocked? | Direction check | Notes |
|---|---|---|---|---|---|
| `increaseMaxTtm(x)` | 258-263 | anyone after timelock | **yes** | `x ≥ maxTtm` | Required for non-custodiality (longer lockups) |
| `decreaseMaxTtm(x)` | 265-270 | curator or sentinel | no | `x ≤ maxTtm` | Risk-off |
| `setForceSellable(id)` | 273-277 | after timelock | **yes** | none | Disables buys; allows sales at any loss down to `minForceSellPrice`. NatSpec recommends zeroing one of the market's caps when submitting |
| `unsetForceSellable(id)` | 279-283 | curator or sentinel | no | none | Risk-off |
| `setSkimRecipient(a)` | 285-289 | after timelock | **yes** | none | |
| `increaseMinNetBuyRate(x)` | 291-296 | curator | no | `x ≥ cur` | Tightening |
| `decreaseMinNetBuyRate(x)` | 298-303 | after timelock | **yes** | `x ≤ cur` | Relaxing |
| `increaseShortfallAllowance(Δ)` | 305-310 | after timelock | **yes** | adds Δ; `toUint128` | Relaxing |
| `decreaseShortfallAllowance(Δ)` | 313-318 | curator | no | **floors at 0** (L312: so a sale can't make a pending decrease revert) | Tightening |
| `increaseMaxNetSellRate(x)` | 320-325 | after timelock | **yes** | `x ≥ cur` | Relaxing |
| `decreaseMaxNetSellRate(x)` | 327-332 | curator | no | `x ≤ cur` | Tightening |
| `setMinForceSellPrice(id, p)` | 334-338 | curator | **no, either direction** | none | Documented as intentional (only matters once forceSellable, which is timelocked) |

Note that `increaseShortfallAllowance` *adds* (it is not set). Two submits of the same Δ are impossible (identical bytes), but Δ1 and Δ2 can both be pending.

## L342-352: allocator functions

```solidity
342 function setConsumed(bytes32 group, uint128 amount) external {
343   require(isAllocator(msg.sender) || isSentinel(msg.sender));
344   IMidnight(midnight).setConsumed(group, amount, address(this));  // cancel or limit the adapter's maker offers in a group
}
348 function setIsSubRatifier(address subRatifier, bool v) external {
349   require(isAllocator(msg.sender) || (!v && isSentinel(msg.sender)));  // sentinels can only remove
```

- Adding a sub-ratifier is **instant and allocator-only**. A permissive sub-ratifier lets *anyone* take the adapter's maker offers on any terms, **but** `onBuy`/`onSell` still enforce `maxTtm`, `minNetBuyRate`, `BuyAtLoss`, `maxNetSellRate`, `shortfallAllowance`, `minForceSellPrice`, and caps. Those are the real guardrails.
- `setConsumed` on group `bytes32(0)` does **not** break IKR, because the IKR offer has sellerAssets = 0 and maxAssets = uint128.max. See PART A-3.

### Role helper functions (L704-714)

`isCurator(a) = a == vault.curator()`, `isSentinel(a) = vault.isSentinel(a)`, `isAllocator(a) = vault.isAllocator(a)`.
They are read live from the vault on every call. A role change on the vault applies to the adapter immediately.
