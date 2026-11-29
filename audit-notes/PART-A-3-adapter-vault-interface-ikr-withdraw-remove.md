# PART A-3: Vault interface: `allocate`, `deallocate` (in-kind redemption), `withdrawToVault`, `forceRemove`, `skim`

MidnightAdapter L378-483, L716-759.

## How the vault and the adapter talk

The vault calls `adapter.allocate/deallocate(data, assets, selector, sender)`, where `selector` = the vault function
that was called (`msg.sig`) and `sender` = who called the vault. The adapter **uses `selector` and `sender` to decide what to do**:

| Vault entry | `selector` | `sender` | Adapter branch |
|---|---|---|---|
| `vault.allocate` called by the **adapter itself** from `onBuy` L606 | allocate | adapter | `allocate`: `returnExactBytes(data)` |
| `vault.allocate` called by a human allocator | allocate | allocator | `allocate` **reverts** (`SelfAllocationOnly`). Allocators must buy via `take`/offers instead |
| deposit through the liquidity adapter | deposit/mint | user | `allocate` reverts. That is why it must not be the liquidity adapter |
| `vault.forceDeallocate` by anyone | **forceDeallocate** | caller | **IKR branch** L427-477 |
| `vault.deallocate` by an allocator or sentinel | deallocate | allocator/sentinel | `withdrawToVault(abi.decode(data,(Market)), assets)` L478-479 |
| `vault.deallocate` called by the **adapter itself** (`onSell`, `forceRemove`, self-funded `onBuy`) | deallocate | adapter | `returnExactBytes(data)` L480-481 |
| withdraw/redeem via liquidity adapter (misconfiguration) | withdraw/redeem | user | `withdrawToVault`: anyone could trigger withdrawals |

`returnExactBytes` (L741-745) uses assembly `return(data)`, so the call ends with `data` as raw return bytes.
The adapter has already ABI-encoded `(bytes32[] ids, int256 change)` itself, which avoids re-computing ids.

`allocate` (L406-414) is `view`. It returns the bytes the adapter itself passed. The vault then does the cap checks.

`deallocate` always starts with `SafeERC20Lib.forceApproveMax(asset, parentVault)` (L426). This satisfies the VaultV2 rule that the vault must be able to pull `assets`.

---

## The IKR / forceDeallocate branch, L427-477 (most important new code)

**Goal:** a vault shareholder can always exit, even when every Midnight market is illiquid. They do it by **buying the
adapter's credit at face value plus the settlement fee**, which puts cash into the vault, and then withdrawing that cash.

```solidity
428 (Market memory market, address taker) = abi.decode(data, (Market, address));
429 require(taker == sender || IMidnight(midnight).isAuthorized(taker, sender));   // nobody can force credit on you
430 require(IVaultV2(parentVault).balanceOf(taker) > 0, TakerHasNoShares());       // ≥ 1 wei share
431 require(market.loanToken == asset);
433 require(!liquidationLocked(marketId));          // not during a sale of this market
435 require(!forceRemoved);
436 Offer memory offer = Offer({ market, buy: false, maker: address(this), start: 0, expiry: max,
        tick: 0,                       // PRICE 0  (tick 0 → tickToPrice = 0)
        group: bytes32(0), callback: address(0),   // no onSell: we're already inside deallocate
        callbackData: "", receiverIfMakerIsSeller: address(this), ratifier: address(this),
        reduceOnly: true,              // the adapter can never go into debt
        maxUnits: 0, maxAssets: type(uint128).max, continuousFeeCap: type(uint256).max });
453 uint256 settlementFeeAssets = assets.mulDivUp(midnight.settlementFee(marketId, ttm), WAD);
456 SafeERC20Lib.safeTransferFrom(asset, sender, address(this), assets + settlementFeeAssets);  // REAL payment, out-of-band
457 if (market.enterGate != 0 && enterGateFactory != 0 && enterGateFactory.isCreated(market.enterGate)) {
462   IIKRCompatibleEnterGate(market.enterGate).admit(taker, factory);   // lets taker pass canIncreaseCredit
463   admitting = true;
    }
465 inForceDeallocate = true;
469 IMidnight(midnight).take(offer, hex"", assets /*units*/, taker, address(0), address(this) /*takerCallback*/, hex"");
471 uint128 newNetCredit = currentNetCredit(marketId);
474 if (newNetCredit == 0 && oldNetCredit > 0) removeMarket(marketId);
477 return (ids(market), newNetCredit − oldNetCredit);
```

### Why price 0?

Midnight computes, for a sell offer at price 0: `sellerAssets = units·0 = 0` and `buyerAssets = ceil(units·fee)`.
- The payer is the buyer callback, which is **the adapter** (`takerCallback = this`), so the adapter pays Midnight the fee.
- The receiver of sellerAssets (0) is the adapter.
- The **face value** (`assets`) was collected from `sender` at L456 and stays in the adapter, so the vault can pull it.
- `settlementFeeAssets` (L453) = `ceil(assets·fee/WAD)`, which is *exactly* Midnight's `buyerAssets − sellerAssets`. I checked that the formulas are identical, so there is no 1-wei mismatch.
- Using `maxAssets = uint128.max` with sellerAssets = 0 makes the `consumed` check `consumed + 0 ≤ max` always pass, **even if an allocator calls `setConsumed(0, uint128.max)`**. So allocators cannot block IKR that way.

### Why the `isRatified` bypass is safe (and what would break it)

While `inForceDeallocate == true`, `isRatified` returns SUCCESS for **any** offer whose ratifier is the adapter, and
`onBuy` returns SUCCESS for **any** take, with no bookkeeping. If attacker code could run in that window, it could take a
fake adapter sell offer at price 0 with `callback = 0` and `receiver = attacker`, and **steal every market's credit**.
I checked the window, from L465 until `onBuy` clears the flag at L522. Everything that executes:
1. Midnight `take` prologue: `touchMarket` (the market exists, so no CREATE; even CREATE runs fixed init code), then `isRatified` on the adapter (view).
2. `IEnterGate.canIncreaseCredit(taker)`: **declared `view` in Midnight's `IGate.sol`, so it is a STATICCALL.** Even a malicious gate cannot re-enter state-changing code.
3. Midnight state writes, the event, and the lock.
4. `adapter.onBuy`, which clears the flag **before** any token transfer.
→ There is **no** non-view external call in the window. The token `transferFrom` (L456) and `admit` (L462) happen *before* the flag is set.
**Conclusion: safe as written.** If you find any way to run a CALL in that window, it would be critical. Keep this as a mental test for every other path.

### Worked example (IKR)

Alice holds shares. In market M (ttm 90d, settlement fee 0.05%), the adapter has credit 1,000 and pendingFee 2 (net 998).
1. Alice calls `midnight.setIsAuthorized(adapter, true, alice)` and `asset.approve(adapter, 100.05)`.
2. Alice calls `vault.forceDeallocate(adapter, abi.encode(M, alice), 100, alice)`.
3. The adapter pulls **100.05** from Alice and admits her in M's gate (if it's a factory gate).
4. Midnight take, 100 units at price 0: Alice gets +100 credit (+ her own pendingFee). The adapter loses 100 credit and `ceil(2·100/1000)` = 0.2 pendingFee. The adapter pays 0.05 to Midnight.
5. `onBuy` (IKR branch) clears the flags and unadmits Alice.
6. New net credit = 900 − 1.8 = 898.2 → change **−99.8**. The vault pulls **100** from the adapter.
7. Penalty (say 1%) = 1 asset of Alice's shares, burned to the vault. `accrueInterest` runs now: the adapter's book fell by ≈ the discounted value of 99.8 (e.g. 97.9), and idle rose by 100, so the vault *gains* ≈ 2.1.
8. Alice redeems her remaining shares for the freed cash. Typically she does all of this with a flash loan; see `MidnightAdapterExitRouter` in the integration test.

**Who wins and who loses?** Alice pays face value for credit worth less than face, so the vault always gains. Depositors cannot be hurt by IKR itself.
The cost is borne by the exiter (fee + penalty + discount), which is the intended deterrent.

### Things to attack in the IKR branch

- **Liveness (non-custodial guarantee).** List every `require` that could make IKR revert when the user is honest. L429-435, Midnight `take` checks (lossFactor maxed, tick spacing (0 always divides), gate), the vault's deallocate `allocation > 0` per id, `safeTransferFrom`, the vault penalty `withdraw` (gates on vault shares). Can a **curator/allocator** make any of these fail *without a timelock*? That would be a valid finding (it breaks a design guarantee).
- `taker` is decoded from user data: can `taker ≠ sender` grief someone? It needs a Midnight authorization from the taker (L429).
- Settlement fee read at L453 vs Midnight's own read: the same block and the same id. `admit` runs in between, but the gate cannot change Midnight fees.
- `assets` is gross units, so the user buys gross credit. The vault's allocation drops by *net* (assets − pfd). Check that the units mismatch doesn't break the caps' `allocation ≥ 0`.
- The adapter must have **no vault role** for this path. Verify that no internal call needs one.

---

## `withdrawToVault(market, withdrawnAssets)` L718-738 (internal)

Reached by `vault.deallocate` (allocator/sentinel) and by `onBuy` self-funding.

```solidity
722 require(market.loanToken == asset);   724 require(!liquidationLocked(id));   726 require(!forceRemoved);
729 IMidnight(midnight).withdraw(market, withdrawnAssets, address(this), address(this));   // needs withdrawable liquidity
731 newNetCredit = currentNetCredit(id);  old = stored;  stored = new;
734 if (new == 0 && old > 0) removeMarket(id);
737 return (ids(market), new − old);      // the vault pulls exactly withdrawnAssets afterwards
```

- `withdrawnAssets = 0` is allowed. It syncs storage after bad debt (L717).
- Withdrawing before maturity (after early repayments) realizes the remaining discount as instant yield (known, Cantina 3.6.5).

## `forceRemove(marketId)` L378-391: timelocked, irreversible

```solidity
379 timelocked();
381 old = netCredit;  382 netCredit = 0;  383 forceRemoved = true;
385 if (old > 0) { removeMarket(id); market = midnight.toMarket(id); vault.deallocate(this, abi.encode(ids(market), −old), 0); }
```

- The book value drops to 0 for that market, and caps are freed. **Midnight credit stays in the adapter forever**: buys, sells, withdrawals and IKR all revert with `ForceRemoved`. Even if the market later repays in full, those funds are stranded (by design, "Irreversibly").
- It needs the adapter to have the allocator or sentinel role (for `vault.deallocate`) when `old > 0`.
- If executed **during** a sale of that market (e.g. from a taker callback), the outer `onSell` reverts at L631 ✓.

## `skim(token)` L395-400

`skimRecipient` only. Sends the **whole balance** of any token, including the vault asset.
The adapter should hold no asset at rest: every flow (sell proceeds, withdraw, IKR payment) is pulled by the vault in the same call.
If you find a path that leaves asset in the adapter between transactions, `skim` turns it into a leak.

## Small internal helpers

- `currentNetCredit(id)` L749-754: calls `updatePositionView(dummyMarket with maturity 0, id, this)` and returns `credit − pendingFee`.
  With maturity 0, `lastAccrual < 0` is false, so `fee = 0`. You get post-slash credit minus post-slash pendingFee. Correct, because net credit is time-invariant.
- `liquidationLocked(id)` L757-759: `midnight.liquidationLocked(id, this)`, which means "the adapter is the seller of a take in progress in this market".
