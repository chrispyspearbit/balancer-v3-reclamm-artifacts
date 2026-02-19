# What To Scan (Balancer v3 reCLAMM)

This checklist is scoped to:

- `deployments/balancer-deployments/v3/tasks/20250702-v3-reclamm-pool-v2`
- `upstream/reclamm/contracts/ReClammPool.sol`
- `upstream/reclamm/contracts/ReClammPoolFactory.sol`
- `upstream/reclamm/contracts/lib/ReClammMath.sol`
- `upstream/reclamm/contracts/lib/ReClammPoolFactoryLib.sol`

## Core Safety Invariants

- Verify swap math never allows effective negative real balances.
- Check `AmountOutGreaterThanBalance` coverage in both exact-in and exact-out paths in `upstream/reclamm/contracts/lib/ReClammMath.sol`.
- Confirm invariant/price behavior is consistent with reCLAMM design (`(x+va)(y+vb)`), especially during virtual-balance motion.
- Revalidate non-composability assumptions (BPT rate intentionally unsupported).

## Virtual Balance Motion And Range Tracking

- Review `computeCurrentVirtualBalances`, `_computeCurrentVirtualBalances`, `_updateVirtualBalances`, and timestamp updates (`_updateTimestamp`).
- Test long inactivity gaps (large `block.timestamp - _lastTimestamp`) and ensure no discontinuity/overflow/precision break.
- Verify transitions in/out of target range do not create exploitable one-transaction arbitrage windows.
- Check invariants around `onlyWithinTargetRange` and `PoolOutsideTargetRange`.

## Price Ratio Update Governance Paths

- Audit `startPriceRatioUpdate` and `stopPriceRatioUpdate`.
- Validate guards:
  - `InvalidStartTime`
  - `PriceRatioUpdateDurationTooShort`
  - `PriceRatioDeltaBelowMin`
  - `PriceRatioUpdateTooFast`
- Confirm max-rate logic based on `_MAX_DAILY_PRICE_RATIO_UPDATE_RATE` cannot be bypassed via boundary timestamps.
- Confirm update events and emitted auxiliary data match state transitions.

## Parameter Update Controls

- Audit `setDailyPriceShiftExponent` and `setCenterednessMargin`.
- Confirm lock-state requirement (`onlyWhenVaultIsLocked`) is enforced where balance-derived values are used.
- Confirm centeredness updates require pool within range before and after the operation.
- Recheck max bounds:
  - `_MAX_DAILY_PRICE_SHIFT_EXPONENT`
  - `_MAX_CENTEREDNESS_MARGIN`

## Initialization And Rate-Provider Semantics

- Review initialization helpers and checks:
  - `computeInitialBalancesRaw`
  - `_checkInitializationBalanceRatio`
  - `_checkInitializationPrices`
  - `_comparePrice`
- Validate tolerance and anti-arbitrage assumptions for initial liquidity (`_BALANCE_RATIO_AND_PRICE_TOLERANCE`).
- Verify wrapped-token/rate-provider flags (`tokenAPriceIncludesRate`, `tokenBPriceIncludesRate`) are handled correctly and cannot be mis-set to distort initial pricing.
- In factory validation (`ReClammPoolFactoryLib.validateTokenConfig`), confirm token-type and token-count assumptions hold under all Vault registration inputs.

## Factory And Registration Surface

- Review `ReClammPoolFactory.create` for registration and role-account correctness.
- Confirm unbalanced liquidity is disabled and donation is disabled for this pool type.
- Confirm pool hooks wiring (`pool` as hook) and Vault registration parameters are coherent.
- Ensure pool creator restrictions are enforced (`StandardPoolWithCreator` path).

## Rounding And Scaling

- Inspect all `mulUp/mulDown/mulDivUp` calls for direction consistency in protocol-favoring paths.
- Verify scaling/rates path consistency in:
  - `_getTokenRates`
  - `_getTokenRate`
  - `_getPriceSettingsAdjustedByRates`
- Check precision behavior near extremes (tiny amounts, high price ratios, near-boundary ranges).

## Operational / Integration Checks

- Confirm `computeBalance` being intentionally unimplemented cannot break integrations that assume unbalanced joins/exits.
- Cross-check routing assumptions if using unbalanced-add-via-swap style integrations.
- Verify pause/recovery flows do not create stale-state or griefing vectors for reCLAMM-specific state.

## Suggested High-Value Tests

- Fuzz around boundary values for:
  - centeredness margin
  - daily shift exponent
  - price ratio update duration and slope
- Time-jump tests with no interactions for long periods, then first swap/add/remove.
- Differential checks on exact-in vs exact-out around narrow liquidity and boundary prices.
- Initialization tests with and without rate-provider inclusion flags for both tokens.
