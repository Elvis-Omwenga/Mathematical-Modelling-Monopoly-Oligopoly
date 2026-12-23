# Mathematical Modelling of Monopoly and Oligopoly Strategies

## 1. Project Overview

How do businesses decide how much to produce and what price to charge? Does a business make different decisions when it operates alone compared to when it faces competition from other businesses?

These questions are central to understanding how markets work.

This research investigates how different market structures influence business decisions, production levels, selling prices, and profits. It uses mathematical models to examine three market situations: monopoly, Cournot competition, and Bertrand competition.

A monopoly represents a market with one supplier. In contrast, an oligopoly is a market in which a small number of businesses compete to attract customers. The study examines two forms of competition between these businesses: competition through production quantities and competition through prices.

The main aim is to understand how the nature and intensity of competition affect market outcomes.

## 2. Research Objectives

The study aims to:

- Examine how businesses determine production quantities and selling prices to maximise profits.
- Investigate how competition influences business decisions and market outcomes.
- Analyse how the number of competing businesses affects market prices and total production.
- Compare competition based on production quantities with competition based on selling prices.
- Examine how different demand functions influence equilibrium outcomes.
- Apply mathematical optimisation and equilibrium analysis to economic problems.

## 3. Mathematical Models

To understand the models, consider a market in which customers generally buy less of a product when its price increases.

This relationship can be represented using a linear demand function:

$$
P(Q)=a-bQ
$$

Where:

- $P$ represents the selling price.
- $Q$ represents the total quantity produced and sold.
- $a$ represents the demand intercept, or the price at which demand would fall to zero.
- $b>0$ measures how strongly the price responds to changes in quantity.

The models also assume a constant marginal production cost, represented by $c$, where $a>c$. This is the additional cost of producing one more unit of the product.

### 3.1 Monopoly: A Market with One Supplier

A monopoly exists when a single business supplies a particular product or service without direct competition from other suppliers in that market.

Since the business is the only supplier, it decides how much to produce while considering how its production level affects the market price.

However, charging a higher price does not necessarily mean earning more profit. A higher price may discourage customers from buying, while increasing production may require lowering the selling price.

The business therefore needs to balance the selling price, production costs, and the quantity customers are willing to buy.

**Profit calculation**

Profit is the difference between the revenue earned from sales and the cost of production.

$$
\pi(Q)=P(Q)\,Q-cQ
$$

Using the linear demand function:

$$
\pi(Q)=(a-bQ-c)\,Q
$$

The model determines the production quantity that gives the business the highest possible profit.

**Optimal production quantity**

$$
Q_M^{\ast}=\frac{a-c}{2b}
$$

**Optimal selling price**

$$
P_M^{\ast}=\frac{a+c}{2}
$$

**Maximum profit**

$$
\pi_M^{\ast}=\frac{(a-c)^2}{4b}
$$

**Interpretation**

The results show that a monopolist must consider how its production decisions affect the selling price. Producing more units can increase sales, but it can also reduce the price received for each unit.

The optimal production quantity and selling price balance these effects to achieve the highest possible profit.

### 3.2 Cournot Competition: Businesses Compete Through Production

Cournot competition describes a market in which several businesses sell the same product and compete by deciding how much each will produce.

Each business makes its production decision while considering the quantities produced by its competitors.

For example, if one business increases its production while others maintain their existing production levels, the total supply in the market increases. This can cause the market price to fall.

The objective of each business is to choose a production quantity that maximises its own profit, given the production decisions of its competitors.

Suppose there are $n$ competing businesses, each with the same marginal production cost.

**Production decision**

The profit of an individual business depends on its own production and the total production of all businesses.

$$
\pi_i=(P-c)\,q_i
$$

Where:

- $\pi_i$ represents the profit of business $i$.
- $q_i$ represents the quantity produced by business $i$.
- $P$ represents the market price.
- $c$ represents the marginal cost of production.

**Equilibrium production per business**

Under the standard linear-demand model, the equilibrium quantity produced by each business is:

$$
q^{\ast}=\frac{a-c}{b(n+1)}
$$

**Total market production**

Since there are $n$ businesses, total production is:

$$
Q_C^{\ast}=\frac{n(a-c)}{b(n+1)}
$$

**Equilibrium market price**

The resulting market price is:

$$
P_C^{\ast}=\frac{a+nc}{n+1}
$$

**Interpretation**

The results show that businesses increase their combined production as more competitors enter the market. As total production increases, the market price decreases.

The equilibrium represents a stable situation in which no individual business can increase its profit simply by changing its own production quantity while the other businesses maintain theirs.

As the number of competing businesses becomes very large, the Cournot market price approaches marginal production cost.

### 3.3 Bertrand Competition: Businesses Compete Through Prices

Bertrand competition examines a market in which businesses compete by setting their selling prices rather than choosing production quantities.

Consider two businesses selling identical products. Customers generally prefer to buy from the business offering the lower price, assuming the products are otherwise identical.

This creates an incentive for each business to lower its price to attract customers from its competitor.

Under the standard Bertrand model, where products are identical, production costs are the same, and businesses have no capacity constraints, price competition leads to the following equilibrium:

**Equilibrium price**

$$
P_B^{\ast}=c
$$

**Total market production**

$$
Q_B^{\ast}=\frac{a-c}{b}
$$

**Interpretation**

The equilibrium price equals the marginal cost of production. This means that businesses cannot maintain a price above their production cost in equilibrium because competitors have an incentive to undercut one another.

Under these standard assumptions, economic profit becomes zero.

This result illustrates how competition through prices can produce a different market outcome from competition through production quantities.

## 4. Comparison of the Three Market Structures

The three models demonstrate how the way businesses compete influences market prices, production levels, and profits.

| Market structure | How businesses make decisions | Main outcome |
|---|---|---|
| Monopoly | One business chooses its production quantity. | The business maximises profit without direct competition. |
| Cournot competition | Businesses independently choose production quantities. | Greater competition generally increases total production and reduces prices. |
| Bertrand competition | Businesses independently set selling prices. | Under standard assumptions, competition drives prices towards marginal cost. |

For the standard linear-demand models with a finite number of firms $n \geq 2$, the equilibrium prices satisfy:

$$
P_B^{\ast} < P_C^{\ast} < P_M^{\ast}
$$

This means that the monopoly market produces the highest price, followed by Cournot competition, while Bertrand competition produces the lowest price.

The total production quantities follow the opposite relationship:

$$
Q_B^{\ast} > Q_C^{\ast} > Q_M^{\ast}
$$

These results demonstrate that the form of competition matters. Markets in which businesses compete through prices can produce different outcomes from markets in which they compete through production quantities.

## 5. Mathematical Methods

The research applies mathematical and analytical techniques to investigate business decisions and determine equilibrium outcomes.

The main methods include:

- **Profit maximisation:** Finding the production quantity or selling price that gives a business the highest possible profit.
- **First-order conditions:** Identifying candidate optimal decisions by examining how profit changes when a business adjusts its decision.
- **Second-order conditions:** Checking whether the identified decision corresponds to a maximum rather than a minimum.
- **Best-response functions:** Describing the most profitable decision for a business given the decisions of its competitors.
- **Nash equilibrium:** Identifying a situation in which no business can improve its outcome by changing its decision independently.
- **Fixed-point arguments:** Applying mathematical techniques to investigate the existence of equilibrium outcomes.
- **Comparative statics:** Examining how changes in market conditions, such as the number of competing businesses, affect equilibrium prices and production.

The study also considers linear and nonlinear demand specifications to investigate how different relationships between price and customer demand influence the resulting market outcomes.

## 6. Key Findings and Economic Implications

The mathematical models provide insights into how different market structures influence business behaviour.

The main findings from the standard linear-demand models include:

1. **Monopoly:** A single supplier determines its production level by balancing the selling price against production costs and customer demand.
2. **Cournot competition:** Increasing the number of competing businesses increases total market production and reduces the equilibrium price.
3. **Bertrand competition:** Under standard assumptions, price competition drives the equilibrium price down to marginal production cost.
4. **Market structure matters:** The way businesses compete influences the prices consumers pay and the quantities available in the market.

These findings illustrate the importance of competition in determining market outcomes and provide a mathematical basis for comparing different forms of business behaviour.

## 7. Research Significance

Understanding how businesses compete is important in economics, business strategy, and market analysis.

This research demonstrates how mathematical modelling can be used to explain pricing decisions, production strategies, and the effects of competition.

By comparing monopoly, Cournot, and Bertrand models, the study provides a framework for understanding why businesses operating under different market structures may make different decisions, even when they face similar production costs and customer demand.

## 8. Repository Contents

This repository contains materials related to the research, including:

- MSc thesis.
- Mathematical formulations and model analysis.
- Supporting computational work, where applicable.

## 9. Research Information

- **Research Title:** Mathematical Modelling of Monopoly and Oligopoly Strategies
- **Degree:** MSc Applied Mathematics
- **Institution:** University of Debrecen
- **Research Area:** Mathematical Economics, Game Theory, and Optimisation
- **Supervisor:** Dr Zoltán Boros
