- **Exam:** Thursday, December 17, 2026
	- Coverage: cumulative — everything from [[Exam 1]] and [[Exam 2]], with no material dropped.
	- SLR and MLR estimator properties ($E$ and $\operatorname{Var}$ of $\hat\beta$ for both). How OLS is obtained in SLR (the two normal equations, solved by substitution) and in MLR (matrix calculus). Hat matrix properties — $H^2=H$, $H'=H$, and the residual sum-of-squares identity $\hat e'\hat e=Y'(I-H)Y$ — direct repeat from Exam 2. Computing parts of an ANOVA table and how $R^2$ relates to the other quantities in it. Hypothesis tests performed directly from given R output. Partial $F$-tests given full/reduced models and ANOVA output. Principal component analysis — variance of the first PC, proportion of variance explained, how many components to keep — also a direct repeat from Exam 2.
	- Format not yet confirmed to match Exam 1/Exam 2's split exactly, but expect the same flavor: R output given for interpretation, conceptual multiple choice, and a theoretical portion covering results proved in class.
	- **Allowed:** a formula sheet, any size.
	- **Memorize:** everything on [[Formula and Identity Sheet]], especially the MLR estimator properties and hat-matrix identities added for this exam.

## Queue

Tested directly on Exam 1 or Exam 2:

1. **[[Fitting a Multiple Linear Regression]]** (Chapter 5)
	- matrix LSE $\hat\beta=(X'X)^{-1}X'Y$; hat matrix $H$, its symmetry/idempotence, and $\hat e'\hat e=Y'(I-H)Y$ — direct repeat from Exam 2

1. **[[Principal Component Analysis]]** (Chapter 8)
	- given eigenvalues/eigenvectors of $\Sigma$, build the principal components, verify $\operatorname{Var}(Y_i)=\lambda_i$, compute proportion/cumulative variance explained, decide how many components to keep — direct repeat from Exam 2

1. **[[Regression Estimator Properties]]** (Chapter 2)
	- $E(\hat\beta_1),\operatorname{Var}(\hat\beta_1),\operatorname{Cov}(\hat\beta_0,\hat\beta_1)$ from the $c_i$ representation, plus the MLR generalization: $E(\hat\beta)=\beta$, $\operatorname{Cov}(\hat\beta)=\sigma^2(X'X)^{-1}$

1. **[[Residual and Sum-of-Squares Proofs]]** (Chapter 2)
	- $\sum\hat e_i=0$, $\sum x_i\hat e_i=0$, $\sum\hat y_i\hat e_i=0$; $SST=SS_{reg}+RSS$

1. **[[Regression Inference and ANOVA]]** (Chapter 2)
	- $R^2$; $t$-tests/CIs for the slope and intercept, including a nonzero null like $\beta_1=1$; ANOVA table; $F=t^2$

1. **[[MLR Inference, ANOVA, and Adjusted R-Squared]]** (Chapter 5)
	- global $F$-test; deriving $F$ from $R^2$ alone; coefficient $t$-tests as partial tests; adjusted $R^2$ and the $R^2_{adj}\le R^2$ proof

1. **[[Regression Diagnostics and Leverage]]** (Chapter 3)
	- residual-pattern recognition; leverage $h_{ii}$, the $4/n$ cutoff; standardized residuals; Cook's distance

1. **[[Analysis of Covariance and Dummy Variables]]** (Chapter 5)
	- indicator-variable encoding; coincident/parallel/interaction model shapes; testing which shape the data supports via partial $F$

1. **[[Model Building and Variable Selection]]** (Chapters 6 and 7.1–7.2)
	- $AIC$/$AIC_c$/$BIC$; `regsubsets()`; forward/backward/stepwise selection

1. **[[Partial F-Tests for Subsets of Predictors]]** (Chapter 5)
	- testing a subset of predictors jointly, given either raw $RSS$ values or only the model statements themselves; Type I vs. Type III sums of squares; nested-model exam checklist

Cumulative, in scope, not yet tested on either exam:

1. **[[Fitting a Simple Linear Regression]]** (Chapter 2)
	- derive the LSE / normal equations from scratch, by hand, from $SSE=\sum(y_i-\beta_0-\beta_1x_i)^2$

1. **[[Reading R Regression Output]]**
	- translate `summary(lm())` / `anova()` / `confint()` back into the math — a presentation format, not a separate question type

1. **[[Weighted Least Squares]]** (Chapter 4)
	- WLS weights and estimation; OLS vs. WLS; Breusch-Pagan test for heteroscedasticity

1. **[[MLR Diagnostics, Transformations, and Multicollinearity]]** (Chapters 3 and 6)
	- the hat matrix's generalization of leverage/standardized residuals/Cook's distance to MLR; Variance Inflation Factor
