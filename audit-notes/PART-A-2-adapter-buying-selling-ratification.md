# PART A-2: Trading: `take`, `isRatified`, `onBuy`, `onSell` (MidnightAdapter L356-373, L488-700)

There are four ways the adapter trades. Learn this table first:

| Path | Who starts it | Adapter is | Midnight calls on adapter | Ratified by |
|---|---|---|---|---|
| **Taker buy** | allocator → `adapter.take(sellOffer)` | taker & buyer | `onBuy` (as takerCallback) | counterparty's ratifier |
| **Taker sell** | allocator → `adapter.take(buyOffer)` | taker & seller | `onSell` (as takerCallback) | counterparty's ratifier |
| **Maker buy** | **anyone** takes the adapter's buy offer | maker & buyer | `isRatified`, then `onBuy` (as offer.callback) | adapter → sub-ratifier |
| **Maker sell** | **anyone** takes the adapter's sell offer | maker & seller | `isRatified`, then `onSell` (as offer.callback) | adapter → sub-ratifier |
| IKR (PART A-3) | anyone, via `vault.forceDeallocate` | maker & seller, *and* buyer callback | `isRatified` (bypassed), `onBuy` (IKR branch) | bypass |

---

## `take()` L356-373

```solidity
359 require(isAllocator(msg.sender));
360 require(offer.market.loanToken == asset);
361 require(!liquidationLocked(IdLib.toId(offer.market)), SellInProgress()); // not inside a sale of this market
362 emit Take(msg.sender);
363 IMidnight(midnight).take(
        offer, ratifierData, units,
        address(this),                              // taker
        offer.buy ? address(this) : address(0),     // receiverIfTakerIsSeller: proceeds come to the adapter on sells; must be 0 on buys
        address(this),                              // takerCallback → onBuy (if buying) or onSell (if selling)
        takerCallbackData);                         // buy: abi.encode(fundingAdapter, fundingData); sell: must be "" (L629)
```

- `offer.maker == adapter` would revert in Midnight (`SelfTake`).
- No `midnight` field check is needed: a market with another `midnight` has a different id, and `touchMarket` reverts on creation.
- There is no slippage parameter (known TrustSec L-4). Per-trade guardrails in `onBuy`/`onSell` act as bounds.

## `isRatified()` L488-506 (view)

Midnight calls this when *someone takes an adapter maker offer* (because `offer.ratifier == adapter`).

```solidity
493 if (inForceDeallocate) return CALLBACK_SUCCESS;      // IKR bypass (see PART A-3 for why this is safe)
494 require(!liquidationLocked(id), SellInProgress());   // no maker trades on a market being sold
496 require(offer.market.midnight == midnight);
497 require(offer.market.loanToken == asset);
498 require(offer.maker == address(this));
499 require(offer.callback == address(this));            // CRITICAL: guarantees onBuy/onSell bookkeeping runs
501 require(offer.buy || offer.receiverIfMakerIsSeller == address(this)); // sale proceeds must reach the adapter
503 (address subRatifier, bytes memory subRatifierData) = abi.decode(ratifierData, (address, bytes));
504 require(isSubRatifier[subRatifier]);
505 return IRatifier(subRatifier).isRatified(offer, subRatifierData, taker);  // the sub-ratifier decides price and size
```

Why L499 matters: if a maker offer could have `callback == 0`, credit would leave or enter the adapter **without**
updating `marketData`. `realAssets` and caps would then be wrong (theft or overvaluation). So every maker trade *must*
hit `onBuy`/`onSell`, and the `inForceDeallocate` bypass is the only exception. Keep that in mind.

Not checked here: `offer.ratifier == this` (known, Cantina 3.2.9; Midnight enforces it anyway via the authorization in the constructor),
`reduceOnly`, `start/expiry`, `group`, sizes. Those are part of the sub-ratifier's signed leaf (Part C).

---

## `onBuy()` L510-615: the adapter is the BUYER

Signature (from Midnight): `onBuy(id, market, buyerAssets, units, pendingFeeIncrease, buyer, data)`.
At this moment the Midnight state **already shows the new credit**, but **no tokens have moved**.
After `onBuy` returns, Midnight pulls `buyerAssets` from the adapter (the payer = buyer callback).

### Step by step (normal branch, L527-612)

```solidity
519 require(msg.sender == midnight);
520 if (inForceDeallocate) { ...IKR branch, see A-3... } else {
528   require(buyer == address(this));           // stops strangers who set takerCallback = adapter (adapter would become PAYER!)
529   require(block.timestamp < market.maturity);
530   uint256 ttm = market.maturity - block.timestamp;
531   require(ttm <= maxTtm);
533   require(!forceRemoved); 534 require(!forceSellable);
535   uint256 boughtNetCredit = units - pendingFeeIncrease;   // units = credit increase (adapter never has debt)
536   require(boughtNetCredit >= buyerAssets, BuyAtLoss());    // never pay more than net face value
537   require((boughtNetCredit - buyerAssets) * WAD >= minNetBuyRate * ttm * buyerAssets);
      //       per-trade simple rate  ≥ minNetBuyRate    ⇔ (q - p)/(p·ttm) ≥ minRate
539   uint128 newNetCredit = currentNetCredit(id);  // live from Midnight: post-slash + bought
540   uint256 oldNetCredit = _marketData.netCredit; // stored (may be stale-high if bad debt happened)
541   uint64  oldNetRate   = _marketData.netRate;
542   _marketData.netCredit = newNetCredit;
543   if (newNetCredit > 0) {
544     uint256 amortizedValue = (newNetCredit - boughtNetCredit).mulDivDown(WAD, WAD + oldNetRate * ttm) + buyerAssets;
          // book value of the pre-existing position at its old rate + what we pay now
547     _marketData.netRate = (newNetCredit - amortizedValue).mulDivDown(WAD, amortizedValue * ttm).toUint64();
          // new rate such that newNetCredit / (1 + r·ttm) ≈ amortizedValue
          // reverts with div-by-0 if amortizedValue == 0 (no prior value AND buyerAssets == 0)
          // reverts on uint64 overflow for absurd rates
548     if (oldNetCredit == 0) { require(marketIds.length < 250); store maturity, index; push(id); }
555   } else if (oldNetCredit > 0) removeMarket(id);   // only possible if bad debt wiped the position and units == pendingFee
561   (inProgressBuyMarketId, inProgressBuyNetCredit, inProgressBuyNetRate) = (id, newNetCredit - boughtNetCredit, oldNetRate);
564   if (newNetCredit > 0 && oldNetCredit == 0) require(gate is OK);   // see PART B; only on FIRST entry
575   IVaultV2(parentVault).accrueInterest();      // realAssets() now sees the pre-buy values via the transients
576   clear inProgressBuy*;
578   (address fundingAdapter, bytes memory fundingData) = abi.decode(data, (address, bytes));
579   if (fundingAdapter == address(this)) {                         // self-fund from another (or the same!) market
580     (ids, change) = withdrawToVault(abi.decode(fundingData, (Market)), buyerAssets);  // Midnight → adapter
581     vault.deallocate(address(this), abi.encode(ids, change), buyerAssets);           // adapter → vault (returnExactBytes branch)
582   } else if (fundingAdapter != address(0)) vault.deallocate(fundingAdapter, fundingData, buyerAssets);
      // (address(0) → use vault idle)
587-603   duration caps (PART A-4)
606   vault.allocate(address(this), abi.encode(ids(market), newNetCredit - oldNetCredit), buyerAssets);
      // vault: accrue (no-op now) → transfer buyerAssets to adapter → adapter.allocate returns exactly these bytes → caps
613 SafeERC20Lib.forceApproveMax(asset, midnight);   // so Midnight can pull buyerAssets
614 return CALLBACK_SUCCESS;
```

### Example 1: fresh market

ttm = 180 days = 15,552,000 s. The allocator takes Bob's **sell** offer at price 0.97 for 1,000 units. The settlement fee is 0.1%, so the buyer price is 0.971. The continuous fee is 0.5%/yr.
- `buyerAssets` = 971, `units` = 1000, `pendingFeeIncrease` = 2.466 → `boughtNetCredit` = 997.534
- L536: 997.534 ≥ 971 ✓
- L537 per-trade rate = 26.534 / (971 × ttm) → **5.54% APR**. It passes if `minNetBuyRate` ≤ that.
- old = 0 → amortizedValue = 0 + 971 → `netRate = 26.534/(971·ttm)` ≈ **1.757e9** (WAD/s)
- `realAssets` now = 997.534 / (1 + 0.027327) = **971**. There is no instant gain; the book equals the cost.

### Example 2: blending into an existing position

Existing: 500 net credit with `r·ttm` = 0.04 now (book 480.77). Buy as above.
- newNetCredit = 1,497.534; amortizedValue = 480.769 + 971 = 1,451.769
- new `r·ttm` = (1,497.534 − 1,451.769) / 1,451.769 = 0.031524
- Book after = 1,497.534 / 1.031524 = 1,451.77 = old book + paid ✓

**Rounding:** amortizedValue is floored (L544), then the rate is floored (L547). Flooring the rate makes the book ≥ the target, so interest is
recognized a hair early (documented L22). A zero-unit fill keeps the book exactly (I checked: `floor(N·W/(W+r'·t)) = A`
when `r' = floor((N−A)W/(A·t))`). The old Cantina "zero-fill drift" finding no longer causes an increase in value.

### What to attack in `onBuy`

1. **Callback reentrancy window**: `accrueInterest` (L575), the funding deallocate (L581-583), and `allocate` (L606) are all external calls *after* state writes. Midnight's seller callback (the counterparty's `onSell`) runs *after* `onBuy` returns. Can a nested op in the window make stored netCredit ≠ the sum of reported changes? (TrustSec R-13 analysed this and found it safe. Re-verify against the **new** code.)
2. **Self-funding from the same market** (`fundingMarket == market`): withdrawToVault re-reads and re-stores netCredit after the buy wrote it. The changes still sum correctly: `(N2−N1) + (N1−old)`. But `netRate` was computed for N1 and is kept for N2. Is the valuation still right? (It's a gain, not a loss: withdrawing at face value something booked below face.)
3. **L548 push vs L555 remove ordering** with the transient override, and `removeMarket` inside the self-funding withdraw.
4. **Enter-gate check only on first entry** (L564): can the adapter hold credit in a bad-gate market without ever passing through a "first entry"?
5. **Maker buy offers can be filled by anyone**: dust takes (0-asset buys), filling up to 250 markets, picking the worst moment (e.g. right before bad debt). Known classes, but check for new twists.

---

## `onSell()` L617-700: the adapter is the SELLER

Signature: `onSell(id, market, sellerAssets, units, pendingFeeDecrease, seller, receiver, data)`.
At this moment the adapter **has already received** `sellerAssets` (receiver = adapter, enforced by `take` L369 or `isRatified` L501).

```solidity
627 require(msg.sender == midnight);  628 require(seller == address(this));  629 require(data.length == 0);
631 require(!forceRemoved);
633 uint128 newNetCredit = currentNetCredit(id);            // post-sale, post-slash
634 uint256 soldNetCredit = units - pendingFeeDecrease;     // net credit that left
635 uint256 oldNetCredit = _marketData.netCredit;  636 _marketData.netCredit = newNetCredit;
638 if (forceSellable) {
639   require(sellerAssets >= soldNetCredit.mulDivUp(minForceSellPrice, WAD));   // the only check; loss realized
    } else {
641   uint256 ttm = market.maturity.zeroFloorSub(block.timestamp);              // 0 after maturity
642   require(sellerAssets >= soldNetCredit.mulDivUp(WAD, WAD + maxNetSellRate * ttm));  // implied sale rate ≤ maxNetSellRate
643   uint256 soldAmortizedValue = disc(newNetCredit + soldNetCredit) - disc(newNetCredit);  // at the stored netRate
645   shortfall = soldAmortizedValue.zeroFloorSub(sellerAssets);
646   if (shortfall > 0) {
647     require(shortfall <= shortfallAllowance);  648 shortfallAllowance -= shortfall;
653     for each active market i:
656       require(i == id || !liquidationLocked(i), OtherSellInProgress());  // nested sale elsewhere → stale storage
657       netCredit_i = lossFactor(i)==0 ? stored : currentNetCredit(i);
660       amortized_i = disc_i(netCredit_i);  totalInterest += netCredit_i − amortized_i;
667     require(shortfall <= totalInterest, ShortfallTooHigh());
669     for each market i with interest:
673       target_i = amortized_i + ceil(shortfall × interest_i / totalInterest);   // proportional share, rounded UP
678       newRate_i = floor((netCredit_i − target_i)·WAD / (target_i · ttm_i));  // rate that values it at target
680       netRate_i = newRate_i;  realizedShortfall += disc(newRate_i) − amortized_i;
685       if (realizedShortfall >= shortfall) break;                              // later markets untouched
      }
    }
690 if (newNetCredit == 0 && oldNetCredit > 0) removeMarket(id);
693 vault.deallocate(address(this), abi.encode(ids(market), newNetCredit − oldNetCredit), sellerAssets);
    // adapter must be allocator/sentinel; vault pulls sellerAssets from the adapter
```

### Example 3: sale with a shortfall

Market A: 1,000 net credit, `r·ttm` = 0.05 (book 952.38). Market B: 2,000 net credit, `r·ttm` = 0.06 (book 1,886.79). Idle = I.
Sell 400 net credit of A for 375.
- L642: needs `maxNetSellRate·ttm` ≥ 400/375 − 1 = 0.0667.
- soldAmortized = 952.381 − 571.429 = **380.952** → shortfall = **5.952** (needs allowance ≥ 5.952)
- interest: A (post-sale 600) = 600 − 571.429 = 28.571; B = 2,000 − 1,886.792 = 113.208; total = 141.779
- A target = 571.429 + 1.1995 = 572.628 → `r·ttm` = 0.04780. realized = 1.1995 < 5.952 → continue
- B target = 1,886.792 + 4.7527 = 1,891.545 → `r·ttm` = 0.05734. realized = 5.952 → break
- **Totals:** before 952.381 + 1,886.792 + I = 2,839.173 + I. After: 572.628 + 1,891.545 + (I + 375) = **2,839.173 + I** ✓. No book loss; future interest drops by 5.95.

### Example 4: forceSellable sale

`minForceSellPrice` = 0.8e18. Sell 400 net credit for 320 (the minimum). Book falls by 380.95, idle rises by 320, so **totalAssets falls by 60.95** at the next accrual. No rates change and no allowance is consumed. If `minForceSellPrice` = 0 (the default!), the sale can be at price 0 (known, Cantina 3.2.4).

### Example 5: non-forceSellable sale after maturity

ttm = 0 → L642 requires `sellerAssets ≥ soldNetCredit` (≥ face), and soldAmortized = sold → no shortfall possible.

### What to attack in `onSell`

1. **Nested sales of the same market**: during a maker sale of A, the taker's `onBuy` can take *another* adapter sell offer in A. The inner `onSell` sees `newNetCredit` reflecting both sales but `soldNetCredit` of the inner one only. I worked it through: the reported changes sum correctly, and the shortfall uses a linear `disc` (only rounding differs). Worth a fuzz test.
2. **The "sold market itself" in the loop**: its netCredit has already been overwritten with the post-sale value (L636) ✓.
3. **Bad debt realized inside the buyer callback** (documented L45-46): the market is overvalued by ≤ shortfall right after.
4. **Cascade**: lowering other markets' rates *raises their book value*. Resting fixed-price sell offers (PriceRatifier) in those markets can turn from "above book" into "below book" and produce more shortfall, consuming the allowance. This is bounded by `shortfallAllowance` and `maxNetSellRate` (see `90-leads`).
5. **Division by zero**: `target_i × ttm_i` is 0 only if ttm_i = 0, but then interest_i = 0 and the market is skipped (L672) ✓. target_i ≥ 1 when shortfall > 0 ✓.
6. **Gas**: 250 markets × (lossFactor + maybe updatePositionView + liquidationLocked) external calls.
