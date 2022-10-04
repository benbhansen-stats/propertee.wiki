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
- parallel versions of each of above `lm()` commands
- `lmitt(y~assigned(des), absorb=TRUE, <...>)`  (absorbs any blocking variables from the Design into treatment assignment variable)
- `lmitt(y~sgrp + sgrp:assigned(des), absorb=FALSE, <...>)` (where `sgrp` is factor)
- `lmitt(y~sgrp + sgrp:assigned(), absorb=FALSE, weights=ett(des), <...>)`  (This and form above absorbs `sgrp` into interactions of  assignment and subgroup dummies, does not absorb Design variables) 

## `vcovDA()`

- `vcovDA(<...>, type="CR1")` 
- `vcovDA(<...>, type="DB1")`. (at least for RCTs and obs studies)