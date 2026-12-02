## Concepts

- **Principal component analysis replaces a set of correlated variables with a new set of uncorrelated ones, built from linear combinations of the originals, that still capture (most of) the original variability.**
	- Motivating picture: several test scores (Math, Calculus, Spoken, Analytic) tend to move together — a student who does well on one math-flavored section tends to do well on the others. PCA finds the combinations of these scores that summarize the shared pattern of variation, instead of treating all four as separate, independent pieces of information.
- **Population PCA starts from the covariance matrix $\Sigma$ of the original variables $X_1,\dots,X_p$.**
	- $\Sigma$ has eigenvalue-eigenvector pairs $(\lambda_1,\underline e_1),\dots,(\lambda_p,\underline e_p)$, ordered $\lambda_1\ge\lambda_2\ge\cdots\ge\lambda_p\ge0$.
	- The $i$-th principal component is $Y_i=\underline e_i'(\underline X-\mu)=\underline e_i'\underline X-\underline e_i'\mu$ — a specific linear combination of the (centered) original variables, using the $i$-th eigenvector as the combination's weights.
	- **Key facts, both provable directly from the eigenvalue/eigenvector definitions:** $\operatorname{Var}(Y_i)=\lambda_i$, and $\operatorname{Cov}(Y_i,Y_j)=0$ for $i\ne j$ — the principal components are automatically uncorrelated with each other, and the $i$-th one's variance is exactly the $i$-th eigenvalue.
	- **The first principal component is, among *all* unit-length linear combinations of $X_1,\dots,X_p$, the one with the largest possible variance** — it's the single direction capturing the most spread in the data. $Y_2$ is the largest-variance combination among those left uncorrelated with $Y_1$, and so on down the list.
- **How much of the total variation does each component explain?**
	- Total variance across all the original variables equals $\sum_{i=1}^p\lambda_i$ (the eigenvalues sum to the trace of $\Sigma$).
	- Proportion of total variance explained by the $k$-th component: $$\boxed{\dfrac{\lambda_k}{\sum_{j=1}^p\lambda_j}}$$
	- In practice, with many original variables (the professor's own example: $103$), the goal is to keep only a handful of components (3, 4, 5) whose cumulative proportion already captures most of the variability — the rest are discarded as mostly noise.
- **Worked example (Johnson & Wichern, Example 8.1) — exactly the skill the exam flags: given eigenvalues, identify/work out the first principal component.** $X_1,X_2,X_3$ have covariance matrix $$\Sigma=\begin{bmatrix}1&-2&0\\-2&5&0\\0&0&2\end{bmatrix}$$
	- Eigenvalue-eigenvector pairs: $\lambda_1\approx5.83,\ \underline e_1'=(.383,-.924,0)$; $\lambda_2=2.00,\ \underline e_2'=(0,0,1)$; $\lambda_3\approx0.17,\ \underline e_3'=(.924,.383,0)$.
	- So the principal components are $Y_1=.383X_1-.924X_2$, $Y_2=X_3$, $Y_3=.924X_1+.383X_2$.
	- $X_3$ ends up *being* a principal component on its own — because $X_3$ already has zero covariance with $X_1,X_2$ in $\Sigma$ (the zero row/column), there's nothing to rotate it against.
	- Checking $\operatorname{Var}(Y_1)=\lambda_1$ directly from the definition of variance of a linear combination: $$\operatorname{Var}(Y_1)=(.383)^2\operatorname{Var}(X_1)+(-.924)^2\operatorname{Var}(X_2)+2(.383)(-.924)\operatorname{Cov}(X_1,X_2)=.147(1)+.854(5)-.708(-2)=5.83=\lambda_1\ \checkmark$$
	- Proportion of variance explained by $Y_1$ alone: $5.83/(5.83+2.00+0.17)=5.83/8.00\approx0.729$ — about $72.9\%$ of the total variability is captured by the first component alone.
- **Sample PCA replaces the unknown $\Sigma$ with the sample covariance matrix $S$** — $\hat\lambda_i,\hat{\underline e}_i$ come from `eigen(S)` in R (`eigen(S)$values` and `eigen(S)$vectors`), and the sample component is $\hat y_i=\hat{\underline e}_i'\underline x$ for an observation $\underline x$.
	- Observations are typically centered first ($\underline x_j-\overline{\underline x}$) so each component's sample mean comes out to $0$ — the variances are still given by the $\hat\lambda_i$'s, centering doesn't change that.
- **Standardize before PCA when the original variables are on very different scales** (e.g. one variable in dollars, another in years) — otherwise the variable with the largest raw variance dominates the components for a reason that has nothing to do with real importance.
	- Standardizing means working with $Z_i=(X_i-\mu_i)/\sqrt{\sigma_{ii}}$ for each variable; PCA on the standardized variables uses the *correlation* matrix instead of the covariance matrix (they coincide here, since $\operatorname{Var}(Z_i)=1$ makes covariance and correlation the same number).
	- Rule of thumb specific to the standardized case: keep only the components whose eigenvalue (of the correlation matrix) exceeds $1$ — there's no deep theoretical justification for this particular cutoff, it's purely a convention.
- **A scree plot is a bar chart of each component's variance ($\hat\lambda_i$) against its component number**, ordered largest to smallest — it's the visual version of the "how many components to keep" question.
	- Reading it: look for the **elbow** — the point where the bars stop dropping sharply and flatten out. Components before the elbow are worth keeping; the flat tail afterward is mostly noise.
	- Deciding how many components to keep, three criteria, not always in agreement: Kaiser's rule (eigenvalue $>1$, standardized case only), a cumulative-variance cutoff (e.g. keep enough components to explain $80$–$90\%$), or the scree plot's elbow. No single criterion is uniquely correct — read all three and use judgment.
	- In R, `plot()` on a `"prcomp"` object dispatches to a scree plot automatically; `factoextra::fviz_eig()` draws the same plot with percentages labeled on each bar.

## Practice Problems

**Problem 1.** A $3\times3$ sample covariance matrix has eigenvalues $\hat\lambda_1=12.4,\ \hat\lambda_2=3.1,\ \hat\lambda_3=0.5$. What proportion of the total sample variance does the first principal component explain? Would you say one component alone summarizes this data reasonably well?

- *Solution.*
	- Total variance $=12.4+3.1+0.5=16.0$.
	- Proportion explained by $\hat\lambda_1$: $12.4/16.0=0.775$.
	- Yes — the first component alone accounts for $77.5\%$ of the total variability, a strong case for summarizing this 3-variable dataset with essentially one number per observation.

**Problem 2.** A covariance matrix $\Sigma=\begin{bmatrix}4&0\\0&1\end{bmatrix}$ is given. Without computing anything beyond inspection, identify the first principal component and its variance, and explain why no actual rotation is needed here.

- *Solution.*
	- $\Sigma$ is already diagonal, so its eigenvectors are just the standard basis vectors: $\underline e_1=(1,0)'$ with $\lambda_1=4$, and $\underline e_2=(0,1)'$ with $\lambda_2=1$.
	- First principal component: $Y_1=X_1$ itself, with $\operatorname{Var}(Y_1)=4$.
	- No rotation is needed because $X_1,X_2$ are already uncorrelated ($\operatorname{Cov}(X_1,X_2)=0$ in $\Sigma$) — PCA's rotation exists specifically to decorrelate variables that start out correlated; if they're already uncorrelated, the "new" coordinate system is just the original one.

**Problem 3.** True or False: before running PCA on a dataset where one variable is measured in dollars (values in the thousands) and another in years (values under 100), it's safe to run PCA directly on the raw covariance matrix without standardizing.

- *Solution.* **False.** With variables on very different scales, the dollar variable will have a far larger raw variance just from its units, and PCA on the raw covariance matrix will end up dominated by that variable for a reason that has nothing to do with which variable is actually more informative. Standardize first (equivalently, run PCA on the correlation matrix) so both variables contribute on a comparable scale.

**Problem 4.** Using Example 8.1's own eigenvectors ($\underline e_1'=(.383,-.924,0)$, $\underline e_2'=(0,0,1)$, $\underline e_3'=(.924,.383,0)$), compute all three principal component values for one observation $\underline x=(4,1,2)$.

- *Solution.*
	- $Y_1=\underline e_1'\underline x=.383(4)-.924(1)+0(2)=1.532-0.924=0.608$
	- $Y_2=\underline e_2'\underline x=0(4)+0(1)+1(2)=2$
	- $Y_3=\underline e_3'\underline x=.924(4)+.383(1)+0(2)=3.696+0.383=4.079$
	- Same mechanical move every time: each component's value is just its eigenvector dotted with the observation's variable values — no new formula needed beyond $Y_i=\underline e_i'\underline x$ itself.
