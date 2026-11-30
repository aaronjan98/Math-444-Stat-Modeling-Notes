## Concepts

- **Ordinary least squares assumes every observation's error has the same variance** $\sigma^2$ — when that's false (heteroscedasticity), OLS coefficients stay unbiased but stop being the *most precise* estimate, and OLS's own standard errors become wrong.
	- Formally: $\operatorname{Var}(\varepsilon_i)=\sigma_i^2$ varies across $i$, instead of being one constant $\sigma^2$ for everyone.
	- Two equivalent ways to write this: $\varepsilon_i\sim N(0,\sigma^2/w_i)$ (the weight form) or $\varepsilon_i\sim N(0,\sigma_i^2)$ (writing the per-observation variance directly) — same statement, since $\sigma_i^2=\sigma^2/w_i$.
- **Weighted least squares fixes this by giving each observation a weight inversely tied to its own variance.**
	- $w_i=1/\sigma_i^2$ — noisy observations (large $\sigma_i^2$) get a small weight, precise observations get a large weight.
	- WLS minimizes $\sum_iw_i(y_i-\hat y_i)^2$ instead of plain $\sum_i(y_i-\hat y_i)^2$ — a point with high weight is penalized more heavily for a given-size miss, so the fit bends toward getting those points right.
- **Getting the weights, in practice.**
	- If the data has repeated $Y$ measurements at each $x$ (several observations sharing the same $x$-value), compute the sample variance of $Y$ *within* each $x$-group directly, and set $w_i=1/\text{(group variance at that }x_i\text{)}$.
	- Most real datasets don't have repeats at every $x$. The general-purpose route: fit OLS first, then model how the *residuals'* spread changes with $x$ (e.g. regress $|\hat e_i|$ or $\log(\hat e_i^2)$ on $x$), and use that fitted relationship to estimate each $\sigma_i^2$.
- **Detecting heteroscedasticity before reaching for WLS: the Breusch-Pagan test.**
	- Fit the original model, get its residuals $\hat e_i$.
	- Regress $\hat e_i^2$ on the predictors (the "auxiliary regression"), and let $R^2_{\text{aux}}$ be that auxiliary regression's $R^2$.
	- $BP=n\times R^2_{\text{aux}}$, and under $H_0$ (constant variance), $BP\sim\chi^2_q$ where $q$ is the number of predictors in the auxiliary regression.
	- Large $BP$ (small $p$-value) is evidence *against* constant variance — the residuals' squared size is predictable from $x$, which shouldn't happen if the variance is really constant.
- **Two different fixes for the same symptom: WLS vs. transforming the response.**
	- Transformation (e.g. $\sqrt Y$ or $\log Y$) changes the model's scale entirely — same idea already used for SLR non-constant variance.
	- WLS keeps $Y$ on its original scale and instead changes how much each point counts toward the fit.
	- In practice the two often land on nearly the same predictions; the choice is frequently about which is easier to interpret for the problem at hand, not which is "more correct."
- **Ignoring the problem has real costs.** With heteroscedasticity present but ignored, OLS coefficients are still unbiased, but every inferential tool built on top of them — $t$-tests, $p$-values, confidence and prediction intervals — uses the wrong standard errors, so none of those tools can be trusted.

## Practice Problems

**Problem 1 (real data — the professor's own contract-cleaning example, `cleaning.txt`/`cleaningwtd.txt`, $n=53$).** A company wants to model `Rooms` (rooms cleaned) as a function of `Crews` (number of crews assigned), suspecting the variability in rooms cleaned grows with crew size. An OLS fit and a WLS fit (weights $1/\text{StdDev}^2$, from the per-crew-size group standard deviation) give:

```r
> m_ols <- lm(Rooms ~ Crews, data = cleaning)
> summary(m_ols)$coefficients
            Estimate Std. Error   t value     Pr(>|t|)
(Intercept) 1.7847    2.0965     0.8513     0.3986
Crews       3.7009    0.2118    17.4721     3.55e-23

> m_wls <- lm(Rooms ~ Crews, data = cleaningwtd, weights = 1/StdDev^2)
> summary(m_wls)$coefficients
            Estimate Std. Error   t value     Pr(>|t|)
(Intercept) 0.8095    1.1158     0.7255     0.4715
Crews       3.8255    0.1788    21.4000     3.90e-27
```

- a) The point estimates for `Crews` moved only slightly (3.70 vs. 3.83), but the standard error shrank noticeably (0.212 vs. 0.179). Explain why WLS doesn't necessarily change the *coefficients* much but does change their *precision*.
- b) Which model's standard errors should be trusted if the variance genuinely grows with `Crews`? Why?

- *Solution.*
	- a)
		- WLS and OLS coefficients coincide exactly only when the weights are all equal; here they're close but not identical because the weights aren't flat across the data.
		- The bigger effect is on precision: OLS treats every residual as equally informative about the slope, even though the high-`Crews` points are noisier and should count for less. WLS downweights those noisier points, so the *effective* information going into the slope estimate is more concentrated in the more reliable (lower-variance) observations — which is exactly what shrinks the standard error.
	- b)
		- The WLS standard errors, since they were computed under a variance structure that matches the actual heteroscedasticity. OLS's reported standard errors assume constant variance; if that assumption is false, those standard errors (and every $t$-test / CI built from them) are unreliable, even though the OLS point estimates themselves stayed roughly unbiased.

**Problem 2 (real data, same `cleaning.txt`, computing Breusch-Pagan by hand).** Using the OLS fit from Problem 1, the auxiliary regression of squared residuals $\hat e_i^2$ on `Crews` gives $R^2_{\text{aux}}=0.274$, with $n=53$.

- Compute the Breusch-Pagan statistic, state $H_0$/$H_a$, and give the conclusion at $\alpha=0.05$ (compare against $\chi^2_1$).

- *Solution.*
	- $H_0$: the error variance is constant (homoscedastic) across values of `Crews`. $H_a$: the error variance is not constant (heteroscedastic).
	- $BP=n\times R^2_{\text{aux}}=53\times0.274\approx14.52$
	- Comparing $14.52$ against $\chi^2_1$ gives $p\approx0.00014$, far below $0.05$ — reject $H_0$. There's strong evidence the error variance changes with `Crews`, confirming plain OLS inference on this model shouldn't be trusted without a fix (WLS or a transformation) — exactly what motivated fitting `m_wls` in Problem 1.

**Problem 3.** Show that when every weight is equal ($w_i=w$ for all $i$, some constant $w>0$), the WLS estimator reduces exactly to the ordinary least squares estimator.

- *Solution.*
	- WLS minimizes $Q(b)=\sum_iw_i(y_i-b_0-b_1x_i)^2$.
	- With $w_i=w$ constant, $Q(b)=w\sum_i(y_i-b_0-b_1x_i)^2=w\cdot SSE(b)$, where $SSE(b)$ is the ordinary (unweighted) sum of squared errors.
	- Minimizing $w\cdot SSE(b)$ over $b$ gives exactly the same minimizer as minimizing $SSE(b)$ alone, since $w>0$ is just a positive constant multiplying the whole objective — it doesn't shift where the minimum sits.
	- So the WLS normal equations collapse to the ordinary least-squares normal equations, and $\hat\beta_{WLS}=\hat\beta_{OLS}$ whenever the weights don't actually vary across observations. $\blacksquare$
