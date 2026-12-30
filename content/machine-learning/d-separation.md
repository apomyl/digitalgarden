---
publish: true
created: 2026-12-07T10:57:48.856Z
modified: 2026-12-29T10:31:03.101Z
tags:
  - machinelearning
  - maths
  - school
---

> [!definition]
> A rule for deciding whether two sets ($A,B$) in a [[Bayesian Networks|Bayesian Network]] are [[Independence and Conditional Independence|Conditionally Independent]] based on a third set of observed variables (conditioning set $C$).
>
> Two nodes are d-separated by the conditioning set if all paths between them are blocked.

“To do so, we consider all possible paths from any node in $A$ to any node in $B$. Any such path is said to be blocked if it includes a node such that either

- (a) the arrows on the path meet either head-to-tail or tail-to-tail at the node, and the node is in the set C, or
- (b) the arrows meet head-to-head at the node, and neither the node, nor any of its descendants, is in the set C.
  If all paths are blocked, then A is said to be d-separated from B by C, and the joint distribution over all of the variables in the graph will satisfy $A \perp\!\!\!\perp B | C$.”
  ([Christopher M. Bishop, p. 378](zotero://select/library/items/FHKRDEUX)) ([pdf](zotero://open-pdf/library/items/UDVP6CFW?page=398\&annotation=CAX7VPTR))

#### References

- Bishop §8.2.2
- [[Causal Inference in Statistics A Primer]]
