# PART C: Sub-ratifiers (≈ 284 nSLOC)

Files: `ratifiers/MidnightAdapterPriceRatifierV1.sol` (110), `ratifiers/MidnightAdapterRateRatifierV1.sol` (116), and 2 interfaces.
These are **copies of Midnight's `PriceRatifierV1`/`RateRatifierV1`**. The only intended difference: *who* may approve a root
is decided by the adapter's **parent vault roles** (allocators approve; sentinels can only revoke), not by the maker's own
Midnight authorizations.

## The flow end to end

1. Off-chain, an allocator builds a Merkle tree of offers. Each **leaf** = `HashLib.hashPriceRatifierV1Offer(offer, allowedTaker)`
   (or `hashRateRatifierV1Offer(offer, rate, allowedTaker)`). The leaf commits to **every Offer field** (market, buy, maker,
   start, expiry, tick (or rate), group, callback, keccak(callbackData), receiver, ratifier, reduceOnly, maxUnits,
   maxAssets, continuousFeeCap) plus `allowedTaker`.
2. The allocator ratifies the **root**: `setIsRootRatified(adapter, root, true, onBehalf)` directly, or a signature submitted with `setIsRootRatifiedWithSig`.
3. The allocator enables the sub-ratifier on the adapter: `adapter.setIsSubRatifier(sub, true)`.
4. A taker calls `midnight.take(offer, ratifierData = abi.encode(sub, abi.encode(root, leafIndex, proof[, rate], allowedTaker)), ...)`.
5. Midnight → `adapter.isRatified` (checks maker, callback, receiver, midnight, token, lock) → `sub.isRatified(offer, subData, taker)`.

## `MidnightAdapterPriceRatifierV1` line by line

```solidity
23 mapping(address maker => mapping(bytes32 root => Ratification{bool isRootRatified; uint128 rootNonce;})) public ratification;

33 setIsRootRatified(maker, root, newIsRootRatified, onBehalf):
37   parentVault = IMidnightAdapter(maker).parentVault();      // maker = any contract (a fake maker only affects its own key)
39   require( (vault.isAllocator(onBehalf) || (!newIsRootRatified && vault.isSentinel(onBehalf)))
41            && (msg.sender == onBehalf || IMidnight(maker.midnight()).isAuthorized(onBehalf, msg.sender)) );
45   ratification[maker][root].isRootRatified = newIsRootRatified;     // NOTE: nonce NOT bumped (known TrustSec R-5)

52 setIsRootRatifiedWithSig(maker, root, height, newIsRootRatified, nonce, deadline, v, r, s):
64   require(deadline >= now);
65   hashStruct = keccak256(abi.encode(priceRatifierV1OfferTreeTypeHash(height), maker, root, newIsRootRatified, nonce, deadline));
70   digest = keccak256("\x19\x01" ‖ DOMAIN_SEPARATOR ‖ hashStruct);  signer = ecrecover(...);  require(signer != 0);
74   require( (isAllocator(signer) || (!new && isSentinel(signer))) && (msg.sender == signer || isAuthorized(signer, msg.sender)) );
82   if (nonce == rootNonce) { store {new, nonce+1} } else { require(nonce < rootNonce); require(status == new); }   // stale = no-op

99 isRatified(offer, ratifierData, taker) view:
100  (root, leafIndex, proof, allowedTaker) = abi.decode(...);
102  require(allowedTaker == 0 || taker == allowedTaker);
103  require(HashLib.isLeaf(root, hashPriceRatifierV1Offer(offer, allowedTaker), leafIndex, proof));
107  require(ratification[offer.maker][root].isRootRatified);
108  return CALLBACK_SUCCESS;
```

## `MidnightAdapterRateRatifierV1`: the only difference

```solidity
102 (root, leafIndex, proof, rate, allowedTaker) = abi.decode(...);
105 ttm = zeroFloorSub(offer.market.maturity, now);  offerPrice = tickToPrice(offer.tick);
107 if (offer.buy) require(offerPrice <= WAD.mulDivDown(WAD, WAD + rate * ttm));   // adapter buys at ≤ discount price
108 else           require(offerPrice >= WAD.mulDivUp(WAD, WAD + rate * ttm));     // adapter sells at ≥ price
110 require(isLeaf(root, hashRateRatifierV1Offer(offer, rate, allowedTaker), ...));
```

**The leaf commits to `rate`, not `tick`.** The *taker* picks any tick that satisfies the bound, so they will pick
the tick at the bound that is worst for the adapter. This is the design (the offer "follows" ttm as time passes).

**Example.** rate = 5% APR = 1.585e9 WAD/s. Buy offer, ttm = 180d → max price = 1/(1 + 0.05×180/365) = **0.97593**.
A seller-taker picks the highest valid tick with price ≤ 0.97593. With tick spacing 4 the granularity is coarse near 1,
so the actual price is a bit lower, which is better for the adapter. 30 days later (ttm 150d) the bound is 0.97987.

Note: these are **gross** prices. The adapter's own `minNetBuyRate` in `onBuy` is checked on *net* credit (after the
continuous fee) against assets paid. Both checks apply.

## `HashLib.isLeaf` (Midnight, used here)

```solidity
require(leafIndex >> proof.length == 0);
for i: current = bit_i(leafIndex)==0 ? keccak(current‖proof[i]) : keccak(proof[i]‖current);
return current == root;
```
- `height` is used only in the **signature typehash** (for wallet clear-signing). `isRatified` does not check `proof.length == height`.
  A tree's root determines its content anyway, and turning an internal node into a "leaf" would need a hash preimage. Not exploitable as far as I can see.

## Attack questions for Part C

1. **Auth delegation is unscoped**: `isAuthorized(allocator, X)` on Midnight lets X ratify roots for *every* adapter whose vault has that allocator. If an allocator ever authorizes a contract that performs arbitrary calls for anyone (e.g. a generic bundler), anyone can ratify any root. That is user error. The Midnight periphery I checked (`EcrecoverAuthorizer`, `BlueBuyCallback`, `BlueFallbackRolling`) makes no arbitrary calls. Known (TrustSec R-6).
2. **Direct setter has no nonce** (known R-5): sentinel unratify, then a pending allocator tx re-ratifies. Known.
3. **Removed allocator's roots stay ratified** (documented in the NatSpec, L21/L23).
4. **`maker` is caller-supplied** in the setters: a fake maker only writes `ratification[fakeMaker][...]`. `isRatified` reads `ratification[offer.maker]`, and the adapter enforces `offer.maker == adapter` ✓.
5. **Same storage layout, different typehashes** for Price vs Rate: a signature for one cannot be replayed on the other (different domain contract plus a different typehash) ✓.
6. Rate math: `rate * ttm` overflow? `rate` is uint256 and attacker-supplied, but it is *in the signed leaf*, so it is allocator-chosen ✓.
7. Rounding: buy bound rounded **down**, sell bound rounded **up**. Both favour the adapter ✓.
