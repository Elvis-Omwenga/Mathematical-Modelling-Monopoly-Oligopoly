# Mathematical Modelling of Monopoly and Oligopoly Strategies

**A mathematical and computational investigation of strategic competition in monopoly and oligopoly markets.**

## Overview

This project examines strategic interactions among firms in monopoly and oligopoly markets through mathematical modelling and game-theoretic analysis. It focuses on two classical models of oligopolistic competition: Cournot quantity competition and Bertrand price competition.

The study develops mathematical representations of firms' strategic decisions using profit functions, optimisation techniques, best-response functions and Nash equilibrium analysis. It investigates how different demand structures and the number of competing firms influence equilibrium prices, production quantities and profitability.

The analysis also considers the relationship between monopoly and oligopoly outcomes, highlighting the implications of alternative competitive strategies for market behaviour.

## Research Objectives

The main objectives of this study are to:

- Formulate mathematical models of monopoly and oligopoly competition.
- Derive and analyse firms' profit functions and optimal strategies.
- Characterise best-response functions and Nash equilibria.
- Examine equilibrium existence using optimisation and fixed-point arguments.
- Investigate the effects of linear and nonlinear demand functions.
- Analyse how the number of competing firms influences market outcomes.
- Compare quantity competition (Cournot) with price competition (Bertrand).

## Mathematical Framework

### 1. Monopoly

Consider a monopolist facing linear inverse demand:

$$
P(Q)=a-bQ,\qquad a>c,\quad b>0
$$

where \(c\) is constant marginal cost.

The profit-maximisation problem is:

$$
\max_{Q\geq 0}\ \pi(Q)=(a-bQ-c)Q
$$

The first-order condition is:

$$
\frac{d\pi}{dQ}=a-c-2bQ=0
$$

The second-order condition is:

$$
\frac{d^{2}\pi}{dQ^{2}}=-2b<0
$$

The resulting monopoly equilibrium is:

$$
Q_{M}^{\ast}=\frac{a-c}{2b}
$$

$$
P_{M}^{\ast}=\frac{a+c}{2}
$$

$$
\pi_{M}^{\ast}=\frac{(a-c)^{2}}{4b}
$$

### 2. Cournot Competition

Consider \(n\) firms producing a homogeneous product, with total market output:

$$
Q=\sum_{i=1}^{n}q_{i}
$$

Under linear inverse demand and identical constant marginal costs:

$$
P(Q)=a-bQ
$$

where \(a>c\), \(b>0\), and \(c\) represents constant marginal cost.

**Profit Function**

Firm \(i\)'s profit function is:

$$
\pi_{i}=(P(Q)-c)q_{i}
$$

Substituting the inverse demand function:

$$
\pi_{i}=(a-bQ-c)q_{i}
$$

**First-Order Condition**

Differentiating with respect to firm \(i\)'s own output:

$$
\frac{\partial\pi_{i}}{\partial q_{i}}
=
a-c-2bq_{i}-b\sum_{j\neq i}q_{j}
$$

Setting the first-order condition equal to zero:

$$
a-c-2bq_{i}-b\sum_{j\neq i}q_{j}=0
$$

**Best-Response Function**

Rearranging gives:

$$
BR_{i}(q_{-i})=
\max\left(0,\frac{a-c-b\sum_{j\neq i}q_{j}}{2b}\right)
$$

where \(q_{-i}\) represents the output choices of all firms other than firm \(i\).

**Symmetric Nash Equilibrium**

For a symmetric equilibrium, all firms produce identical quantities:

$$
q_{1}^{\ast}=q_{2}^{\ast}=\cdots=q_{n}^{\ast}=q^{\ast}
$$

Substituting into the first-order condition:

$$
a-c-b(n+1)q^{\ast}=0
$$

Therefore, the equilibrium output per firm is:

$$
q^{\ast}=\frac{a-c}{b(n+1)}
$$

**Aggregate Equilibrium Output**

$$
Q_{C}^{\ast}=\frac{n(a-c)}{b(n+1)}
$$

**Equilibrium Market Price**

$$
P_{C}^{\ast}=\frac{a+nc}{n+1}
$$

**Second-Order Condition**

$$
\frac{\partial^{2}\pi_{i}}{\partial q_{i}^{2}}=-2b<0
$$

This establishes strict concavity of each firm's profit function in its own output and confirms that the first-order condition characterises its unique optimal response.

**Comparative Statics**

The effect of the number of firms on equilibrium price and aggregate output can be examined by differentiation:

$$
\frac{\partial P_{C}^{\ast}}{\partial n}
=
-\frac{a-c}{(n+1)^{2}}<0
$$

$$
\frac{\partial Q_{C}^{\ast}}{\partial n}
=
\frac{a-c}{b(n+1)^{2}}>0
$$

Thus, an increase in the number of firms reduces the equilibrium market price and increases aggregate output.

Furthermore:

$$
\lim_{n\to\infty}P_{C}^{\ast}=c
$$

$$
\lim_{n\to\infty}Q_{C}^{\ast}=\frac{a-c}{b}
$$

### 3. Bertrand Competition

Consider two firms competing through prices in a homogeneous-product market, with identical constant marginal costs and no capacity constraints.

Firm \(i\)'s profit function is:

$$
\pi_{i}=(p_{i}-c)D_{i}(p_{i},p_{j})
$$

where \(D_{i}(p_{i},p_{j})\) represents the demand facing firm \(i\) as a function of its own price and its rival's price.

Under the standard Bertrand assumptions, including homogeneous products, simultaneous price setting and sufficient capacity to serve market demand, the Nash equilibrium is:

$$
p_{1}^{\ast}=p_{2}^{\ast}=c
$$

Consequently:

$$
P_{B}^{\ast}=MC=c
$$

and:

$$
\pi_{1}^{\ast}=\pi_{2}^{\ast}=0
$$

When a firm charges above marginal cost, its rival has an incentive to undercut that price and attract demand. This competitive incentive drives the equilibrium price towards marginal cost.

This result illustrates the Bertrand paradox, in which price competition between two firms can produce the competitive pricing outcome.

## Comparative Analysis

Under the same linear demand and cost assumptions, the equilibrium outcomes can be summarised as follows:

| Market Structure | Equilibrium Price | Aggregate Output |
|---|---|---|
| Monopoly | \(\frac{a+c}{2}\) | \(\frac{a-c}{2b}\) |
| Cournot (\(n\) firms) | \(\frac{a+nc}{n+1}\) | \(\frac{n(a-c)}{b(n+1)}\) |
| Bertrand (2 firms) | \(c\) | \(\frac{a-c}{b}\) |

For \(n>1\) and \(a>c\), the equilibrium prices satisfy:

$$
P_{B}^{\ast}<P_{C}^{\ast}<P_{M}^{\ast}
$$

Similarly, equilibrium aggregate outputs satisfy:

$$
Q_{B}^{\ast}>Q_{C}^{\ast}>Q_{M}^{\ast}
$$

The results demonstrate how the strategic variable chosen by firms influences market equilibrium.

## Mathematical Methods

The project draws on the following mathematical concepts:

- Game theory and strategic interaction.
- Mathematical optimisation and profit maximisation.
- First-order and second-order optimality conditions.
- Best-response correspondences and functions.
- Nash equilibrium.
- Fixed-point arguments.
- Comparative statics.
- Analysis of linear and nonlinear demand functions.

## Computational Tools

The computational extension of this research uses:

| Tool | Application |
|---|---|
| Python | Numerical implementation |
| NumPy | Numerical computations |
| SciPy | Optimisation and numerical methods |
| Matplotlib | Mathematical visualisation |
| Jupyter Notebook | Reproducible experiments |

## Research Significance

This research provides a mathematical framework for understanding how firms make strategic decisions under different competitive market structures. It connects game-theoretic reasoning with optimisation and equilibrium analysis, providing a foundation for further investigation into mathematical economics and computational modelling.

## References

The theoretical development draws on classical contributions to monopoly theory, Cournot competition, Bertrand competition and non-cooperative game theory.

Full bibliographic references should be provided in the project documentation.

---

**Research Area:** Applied Mathematics | Mathematical Economics | Game Theory | Optimisation
