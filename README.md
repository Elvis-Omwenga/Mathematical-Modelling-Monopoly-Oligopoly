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

For a symmetric
