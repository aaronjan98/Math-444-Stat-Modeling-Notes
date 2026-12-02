- **Exam:** Thursday, December 3, 2026
	- **Coverage confirmed by the instructor:** Chapter 3 (diagnostics/transformation, repeated from Ch. 6), Chapter 4 (Weighted Least Squares), Chapter 5 (MLR, ANCOVA/dummy variables), Chapter 6 (leverage, residual properties, transformation, multicollinearity/VIF, variable selection), Chapter 7.1–7.2 only (adjusted $R^2$, AIC, BIC), and a multivariate unit on Principal Component Analysis (Johnson & Wichern, Ch. 8: eigenvalues/eigenvectors, PC values, scree plots). Plus multiple choice/conceptual questions.
	- **Confirmed exam-content flag:** PCA — eigenvalues of $\Sigma$ will be given, with the task of identifying/working out the first principal component from them.
	- **Confirmed exam-content flag:** the hat matrix $H=X(X'X)^{-1}X'$ — its diagonal entries are what's used to find leverage points, standardized residuals, and Cook's distance, generalizing SLR diagnostics ([[Regression Diagnostics and Leverage]]) to MLR.
	- **Confirmed NOT directly tested:** the MLE derivation itself — know *what* MLE does and that Gaussian MLE coefficients equal OLS, not how to re-derive the general MLE machinery.
	- **Confirmed NOT required:** PCA's "Large Sample Inference" material.
	- **Confirmed excluded:** Chapter 7.3, training/test split validation — reserved for the course's model-building project, not this exam.
	- Nonparametric regression was announced but the class session meant to cover it ran out of time on a PCA demo instead — unlikely to appear.
	- Format not yet confirmed — Midterm I was 50% R output interpretation, 20% conceptual multiple choice, 30% theoretical; no statement yet on whether this holds for Midterm II.
	- Covers material **since Midterm I** — see [[Exam 1]] for everything before that.

## Queue

**Chapter 4 — Weighted Least Squares**

1. **[[Weighted Least Squares]]**
	- WLS weights and estimation; OLS vs. WLS; Breusch-Pagan test for heteroscedasticity; transformation vs. WLS

**Chapter 5 — ANCOVA and Dummy Variables**

1. **[[Analysis of Covariance and Dummy Variables]]**
	- indicator-variable encoding; coincident/parallel/interaction model shapes; testing parallel vs. coincident lines via partial $F$

**Chapters 3 and 6 — Diagnostics, Transformations, and Multicollinearity**

1. **[[MLR Diagnostics, Transformations, and Multicollinearity]]**
	- the hat matrix and its generalization of leverage/standardized residuals/Cook's distance to MLR; marginal model plots; omitted-nonlinearity residual patterns; Variance Inflation Factor

**Chapters 6 and 7.1–7.2 — Model Building and Variable Selection**

1. **[[Model Building and Variable Selection]]**
	- MLE conceptually; $AIC$/$AIC_c$/$BIC$; `regsubsets()`; stepwise selection

**Chapter 8 — Principal Component Analysis**

1. **[[Principal Component Analysis]]**
	- population and sample PCA; eigenvalues/eigenvectors of $\Sigma$; proportion of variance explained; standardization before PCA
