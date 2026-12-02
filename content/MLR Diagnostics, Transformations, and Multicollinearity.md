## Concepts

- **MLR diagnostics extend the same SLR checks ([[Regression Diagnostics and Leverage]]) to multiple predictors, plus a few checks that only make sense once there's more than one $X$.**
	- The seven goals: check linearity (per predictor, not just overall), check constant variance, check normality of residuals, identify outliers, identify high-leverage/influential points, check multicollinearity among predictors, and (if data is time-ordered) check whether residuals are correlated.
- **The hat matrix $H=X(X'X)^{-1}X'$ generalizes SLR's leverage/residual diagnostics to MLR directly** — same formulas as [[Fitting a Multiple Linear Regression]], now applied to diagnostics specifically.
	- Leverage of point $i$ is the diagonal entry $h_{ii}$ of $H$; high-leverage cutoff $h_{ii}>2p/n$, where $p$ is the total parameter count (intercept included).
	- Standardized residual: $r_i=\dfrac{\hat e_i}{S\sqrt{1-h_{ii}}}$.
	- Cook's distance: $D_i=\dfrac{r_i^2}{2}\cdot\dfrac{h_{ii}}{1-h_{ii}}$, flagged when $D_i>4/(n-2)$.
	- Nothing here is a new formula — it's the same $H$, $h_{ii}$, $r_i$, $D_i$ already defined for SLR, just evaluated on MLR's larger $X$ matrix.
- **A single residuals-vs-fitted plot can hide which predictor is actually causing a problem — marginal model plots isolate one predictor at a time.**
	- Idea: plot the response (or residuals) against one predictor while implicitly controlling for the others, instead of collapsing everything into one fitted-value axis.
	- **Confounding warning, same idea as a marginal model plot's whole point**: two variables can look strongly related only because both are driven by a third variable. Classic example: shoe size and height look correlated across a general population, but that's driven by age (in children) — control for age and the shoe-size/height relationship itself disappears.
- **When the true relationship is nonlinear but the fitted model is linear, the omitted structure doesn't vanish — it leaks into the residuals as a predictable pattern** (same mechanism as the single-predictor case in [[Regression Diagnostics and Leverage]], just now with multiple predictors and possibly predictors that depend on each other).
	- If a predictor's true relationship with $Y$ is curved and the model fits it linearly, the residuals plotted against that one predictor will trace out the missing curvature.
	- If two predictors are related to each other (one depends on the other), fitting both as if they were independent, additive, linear effects can distort both their estimated coefficients, not just leave a visible residual pattern.
- **Transformations (Box-Cox and friends) aren't only for the response.** Power transforms can be applied to individual predictors $X_1,\dots,X_p$ too, pursuing the same two goals as any transformation: better linearize the relationship, and stabilize the variance.
	- Box-Cox for $Y$ picks $\hat\lambda$ to maximize a profile log-likelihood over a grid of candidate $\lambda$ values — the peak of that curve is the estimate, and the curve's shape around the peak gives a sense of how precisely $\lambda$ is pinned down.
	- **The simplest and most common special case: take $\log$ of one variable, or $\log$ of both.** $\log(Y)$ alone handles right-skewed/multiplicative-error responses; $\log(Y)$ and $\log(X)$ together linearizes a relationship that's genuinely a power law ($Y=aX^b\Leftrightarrow\log Y=\log a+b\log X$). This is the $\lambda=0$ case of Box-Cox, but it's common enough to recognize directly rather than always running the full profile-likelihood search.
- **Multicollinearity: when predictors are themselves strongly correlated, the model struggles to tell their individual effects apart.**
	- Symptom, not just theory: the *variance* of each affected $\hat\beta_j$ inflates, sometimes drastically, even though the overall fit ($R^2$, predictions) can still look fine.
	- **Variance Inflation Factor**, for predictor $j$: $$\boxed{VIF_j=\dfrac{1}{1-R_j^2}}$$ where $R_j^2$ is the $R^2$ from regressing $X_j$ on *all the other predictors* (not on $Y$) — it measures how well the other predictors already explain $X_j$.
	- As $R_j^2\to1$ (predictor $j$ is almost a perfect linear combination of the others), $VIF_j\to\infty$ — the denominator in the formula above collapses toward $0$.
	- Numeric anchor: two predictors with pairwise correlation $r_{12}=0.99$ (so $R_1^2=r_{12}^2=0.9801$) give $VIF_1=1/(1-0.9801)\approx50.25$ — the variance of $\hat\beta_1$ is over $50\times$ larger than it would be if the two predictors were uncorrelated.
	- Common remedies: drop one of the correlated predictors, center the variables, or (for many highly-correlated predictors at once, e.g. gene-expression-style data) move to principal component regression instead of ordinary MLR — see [[Principal Component Analysis]].

## Practice Problems

**Problem 1 (real data, `mtcars`).** A model `mpg ~ disp + hp + wt` is fit, and VIFs are computed for each predictor:

```r
> vif(m)
   disp      hp      wt
7.3245  2.7366  4.8446
```

A common rule of thumb flags $VIF>10$ as a serious multicollinearity concern (some texts use $5$). Using the $VIF>10$ cutoff, is there a serious multicollinearity problem here? Using $R_j^2$ directly, what does `disp`'s VIF of $7.32$ say about how well the other two predictors explain `disp`?

- *Solution.*
	- No predictor exceeds $10$, so by that specific cutoff there's no *severe* flag — though `disp` at $7.32$ is already past the more conservative $5$-cutoff some texts use, and worth watching.
	- $VIF_{disp}=7.3245=1/(1-R^2_{disp})\Rightarrow R^2_{disp}=1-1/7.3245\approx0.863$ — about $86.3\%$ of the variation in `disp` is already explained by `hp` and `wt` together, meaning `disp` carries relatively little *independent* information once those two are in the model.

**Problem 2.** Two predictors $X_1,X_2$ have sample correlation $r_{12}=0.9$. Compute $VIF_1$ by hand and interpret the inflation factor in plain language.

- *Solution.*
	- $R_1^2=r_{12}^2=0.81$
	- $VIF_1=\dfrac{1}{1-0.81}=\dfrac{1}{0.19}\approx5.26$
	- The variance of $\hat\beta_1$ is about $5.26\times$ larger than it would be if $X_1$ and $X_2$ were uncorrelated — the standard error on $X_1$'s coefficient is inflated by a factor of $\sqrt{5.26}\approx2.29$, making it noticeably harder to detect a real effect of $X_1$ even if one exists.

**Problem 3.** Show that $VIF_j=\dfrac{1}{1-R_j^2}\to\infty$ as $R_j^2\to1$, and explain in one sentence why this matches the intuitive story of multicollinearity.

- *Solution.*
	- As $R_j^2\to1^-$, the denominator $1-R_j^2\to0^+$, and a fraction with a fixed positive numerator ($1$) over a denominator shrinking to $0$ grows without bound — so $VIF_j\to\infty$.
	- This matches the intuition directly: $R_j^2\to1$ means the other predictors can reconstruct $X_j$ almost perfectly, so there's almost no information left in the data to separate $X_j$'s own effect from the others' — and the model expresses that total lack of separable information as an unbounded variance on $\hat\beta_j$.
