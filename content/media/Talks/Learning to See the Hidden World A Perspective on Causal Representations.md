---
publish: true
created: 2026-12-29T12:38:29.474Z
modified: 2026-12-30T14:46:44.474Z
tags:
  - causality
  - talks
---

> [!garden] Summary
> How can we combine Causal Models with Representation Learning in order to get a representation that makes it easier to extract causal information downstream?

#### Notes

- ant collective hygiene policy to prevent toxic substances affecting the colony
  - what causes this behaviour? causal question
- focus areas:
  - prediction-powered causal inference
  - exploratory causal inference
  - beyond "standard" causal models
- goal: estimate intervention distribution (which could be computed with access to variables) with only access to representation and not variables
- "representation should make it easier/possible to extract causal information with some downstream error"
- use observations to learn latent causal representation
  - relevant topics from course: [[Gaussian Mixture Models (GMM)]], [[EM Algorithm]], [[Hidden Markov Models (HMM)]]
  - causal representation also gives us the tools to verify if a proposed representation is the true one
    - this isn't done through the d-separation method discussed in [[Causal Inference in Statistics A Primer]] because there we assume the causal variables are given to us whereas in CRL nothing is given
- use causal estimate to evaluate a model's performance vs manual classification

What causes errors in CRL?

- selection bias: which samples are labelled?

- pre-training data

- discretisation bias

- causal representation learning - "learning representation that preserves specific invariances defined at the level of the causal variables"
  - prove identifiability using invariance constraint and sufficiency constraint

reduce selection bias with invariance

- invariance principle - optimise for invariance, force model to ignore factors that can change (e.g. background of image) and only keep the true underlying cause (e.g. object of interest in image)
- provide groupings so invariant features can be learnt

goal: find statistically significant signals?

- "when a causal question identifies in a statistical estimand"
  CRL: representation that makes it easier / possible to extract causal information with some downstream estimator

#### References

- https://www.youtube.com/watch?v=E0i9qDhKF3o
