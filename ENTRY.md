# Sharpe-ratio climb entry

Entrant: lj827743-maker
Bounty: desk-sharpe-climb-20261224

## Proposed change
Lower COST_MULT from 0.11 to 0.10 in strategy/index.js.
Rationale: a slightly lower cost penalty lets the optimizer keep small positive-edge rebalances that the current penalty suppresses, while existing turnover and gross-exposure caps still bound churn.

## Checks
- Free entry, no payment made.
- Public fork with LICENSE present.
- Wallet linked on make.fun for payout (6yfa...wT7w).
