# PART B: Midnight enter gates (≈ 267 nSLOC, no prior audit)

Files: `gates/IKRCompatibleEnterGate.sol` (62), `gates/IKRCompatibleEnterGateFactory.sol` (22),
`gates/WhitelistEnterSubGate.sol` (118), `gates/WhitelistEnterSubGateFactory.sol` (29), and 6 interfaces.

**These are Midnight gates, not VaultV2 gates.** Midnight calls `market.enterGate.canIncreaseCredit(buyer)` and
`canIncreaseDebt(seller)` (both `view`) whenever a take *increases* credit or debt.

## The problem they solve

A permissioned market (e.g. KYC lenders only) would block in-kind redemption: the shareholder buying the vault's
credit is not on the whitelist. So the market uses an **IKR-compatible gate**: it normally asks a *subgate* (the
whitelist), but a registered Midnight adapter can **temporarily admit** the shareholder for the duration of its own IKR sale.

```
Midnight.take ──canIncreaseCredit(acct)──▶ IKRCompatibleEnterGate ──creditIncreaseAllowed(acct)──▶ subGate (e.g. WhitelistEnterSubGate)
                                              ▲ admit(user, factory) / unadmit()
                                              │
                                       MidnightAdapter (during forceDeallocate only)
```

---

## `IKRCompatibleEnterGate.sol` line by line

```solidity
14 address public immutable subGate;          // any IEnterSubGate
16 bool public immutable admitEnabled;        // fixed forever, so registered vaults' IKR guarantee can't be revoked
18 mapping(address => bool) public admitterFactory;   // add-only
20 address transient admitted;                // ONE slot for the whole gate (all markets, any Midnight)

27 function roleSetter() public view returns (address) { return IEnterSubGate(subGate).roleSetter(true); }
   // the gate's admin = the CREDIT-side roleSetter of the subgate

32 function addAdmitterFactory(address f) external { require(msg.sender == roleSetter()); admitterFactory[f] = true; }
   // no remove function → once an adapter enters, the condition it checked (L564-571 of the adapter) holds forever

40 function admit(address user, address adapterFactory) external {
41   require(admitEnabled);
42   require(admitterFactory[adapterFactory] && IMidnightAdapterFactory(adapterFactory).isCreated(msg.sender));
46   admitted = user;
   }
51 function unadmit() external { admitted = address(0); }   // PERMISSIONLESS (anyone can clear)

55 function canIncreaseCredit(address a) external view returns (bool) {
56   return (admitted != address(0) && a == admitted) || IEnterSubGate(subGate).creditIncreaseAllowed(a);
   }  // short-circuit: an admitted user passes even if the subgate reverts
59 function canIncreaseDebt(address a) external view returns (bool) { return IEnterSubGate(subGate).debtIncreaseAllowed(a); }
   // borrowers are never admitted
```

### How the adapter uses it

1. At **first entry** into a gated market (`onBuy` L564-571), the adapter requires: `enterGate == 0`, or `enterGateFactory == 0`, or
   (`enterGateFactory.isCreated(gate)` && `gate.admitEnabled()` && `gate.admitterFactory(adapter.factory)`).
2. On IKR (`deallocate` L457-463): if `enterGateFactory.isCreated(gate)`, it calls `gate.admit(taker, factory)` and sets `admitting = true`.
3. In `onBuy` (IKR branch, L523-526): `gate.unadmit()`. This happens **before** Midnight transfers tokens, so the taker cannot reuse the admission in a token hook.

### Example

Gate G (subgate = whitelist W, admitEnabled = true, admitterFactory[MidnightAdapterFactory] = true). Market M uses G.
Alice is not on W. She calls `vault.forceDeallocate(adapter, (M, alice), 100, alice)`:
- adapter → `G.admit(alice, factory)` → G checks that the factory is registered and that `factory.isCreated(adapter)` → `admitted = alice`
- Midnight take → `G.canIncreaseCredit(alice)` → true (admitted)
- adapter.onBuy → `G.unadmit()` → `admitted = 0`
- Any later attempt by Alice to buy in M is rejected by W.

### Attack questions for this contract

- **Single shared transient slot.** All markets and all Midnights share `admitted`. Within the window `admit → onBuy` the adapter makes no non-view external call (see PART A-3), so no other market can use the admission. Is there any path where `admit` is called **and the matching `onBuy` never runs** in the same tx, while the tx continues? (`take` always calls the buyer callback, since `takerCallback = adapter ≠ 0`.)
- **Who can call `admit`?** *Any* contract that the registered factory reports as `isCreated`. **`MidnightAdapterFactory` deploys adapters for any `parentVault`, including a fake vault** that answers `balanceOf(x) > 0` for everyone and makes the attacker an allocator. Such an adapter can admit **arbitrary** users. To turn that into a whitelist bypass, the fake adapter must *sell credit it holds in a market using G*. To get that credit it must have passed `canIncreaseCredit(adapter)` itself (i.e. be whitelisted). I could not find a way around that (see `90-leads` L-4). The README explicitly trusts factories and their adapters, so this is probably out of scope unless you find a concrete bypass.
- `unadmit()` is permissionless. Harmless, as far as I can tell (it can only *remove* an admission, and nobody can run code in the window).
- `roleSetter()` depends on the subgate. If the subgate's credit roleSetter is renounced (0), no more factories can be added. That is fine: it only blocks *new* vaults' adapters from entering.
- A gate deployed with `admitEnabled = false` can never admit. The adapter refuses to enter it when `enterGateFactory` is set ✓.

## `IKRCompatibleEnterGateFactory.sol`

`createIKRCompatibleEnterGate(subGate, admitEnabled, preSalt)`: CREATE2 with `salt = keccak(preSalt, msg.sender)`, then `isCreated[gate] = true`.
This is the factory a vault should pass as `enterGateFactory` to get the IKR guarantee. Anyone can deploy gates with any subGate, but the gate's own admin power is limited to `addAdmitterFactory`.

---

## `WhitelistEnterSubGate.sol` line by line (fully standalone)

```solidity
20 bool public immutable CREDIT_OPEN;  21 bool public immutable DEBT_OPEN;   // "open" side = anyone forever
23 mapping(bool creditSide => address) public roleSetter;
24 mapping(bool => mapping(address => bool)) public isWhitelister;
25 mapping(bool => mapping(address whitelister => mapping(address account => uint256))) public nonces;
26 mapping(bool => mapping(address => bool)) public isWhitelisted;

40 setRoleSetter(side, new)          only the current roleSetter[side]; can be set to 0 (renounce)
46 setIsWhitelister(side, a, v)      only roleSetter[side]
52 setIsWhitelisted(side, a, v)      only isWhitelister[side][msg.sender]

59 setIsWhitelistedWithSig(side, account, v, nonce, deadline, v8, r, s):   // anyone can submit
69   require(deadline >= block.timestamp);
70   hashStruct = keccak256(abi.encode(SET_IS_WHITELISTED_TYPEHASH, side, account, v, nonce, deadline));
72   digest = keccak256("\x19\x01" ‖ DOMAIN_SEPARATOR() ‖ hashStruct);      // domain = (chainId, this)
74   whitelister = ecrecover(digest, ...);
75   require(whitelister != 0 && isWhitelister[side][whitelister]);     // must be CURRENT whitelister
76   prev = nonces[side][whitelister][account];                          // nonce per (side, whitelister, account)
77   if (nonce == prev) { nonces = prev+1; isWhitelisted[side][account] = v; }
80   else { require(nonce < prev); require(isWhitelisted[side][account] == v); }   // stale sig = no-op if already in that state
96 creditIncreaseAllowed(a) = CREDIT_OPEN || isWhitelisted[true][a]
100 debtIncreaseAllowed(a)  = DEBT_OPEN  || isWhitelisted[false][a]
108 multicall: delegatecall to self (msg.sender preserved)
```

### Why the "stale nonce accepted" branch exists

A user batches `setIsWhitelistedWithSig` + `take` in one tx. A front-runner submits the same signature first; without
the stale branch, the user's batch would revert. With it, the user's call is a no-op and the batch proceeds.

### Signature replay scenarios I checked

| Scenario | Result |
|---|---|
| Replay the same sig | nonce < prev and state equal → no-op ✓ |
| Malleated `(r, n−s)` copy | same as above ✓ |
| W signs "add A" (nonce 0), executes, then W directly removes A, then someone replays the old sig | nonce 0 < 1, state differs → **revert** ✓ |
| W removed as whitelister, then a pending sig is submitted | `isWhitelister` false → revert ✓ |
| W removed, then **re-added** later | old unused signatures with nonce == current become valid again until the deadline. That is the documented intent ("from a current whitelister") |
| Cross-chain or cross-contract | domain has chainId and verifyingContract ✓ |
| Two whitelisters sign opposite values for A | last one executed wins (nonces are separate per whitelister) |
| Typehash constants | **Verified (I computed keccak256 of both type strings): both match.** `SET_IS_WHITELISTED_TYPEHASH` = `0xa19e…4982` = keccak("SetIsWhitelisted(bool creditSide,address account,bool newIsWhitelisted,uint256 nonce,uint256 deadline)"), and `EIP712_DOMAIN_TYPEHASH` = `0x47e7…9218` = keccak("EIP712Domain(uint256 chainId,address verifyingContract)"). No lead here. |

## `WhitelistEnterSubGateFactory.sol`

`createWhitelistEnterSubGate(creditRoleSetter, debtRoleSetter, creditOpen, debtOpen, preSalt)`: CREATE2 + `isCreated`.
Note that `IKRCompatibleEnterGate` does **not** check that its subGate came from this factory. Any `IEnterSubGate` works.

## Coupling summary

- `WhitelistEnterSubGate`: zero dependencies; audit it standalone.
- `IKRCompatibleEnterGate`: depends on `IEnterSubGate.roleSetter/creditIncreaseAllowed/debtIncreaseAllowed` (views) and `IMidnightAdapterFactory.isCreated`.
- The adapter depends on the gate through `admit`, `unadmit`, `admitEnabled`, `admitterFactory`, and `IEnterGateFactory.isCreated`.
