## Concepts

- **A dummy (indicator) variable turns a categorical predictor into something a regression model can use.**
	- A category with $k$ levels needs $k-1$ indicator variables, not $k$ — one level is chosen as the *reference category*, and every other level gets its own $0/1$ indicator for "is this observation that level."
	- A 3-level categorical variable (e.g. house location: in-town, inner suburb, outer suburb) needs two indicators, $I_1,I_2$: in-town is the reference (both indicators $0$), inner suburb has $I_1=1,I_2=0$, outer suburb has $I_1=0,I_2=1$.
	- Treating a category's levels as if they were an ordinary numeric variable (e.g. coding in-town/inner/outer as $0,1,2$) is wrong — it forces a constant per-unit effect between adjacent categories that has no real meaning.
- **ANCOVA (analysis of covariance) is just MLR with both a continuous predictor and one or more categorical predictors in the same model** — the continuous one is the "covariate," the categorical one is what we actually care about comparing across groups.
	- Plain ANOVA would compare group means directly (e.g. is mean house price the same across all three locations), completely ignoring a covariate like square footage that also affects price.
	- ANCOVA instead asks the comparison *after accounting for* the covariate — are location differences still there once square footage is controlled for?
- **Three model shapes, same continuous predictor $X$ and categorical indicators $I_1,I_2$, from least to most flexible:**
	- **Coincident lines**: $\mu_{Y\mid X}=\beta_0+\beta_1X$ — one single line, location has no effect on either intercept or slope at all.
	- **Parallel lines**: $\mu_{Y\mid X}=\beta_0+\beta_1X+\beta_2I_1+\beta_3I_2$ — same slope $\beta_1$ for every location, but each location gets its own intercept shift ($\beta_2$, $\beta_3$).
	- **Full interaction (non-parallel) model**: $\mu_{Y\mid X}=\beta_0+\beta_1X+\beta_2I_1+\beta_3I_2+\beta_4(XI_1)+\beta_5(XI_2)$ — each location gets both its own intercept *and* its own slope.
- **Interpreting the coefficients, holding the covariate fixed — same "holding others fixed" rule as any MLR coefficient.**
	- In the parallel-lines model, $\beta_2$ is the shift in intercept (mean $Y$ difference) between the $I_1$ group and the reference group, *holding $X$ fixed* — not an unconditional group difference.
	- In the interaction model, the coefficient on $XI_1$ is the *difference in slope* between the $I_1$ group and the reference group — a positive value means that group's line rises faster with $X$ than the reference group's.
- **Testing which shape the data actually supports is a nested-model (partial $F$) question, not something you eyeball from a plot.**
	- **Test for parallel lines** (do all groups share one slope?): starting from the full interaction model, $H_0:$ all interaction coefficients $=0$ (here, $\beta_4=\beta_5=0$). Reduced model drops the interaction terms, full model keeps them — ordinary partial $F$-test.
	- **Test for coincident lines** (is one single line enough?): within the parallel-lines model, $H_0:$ all the intercept-shift coefficients $=0$ (here, $\beta_2=\beta_3=0$). Reduced model is just $\mu_{Y\mid X}=\beta_0+\beta_1X$.
	- These are literally the same partial $F$-test machinery already used for subsets of ordinary predictors — the only thing special about ANCOVA is which coefficients get grouped into $H_0$.

## Practice Problems

*Problems 1–2 are modeled on the professor's house-price/location example ([[Class Notes stat modeling 22.10.26]], handout pp. 34-36, $n=30$) — the specific coefficient values below are illustrative, not independently re-run, since the raw dataset isn't available outside the handout.*

**Problem 1.** House sale price (`Price`, \$1000s) is modeled using area (`Area`, 100s sq ft) and location, with in-town as the reference category and two indicators for inner suburb ($I_1$) and outer suburb ($I_2$), allowing both intercept and slope to vary by location:

```r
> m <- lm(Price ~ Area * Location, data = houses)
> summary(m)$coefficients
                    Estimate Std. Error t value Pr(>|t|)
(Intercept)           18.2      3.9      4.67    0.0001
Area                   3.1      0.42     7.38    <0.0001
LocationInner         -6.4      5.1     -1.25    0.2224
LocationOuter        -14.8      4.8     -3.08    0.0051
Area:LocationInner     0.3      0.55     0.55    0.5877
Area:LocationOuter    -1.1      0.51    -2.16    0.0398
```

Interpret `LocationOuter` and `Area:LocationOuter` in the context of the problem.

- *Solution.*
	- `LocationOuter` ($-14.8$): holding `Area` fixed, outer-suburb homes have a predicted price $14.8$ (\$1000s) lower than in-town homes **at $Area=0$** — the intercept shift specifically, not the difference at a typical house size.
	- `Area:LocationOuter` ($-1.1$): holding the location category fixed, the slope of price on area is $1.1$ (\$1000s per 100 sq ft) *lower* for outer-suburb homes than for in-town homes — outer-suburb prices rise more slowly with area than in-town prices do.

**Problem 2.** Using the model from Problem 1, test whether the three locations share a common slope (parallel lines), given $RSS_{\text{full}}=812.4$ (full interaction model, $n=30$) and $RSS_{\text{reduced}}=850.1$ (parallel-lines model, interaction terms dropped).

- *Solution.*
	- $H_0:\beta_{\text{Area:Inner}}=\beta_{\text{Area:Outer}}=0$ (common slope across all three locations) vs. $H_a:$ at least one differs.
	- $q=2$ (two interaction terms dropped), full model df $=n-6=24$ (6 parameters: intercept, Area, 2 location indicators, 2 interactions).
	- $F=\dfrac{(850.1-812.4)/2}{812.4/24}=\dfrac{18.85}{33.85}\approx0.557$
	- Compared against $F_{2,24}$, this is a small $F$ — fail to reject $H_0$ at $\alpha=0.05$: no strong evidence the slopes actually differ across locations, so the simpler parallel-lines model is defensible here.

**Problem 3.** True or False: in a regression with a 4-level categorical predictor and no other predictors, the model needs 4 indicator variables to represent all 4 levels.

- *Solution.* **False.** A $k$-level categorical predictor needs only $k-1$ indicators; one level is absorbed into the intercept as the reference category. A 4-level predictor needs 3 indicators, not 4.
