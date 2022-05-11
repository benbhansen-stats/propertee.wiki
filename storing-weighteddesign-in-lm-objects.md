# Notes on storing extra data in `lm` objects

We are using a trick (oversight?) in the `lm` code in order to keep the weights
in the `lm` call as `WeightedDesign` (and if included, the offset from `cov_adj`
as `SandwichLayer`). Jotting down some notes here about how/why this works in
case R changes things internally and we need to fix something.

## A Discrepancy

If we have some model,

```
m <- lm(y ~ x, data = d, weights = ate(des))
```

The output of `ate(des)` is a `WeightedDesign` object which extends a numeric
vector.

There are two ways to extract the weights from `m`:

```
w1 <- m$weights
w2 <- m$model$`(weights)`
```

`w1` above will have only the vector and will lose the additional information
carried in `WeightedDesign`.

On the other hand, `w2` remains a `WeightedDesign` object.

## Why does `w2` stay a `WeightedDesign`?

Inside `lm`, the call to `lm(...)` is
[replaced](https://github.com/wch/r-source/blob/7c286ab419c0be5fddfd50c71a3fd8b228751631/src/library/stats/R/lm.R#L34-L35)
with a call to `model.frame(...)` and evaluated and stored in `mf`.
`model.frame` simply
[evaluates](https://github.com/wch/r-source/blob/068581fb78cb293acbcb5d541cd7ed1232cdd511/src/library/stats/R/models.R#L555)
the `weight=` argument in the proper frame, and since `WeightedDesign`
"inherits" from a numeric vector, doesn't complain.

After this, while `lm` extracts pieces from `mf`, it never again modifies it,
and thus when `mf` gets
[saved](https://github.com/wch/r-source/blob/7c286ab419c0be5fddfd50c71a3fd8b228751631/src/library/stats/R/lm.R#L83)
in `m$model`, its include a `WeightedDesign` weight column.

## Why does `w1` lose its extra information?

After creating `mf` above, one of the first things `lm` does is [pass the
weights to
`as.vector`](https://github.com/wch/r-source/blob/7c286ab419c0be5fddfd50c71a3fd8b228751631/src/library/stats/R/lm.R#L44).

## `offset`

`offset` proceeds much the same. While `model.offset` respects the class of the
offset, after extracting via `model.offset`, lm again [passes it to
`as.vector`](https://github.com/wch/r-source/blob/7c286ab419c0be5fddfd50c71a3fd8b228751631/src/library/stats/R/lm.R#L51)
