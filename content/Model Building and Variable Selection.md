## Concepts

- **Model building asks a different question from fitting one model: given several candidate sets of predictors, which one should we actually use?** More predictors always lowers training $RSS$ (or keeps it the same), even when the extra predictors don't help predict new data — so "lowest $RSS$" can't be the selection criterion on its own.
- **Maximum likelihood estimation (MLE), conceptually**: pick the parameter values that make the *observed data* most probable under the model. Not examinable as a derivation in this course — know what it does and the one key equivalence below, not how to re-derive the general machinery.
	- For ordinary Gaussian-error linear regression, the MLE coefficients are **exactly** the OLS coefficients (both minimize the same thing, $RSS$, once the algebra is worked through).
	- The MLE of the error variance is $\hat\sigma^2_{MLE}=RSS/n$ — **not** the usual unbiased estimator $s^2=RSS/(n-p-1)$. Same target ($\sigma^2$), two different estimators, two different denominators.
- **AIC (Akaike Information Criterion) balances fit against complexity using that same likelihood.** $$\boxed{AIC=-2\log(\hat L)+2K}$$
	- $\hat L$ is the likelihood at the MLE; $K$ is the total number of estimated parameters (for ordinary regression with $p$ slopes and an intercept, $K=p+2$ — the $+2$ counts the intercept and the error variance $\sigma^2$).
	- Lower $AIC$ is preferred. Adding a predictor can only help or hurt: it can lower the fit term ($-2\log\hat L$), but it always raises the penalty term ($2K$) by $2$ — so a predictor needs to improve the fit by *more* than that fixed penalty to actually lower $AIC$.
	- **Watch for two different "$p$"s**: a textbook's $AIC$/adjusted-$R^2$ formulas often use $p$ to mean the *total* parameter count (intercept included); informal shorthand sometimes uses $p$ for "just the predictors." R sidesteps the ambiguity: `npar <- length(model$coefficients) + 1` gives $K$ directly.
- **$AIC_c$ corrects $AIC$ for small samples**, where ordinary $AIC$ is biased toward overly complex models: $$AIC_c=AIC+\dfrac{2K(K+1)}{n-K-1}$$
	- The correction term grows as $K$ gets large relative to $n$ — rule of thumb, trust $AIC_c$ over plain $AIC$ whenever $n/K$ is small (commonly cited around $n/K<40$).
- **BIC swaps $AIC$'s fixed penalty $2K$ for one that grows with sample size**: $BIC=-2\log(\hat L)+K\log(n)$. Since $\log(n)>2$ for any $n\ge8$, BIC penalizes extra parameters more harshly than AIC once the sample is reasonably sized — so BIC tends to prefer smaller models than AIC does on the same data.
- **`regsubsets()` finds the best model *of each size* by directly minimizing $RSS$** (equivalently maximizing $R^2$/adjusted $R^2$) — it is **not** doing a sequence of hypothesis tests. Comparing across sizes afterward (by adjusted $R^2$, $AIC$, $AIC_c$, or $BIC$) is a separate step.
- **Stepwise selection (forward / backward / both) adds or removes one variable at a time**, guided by whichever criterion is specified (`step(..., k=2)` for $AIC$, `step(..., k=log(n))` for $BIC$) — unlike `regsubsets()`, this *is* a sequential, one-variable-at-a-time search, not an exhaustive comparison of every subset.
	- Caution: stepwise procedures can keep adding a variable for a negligible gain in fit — "passing" the inclusion criterion by a hair doesn't mean the variable is practically worth keeping.
- **Train/test validation checks predictive performance directly**, independent of any likelihood-based penalty: fit candidate models on a training subset, then compare their prediction error on a held-out test subset they never saw during fitting. (Confirmed excluded from Midterm II — reserved for the course's model-building project instead.)

## Practice Problems

**Problem 1.** Two candidate models are fit to the same $n=25$ observations and the same response. Model A has $RSS_A=18.4$ and $K_A=4$; Model B adds one more predictor, giving $RSS_B=16.9$ and $K_B=5$. Using $AIC=n\log(RSS/n)+2K$ (the same-constant-dropped comparison form), which model does AIC favor?

- *Solution.*
	- $AIC_A=25\log(18.4/25)+2(4)=25\log(0.736)+8\approx25(-0.306)+8\approx-7.65+8=0.35$
	- $AIC_B=25\log(16.9/25)+2(5)=25\log(0.676)+10\approx25(-0.391)+10\approx-9.78+10=0.22$
	- $AIC_B<AIC_A$ ($0.22<0.35$), so **AIC favors Model B** — the extra predictor's drop in $RSS$ was enough to outweigh the one-parameter penalty, even though the margin is thin.
	- Given how close the two values are and $n/K_B=25/5=5$ (small), this is exactly the kind of comparison where it's worth double-checking with $AIC_c$ rather than trusting plain $AIC$ alone.

**Problem 2.** `regsubsets()` is run on a dataset with 5 candidate predictors, giving the best model at each size. A classmate asks: "why does it only show us 5 models instead of all $2^5=32$ possible subsets?"

- *Solution.* `regsubsets()` already performs the exhaustive search over all $32$ subsets internally — it just reports only the single best model *at each size* (best 1-predictor model, best 2-predictor model, ..., best 5-predictor model), since comparing all $32$ directly isn't useful: a worse 3-predictor model is never worth reporting once the best 3-predictor model is known. The remaining step — choosing *among* those 5 best-per-size models — is what adjusted $R^2$/$AIC$/$AIC_c$/$BIC$ are for.

**Problem 3.** True or False: `regsubsets()` selects the best model at each size using a sequence of partial $F$-tests.

- *Solution.* **False.** `regsubsets()` selects by directly minimizing $RSS$ (equivalently maximizing $R^2$ or adjusted $R^2$) at each subset size — a pure fit comparison, no hypothesis test or $p$-value involved. Forward/backward/stepwise procedures are the ones that use partial $F$-tests (or an AIC/BIC criterion) to decide whether to add or remove one variable at a time.
