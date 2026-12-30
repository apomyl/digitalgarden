---
publish: true
created: 2026-12-27T11:39:07.959Z
modified: 2026-12-30T14:10:32.271Z
tags:
  - causality
  - ai-research
  - textbook
---

> [!garden] Summary
> Introductory textbook to causal inference and the foundational statistics needed.

### Notes

##### 1.1 Why study causation?

- impactful work, understanding why something is happening can help affect it/change it
- we can not interpret causation from data directly
- we need extra-statistical methods to interpret, test and represent causal assumptions

> [!definition] Causation
> A variable X is a cause of a variable Y if Y in any way relies on X for its value.

##### 1.2 [[Simpson's Paradox]]

- unsegregated vs segregated data might show different results
- understanding causal mechanisms helps identify the "truth"
- not every segregation tells the truth

##### 1.3 Probability and Statistics

- variables are properties or descriptors that can take any value
  - we can think of them as questions
- events are when a value is assigned to a variable
  - declarative statements
- conditional probability
  - [[Bayes' Rule]]
- [[Independence and Conditional Independence]]
- [[Rules of Probability]]
- [[Covariance]]
- [[Correlation Coefficient]]

##### 1.4 Graphs

- basic graph theory
- [[Directed Acyclic Graph (DAG)]]

##### 1.5 Structural Causal Models

###### 1.5.1 Modelling Causal Assumptions

- we use a graphical model ([[Structural Causal Model (SCM)]]) to formalise assumptions and environment
  - two variable sets $U$ and $V,$ endogenous and exogenous, and a set of function $f$ that describe variable value assignment
- “Here, as promised, we expand on our definition of causation: A variable X is a direct cause of a variable Y if X appears in the function that assigns Y’s value. X is a cause of Y if it is a direct cause of Y, or of any cause of Y.” (Pearl et al., 2016, p. 26)
- “Because of the relationship between SCMs and graphical models, we can give a graphical definition of causation: If, in a graphical model, a variable X is the child of another variable Y, then Y is a direct cause of X; if X is a descendant of Y, then Y is a potential cause of X” (Pearl et al., 2016, p. 27)

###### 1.5.2 Product Decomposition

- for DAG we write joint distributions as a product of each variable given only its direct parents
  $P(x_1, \dots, x_n) = \prod_i P(x_i \mid pa_i)$
- we can reconstruct the full table by using product rule and multiplying the conditional probabilities
  - e.g. we store P(X) and P(Y | X) to construct P(X,Y)

##### 2.1 Connecting Models to Data

- show independence through DAGs (bayesian networks?)

##### 2.2 Chains and Forks

- directly connected variables are dependent
- transitive connections are likely dependent i.e. a -> b -> c
  - there are intransitive cases where value of a affects b but has no effect on c
- [[Independence and Conditional Independence]]

The structures below are equivalent to head-to-head, tail-to-tail, head-to-tail structures discussed for [[d-separation]]

- Chain: a->b->c (head-to-tail)

- “**Rule 1 (Conditional Independence in Chains):** Two variables, X and Y, are conditionally independent given Z, if there is only one unidirectional path between X and Y and Z is any set of variables that intercepts that path.” (Pearl et al., 2016, p. 39)
  - Rule 1 only holds when we assume that the error terms UX, UY , and UZ are independent of each other.

- Fork: c<-a->b (tail-to-tail)

- “**Rule 2 (Conditional Independence in Forks):** If a variable X is a common cause of variables Y and Z, and there is only one path between Y and Z, then Y and Z are independent conditional on X.” (Pearl et al., 2016, p. 40)

##### 2.3 Colliders

- Final graphical structure (collider) head-to-head: a->c<-b

- “**Rule 3 (Conditional Independence in Colliders):** If a variable Z is the collision node between two variables X and Y, and there is only one path between X and Y, then X and Y are unconditionally independent but are dependent conditional on Z and any descendants of Z.” (Pearl et al., 2016, p. 44)
  - a and b independent conditioned on c

- logic
  - given c = 3 we can not say what the values of a or b are
  - but then given also a = 1, b now must be 4 so we can get c = 3, so b is dependent on a given c

##### 2.4 d-separation

[[d-separation]]

- “**Definition 2.4.1 (d-separation):** A path p is blocked by a set of nodes Z if and only if 1. p contains a chain of nodes A → B → C or a fork A ← B → C such that the middle node B is in Z (i.e., B is conditioned on), or 2. p contains a collider A → B ← C such that the collision node B is not in Z, and no descendant of B is in Z.” (Pearl et al., 2016, p. 46)

##### 2.5 Model Testing and Causal Search

- we can test if a proposed graphical representation $G$ is the true causal graph for a distribution $S$ by testing if every d-separation in $G$ corresponds to conditional independence in $S$.

- we could test model globally
  - “There are other methods for testing the fitness of a model. The standard way of evaluating fitness involves a statistical hypothesis test over the entire model, that is, we evaluate how likely it is for the observed samples to have been generated by the hypothesized model, as opposed to sheer chance. However, since the model is not fully specified, we need to first estimate its parameters before evaluating that likelihood. This can be done (approximately) when we assume a linear and Gaussian model (i.e., all functions in the model are linear and all error terms are normally distributed), because, under such assumptions, the joint distribution (also Gaussian) can be expressed succinctly in terms of the model’s parameters, and we can then evaluate the likelihood that the observed samples have been generated by the fully parameterized model (Bollen 1989).” (Pearl et al., 2016, p. 49)

- d-separation advantages
  - non-parametric - do not need to specify functions only graph
  - local - identify specific flawed areas and fix them

“The importance of this result is that it allows us to search a data set for the causal models that could have generated it. Thus, not only can we start with a causal model and generate a data set—but we can also start with a data set, and reason back to a causal model.” (Pearl et al., 2016, p. 50)

##### 3.1 Interventions

- the ultimate goal is to find and predict the effect of interventions

- randomised controlled experiment - only one variable varied everything else controlled or randomised

- observation study - don't try to control or randomise variables just record observations

- by intervening, we remove dependencies (arrows) and reveal independence (_graph surgery_)
  - [[Graph Surgery]]

- X <- Z -> Y

- X      Z -> Y

“In notation, we distinguish between cases where a variable $X$ takes a value $x$ naturally and cases where we fix $X = x$ by denoting the latter $do(X = x)$. So $P(Y = y|X = x)$ is the probability that $Y = y $conditional on finding $X = x$, while $P(Y = y|do(X = x))$ is the probability that $Y = y $when we intervene to make $X = x$.” (Pearl et al., 2016, p. 55)

- [[do-expressions]]

- interventions can have side effects

##### 3.2 The Adjustment Formula

- "Denoting the first intervention by $do(X = 1)$ and the second by $do(X = 0)$, our task is to estimate the difference which is known as the “causal effect difference,” or “average causal effect” (ACE)."

- $P(Y = y|do(X = x))  = P_m(Y = y|X = x)$
  - the true probability given the intervention is the modified probability

- $P(Y = y | do(X = x)) = Σ_z P(Y = y | X = x, Z = z) P(Z = z) \,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,\,(3.5)$
  - "Equation (3.5) is called the _adjustment formula_, and as you can see, it computes the association between X and Y for each value z of Z, then averages over those values. This procedure is referred to as "adjusting for Z" or "controlling for Z." "

- average results based on different cofounder Z values
  - method to resolve simpsons paradox

- **If $Z$ is a confounder ($Z \to X$ and $Z \to Y$):**
  Like age affecting both who takes the drug and who recovers. You **should** adjust for $Z$ using the adjustment formula. It prevents Simpson's paradox by comparing apples to apples inside each group and then averaging.

- **If $Z$ is a mediator ($X \to Z \to Y$):**
  Like a drug lowering blood pressure ($Z$), which then helps you recover ($Y$). Here, you should **not** adjust for $Z$—doing so would block the very effect you're trying to measure and give you the wrong answer.

- **If $Z$ is a collider ($X \to Z \leftarrow Y$):**
  You also should **not** adjust for $Z$, because conditioning on a collider actually _creates_ a fake correlation out of thin air.

[[Adjustment Formula]]

###### 3.2.1 To Adjust or not to Adjust?

- "**Rule 1 (The Causal Effect Rule)** _Given a graph $G$ in which a set of variables $PA$ are designated as the parents of $X$, the causal effect of $X$ on $Y$ is given by_ $P(Y = y \mid do(X = x)) = \sum_{z} P(Y = y \mid X = x, PA = z) P(PA = z) \quad (3.6)$_where $z$ ranges over all the combinations of values that the variables in $PA$ can take._"

###### 3.2.2 Multiple Interventions and the Truncated Product Rule

[[Adjustment Formula]] - truncated product rule

### Study Questions

###### 1.2.1

a) Assuming correlation is causation, people with higher income are more likely to marry as they have stability
b) Mistaking the cause and outcome, the number of fire fighters increases as fires increase not the other way around
c) People hurry because they will be late not the other way around

###### 1.2.2

| Stat                  | Tim            | Frank          |
| --------------------- | -------------- | -------------- |
| Right-handed pitchers | 106/400 = .265 | 27/100 = .270  |
| Left-handed pitchers  | 25/100 = .250  | 101/400 = .253 |
| Batting average       | 131/500 = .262 | 128/500 = .256 |
Tim faces more right-handed pitchers, which is the easier matchup, so his average is skewed higher.

###### 1.2.3

a) They should use the segregated data as it gives a better representation of results, severe cases will have a lower success rate which lowers the aggregate.

b) Consult segregated results as the doctor with harder cases may have a lower aggregated success rate.

###### 1.2.4

a) The drug is beneficial as a whole, as the aggregate shows, segregating data based on the lollipop is irrelevant and has no causal effect.
b) No, because the sex-specific data in the previous example had a causal effect
c)
d) Lollipops were given to more patients that were due to receive the treatment, as well as patients showing symptoms of depression, which is a factor that could lower the likelihood of recovery, skewing results.
e) No, the lollipops would still have no effect.

###### 1.3.1

Variables

- Did the patient receive the treatment or placebo?
- Did the patient recover or not?
- Did the patient receive a lollipop or not?
- Does the patient exhibit symptoms of depression?
  Events
- Patient received treatment / placebo
- Patient recovered / not
- Patient received lollipop / not
- Patient exhibits symptoms / not

###### 1.3.2

a) 2192/2440 = 0.898
b) 2358/2440 = 0.966
c) (0.898 \* 0.513) / 0.516 = 0.893
d) 0.513

###### 1.3.3

a) Swap assumption of P("craps") = 1/2 with 1/3, so P("craps" | "11") = 0.514
b) P("roulette" | "10") = (P("roulette") P("10" | "roulette") )/ P("10") = (1/3 \* 1/38) / 0.045809 = 0.191

###### 1.3.4

a) Intuitively if we observe a black face we either have the double black card or the 50/50 card, so the other side is either black or white with a 1/2 chance. It might be greater than 1/2 because since the front side is black it's more likely we have the double black card.
b/c) $P(C_D = B \mid C_U = B)$ is equivalent to $P(I=1 \mid C_U=B)$ (where $I=1$ is the double black face card)
$P(I = 1 \mid C_U = B) = \frac{P(C_U = B \mid I = 1) P(I = 1)}{P(C_U = B)}=2/3$

###### 1.3.5

3 doors, 2 goats and 1 car. After you choose a door, the one door is removed (that isn't the car) and you are allowed to swap.

P(you chose the car first try) = 1/3
P(you chose a goat first try) = 2/3

therefore once a door is removed if you stay with your door there is a 1/3 chance you chose the car, if you swap, there is a 2/3 chance you get the car.

###### 1.4.1

a) W and Y
b) Y, W and X
c) Y and Z
d) Y, Z and T
e)
f) X -> Y -> T, X -> W -> Y -> T, X -> W -> Z -> T, X -> Y -> Z -> T

###### 1.5.1

a)

```
U_x  U_y  U_z
|     |    |
v     v    v
X –>  Y -> Z
```

b) Z = 3/16
c) Z = 1/16
d) Z = 3/16
e)
i)

###### 1.5.2

[[Rules of Probability]]
a) Define each conditional probability e.g. $P(z_1)=r$ and $P(y_1 \mid x_0, z_0) = p_1$
Build joint distributions by multiplying probabilities together for every single distribution

b)
$P(y_1|x_1)-P(y_1|x_0)$

conditioned for $z_1$:
$P(y_1 \mid x_1, z_1) = \frac{P(x_1, y_1, z_1)}{P(x_1, z_1)} = \frac{r q_2 p_4}{r q_2} = p_4$
$P(y_1 \mid x_0, z_1) = \frac{P(x_0, y_1, z_1)}{P(x_0, z_1)} = \frac{r (1 - q_2) p_3}{r (1 - q_2)} = p_3$

$P(y_1 \mid x_1, z_1) - P(y_1 \mid x_0, z_1) = p_4 - p_3$

etc

###### 1.5.3

$P(X_1 = 1, X_2 = 0, X_3 = 1, X_4 = 0)=p_0(1-p)q(1-p)=p_0q(1-p)^2$
$P(X_4 \mid X_1=1)= $

### References

### AI use statement

- Gemini Neon and Helium, Gemini Notebook with attached sources
- Checking answers to study questions
- Study guide, explaining content and clarifying misunderstanding
