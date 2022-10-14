## `lm()` & `lmitt()`

These should work, and give outputs acceptable to `as.lmitt()`:
- `lm(<...>, weights=ett(des))`
- `lm(y ~ assigned(), weights=ett(des), <...>)`
- `lm(y ~ assigned(des), <...>)`
- `lm(y ~ assigned() + offset(cov_adj(cmod)), <...>)`
- `lm(y ~ assigned(),  offset=cov_adj(cmod), <...>)`
- `lm(y ~ sgrp + assigned(des):sgrp, <...>)` (where `sgrp` is a factor)

Outputs don't need to align precisely w/ parallel `lmitt()` outputs.  In particular, `lmitt()` will report subsets of coefficients & coefficient-determined artifacts that `lm()` reports. 

The following should work with `lmitt.formula()`:
- `lmitt(y~1, absorb=FALSE, design=des, <...>)` (treatment main effect, no weighting or absorbtion) 
- `lmitt(y~1, absorb=FALSE, weights=ett(), design=des, <...>)` (treatment main effect w/ weighting by the odds/ETT weights) 
- `lmitt(y~1, absorb=TRUE, design=des, <...>)`  (absorbs any blocking variables from the Design into treatment assignment variable)
- `lmitt(y~sgrp, absorb=FALSE, design=des, <...>)` (where `sgrp` is factor; returns same subgroup ITT coeffs as returned by `lm(y ~ sgrp + assigned(des):sgrp, <...>)`, but without the subgroup "main effects")
- `lmitt(y~sgrp, absorb=FALSE, weights=ett(), design=des, <...>)`  (This and form above absorbs `sgrp` into interactions of  assignment and subgroup dummies, does not absorb Design variables) 
- `lmitt(y~sgrp, absorb=TRUE, design=des, <...>)` (calculates interaction of treatment variable with an indicator for each subgroup, then absorbs into these variables both blocking variables from the Design and subgroup indicators. [But not those variables' interactions.]) 

## `vcovDA()`

- `vcovDA(<...>, type="CR1")` 
- `vcovDA(<...>, type="DB1")`. (at least for RCTs and obs studies)