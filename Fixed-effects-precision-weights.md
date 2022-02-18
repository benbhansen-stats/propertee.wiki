### Conjectures, relating to prospects for fast implementation of fixed effects.  

a. Let `z_tilde` be the residual of a regression of the treatment variable on the fixed effects. In an RCT without clustering, case weights or attrition, the z-coeff in `lm(y ~ z + stratum_fixed_effects)` and the z-tilde coeff in `lm(y ~ ztilde -1)` are the same.  

b. In an RCT with clustering and/or case weights but without attrition, let `z_tilde` be the residual of a weighted regression of the treatment variable on the fixed effects.  Then the z-coeff in `lm(y ~ z + stratum_fixed_effects, weights=w)` and the z-tilde coeff in `lm(y ~ ztilde, weights=w)` are the same. 

c. In both (a) and (b), it doesn't matter whether the regression you perform to calculate `z_tilde` is done on a data frame representing clusters, weighted by the total amount of case weight living within the cluster, versus on a data frame representing people/things within clusters. 

d. In an RCT with attrition, with or without clustering and/or case weights, there is hidden causal relevance, in terms of implied assumptions, consistency etc, embedded in whether you perform the regression to calculate `z_tilde` on the data frame representing all the clusters, attritted or not, versus non-attriting clusters only. 

e. Whatever the right way to calculate `z_tilde`, we could rig up a lightning fast function to calculate it off of our study design object. (In my minds' eye I see a way to do this using SparseM functionality.  But I know there'll also be plenty of ways to do it using more actively maintained engines such as data.table, if not dplyr::group_by.)  

   *Update*: this isn't quite right. For `lm(y ~ ztilde, weights=w)` to wind up with the same coeff on `ztilde` as `lm(y ~ z + stratum_fixed_effects, weights=w)` gets on `z`, the calculation of `ztilde` needs to attend to the weights `w` as well as the design. (It should be equal to `resid(lm(z ~ stratum_fixed_effects, weights=w))`.) 

f. It would require only manageable extensions of our currently existing plans to overload and otherwise abuse the existing `lm` class to automagically store standard error-relevant design related info within the results of a call like
```r
       lm(y ~ fe_adjusted_treatment(my_design)) 
```