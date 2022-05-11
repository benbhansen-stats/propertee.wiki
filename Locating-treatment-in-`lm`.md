After creating a `Design` and generating weights or covariance adjustment, an
`lm` model should be generated to estimate the treatment effect. This is then
passed to `as.DirectAdjusted()`, which needs to identify the treatment variable.

This is complicated by two factors.

1. The user can use a different data set to create the `Design` and to fit the
   `lm`. E.g.

    ```
    des <- rct_design(z ~ uoa(unit), data = data1)
    mod <- lm(y ~ z, data = data2, weights = ate(des))
    ```

    If `data2 != data1`, then there is no guarantee that `z` exists in `data2`,
    or may exist with a different name.

2. If the `Design` is created without a binary weight, then the effect on the
   treatment variable in the `lm` may be nonsense. E.g. if `q` is a ordinal
   treatment variable with several levels but the specific comparison of
   interest is `q = 1` vs `q = 2`, the user would run:

   ```
   des <- rct_design(q ~ uoa(unit), data = data1,
                     dichtomy = q = 1 ~ q = 2)
   mod <- lm(y ~ q, data = data2, weights = ate(des))
   ```

   However, `q` would enter the model as the full ordinal instead of the simple
   binary comparison.

To handle this, we have the (currently named) `adopters()` function which should
be entered in the `lm` in place of the treatment variable. `adopters()` will
identify the treatment variable in the `Design` and expand it to `data2` as
appropriate.

```
mod <- lm(y ~ adopters(), data = data2, weights = ate(des))
```

`adopters()` will locate the data automatically (similar to how `ate()`/`ett()`
work currently.) If the model has our weights or `cov_adj()` in `offset=`, then
it will also locate the `Design` automatically as well; failing that it can
optionally take a `design=` argument.

## Scenario 1

1. the treatment is binary
2. the treatment exists in `data2`

In this scenario, the user can just enter the treatment variable name and
`as.DirectAdjusted()` will locate it by searching for names (instead of position
as it currently operates).

## Scenario 2

If either

1. The treatment is not binary (and requires a `dichotomy`), or
2. The treatment variable does not exist in `data2`,

then we'll require `adopters()` to be found in the formula of the model being
passed to `as.DirectAdjusted()`.

## Renamed treatment variables

Special note: `as.DirectAdjusted()` is going to gain a `by` argument for
situations where the treatment variable exists in `data2` but under a different
name. This obviously only comes into play in Scenario 1.
