# Automatica locating of `data` and `Design`

There are three classes of functions which could enter into the final `lm` call
that come from flexida:

1. Weights (`ate`/`ett`)
2. Covariance Adjustment (`cov_adj`)
3. Treatment identification in formula (`adopters`)

## Data

All three classes need the `data` argument passed to `lm` to operate. All three
will attempt to identify said data in the call stack.

## Design

Likewise, the `Design` information is needed for all three classes.

1. If `weights = ate()` is passed to `lm`, `ate()` will look for the presence of
   an `offset = cov_adj(..., design = des)` argument to the same `lm` and
   extract the `Design` from it.
2. If `offset = cov_adj(mod)` is passed to `lm`, `cov_adj()` will look for the
   presence of an `weights = ate(des)` argument to the same `lm` and extract the
   `Design` from it. (Or `ett()`).
3. If `adopters()` is entered in the formula to `lm`, `adopters()` will look for
   either `cov_adj` or weights, and extract `Design`s from both if present. If
   these `Design`s differ, it errors, otherwise it extracts the `Design`.
