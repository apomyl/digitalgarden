---
publish: true
created: 2025-12-10T15:18:13.970Z
modified: 2026-11-05T15:03:55.009Z
tags:
  - school
  - machinelearning
---

> [!definition] Classification
> A [[Supervised learning]] technique used to predict what predefined class an input fits into.
>
> [[Linear Classification]]

> [!info] Bayesian Classifiers
> General problem formulation:
>
> - Feature vector $x=[x_{1},x_{2},\dots,x_{l}]$ represents an unknown pattern
> - Classification task: M classes $\omega_{1}, \omega_{2},\dots,\omega_M$
> - $M$ conditional probabilities - $P(\omega_{i}\mid x), i=1,2,\dots ,M$
>   - a posteriori probabilities
>   - this is the probability that unknown pattern belongs to class $\omega_{i}$ given it has a feature vector $x$
> - Bayesian classifier computes the maximum of these $M$ values or maximum of a function of them

> [!eg] Bayes' Rule
> $P(\omega_{i}\mid x)=\frac{P(x\mid \omega_{i})P(\omega_{i})}{P(x)}$
> where $P(x)$ is the evidence: $P(x)=\sum^2_{i=1}P(x\mid \omega_{i})P(\omega_{i})$
>
> ![[Images/Screenshot 2025-12-10 at 17.42.43.png]]![[Images/Screenshot 2025-12-10 at 17.48.57.png]]

> [!error] Probability of decision error
> $P_{e}= \int^{x_{0}}_{-\infty}p(x\mid \omega_{2})dx+\int^{\infty}_{x_{0}}p(x\mid\omega_{1})dx$
> ![[Images/Screenshot 2025-12-10 at 17.53.21.png|300]]
> Plot for a single feature, the threshold (dotted line) separates the feature space into two regions, $R_{1}$ for $\omega_{1}$ and $R_{2}$ for $\omega_{2}$, however there is some overlap. This is the decision error.

> [!question] How to minimise probability of error?
> ![[Images/Screenshot 2025-12-10 at 18.23.58.png]]
> ![[Images/Screenshot 2025-12-10 at 18.27.25.png]]

![[Images/Screenshot 2025-12-10 at 18.29.52.png]]

> [!definition] Threshold
> Where $P(\omega_{1} \mid x)=P(\omega_{2} \mid x)$

> [!info] Weighted probability error / Minimising average risk
>
> - Classification error probability not best criterion for minimisation
>   - it assigns same importance to all errors
>   - there are cases in which some wrong decisions may have more implications
>     - false diagnosis vs missed diagnosis
>
> ![[Images/Screenshot 2025-12-10 at 18.34.16.png]]
>
> - $\lambda_{12}$ is the weight of the decision that $x$ is in $R_{2}$ when it is $\omega_{1}$ and vice versa
>
> ![[Images/Screenshot 2025-12-10 at 18.37.54.png|600]]
>
> - likelihood ratio test, loss matrix

![[Images/Screenshot 2025-12-10 at 18.40.43.png]]
![[Images/Screenshot 2025-12-10 at 18.41.35.png]]

> [!eg] Neyman-Pearson Criterion
> Alternative to likelihood ratio test:
> $x \in \omega_{1} \text{ if } \frac{P(x\mid\omega_{1})}{P(x\mid\omega_{2})}>\theta$
> The error for one of the classes is fixed and equal to a chosen value

> [!definition] Sigmoid Function
> The formula is $\sigma(z)=\frac{1}{1+e^z}$, but here is what matters practically:
>
> 1. **If the input is 0:** The output is exactly **0.5** (50/50 chance).
> 2. **If the input is a big positive number (e.g., 10):** The output is close to **1.0** (Almost certain it's true).
> 3. **If the input is a big negative number (e.g., -10):** The output is close to **0.0** (Almost certain it's false).
