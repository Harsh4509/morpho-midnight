# Morpho Midnight Adapter: audit study pack

Contest: Cantina, "Morpho Midnight Adapter". $400k pool, 23 Nov to 3 Dec 2026.
Scope: `src/adapters/midnight/**` at commit `bbeda7b27ae80abcf070e0158cb8a31e87bb2286` of `morpho-org/vault-v2`.

> The local folder is not a git checkout, so the commit can't be verified here. Before you submit,
> re-clone at `bbeda7b` and diff `src/adapters/midnight` against this copy.

## Reading order

| # | File | What it covers |
|---|------|----------------|
| 1 | [01-contest-rules-scope-known-issues.md](01-contest-rules-scope-known-issues.md) | Rules, severity, PoC rule, out-of-scope items, the **known-issue map** (which old audit findings are fixed and which still apply, so you avoid duplicates) |
| 2 | [02-background-midnight-vaultv2.md](02-background-midnight-vaultv2.md) | The two **out-of-scope** systems the adapter is glued to (Midnight, VaultV2). You cannot audit the adapter without this. |
| 3 | [PART-A-1-adapter-header-storage-timelocks-settings.md](PART-A-1-adapter-header-storage-timelocks-settings.md) | `MidnightAdapter.sol` L1-352: NatSpec, storage, constructor, multicall, timelocks, curator/allocator settings |
| 4 | [PART-A-2-adapter-buying-selling-ratification.md](PART-A-2-adapter-buying-selling-ratification.md) | `take`, `isRatified`, `onBuy`, `onSell` (the money math) |
| 5 | [PART-A-3-adapter-vault-interface-ikr-withdraw-remove.md](PART-A-3-adapter-vault-interface-ikr-withdraw-remove.md) | `allocate`, `deallocate` (in-kind redemption), `withdrawToVault`, `forceRemove`, `skim` |
| 6 | [PART-A-4-adapter-valuation-caps-durations-factory.md](PART-A-4-adapter-valuation-caps-durations-factory.md) | `realAssets`, `ids`, duration caps, `PackedDurationsLib`, the factory, the interface file |
| 7 | [PART-B-enter-gates.md](PART-B-enter-gates.md) | `IKRCompatibleEnterGate`, `WhitelistEnterSubGate`, their factories. **No prior audit.** |
| 8 | [PART-C-sub-ratifiers.md](PART-C-sub-ratifiers.md) | `MidnightAdapterPriceRatifierV1`, `MidnightAdapterRateRatifierV1` |
| 9 | [90-leads-and-findings.md](90-leads-and-findings.md) | What I found: open leads to PoC, plus leads I **ruled out** (with reasons) so you don't burn time |

## Scope size (counted from the local files)

nSLOC = lines that are not blank and not comments (`//`, `///`, `/* */`).

| File | Lines | nSLOC |
|------|------:|------:|
| MidnightAdapter.sol | 864 | **612** |
| MidnightAdapterFactory.sol | 42 | 24 |
| libraries/PackedDurationsLib.sol | 31 | 22 |
| interfaces/IMidnightAdapter.sol | 197 | 171 |
| interfaces/IMidnightAdapterFactory.sol | 28 | 20 |
| gates/IKRCompatibleEnterGate.sol | 62 | 40 |
| gates/IKRCompatibleEnterGateFactory.sol | 22 | 16 |
| gates/WhitelistEnterSubGate.sol | 118 | 83 |
| gates/WhitelistEnterSubGateFactory.sol | 29 | 22 |
| gates/interfaces/* (6 files) | 161 | 106 |
| ratifiers/MidnightAdapterPriceRatifierV1.sol | 110 | 91 |
| ratifiers/MidnightAdapterRateRatifierV1.sol | 116 | 96 |
| ratifiers/interfaces/* (2 files) | 132 | 97 |
| **TOTAL (19 files)** | **1,912** | **1,400** |

About 1,006 nSLOC is logic and about 394 is interfaces, events and errors.
Roughly 60% of the real logic is in `MidnightAdapter.sol`.

## How the codebase splits into independent audit units

```
                        ┌──────────────────────── OUT OF SCOPE ───────────────────────┐
                        │   Midnight.sol (fixed-rate market)      VaultV2.sol (vault) │
                        └───────▲───────────────▲──────────────────────▲──────────────┘
                                │ take/withdraw │ callbacks             │ allocate/deallocate/
                                │ views         │ onBuy/onSell/         │ accrueInterest/roles/caps
                                │               │ isRatified            │
 ┌──────────────── PART A (core, ~849 nSLOC, everything interlinked) ───┴──────────────┐
 │ MidnightAdapter.sol + IMidnightAdapter.sol + PackedDurationsLib + MidnightAdapterFactory│
 └──────┬───────────────────────────────────────────────┬───────────────────────────────┘
        │ admit()/unadmit()/admitEnabled()/             │ isRatified(offer,data,taker)
        │ admitterFactory()/factory.isCreated()         │ (forwarded to sub-ratifier)
 ┌──────▼─────────── PART B (~267 nSLOC) ─────┐  ┌──────▼──────── PART C (~284 nSLOC) ──────┐
 │ IKRCompatibleEnterGate (+Factory)          │  │ MidnightAdapterPriceRatifierV1           │
 │   └─ calls subGate (view)                  │  │ MidnightAdapterRateRatifierV1            │
 │ WhitelistEnterSubGate (+Factory)           │  │   read adapter.parentVault(), midnight() │
 │   (fully standalone: whitelist + EIP-712)  │  │   read vault.isAllocator/isSentinel      │
 └────────────────────────────────────────────┘  └──────────────────────────────────────────┘
               B and C never call each other.
```

- **Part A**: one big, tightly coupled unit. Audit it as a whole, A-1 → A-4.
- **Part B**: touches A through 5 functions only. `WhitelistEnterSubGate` has **no** dependency on anything; you can audit it in isolation like an ordinary whitelist plus EIP-712 contract.
- **Part C**: touches A through `isRatified` only, plus two view getters. The two ratifiers are near-copies of each other; they differ only in the price check.

Suggested time split for this contest: A ≈ 65%, B ≈ 20% (new, unaudited code), C ≈ 15%.

## Setting up to write PoCs

`lib/` is empty in this download (git submodules were not fetched) and `forge` is not installed on this machine.
I cloned Midnight at the locked commit `4e2570e5` into the session scratchpad only to read it.

```bash
git clone https://github.com/morpho-org/vault-v2 && cd vault-v2
git checkout bbeda7b27ae80abcf070e0158cb8a31e87bb2286
git submodule update --init --recursive
forge test --match-contract MidnightAdapterTest -vv   # unit tests against a VaultV2Mock
forge test --match-contract MidnightAdapterIntegrationTest -vv   # real VaultV2 + real Midnight
```

`foundry.toml` needs the `osaka` EVM (Midnight uses the `clz` opcode) and solc 0.8.37/0.8.34.

Good PoC templates:
- `test/integration/MidnightAdapterIntegrationTest.sol`: `setUp()` deploys a real vault, real Midnight and the adapter. It has `testMakerBuy`, `testTakerSell`, `testForceDeallocate` and `testForceSell`, plus helpers `_market(duration)`, `_increaseCaps`, `_submitAndSet`.
- `test/MidnightAdapterTest.sol`: helpers `buy(duration, assets[, tick])`, `makeBuyOffer`, `makeSellOffer`, `sell`, `sellUnits`, `ratify(offers, signer)`, `ratifierData(root, signer)`, `makeForceDeallocateBuyer`, `setUpEnterGateRealVault`, `buyShortfallMarkets`, `sellWithShortfall`. `SaleCallback` (top of file) is a ready-made "do arbitrary things inside the buyer's callback" contract, which is ideal for re-entrancy PoCs.
