### Facts & conjectures, relating to options for fast/clean emulation of stratum fixed effects  

a. Let `z_tilde` be the residual of a regression of the (binary) treatment variable on the fixed effects -- z with those fixed effects *absorbed*. Within a stratum *s*, precision weights `pwt(des)` are proportional to $(1-\bar{z}_s)$ if *z*=1 and to $\bar{z}_s$ if *z*=0, with constant of proportionality $(\sum_s n_s\bar{z}_s(1-\bar{z}_s))^{-1}$. In an RCT without clustering, case weights or attrition, the z-coeffs in `lm(y ~ z + stratum_fixed_effects)`, `lm(y ~ ztilde -1)` and `lm(y ~ z, weights=pwt(des))` are all the same.  

b. In an RCT with clustering and/or case weights but without attrition, let `z_tilde` be the residual of a weighted regression of the treatment variable on the fixed effects.  Then the z-coeff in `lm(y ~ z + stratum_fixed_effects, weights=w)` and the z-tilde coeff in `lm(y ~ ztilde, weights=w)` are the same.  However, they differ from the z-coeff of `lm(y ~ z, weights=w*pwt(des))`. 

c. In both (a) and (b), it doesn't matter whether the regression you perform to calculate `z_tilde` is done on a data frame representing clusters, weighted by the total amount of case weight living within the cluster, versus on a data frame representing people/things within clusters. 

## UI 

### Fixed effects can't be implemented as another weighting scheme

You can't get an equivalent of the fixed effects model by something like 

```r
lm(y ~ z, weights=mimic_fixed_effects(des))
```
The reason being that this would run into trouble with  
```r
lm(y ~ z, weights=w0 * mimic_fixed_effects(des))
```
as the fixed effects mimicry would have to be able to see `w0` as well as `des`. (This is as it should be, as fixed effects estimation compares separate ratio estimators, whereas the estimators we implement with weights give contrasts of combined ratio estimators or Hajek estimators.  Separate and combined ratio estimators being sampling ideas, discussed e.g. [here](https://math.montana.edu/jobo/st446/documents/ho8.pdf).) 

