# PART A-4: Valuation, cap ids, duration caps, market list, `PackedDurationsLib`, factory, interface

## `realAssets()` L837-863: what the vault thinks the adapter is worth

```solidity
for each i in marketIds:
  stored = marketData[id].netCredit; maturity = marketData[id].maturity;
  if (id == inProgressBuyMarketId)        (netCredit, netRate) = (inProgressBuyNetCredit, inProgressBuyNetRate); // pre-buy view during onBuy
  else if (midnight.lossFactor(id) == 0)  (netCredit, netRate) = (stored, stored rate);   // no slash ever → stored is exact
  else { require(!liquidationLocked(id), OtherSellInProgress());                         // stored is stale mid-sale
         (netCredit, netRate) = (currentNetCredit(id), stored rate); }                   // read the slashed value live
  unchecked { assets += netCredit * WAD / (WAD + netRate * ttm); }   // floor; ttm = maturity − now, floored at 0
```

- After maturity, ttm = 0, so the value = full net credit.
- **Bad debt** is reflected immediately, but only for markets where `lossFactor > 0`, which is exactly when a slash exists ✓.
- Overflow (L856-857): `uint128 × 1e18` ≪ 2^256 and at most 250 additions ✓.
- **Reverts** whenever a market with `lossFactor > 0` is mid-sale. Any `vault.accrueInterest()` during a maker or taker sale of such a market reverts. This is only reachable inside the seller's own tx. The nested-vault case is known (TrustSec R-11).

**Example (from PART A-2, Example 1):** one market, netCredit 997.534, `netRate·ttm` = 0.027327 at the buy → 971.
After 90 days (`netRate·ttm` halves to 0.0136635) → 997.534 / 1.0136635 = **984.09**. At maturity → **997.534**.

### Invariants worth fuzzing (the Certora specs cover parts of these)

1. `marketIds` contains exactly the markets with stored netCredit > 0. `marketData[id].index` = position. Length ≤ 250. (`MarketIdsMidnightAdapter.spec`)
2. Live Midnight net credit ≤ stored net credit, unless force removed. (`NetCreditMidnightAdapter.spec`)
3. `vault.allocation(adapterId)` = Σ stored netCredit (sum of reported changes).
4. For each family id and collateral id: allocation ≥ Σ of the stored netCredit of the adapter's markets with that id (other adapters can add to shared ids).
5. Outside a buy or sale, `realAssets` ≤ Σ live net credit, and it does not revert (`LivenessMidnightAdapter.spec`).
6. A buy increases `realAssets` by ≈ `buyerAssets` (± rounding toward early recognition). A non-forceSellable sale decreases it by ≈ `sellerAssets`.

## `ids(market)` L790-809: which vault caps a position fills

```
[0] adapterId = keccak256(abi.encode("this", adapter))                               // whole adapter
[1] keccak256(abi.encode("collateralParams/rcfThreshold/liquidatorGate/enterGate",
                         collateralParams, rcfThreshold, liquidatorGate, enterGate))   // "family": maturity ignored
[2..] keccak256(abi.encode("collateralToken", token_i)) for each collateral           // SHARED with MorphoMarketV1AdapterV2 (known L-2)
```

Example: a market with collaterals `[WETH, wstETH]` has 4 ids. Two markets that differ only by maturity share all ids.
The VaultV2 rule "ids must not repeat" holds because Midnight forces sorted, unique collateral tokens.
Each position fills its caps with **stored net credit (face value)**, not book value (known L-3).
`deallocate` requires `allocation > 0` for each id. Since the family id is shared across maturities, a 0-asset
forceDeallocate on *any* created market of a held family passes that check (a no-op).

## Duration caps: `onBuy` L586-603 + `durationAllocations` L817-834

Durations are fixed at deployment (≤ 8, strictly increasing, > 0, ≤ uint32). For each duration `d` the cap id is
`keccak256(abi.encode("this/duration", adapter, d))`. The *vault* stores caps for this id but **never an allocation**.
The adapter computes the allocation live from the stored net credit.

```solidity
// onBuy: only durations ≤ ttm of the bought market are affected
while (k < durationsLength && durations[k] <= ttm) k++;
allocations = durationAllocations(k);
for i < k: require(absoluteCap(id_i) > 0); require(allocations[i] <= absoluteCap(id_i));
           require(relCap == WAD || allocations[i] <= firstTotalAssets * relCap / WAD);
```

```solidity
// durationAllocations(length): allocations[j] = Σ netCredit of markets with ttm ≥ durations[j]
for each market: bucket = #durations (among the first `length`) that are ≤ market ttm;
                 if bucket > 0: allocations[bucket−1] += netCredit;
suffix-sum: for j = length−1 down to 1: allocations[j−1] += allocations[j];
```

**Example.** durations = [30d, 90d, 180d]. Markets: M1 (ttm 20d, nc 100), M2 (ttm 60d, nc 200), M3 (ttm 200d, nc 300).
- M1: no duration ≤ 20d → not counted anywhere
- M2: [30d] ≤ 60d → bucket 1 → alloc[0] += 200
- M3: all 3 ≤ 200d → bucket 3 → alloc[2] += 300
- Suffix sum: alloc = [500, 300, 300]: "credit maturing in ≥ 30d" = 500, "≥ 90d" = 300, "≥ 180d" = 300.
- Buying in a market with ttm 100d checks the 30d and 90d caps (not 180d).

Notes:
- Caps are checked **only on buys**. Positions slide into lower buckets as time passes. That is fine, because shorter exposure only loosens caps.
- If durations exist, the curator *must* set non-zero absolute caps for every duration ≤ ttm, or the buys revert (`DurationZeroAbsoluteCap`).
- The check runs after funding and before `vault.allocate`, so the funding withdrawals are already reflected in storage.

## Market list: `removeMarket` L769-778, `marketIdAt` L762-767

```solidity
last = marketIds[len−1]; marketIds[index] = last; marketData[last].index = index; pop();
netRate = 0; maturity = 0; index = 0;     // forceSellable, forceRemoved and minForceSellPrice are KEPT
```

Swap-and-pop. Example: `[A, B, C]`, remove A (index 0) → `[C, B]`, with C.index = 0.
`marketIdAt(i)` reads `keccak256(slot)+i` in assembly without a bounds check. Callers only pass `i < length` ✓.

## `PackedDurationsLib` (31 lines)

```solidity
get(packed, i)   = uint32(uint256(packed >> (32*i)))  // i < 8, else returns 0 ("unspecified")
pack(durations)  = OR of (d_i << (32*i))
unpack(packed,n) = [get(packed,0..n-1)]
```

Example: [30d=2,592,000, 90d=7,776,000] → `packed = 2,592,000 | (7,776,000 << 32)`, so `get(packed, 1)` = 7,776,000.
The constructor guarantees that each value is ≤ uint32 and that the count is ≤ 8, so `pack` never bleeds into the next slot.

## `MidnightAdapterFactory` (42 lines)

```solidity
constructor(address _midnight)  // one factory per Midnight instance
createMidnightAdapter(parentVault, durations, enterGateFactory, preSalt):
  salt = keccak256(abi.encode(preSalt, msg.sender));   // front-run-proof CREATE2
  adapter = new MidnightAdapter{salt}(parentVault, midnight, durations, enterGateFactory);
  isCreated[adapter] = true;
```

- **Permissionless** with an arbitrary `parentVault` and `enterGateFactory`. `isCreated` is what IKR gates trust (PART B).
- `MidnightAdapter` is compiled with `optimizer_runs = 833` so the factory fits EIP-170 (`foundry.toml`).

## `interfaces/IMidnightAdapter.sol` (197 lines)

- `MarketData` struct (L10-23), events (L30-69), errors (L73-118), getters.
- There are three interfaces: `IMidnightAdapterBase` (shared), `IMidnightAdapterStaticTyping` (marketData returns a tuple, as the auto-getter does, and is inherited by the contract for compiler checking), and `IMidnightAdapter` (marketData returns the struct, for integrators).
- Minor: `inForceDeallocate()` is public on the contract but missing from the interface (Info at most).
- `IMidnightAdapterFactory.sol`: events plus `midnight()`, `isCreated()`, `createMidnightAdapter()`.
