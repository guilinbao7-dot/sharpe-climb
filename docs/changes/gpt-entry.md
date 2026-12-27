# Variance-score drift correction and maturity-scaled joint book

This change touches three strategy files; the external
`createStrategy() -> { onBar(hour) }` interface is unchanged.

- `strategy/drift-phases.js`: observations fade faster (`FADING`
  0.0005 -> 0.003 per hour, about ten days to halve an observation's
  weight). A new variance score works backwards over the observed prefix
  only: if later closed bars were unusually wide, part of the original
  move was more likely a shock than persistent drift, so the drift score
  is corrected accordingly (close and range components, projected back
  through the market estimate). Posterior precision is scaled by 1.05.
- `strategy/joint-book.js`: risk aversion 38 -> 25. Aversion now grows
  with maturity (0.7x early, 1.3x once evidence has accumulated), so the
  initial position is built while it has time to pay for entry and later
  trades must clear a higher bar. The cost-amortisation horizon shrinks
  with the square root of the prefix instead of growing with its cube
  root.
- `strategy/index.js`: zero target weights are emitted explicitly, and
  the initial book is the quantised zero book, so flat legs are stated
  rather than omitted.

Local public-sample backtest (32 paths, in-sample): Sharpe 6.700 ->
7.215, paired improvement Δ̂ +0.515 (SE 0.187, margin 0.335), mean
gross exposure 0.562, turnover 0.86x head, double-cost Δ̂ +0.694.
