### Conjectures, relating to prospects for fast implementation of fixed effects.  

a. Let `z_tilde` be the residual of a regression of the treatment variable on the fixed effects. In an RCT without clustering, case weights or attrition, the z-coeff in `lm(y ~ z + stratum_fixed_effects)` and the z-tilde coeff in `lm(y ~ ztilde -1)` are the same.  

b. In an RCT with clustering and/or case weights but without attrition, let `z_tilde` be the residual of a weighted regression of the treatment variable on the fixed effects.  Then the z-coeff in `lm(y ~ z + stratum_fixed_effects, weights=w)` and the z-tilde coeff in `lm(y ~ ztilde, weights=w)` are the same. 

c. In both (a) and (b), it doesn't matter whether the regression you perform to calculate `z_tilde` is done on a data frame representing clusters, weighted by the total amount of case weight living within the cluster, versus on a data frame representing people/things within clusters. 

d. In an RCT with attrition, with or without clustering and/or case weights, there is hidden causal relevance, in terms of implied assumptions, consistency etc, embedded in whether you perform the regression to calculate `z_tilde` on the data frame representing all the clusters, attritted or not, versus non-attriting clusters only. 

e. Whatever the right way to calculate `z_tilde`, we could rig up a lightning fast function to calculate it off of our study design object. (In my minds' eye I see a way to do this using SparseM functionality.  But I know there'll also be plenty of ways to do it using more actively maintained engines such as data.table, if not dplyr::group_by.)  

   *Update*: this isn't quite right. For `lm(y ~ ztilde, weights=w)` to wind up with the same coeff on `ztilde` as `lm(y ~ z + stratum_fixed_effects, weights=w)` gets on `z`, the calculation of `ztilde` needs to attend to the weights `w` as well as the design. (It should be equal to `resid(lm(z ~ stratum_fixed_effects, weights=w))`.) 

f.  It would require only manageable extensions of our currently existing plans to overload and otherwise abuse the existing `lm` class to automagically store standard error-relevant design related info within the results of a call like
```r
       lm(y ~ fe_adjusted_treatment(my_design)) 
```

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

### `itt_fixef()`, `itt_hajek()` and `itt()`.  

Let `des` be a Design object encoding a design and treatment allocation `z`, with stratification . The proposal is to enable a function `itt()` ("intention to treat") s.t. the following pairs of calls give equivalent treatment effect estimates:

```r
des <- RCT_Design(z~strata(m), data=foo)
lm(Y ~ itt(des), data=foo)
lm(Y ~ z + m, data=foo)
```

```r
des <- RCT_Design(z~strata(m), data=foo)
lm(Y ~ itt(des), offset=cov_adj(covmod), data=foo)
lm(Y ~ z + m, offset=cov_adj(covmod), data=foo)
```

```r
des <- RCT_Design(z~strata(m), data=foo)
lm(Y ~ itt(des) + x,  data=foo)
lm(Y ~ z + m + x,   data=foo)
```

& the tricky part:

```r
des <- RCT_Design(z~strata(m), data=foo)
lm(Y ~ itt(des), weights=w, data=foo)
lm(Y ~ z + m, weights=w, data=foo)
```
This is tricky b/c `itt(des)` needs access to the weights in order to calculate `resid(lm(z~m, weights=w))`  (or `resid(SparseM::slm(z~m, weights=w))`.   It needs to look outside of itself, so to speak, at least when invoked in the context of a `model.frame()` call.  (It seems that `cov_adj()` needs to do this also, per #4.)

If we could solve this problem of having the function look outside of itself to retrieve the `lm()`'s model weights, then I'd be interested to have `itt()` use that power look up those weights and determine whether they're one of our objects, the result of a call to `ett()`/`ate()`, with or without post-manipulation. If so, then it wouldn't change `z` after all; in this case the use of `itt()` would just serve to bring the treatment assigment variable into the regression, and to mark it in the formula that gets stored.  We might have a dedicated function `itt_hajek()` to do this and only this.  When there were no weights, or the weights didn't bear the mark of having been created from one of our Design objects, then `itt()` would do its fixed effects thing, as indicated above. A dedicated function that always does this might be called `itt_fixef()` or similar.  

A separate challenge has to do with standard errors.  Existing routines that associate standard errors with z in `lm(Y ~ z + m)` may all expect to see literal fixed effects being estimated there, something we won't do. 

