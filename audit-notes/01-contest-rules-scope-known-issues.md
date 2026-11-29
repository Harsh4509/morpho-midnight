# 01: Contest rules, scope, and known issues

Source: the Cantina competition page (fetched 29 Nov 2026) and Cantina's standards pages. The rules in the contest README take precedence over everything else.

## 1. Basics

| Item | Value |
|---|---|
| Pool | Up to **$400,000** USDC. One valid **Medium** or more → pot is $150k. One valid **High** → pot is $400k. |
| Low/Info pool | **$40,000** is reserved for Low/Info and judged on **quality**: researchers are ranked 1st-10th. Many low-quality lows earn nothing. |
| Dates | 23 Nov → **3 Dec 2026** |
| Entry | $30 one-time fee with the first submission (waived if you have ≥ $1k lifetime on Cantina). KYC required. |
| Repo | `morpho-org/vault-v2` @ `bbeda7b27ae80abcf070e0158cb8a31e87bb2286` |
| In scope | `src/adapters/midnight/`: `MidnightAdapter.sol`, `MidnightAdapterFactory.sol`, `gates/IKRCompatibleEnterGate.sol`, `gates/IKRCompatibleEnterGateFactory.sol`, `gates/WhitelistEnterSubGate.sol`, `gates/WhitelistEnterSubGateFactory.sol`, `libraries/PackedDurationsLib.sol`, `ratifiers/MidnightAdapterPriceRatifierV1.sol`, `ratifiers/MidnightAdapterRateRatifierV1.sol`, and every interface under `interfaces/`, `gates/interfaces/`, `ratifiers/interfaces/` |
| Out of scope | VaultV2 itself, Midnight itself, the other adapters, periphery. Also: **previous reports** (Cantina draft 2026-10-12, TrustSec draft 2026-10-12), "expected behaviours such as trusted/untrusted roles", and accepted risks. |
| Docs to treat as spec | Midnight adapter README (`src/adapters/midnight/README.md`), the NatSpec/dev comments, VaultV2 README/docs, Midnight docs and whitepaper |

## 2. Severity matrix (Cantina standard)

|                 | Impact High | Impact Medium | Impact Low |
|-----------------|-------------|---------------|------------|
| Likelihood High | **High**    | High          | Medium     |
| Likelihood Med  | High        | **Medium**    | Low        |
| Likelihood Low  | Medium      | Low           | Info       |

- High impact = funds can be lost. High likelihood = **any participant** can trigger it.
- Ask "what happens if this is never fixed?" If the protocol keeps working, it is likely Low.
- **Requires admin access (curator/allocator/owner) → at most Low**, unless the protocol was *designed* to resist that action. This matters a lot here: VaultV2 and this adapter *are* designed to resist a malicious curator through timelocks, so "a curator can do X **without** a timelock that hurts depositors" can be valid. "An allocator, inside its documented powers, loses money" is not.
- User error that a frontend can handle → at most Info.
- Weird tokens → at most Low (assume standard ERC-20). The adapter also explicitly disclaims WBTC/cbBTC/2-decimal tokens (header L24).
- Losing dust through rounding → at most Low.
- Anything acknowledged in a previous report is invalid.
- A fix that goes against the design philosophy → likely Info.

## 3. Mandatory PoC rule

**All High and Medium findings need a coded, compiling PoC before 3 Dec** (unless your reputation score is ≥ 80). Write it in Foundry against the repo (see `00-START-HERE.md`).

## 4. Scoring

- High = 10 pts, Medium = 3 pts. With n duplicates, each gets `points / (1 + 0.8·(n-1))`.
- Escalations: only the submitter can escalate. An invalid escalation costs a **$100 penalty**.
- Unverified or unchecked AI-generated submissions get a **ban and forfeiture**. Reproduce every lead in this pack yourself before you submit anything.

## 5. Trusted roles (from the README and NatSpec)

| Role | Trust level | Powers in the adapter |
|---|---|---|
| Vault **owner** | Trusted | Sets curator and sentinels on the vault (not in the adapter) |
| **Curator** | *Semi-trusted*: anything that hurts depositors must be timelocked | Submits timelocked actions; immediate *tightening* (increase `minNetBuyRate`, decrease `maxNetSellRate`, `shortfallAllowance`, `maxTtm`); `setMinForceSellPrice` (immediate, either direction); `unsetForceSellable` |
| **Allocators** | Trusted within caps and guardrails | `take`, `setConsumed`, `setIsSubRatifier`, ratify or unratify roots, `vault.deallocate` → `withdrawToVault` |
| **Sentinels** | Trusted for risk-off only | `revoke`, `decreaseMaxTtm`, `unsetForceSellable`, remove sub-ratifiers, unratify roots, `setConsumed`, withdraw |
| **skimRecipient** | Set by timelock | Takes any token balance of the adapter |
| **Depositors / anyone** | Untrusted | `vault.forceDeallocate` (in-kind redemption), taking the adapter's *maker* offers, executing matured timelocks, Midnight `liquidate`/`updatePosition` |
| Gate `roleSetter` (credit side of subgate) | Trusted by markets that pick that gate | Adds admitter factories (cannot remove them) |
| Registered adapter factories | **Explicitly trusted** to return `isCreated` correctly, and their adapters "must behave correctly" | Their adapters may call `admit` |

Assumptions written into the code (violating them is not a bug):
- The loan token does not re-enter the adapter on transfer or `transferFrom` (header L85).
- Gates created by `enterGateFactory` do not re-enter the adapter on `admit`/`unadmit` (L76).
- The adapter must **not** be the vault's liquidity adapter (L31).
- Timelocks must be set correctly, with nothing unsafe pending, *before* the adapter is added (L80).
- If `enterGateFactory == 0`, the adapter may enter markets whose gates block IKR (L77).

## 6. Known issues: previous findings mapped to the current code

Both draft reports audited an **older commit, `6476e9d9`**. The code has changed a lot since then. Several functions were renamed or replaced: `minRate` → `minNetBuyRate`, `noSalesBelowFaceValue`/`noSalesWithShortfall` → `maxNetSellRate` + `shortfallAllowance` + `minForceSellPrice`. The IKR flow was redesigned, and the **enter gates are new**.
Anything in these reports is out of scope. If a finding is "still present", you **cannot** resubmit it.

### Cantina draft (Saw-mon and Natalie)

| ID | Title | Status in current code |
|---|---|---|
| M 3.1.1 | Blended-rate updates hide allocator-controlled round-trip losses | Still conceptually possible (allocator powers). Now bounded by `shortfallAllowance`, `maxNetSellRate`, `minNetBuyRate` (per-trade). **Known.** |
| L 3.2.1 | `revoke` prevents no-ops (batch revokes race) | **Still present** (`require(executableAt[data] != 0)`). Known. |
| L 3.2.2 | `isRatified` not bound to the configured Midnight | Partly fixed: now checks `offer.market.midnight == midnight`; still no `msg.sender == midnight`. Known. |
| L 3.2.3 | Duration caps omit the `absoluteCap > 0` check | **Fixed** (`DurationZeroAbsoluteCap`). |
| L 3.2.4 | Pending force-sale lets an allocator enlarge the position, then sell at price 0 | Mitigated by `minForceSellPrice` and a NatSpec recommendation to zero caps. Known. |
| L 3.2.5 | Duration checks use stale (≥ live) net credit | Still present, now documented ("upper bound"). Known. |
| L 3.2.6 | Mid-flight cap invariants broken during self-funding | Still present; documented in the CAPS section ("transiently exceeded"). Known. |
| L 3.2.7 | Global `noSalesBelowFaceValue` | Design replaced (per-market `forceSellable` + `minForceSellPrice`). |
| L 3.2.8 | Repeated 0-unit buy callbacks lower the rate | Changed: the carried value is now rounded **down** (`mulDivDown`, L545). My math shows a 0-fill now keeps book value exactly (see `90-leads`). Effectively fixed. |
| L 3.2.9 | `isRatified` does not require `offer.ratifier == this` | **Still present.** Known. |
| L 3.2.10 | Risk controls lack directional timelocks | **Fixed** (increase/decrease split). |
| L 3.2.11 | Rounding carried value up breaks the blended-rate bound | Changed (now rounds down). |
| Gas 3.5.1 | Pack durations in factory | Changed (durations are now passed per adapter and packed in the adapter). |
| I 3.6.2 | Use the `"this/duration"` prefix | **Fixed.** |
| I 3.6.3 #8 | `setConsumed` reverts if amount < current | Still present (Midnight requires an increase). Known. |
| I 3.6.5 | Depositors time entry before early `withdrawToVault` | Still present. Known. |
| I 3.6.6 | Rate-rounding bias between cohorts | Known. |

### TrustSec draft (Trust, HollaDieWaldfee)

| ID | Title | Status |
|---|---|---|
| L-1 | Force-deallocate buy offer can be front-run | **Design replaced.** IKR now sells the adapter's own price-0 offer and checks `taker == sender \|\| isAuthorized(taker, sender)`. The new flow is in scope and **not audited by either report**. |
| L-2 | Shared `collateralToken` cap id mixes face value (Midnight) with book value (MarketV1AdapterV2) | **Still present** (both use `keccak256(abi.encode("collateralToken", token))`). Known. |
| L-3 | Relative caps compare face value with book-value total assets | Still present, documented (CAPS L60-61). Known. |
| L-4 | `take()` does not bound settlement and continuous fees | Partly mitigated: `minNetBuyRate` is now checked per trade on net amounts, and `maxNetSellRate` on proceeds after fees. Known. |
| L-5 | `setMinRate` not timelocked | **Fixed** (`decreaseMinNetBuyRate` is timelocked). |
| PR-1 | Capped-allowance tokens | **Fixed** (`forceApproveMax` re-approves when below 2^95). |
| R-1 | Same durations for all adapters | Fixed (per-adapter durations). |
| R-2 | Maturity uint48 → uint40, widen the rate | Maturity is now uint40, but the rate is **still uint64**. Rate overflow on very cheap or very short buys is known ("Can revert on extremely high rates", L509). |
| R-3 | Unneeded accrual in the forceDeallocate path | Removed. |
| R-4 | Factory CREATE2 front-run | Fixed (salt = keccak(preSalt, msg.sender)). |
| R-5 | `setIsRootRatified` has no nonce | Still present. Known. |
| R-6 | Signatures submittable by other authorized parties | Changed: `msg.sender` must be the signer or authorized by the signer on Midnight. |
| R-9 | `revoke` prevents no-ops | Still present. Known. |
| R-11 | Nested-vault Midnight adapters cannot trade with each other | Documented (MISC L88). Known. |
| R-12 | `isRatified` does not validate the midnight address | Fixed. |
| R-13 | Buy-side re-entrancy relies on undocumented assumptions | Now partially handled through the `inProgressBuy*` transients and NatSpec. Known. |
| R-15 | Decreasing `maxTtm` should not be timelocked | Fixed (`decreaseMaxTtm` is immediate, curator or sentinel). |
| CR/SR | Centralization and systemic risks | Known. |

### Not covered by any prior audit (where new bugs are most likely)

1. **The new IKR flow** in `deallocate` (adapter self-sells at tick 0 + `inForceDeallocate` ratifier bypass + `admit`/`unadmit`), L427-477 and L520-526.
2. **`IKRCompatibleEnterGate`, `WhitelistEnterSubGate` and their factories** (the Blackthorn "gates" audit covered only the VaultV2 periphery gates).
3. **`shortfallAllowance`, `maxNetSellRate`, `minForceSellPrice`** and the new shortfall-absorption loop.
4. **`forceRemove`.**
5. The `inProgressBuy*` transient realAssets override in `onBuy`.
6. The per-trade `minNetBuyRate` check and the new rounding direction (L537, L545).
