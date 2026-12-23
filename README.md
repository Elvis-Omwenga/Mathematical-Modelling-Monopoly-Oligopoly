# Mathematical Modelling of Monopoly and Oligopoly Strategies

## 1. Project Overview

How do businesses decide what price to charge and how much to produce? Does a company behave differently when it has no competitors compared to when it competes with several other businesses?

This research uses mathematical modelling to investigate these questions. It examines how different market structures influence business decisions, production levels, selling prices, and profits.

The study focuses on three market structures:

- **Monopoly:** A market with one supplier.
- **Cournot competition:** Businesses compete by choosing how much to produce.
- **Bertrand competition:** Businesses compete by setting their selling prices.

The objective is to understand how competition changes the decisions businesses make and the outcomes experienced by consumers.

## 2. Research Objectives

- Examine how businesses determine production levels and prices to maximise profits.
- Analyse how competition influences business decisions.
- Investigate how the number of competing firms affects market prices and production.
- Compare competition based on production quantities with competition based on prices.
- Examine how different demand patterns influence market outcomes.

## 3. The Mathematical Models

To illustrate the models, consider a market where customers generally buy less of a product when its price increases.

A simple representation of this relationship is:

\[
P = a-bQ
\]

Where:

- \(P\) = selling price.
- \(Q\) = total quantity demanded.
- \(a\) = maximum price customers would be willing to pay when quantity is zero.
- \(b\) = how strongly the price responds to changes in quantity.

Let \(c\) represent the cost of producing one additional unit of the product.

### 3.1 Monopoly: One Business Controls the Market

A monopoly exists when a single business supplies a product without direct competition from other suppliers.

The business chooses how much to produce to maximise its profit.

Profit is calculated as:

\[
\text{Profit} = \text{Revenue} - \text{Cost}
\]

For this simple model:

\[
\pi = (P-c)Q
\]

The optimal production quantity is:

\[
Q_M^*=\frac{a-c}{2b}
\]

The corresponding selling price is:

\[
P_M^*=\frac{a+c}{2}
\]

**What does this mean?**

The monopolist considers both the price customers are willing to pay and the cost of production. It chooses a production level that gives it the highest possible profit.

### 3.2 Cournot Competition: Businesses Compete Through Production

In Cournot competition, several businesses sell the same product. Each business independently decides how much to produce while considering the production decisions of its competitors.

Suppose there are \(n\) competing businesses with identical production costs.

The production quantity of each business at equilibrium is:

\[
q^*=\frac{a-c}{b(n+1)}
\]

The total market production is:

\[
Q_C^*=\frac{n(a-c)}{b(n+1)}
\]

The equilibrium market price is:

\[
P_C^*=\frac{a+nc}{n+1}
\]

**What does this mean?**

As more businesses enter the market, total production increases and the selling price decreases.

No individual business can increase its profit simply by changing its production quantity while its competitors keep their quantities unchanged.

### 3.3 Bertrand Competition: Businesses Compete Through Prices

In Bertrand competition, businesses compete by setting prices rather than choosing production quantities.

When two businesses sell identical products, customers can easily switch to the cheaper supplier. This creates an incentive for businesses to lower their prices to attract customers.

Under the standard Bertrand assumptions, the equilibrium price is:

\[
P_B^*=c
\]

Where \(c\) is the cost of producing one additional unit.

**What does this mean?**

When businesses compete directly through prices, competition can push the selling price down to the cost of producing the product. Under these assumptions, businesses earn zero economic profit in equilibrium.

## 4. Comparing the Three Market Structures

The models produce different outcomes because businesses make decisions in different competitive environments.

| Market structure | Equilibrium price | Interpretation |
|---|---|---|
| Monopoly | \(\frac{a+c}{2}\) | The single supplier chooses a price to maximise profit. |
| Cournot | \(\frac{a+nc}{n+1}\) | Competition through production reduces the market price. |
| Bertrand | \(c\) | Price competition drives the price to marginal cost. |

For the standard linear-demand models, where \(a>c\) and there is more than one Cournot firm:

\[
P_B^* < P_C^* < P_M^*
\]

This means that the monopoly price is highest, the Cournot price is lower, and the Bertrand price is lowest.

The corresponding production outcomes follow the opposite ordering:

\[
Q_B^* > Q_C^* > Q_M^*
\]

In other words, stronger competition generally results in greater total market production and lower prices.

## 5. Mathematical Methods

The research applies several mathematical techniques to analyse business decisions and market outcomes:

- **Optimisation:** Finding production quantities or prices that maximise profit.
- **First- and second-order conditions:** Identifying optimal decisions and verifying profit maximisation.
- **Best-response functions:** Determining how a business should respond to the decisions of competitors.
- **Nash equilibrium:** Identifying outcomes where no business benefits from changing its decision independently.
- **Fixed-point arguments:** Investigating the existence of equilibrium outcomes.
- **Comparative statics:** Studying how changes in market conditions affect prices, production, and profits.

The study considers both linear and nonlinear demand specifications to investigate how different relationships between price and demand affect the results.

## 6. Significance of the Research

The study demonstrates how mathematical modelling can explain the behaviour of businesses operating under different competitive conditions.

It provides a mathematical comparison of monopoly, quantity-based competition, and price-based competition. The results help explain why market structure matters when analysing production decisions, pricing strategies, competition, and consumer welfare.

## 7. Repository Contents

This repository contains materials related to the research:

- MSc thesis.
- Mathematical formulations and model analysis.
- Supporting computational work, where applicable.

## 8. Research Information

- **Research title:** Mathematical Modelling of Monopoly and Oligopoly Strategies
- **Degree:** MSc Applied Mathematics
- **Institution:** University of Debrecen
- **Research area:** Mathematical Economics, Optimisation, and Game Theory
- **Supervisor:** Dr Zoltán Boros
