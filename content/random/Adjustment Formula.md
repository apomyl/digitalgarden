---
publish: true
created: 2026-12-29T12:05:25.086Z
modified: 2026-12-30T14:10:06.484Z
tags:
  - causality
  - statistics
---

> [!definition]
> Formula that lets us simulate a randomised controlled trial from observational data in order to calculate intervention probability.
>
> $P(Y = y | do(X = x)) = \sum_z P(Y = y | X = x, Z = z) P(Z = z)$
> $P(Y = y \mid do(X = x)) = \sum_{z} P(Y = y \mid X = x, PA = z) P(PA = z)$
>
> Consider Figure 3.3, our data might suffer from [[Simpson's Paradox]], due to the cofounder variable age $Z$. Older peole are more likely to take the drug $X$ and less likely to recover than younger people so our data is skewed. We use the adjustment formula to "adjust for" $Z$ and calculate the intervention probability of recovery when administering the drug as an average across all age groups.
>
> ![[images/Screenshot 2026-12-30 at 13.56.41.png]]

> [!eg] Example
> ![[images/Screenshot 2026-12-29 at 12.05.13.png]]

> [!definition] Truncated Product Rule
> Joint probability distribution for a causal graph after intervening on one or more variables.
> $P(x_1, \dots, x_n \mid do(X = x)) = \prod_{i \mid X_i \notin X} P(x_i \mid pa_i)$
>
> _(for values consistent with $X = x$, and $0$ otherwise)._

#### References

- [[Causal Inference in Statistics A Primer]]
- [[do-expressions]]
