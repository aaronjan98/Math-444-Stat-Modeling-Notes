- **Exam:** Thursday, December 3, 2026
	- Coverage not yet locked by the instructor. Confirmed so far: Chapter 4 (Weighted Least Squares), the back half of Chapter 5 (ANCOVA/dummy variables), Chapter 6 (MLR diagnostics, transformations, multicollinearity), Chapter 7 (model building/variable selection), and a multivariate unit on Principal Component Analysis (Johnson & Wichern, Ch. 8). Nonparametric regression was announced for the class session immediately before the exam — watch for an update once that's covered.
	- **Confirmed exam-content flag:** PCA — eigenvalues of $\Sigma$ will be given, with the task of identifying/working out the first principal component from them.
	- **Confirmed NOT directly tested:** the MLE derivation itself — know *what* MLE does and that Gaussian MLE coefficients equal OLS, not how to re-derive the general MLE machinery.
	- **Confirmed NOT required (for now):** PCA's "Large Sample Inference" material.
	- Format not yet confirmed — Midterm I was 50% R output interpretation, 20% conceptual multiple choice, 30% theoretical; no statement yet on whether this holds for Midterm II.
	- Covers material **since Midterm I** — see [[Exam 1]] for everything before that.

## Queue

1. **[[Weighted Least Squares]]**
	- WLS weights and estimation; OLS vs. WLS; Breusch-Pagan test for heteroscedasticity; transformation vs. WLS

1. **[[Analysis of Covariance and Dummy Variables]]**
	- indicator-variable encoding; coincident/parallel/interaction model shapes; testing parallel vs. coincident lines via partial $F$

1. **[[MLR Diagnostics, Transformations, and Multicollinearity]]**
	- marginal model plots; omitted-nonlinearity residual patterns generalized to MLR; Variance Inflation Factor

1. **[[Model Building and Variable Selection]]**
	- MLE conceptually; $AIC$/$AIC_c$/$BIC$; `regsubsets()`; stepwise selection; train/test validation

1. **[[Principal Component Analysis]]**
	- population and sample PCA; eigenvalues/eigenvectors of $\Sigma$; proportion of variance explained; standardization before PCA
