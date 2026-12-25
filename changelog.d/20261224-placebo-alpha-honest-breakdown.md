### Fixed
- **Placebo tests: the confidence interval follows `alpha`**: `placebo_timing_test` and
  `placebo_group_test`, also through `run_placebo_test` and `run_all_placebo_tests`, always
  returned the 95% interval and printed it under the requested level (with `alpha=0.10`, a 95%
  interval as "90% CI"). `PlaceboTestResults.summary()` now names the `alpha` used instead of
  always printing "p < 0.05" or "p >= 0.05", and reports undefined inference (a NaN p-value, for
  example on a constant outcome) instead of evidence consistent with parallel trends. Estimates,
  standard errors and analytical p-values are unchanged; a wild-bootstrap p-value of zero is
  floored by a rule that depends on `alpha`. Fixes #1112.
- **`HonestDiD` breakdown values: one search from `M = 0`, and what `None` means**:
  `breakdown_value` stopped at `M = 10` and returned `None`, documented as "always significant",
  for any larger value. `sensitivity_analysis` reported 0.0 for a grid that started above the
  breakdown value (also in `DiagnosticReport` and `BusinessReport`, whose default grid starts at
  0.5) and for some grids not in ascending order. Both now step up from `M = 0` and bisect the
  first step that loses the significance or sign the interval has at `M = 0` (a combined interval
  can jump across zero without including it). If the `M = 0` interval includes zero or is undefined
  the value is 0.0, whatever the grid. Under smoothness, where significance can be lost, regained
  and lost again as `M` grows, this finds the first loss; one regained within a single step can
  still be missed (see the docstring). `None` always means "not reached": `breakdown_value` warns
  with the largest `M` searched, `summary()` says "not reached by M = ..." instead of "always
  significant", and the two reports no longer call the result robust to plausible violations. A
  `tol` below floating-point resolution no longer loops forever, an empty `M_grid` raises
  `ValueError`, and `sensitivity_analysis` issues the small-sample warning of the smoothness
  interval at `M = 0` also when the grid omits 0. A combined analysis issues its coverage warning
  once per call instead of once per internal fit. `breakdown_value` can differ from earlier
  releases within its `tol`. Fixes #1113.
- **Reports no longer grade a smoothness or combined breakdown value**: `DiagnosticReport` and
  `BusinessReport` compared it with 0.5 and 1 and called it a multiple of the pre-period variation,
  which holds for relative magnitudes only, so the verdict changed with the outcome's units. They
  now state the value, and `conclusion` is "fragile" only when it is 0. The texts also name
  `HonestDiD.sensitivity_analysis()`, which exists, instead of `sensitivity()`. Fixes #1119.
- **`HonestDiD` smoothness intervals for outcomes in large units**: with several pre-treatment
  periods and standard errors from the tens upward (an outcome in dollars), the interval at
  `M > 0` could be NaN or slightly off, because the solver's tolerances are absolute. The problem
  is now solved in smaller units, so scaling the outcome and `M` up scales the interval with them.
  Results with standard errors well below 1 are unchanged.
