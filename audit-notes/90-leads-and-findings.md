# 90: Leads and findings from my pass

**Status: none of these is a confirmed High or Medium.** I could not run Foundry here, so nothing below has a PoC.
Treat every item as a *hypothesis*. The contest bans unverified submissions, so reproduce each one yourself before you write it up.

Legend: 🟡 = open lead worth a PoC · ⚪ = probably Low/Info · ✅ = investigated and ruled out (don't spend time here)

---

## A. Open leads (ranked by how much I would invest)

### 🟡 L-1: IKR liveness: can a role holder block `forceDeallocate` *without a timelock*?
**Why it matters:** "a depositor can always redeem in-kind" is the adapter's headline guarantee. Breaking it with an
*immediate* curator, allocator or sentinel action is exactly the "admin, but the protocol was designed to resist it" case that Cantina treats as valid.
**Checklist of every revert on the IKR path** (PART A-3) and who controls it:
- `setConsumed(0, max)`: ✅ no effect (sellerAssets = 0).
- Sub-ratifier set: ✅ bypassed.
- `maxTtm`, `forceSellable`, `minForceSellPrice`, guardrails: ✅ not checked on IKR.
- **Vault side**: `forceDeallocatePenalty` and the vault gates (`sendSharesGate`, `receiveAssetsGate`) are VaultV2 settings, timelocked there (out of scope).
- **Midnight fee setter** raises the settlement fee: the user pays more (≤ 0.5%), which is not a block.
- **Gate**: if `enterGateFactory == 0`, a whitelist gate can block. That is documented (L77).
- **Still open:** any path where `vault.deallocateInternal`'s `allocation > 0` check fails for a market the adapter still holds. For example: can the *family* or *collateral* id allocation be driven to 0 by **another adapter** sharing the `collateralToken` id, while this adapter still holds credit? Allocation is a sum, so another adapter's deallocations should never take it below this adapter's stored part, but verify it with a fuzz test across two adapters.
- **Still open:** a market where the adapter's net credit > 0 but gross credit is smaller than what the user requests. That is the user's own sizing, not a block.

### 🟡 L-2: Nested same-market sale inside a maker sale (accounting)
During an adapter **maker sell** of market A, the taker's `onBuy` can take *another* adapter sell offer in A. Lock is already set, so `wasLocked = true`.
The inner `onSell` reads `newNetCredit` reflecting **both** sales but `soldNetCredit` of the inner one only, then overwrites storage.
The outer `onSell` then sees `old == new` (change 0) and computes its own shortfall on the same base.
My algebra says the changes sum correctly, and `disc()` is linear except for rounding, so each sale's shortfall is right.
**PoC idea:** use `SaleCallback` in `MidnightAdapterTest.sol`. Do a maker sale of A whose buyer callback takes a second adapter sell offer in A below book. Assert `vault.allocation(adapterId) == Σ stored netCredit` and `realAssets + idle` before and after. Also try the inner trade as a **forceDeallocate on market A** (blocked by L433 ✓) and on **market B** (allowed, then the outer shortfall loop runs over B's fresh storage).

### 🟡 L-3: Shortfall cascade through rate cuts
A shortfall sale **lowers other markets' rates**, which **raises their book value**. Resting **fixed-price** (PriceRatifier) sell offers in those
markets that used to sit above book can now sit **below** book, so any taker can fill them and consume more `shortfallAllowance` and future interest.
Bounded by `shortfallAllowance` (curator, timelocked increase) and `maxNetSellRate`. It is probably "allocator should use the RateRatifier", so **Low or Info**.
It could be stronger if a *permissionless* actor can **trigger** the first shortfall. They can't directly: a shortfall needs a below-book adapter sale, which only allocator-approved offers allow.

### ⚪ L-4: Fake-vault adapters are `isCreated` by the official factory and can call `gate.admit`
`MidnightAdapterFactory.createMidnightAdapter(fakeVault, …)` is permissionless. The resulting adapter can call `admit(anyUser)` on every IKR gate
that registered the official factory (the fake vault controls `deallocate`, `balanceOf` and `sender`).
I tried to turn this into a **whitelist bypass** and failed at every step:
- To give the admitted user credit, the fake adapter must **sell** credit it holds in a market using that gate (`reduceOnly`).
- To hold that credit it must have **bought** it, which requires `canIncreaseCredit(fakeAdapter)`, i.e. being whitelisted (or `CREDIT_OPEN`).
- Self-admission fails because `take` reverts on `maker == taker`. Admitting a *second* fake adapter as taker needs that adapter to authorize the first one on Midnight, which no adapter code does.
- Admission is cleared in the same take, and there are no external CALLs in the window.

Conclusion: needs whitelisting of an attacker adapter, and the README says registered factories and their adapters are trusted. Report only if you find a step I missed.

### ⚪ L-5: Force-removed markets strand funds permanently
After `forceRemove`, `withdrawToVault`, sales and IKR all revert, and `skim` cannot move Midnight credit. If the market later **repays in full**, those assets can never return to the vault.
The NatSpec says "Irreversibly removes", and the decision is timelocked → design choice. At most Info ("consider allowing withdrawals after maturity"). Expect it to be judged as intended.

### ⚪ L-6: `isRatified` returns SUCCESS for *any* offer while `inForceDeallocate` is set
Safe today because nothing non-view runs in the window (see ✅ R-1). Two Info notes: (a) off-chain integrators calling `isRatified` mid-tx get a wrong answer; (b) it is fragile, because the whole adapter's safety hinges on Midnight declaring `IEnterGate` functions as `view`.

### ⚪ L-7: Timelock entries keyed by exact calldata (non-canonical encodings)
`forceRemove(bytes32)` plus 32 junk bytes is still ≤ 68 bytes, so it is a *different* pending entry that executes the same action. A curator can create many variants, and a sentinel must revoke each one.
Every variant still waits the full timelock, so depositors keep their exit window. VaultV2 has the same pattern. Info.

### ⚪ L-8: `inForceDeallocate()` missing from `IMidnightAdapterBase`
The interface lists `admitting()` and `inProgressBuy*()` but not `inForceDeallocate()`. Info / quality-pool only.

---

## B. Investigated and ruled out ✅ (with the reason, so you can skip them)

| # | Hypothesis | Why it fails |
|---|---|---|
| R-1 | Re-enter during the IKR window (flag set) via a malicious **enter gate** and take arbitrary adapter offers at price 0 | `IEnterGate.canIncreaseCredit/IncreaseDebt` are declared **view** in Midnight → STATICCALL. Ratifier is view. `transferFrom` and `admit` happen *before* the flag. No CALL in the window. |
| R-2 | IKR fee mismatch (adapter collects ≠ Midnight charges) | Price 0 → sellerAssets = `ceil(u·0)` = 0; buyerAssets = `ceil(u·fee/WAD)`, the identical formula to L453 in the same block. I computed `tickToPrice(0) = 0` exactly. |
| R-3 | Allocator blocks IKR with `setConsumed(group 0, max)` | maxAssets mode with sellerAssets = 0 → `consumed + 0 ≤ uint128.max` always holds. |
| R-4 | Stranger sets `takerCallback = adapter` to make the adapter the payer of their take | `onBuy` requires `buyer == this` (L528), and `onSell` requires `seller == this` (L628). The only exception is the IKR window (R-1). |
| R-5 | Third-party offer with `callback = adapter` but `maker ≠ adapter` | Same checks (buyer/seller must be the adapter). |
| R-6 | Adapter goes into debt by selling more than its credit (maker sell) | Midnight's final `isHealthy(seller)`: no collateral → revert. IKR uses `reduceOnly`. |
| R-7 | Force a taker to receive credit (old TrustSec L-1) | L429: `taker == sender \|\| isAuthorized(taker, sender)`. |
| R-8 | `isRatified` bypass via an offer with `ratifier ≠ adapter` | Midnight calls `offer.ratifier`, and requires `isAuthorized[adapter][ratifier]`. The adapter authorized only itself. |
| R-9 | Buying back into a market during its own sale | `isRatified` L494 and `take` L361 check the liquidation lock. |
| R-10 | Stale stored netCredit makes `realAssets` overvalue silently | Stored is used only when `lossFactor == 0`, meaning no slash ever happened, so stored is exact. Continuous-fee accrual doesn't change `credit − pendingFee`. |
| R-11 | Zero-unit buy fills inflate book value (old Cantina 3.2.8) | The carried value is now floored. Algebra: with `r' = floor((N−A)W/(A·t))`, `floor(N·W/(W+r'·t)) = A` exactly, so the book is unchanged. |
| R-12 | Shortfall loop division by zero or underflow | A market with ttm 0 has interest 0 and is skipped. `target ≥ 1` when shortfall > 0. `target ≤ netCredit` because `shortfall ≤ totalInterest`. `disc(newRate) ≥ target` because the rate is floored. |
| R-13 | `newRate` higher than the old rate after a shortfall | `target ≥ amortized + 1` → `(N−T)/T < r_old` → `newRate < r_old`. |
| R-14 | Signature replay in `WhitelistEnterSubGate`, malleability, stale nonces | All cases end as a no-op or a revert (table in PART B). |
| R-15 | Wrong EIP-712 constants in the subgate or ratifier interfaces | Verified with keccak256: both `SET_IS_WHITELISTED_TYPEHASH` and `EIP712_DOMAIN_TYPEHASH` match. |
| R-16 | Sub-ratifier lets a fake maker pollute a real adapter's roots | Storage is keyed by `maker`. `isRatified` reads `ratification[offer.maker]`, and the adapter enforces `offer.maker == this`. |
| R-17 | Midnight periphery contracts that allocators authorize could ratify roots for them | `EcrecoverAuthorizer` only calls `setIsAuthorized`, and `BlueBuyCallback` only handles Blue positions. Neither makes arbitrary calls. |
| R-18 | `removeMarket` index corruption | Only called when stored old > 0 (so the market is in the list). Swap-and-pop updates the moved index. uint8 index with ≤ 250 entries. |
| R-19 | IKR with `assets = 0` on an arbitrary market of a held family | Passes (family id allocation > 0), but it is a pure no-op (change 0, no transfers). Uncreated markets revert in `settlementFee`. |

---

## C. Ideas I did not finish. Good places to spend your own time

1. **Two Midnight adapters on the same vault** sharing `collateralToken` and family ids: do cross-adapter trades, IKR, and `forceRemove` keep every id's allocation ≥ 0 and consistent?
2. **`onBuy` self-funding from the *same* market** that is being bought (`fundingMarket == market`) when that market has `withdrawable > 0` before maturity: check `removeMarket` ordering, `inProgressBuy` values, and duration caps in one tx.
3. ~~**`forceRemove` executed mid-`onBuy`**~~. I traced this and it is **dead**. Between L542 (storage written) and L606 (`allocate`), the only external callees are the vault (`accrueInterest` → other adapters' *view* `realAssets`), the allocator-chosen funding adapter (trusted), the vault cap getters, and gate *views*. None of them is permissionless code. The counterparty's own seller callback runs only **after** `onBuy` returns, when storage is already consistent, so a `forceRemove` there deallocates exactly the stored value. Re-open it only if you find an untrusted CALL inside `onBuy`.
4. **Rounding at extreme ttm** (seconds before maturity) for buys: `netRate` uint64 overflow is known, but what about the shortfall loop's `newRate.toUint64()` when `target·ttm` is tiny?
5. **Gas griefing**: fill the adapter to 250 markets via dust takes of its *maker buy offers*, then measure `realAssets` and shortfall-loop gas inside a VaultV2 with several adapters. Is `forceDeallocate` + `withdraw` still below the block gas limit?

---

## D. If you write something up

- Cantina wants **impact + likelihood + a coded PoC + a mitigation that fits the design**.
- Check sections 5-6 of `01-contest-rules-scope-known-issues.md` first, to avoid duplicates of the draft reports.
- For the Low/Info pool, quality beats quantity. One clean write-up of L-5/L-6/L-8 grouped as "robustness" is better than three thin ones.
