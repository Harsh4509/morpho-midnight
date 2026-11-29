# 02: Background: Midnight and VaultV2 (out of scope, but required)

The adapter is roughly 1,000 nSLOC of glue between two large out-of-scope systems. Most bugs in glue code
come from a wrong assumption about *the other side*, so this file is a primer on exactly the parts the adapter uses.
Midnight was read at the commit locked in `foundry.lock` (`4e2570e5`, `lib/midnight/src/Midnight.sol`).

---

## Part 1: Midnight (fixed-rate, fixed-maturity lending)

### 1.1 Markets

```solidity
struct Market { uint256 chainId; address midnight; address loanToken; CollateralParams[] collateralParams;
                uint256 maturity; uint256 rcfThreshold; address enterGate; address liquidatorGate; }
```

- A market is **just a struct**. Its id is `IdLib.toId(market)`, the CREATE2 address of a tiny contract whose code stores `abi.encode(market)`, deployed by `market.midnight`. Changing *any* field (maturity, gate, oracle, …) gives a different market.
- `touchMarket(market)` creates it on first use. It checks `chainId == block.chainid`, `midnight == address(this)`, `maturity ≤ now + 100y`, that collateral params are sorted and unique (1..128), and that LLTVs and cursors are enabled. It then copies the default fees. "Created" ⇔ `tickSpacing(id) > 0`.
- `toMarket(id)` decodes the struct back from that code (`forceRemove` uses this).

### 1.2 Positions: credit, pendingFee, debt

```solidity
struct Position { uint128 credit; uint128 pendingFee; uint128 lastLossFactor; uint128 lastAccrual; uint128 debt; ... }
```

- **credit** = units owed to the lender at maturity. One unit = 1 loan token at maturity.
- **debt** = units the borrower owes at maturity.
- **pendingFee** = Midnight's continuous fee not yet charged. When a buyer gains `c` units of credit:
  `pendingFee += c * continuousFee * ttm / WAD` (Midnight L373-374).
- Accrual (`updatePositionView`, L794-816): `fee = pendingFee * elapsed / (maturity - lastAccrual)`, then **both** `credit -= fee` and `pendingFee -= fee`.
  **So `credit - pendingFee` never changes with time.** The adapter calls this quantity **net credit**, and relies on its time-invariance (adapter L748: "It does not change with time").

**Example:** buy 1,000 units, `continuousFee` = 0.5%/yr, ttm = 180 days.
pendingFee = 1000 × 0.005 × 180/365 = 2.466 → net credit = 997.534.
90 days later, 1.233 has accrued: credit = 998.767, pendingFee = 1.233 → net credit is still 997.534.

- **Bad debt / slashing.** When `liquidate` realizes bad debt, the market's `lossFactor` rises (L621-636). On any later read or update of a lender:
  `postSlashCredit = credit * (MAX - lossFactor) / (MAX - lastLossFactor)`, and pendingFee is reduced pro rata.
  If `lossFactor == 0`, no slash ever happened, so the stored credit is exact. The adapter's `realAssets` uses exactly this shortcut (adapter L848).

- **Selling more than you own = borrowing.** In `take`, if the seller's `units > credit`, the excess becomes **debt** (L370-372). It must then pass `isHealthy` at the end (L469), so a seller with no collateral reverts. The adapter has no collateral, so it can never end up in debt.

### 1.3 Withdraw

`withdraw(market, units, onBehalf, receiver)`: burns `units` of credit and pays `units` tokens from `withdrawable`. Liquidity comes from repayments and liquidations, *before or after* maturity. pendingFee is decreased pro rata (rounded up), so withdrawing early **escapes the remaining pending fee** on the withdrawn part.

### 1.4 Offers and ticks

```solidity
struct Offer { Market market; bool buy; address maker; uint256 start; uint256 expiry; uint256 tick; bytes32 group;
               address callback; bytes callbackData; address receiverIfMakerIsSeller; address ratifier;
               bool reduceOnly; uint128 maxUnits; uint128 maxAssets; uint256 continuousFeeCap; }
```

- Offers are **not stored on-chain**. A taker submits the full struct, and Midnight asks `offer.ratifier.isRatified(offer, ratifierData, taker)` whether the maker approved it. The maker must have authorized the ratifier: `isAuthorized[maker][ratifier]` (L343).
- **tick → price** (`TickLib.tickToPrice`): a logistic curve. **Tick 0 = price 0**, tick 3372 = 0.5, **tick 6744 (MAX_TICK) = 1.0**. Prices are rounded to multiples of 1e-7.
  (I computed this numerically: tick 0 → 0, tick 4 → 1e-7, tick 1000 → 7.3e-6, tick 6000 → 0.999998.)
  **The adapter's IKR offer uses `tick: 0`, i.e. price 0.** This is deliberate (see PART-A-3).
- `maxAssets` XOR `maxUnits` must be non-zero. `consumed[maker][group]` tracks fills across all offers in a group. `setConsumed` can only **increase** it; setting it to `uint128.max` cancels the group (except for 0-asset takes).
- `reduceOnly`: the maker must not *increase* credit (on a buy) or *increase debt* (on a sell).

### 1.5 `take()`: the core flow, in order (Midnight L320-472)

1. `taker == msg.sender || isAuthorized[taker][msg.sender]`
2. `touchMarket`, lossFactor not maxed, cap XOR, `continuousFee ≤ offer.continuousFeeCap`, `tick % tickSpacing == 0`, start/expiry, **`maker != taker`**, the unused receiver is 0, the ratifier is authorized, **`ratifier.isRatified(...) == CALLBACK_SUCCESS`** (a *view* call, i.e. STATICCALL)
3. Prices: `fee = settlementFee(id, ttm)`.

| | `offer.buy = true` (maker buys) | `offer.buy = false` (maker sells) |
|---|---|---|
| buyer / seller | maker / taker | taker / maker |
| sellerPrice / buyerPrice | `price − fee` / `price` | `price` / `price + fee` |
| rounding of assets | **down** (favours maker) | **up** (favours maker) |
| buyerCallback / sellerCallback | `offer.callback` / `takerCallback` | `takerCallback` / `offer.callback` |
| **payer** | buyerCallback, else maker | buyerCallback, else `msg.sender` |
| receiver of sellerAssets | `receiverIfTakerIsSeller` | `offer.receiverIfMakerIsSeller` |

4. Consumed check, `_updatePosition` for buyer and seller (slash and accrue)
5. Compute `buyerCreditIncrease`, `sellerCreditDecrease`, `sellerDebtIncrease`, `buyerPendingFeeIncrease`, `sellerPendingFeeDecrease = ceil(pendingFee·sold/credit)`
6. reduceOnly and post-maturity debt checks; **enter-gate checks** `enterGate.canIncreaseCredit(buyer)` / `canIncreaseDebt(seller)`. These are `view` in `IEnterGate`, so they are STATICCALLs.
7. **Write all state** (positions, totalUnits, claimable fee, consumed)
8. **Set the liquidation lock for the seller** (transient `(id, seller)`)
9. **`buyerCallback.onBuy(id, market, buyerAssets, units, buyerPendingFeeIncrease, buyer, data)`**
10. `transferFrom(payer → Midnight, buyerAssets − sellerAssets)` (the fee), then `transferFrom(payer → receiver, sellerAssets)`
11. **`sellerCallback.onSell(id, market, sellerAssets, units, sellerPendingFeeDecrease, seller, receiver, data)`**
12. Unlock (only if it was not already locked) and require that the seller is healthy

Key consequences for the adapter:
- In `onBuy`, Midnight state is *already updated*, but **no tokens have moved yet**. The buyer callback's job is to have the funds ready and approved.
- In `onSell`, the seller has **already received** `sellerAssets`.
- During the callbacks, `liquidationLocked(id, seller) == true`. The adapter uses this as a "sale in progress" flag.
- Callbacks run *after* state writes, so callbacks may re-enter Midnight (nested takes on the same or other markets are possible).

### 1.6 Fees

- **Settlement fee**: piecewise-linear in ttm with 7 breakpoints (0d, 1d, 7d, 30d, 90d, 180d, 360d). Max 0.5% at 360d. Charged to the buyer on sell offers and to the seller on buy offers (see the table). The fee setter can change it at any time.
- **Continuous fee**: max 1%/yr, fixed per lender at entry via `pendingFee`.

### 1.7 Authorization

`isAuthorized[a][b]`: `b` can do *anything* for `a`: take as `a`, withdraw `a`'s credit, set consumed, and **authorize others for `a`**. It is not scoped. The sub-ratifiers in Part C reuse this mapping to let allocators delegate.

### 1.8 Gates

`IEnterGate { canIncreaseCredit(account) view; canIncreaseDebt(account) view; }`: checked only when credit or debt *increases*. A gate never blocks exiting.

---

## Part 2: VaultV2 (the parent vault)

Line numbers below refer to `src/VaultV2.sol`.

| Function | What matters for the adapter |
|---|---|
| `allocate(adapter, data, assets)` L534 → `allocateInternal` L539 | Caller must be an **allocator**. `accrueInterest()` → transfer `assets` to the adapter → `adapter.allocate(data, assets, msg.sig, msg.sender)` returns `(ids, change)` → for each id: `allocation += change`, require `absoluteCap > 0`, `allocation ≤ absoluteCap`, `relativeCap == WAD \|\| allocation ≤ firstTotalAssets × relCap` |
| `deallocate(adapter, data, assets)` L562 → `deallocateInternal` L567 | Caller must be an **allocator or sentinel**. **No accrual.** `adapter.deallocate(data, assets, msg.sig, msg.sender)` → for each id: require `allocation > 0`, `allocation += change` → `transferFrom(adapter → vault, assets)` |
| `forceDeallocate(adapter, data, assets, onBehalf)` L790 | **Anyone.** `deallocateInternal` (msg.sig = forceDeallocate selector, msg.sender = caller) → penalty = `assets × forceDeallocatePenalty[adapter]` (≤ 2%) → `withdraw(penalty, vault, onBehalf)` burns `onBehalf`'s shares. That `withdraw` calls `accrueInterest` **after** the deallocation. |
| `exit` (withdraw/redeem) L766 | If idle < assets and a liquidity adapter is set, calls `deallocateInternal(liquidityAdapter, …)` with msg.sender = user. This is why the Midnight adapter must not be the liquidity adapter. |
| `accrueInterest` L610 | Once per tx: `firstTotalAssets` (transient) is set on the first call; later calls in the same tx are no-ops. `realAssets = idle + Σ adapter.realAssets()`; `newTotalAssets = min(realAssets, last + maxRate × elapsed)`. |
| roles | `curator()`, `isAllocator(x)`, `isSentinel(x)`, `absoluteCap(id)`, `relativeCap(id)`, `allocation(id)`, `firstTotalAssets()`, `balanceOf(x)` |

Important VaultV2 adapter rules (L57-69):
- Adapters must report changes such that **the sum of changes = the current position**, for each id.
- `realAssets` must not re-enter the vault.
- `deallocate` must leave the vault with approval for `assets`.
- Ids must not repeat.
- `forceDeallocate` must always be possible (non-custodial guarantee). **This is the adapter's #1 liveness property.**

### Example: how a vault's share price moves when the adapter books credit

Vault idle = 10,000. The allocator buys 1,000 units (net) for 971 assets, 180 days out.
- Before: idle 10,000, adapter 0 → totalAssets 10,000.
- After: idle 9,029, adapter `realAssets` = 997.534 / (1 + r·ttm) = 971 → still 10,000 (no instant gain).
- 90 days later: adapter is worth ≈ 984.1, so totalAssets ≈ 10,013.1. Interest accrues linearly in "simple interest" form.
- At maturity: 997.534 → +26.5 total interest.
