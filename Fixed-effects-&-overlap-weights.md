# Background 

## Jargon 

Let *Z*/*z* be a binary treatment variable, let $s$ range over strata and let $\bar{z}_s$ = $n_s^{-1}\sum_s z_i$.  With $\pi_i$ defined to be unit $i$'s propensity score, Li et al's (*JASA* 2017<sup>[1](#liMorganZaslavsky18)</sup>) *overlap weights* are $1-\pi_i$ where $z_i = 1$ and $\pi_i$ where $z_i = 0$. In RCTs, and under additional assumptions in RDDs and matched observational studies, $\pi_i = \bar{z}_s$ for $i \in s$.  In each of these cases we use "overlap weights" for weights proportional to $(1-\bar{z}_s)$ if *z*=1 and to $\bar{z}_s$ if *z*=0, with constant of proportionality $[\sum_s n_s\bar{z}_s(1-\bar{z}_s)]^{-1}$. (Earlier versions of this page called these "precision weights", as do some print references; but other print references use that term to mean different things.). If the data arrive with a priori case weights $(w_i: i)$, for example frequency counts, then these overlap weights are used as a weighting factor: the weights are in proportion to $(1-\bar{z}_s)w_i$ if $z_i=1$ and $i \in s$, or to $\bar{z}_sw_i$ if $z_i=0$ and $i \in s$.   

### Facts relating to options for fast/clean emulation of stratum fixed effects  

a. Let `z_tilde` be the residual of a regression of the (binary) treatment variable on the fixed effects -- z with those fixed effects *absorbed*. Let `olp(des)` return overlap weights. Without clustering or case weights, the z-coeffs in `lm(y ~ z + stratum_fixed_effects)`, `lm(y ~ ztilde -1)` and `lm(y ~ z, weights=olp(des))` are all the same.  

b. With clustering and/or case weights, let `z_tilde` be the residual of a weighted regression of the treatment variable on the fixed effects.  Then the z-coeff in `lm(y ~ z + stratum_fixed_effects, weights=w)` and the z-tilde coeff in `lm(y ~ ztilde, weights=w)` are the same; call this the one-way fixed effects estimator.  However, in general the one-way fixed effects estimate differ from the z-coeff of `lm(y ~ z, weights=w*olp(des))`. 

c. With or without clustering and/or case weights, the one-way fixed effects estimate calculates differences of weighted means within strata, then averages these together using weights proportional to $n_s\hat{\pi}_s(1-\hat{\pi}_s)$, where $\hat{\pi}_s = (\sum_s w_i)^{-1}\sum_s w_i z_i$. Equivalently, it figures differences of weighted marginal means under treatment and under control, where the weights are proportional to: 
- $(1-\hat{\pi}_s)w_i$ if $z_i=1$, $i \in s$ and $0 < \sum_s w_i z_i < \sum_s w_i$; 
- $\hat{\pi}_s w_i$ if $z_i=0$, $i \in s$ and $0 < \sum_s w_i z_i < \sum_s w_i$; and 
- 0 if  $i\in s$ and either $\sum_s w_i z_i = 0$ or $\sum_s w_i z_i = \sum_s w_i$.

Call this "*one-way fixed effects weighting*," unless/until we think of a better term. The form of the weights is similar to that overlap weighting, where the weights are proportional to $(1-\pi_s)w_s$ if *z*=1 and to $\pi_s w_s$ if *z*=0, and where the weight on $i \in s$ is 0 if either $\bar{z}_s=0$ or $\bar{z}_s=1$. Differences include the facts that:
- overlap weights are determined by the study design, without reference to $(w_i:i)$, whereas one-way fixed effects weights depend on both the $w$'s and the realized configuration of $z$s; 
- overlap weighting allows strata to contribute even when $\sum_s w_i z_i = 0$ or $\sum_s w_i$, as might occur in aggregate data settings when $w_i$ represents frequencies of a minority subgroup;
- Even if $E[\hat{\pi}_i]=\pi_i$, it doesn't follow that $E[\sum_s(1-Z_i)\hat{\pi}_ic_i]$ equals $E[\sum_s(1-Z_i)\pi_ic_i]=\sum_s(1-\pi_i)\pi_ic_i$.  One-way fixed effects weighted averages differ in expected value from overlap-weighted averages. 

### Conjectures


d. Under modest moment conditions on $w$, the overlap-weighted Hajek estimator of treatment effect, ie z-coeff from `lm(y ~ z, weights=w*olp(des))`, is consistent for the sample average treatment effect with overlap weighting. (In the sense of $\hat{\tau}_n - \tau_n = o_P(1)$.)
e. Similar moment conditions do not make fixed effect estimator consistent for the overlap-weighted SATE. (XW & BH have counterexamples.)  
f. Under modest moment conditions on $w$, the overlap-weighted control group mean, ie intercept from `lm(y ~ 1, weights = w*olp(des), subset=(z==0))`, is consistent for the sample mean potential response to treatment, as figured with overlap weighting. 
g. Similar conditions do not make the fixed effect weighted estimator of the control group (treatment group) consistent for the overlap-weighted average potential response to control (or treatment, resp.).   

## UI 

- `olp()` could have synonyms `olw()` and `overlap_weights()`.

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

<a name="liMorganZaslavsky18">1</a>: Li, F., Morgan, K. L., & Zaslavsky, A. M. (2018). Balancing covariates via propensity score weighting. Journal of the American Statistical Association, 113(521), 390-400.