---
publish: true
aliases:
  - Product rule
  - Sum rule
created: 2026-12-06T11:21:39.291Z
modified: 2026-12-29T12:39:03.977Z
tags:
  - statistics
  - maths
---

![[Screenshot 2026-12-07 at 11.26.37.png]]

> [!definition]
> $p(X, Y) = p(Y \mid X)p(X)$
>
> - joint probability $p(X, Y)$
> - marginal probability $p(X)$
> - conditional probability $p(Y \mid X)$
>
> $p(a, b, c) = p(c \mid a, b)\,p(b \mid a)\,p(a)$

> [!eg] Derivation for 3 variables
>
> - **Group $(a, b)$ together as one block** and apply the product rule to separate $c$ out first:$p(a, b, c) = p(c \mid a, b)\,p(a, b)$
> - **Apply the product rule a second time** to split up $p(a, b)$:  $p(a, b) = p(b \mid a)\,p(a)$
> - **Substitute Step 2 back into Step 1:**$p(a, b, c) = p(c \mid a, b)\,p(b \mid a)\,p(a)$
>
> We can turn this into a graph using $p(\text{child} \mid \text{parents})$
> ![[images/Screenshot 2026-12-06 at 11.26.42.png]]

#### References

- Bishop §1.2
