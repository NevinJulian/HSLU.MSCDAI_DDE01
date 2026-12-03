# Lecture 10: Conjoint experiments

**Date:** 26 Nov 2026 (onsite) · **Lecturer:** Lukas Schmid · [Exercises](exercises.md) · [Notebook](exercises.ipynb)

## Contents

1. [Motivation](#1-motivation)
2. [Assumptions and identification](#2-assumptions-and-identification)
3. [Applications](#3-applications)
4. [Key terms](#key-terms)

The slides give assumptions 10.1 to 10.3 and examples 10.1 to 10.3. The recomputed numbers, the checks of the assumptions against the data, the forced-choice reading of the AMCE, and the two places where slides 17 and 18 do not reconcile with the dataset are my additions, sources at the end. Slide numbers are the ones printed in the footer.

Lecture 9 crossed two or three binary treatments and estimated every cell. A conjoint experiment pushes the same idea much further: many attributes, several levels each, far more combinations than there are respondents. It stops trying to estimate the cells and instead estimates one number per attribute level, the average marginal component effect.

---

## 1. Motivation

#### Example 10.1: Global climate cooperation

Suppose countries negotiate a new international climate agreement. Which agreement would you support?

- How ambitious should emission reductions be?
- Who should pay for reducing emissions?
- Should all countries participate?
- Should countries that fail to comply face sanctions?
- How much would you personally be willing to pay?

How can we find out which features matter most for public support?

Asking each question on its own does not answer that. People like ambitious reductions and dislike paying for them, and a real agreement is always both at once. What matters is how they trade one feature against another, and that only shows when they choose between complete packages.

The arithmetic is also why lecture 9's approach does not scale. The study in section 3.6 varies six features with 5, 4, 3, 3, 4 and 4 levels, which is 5 × 4 × 3 × 3 × 4 × 4 = **2880** possible agreements. A factorial design would need every one of those cells filled. A conjoint design shows each respondent a few randomly drawn packages and never needs most combinations to appear at all.

## 2. Assumptions and identification

### 2.1 The key idea

The idea of conjoint or vignette experiments is to hold constant other observed and unobserved factors that might bias our coefficient of interest.

#### Example 10.2: Ratings and restaurant visits

Slide 5 shows two vignettes of the same listing, HSLU Mensa, 36 reviews, $$$, Swiss food, identical except that one is rated 6.0 and the other 5.0. Comparing real restaurants with high and low ratings would mix the rating with everything else that differs between them. Holding the listing fixed and changing only the number isolates the rating.

More formally, we present our survey participants the following choice:

| | Restaurant 1 | Restaurant 2 |
| --- | --- | --- |
| Name | HSLU Mensa | Lakesite |
| Prices | Cheap | Expensive |
| Rating | Low | High |
| No. reviews | 120 | 220 |
| Origin | Swiss food | English food |

The outcome of the conjoint experiment is either the choice between the two options ("choice-based conjoint analysis") or a rating of both options.

### 2.2 Notation

- The choice alternatives are called **profiles** with L attributes, each of which has D_l levels
- Each respondent is presented with K choice tasks, and in each of her tasks the respondent chooses the most preferred (or rates each) of the J alternatives
- Treatment is denoted by T_ijk. The vector T_i denotes the entire set of all JK profiles respondent i sees throughout the experiment
- The potential outcome is denoted by Y_ik(t̄) and expresses individual i's decision in her kth task if she had received the sequence of attributes t̄

In the restaurant table, L = 5, every D_l = 2, J = 2 and K = 1.

The indices are worth reading slowly. T_ijk is profile j in task k of respondent i, itself a vector of L attribute levels, and T_ijkl is the level of attribute l on that profile. The potential outcome is written as a function of **everything** the respondent saw, t̄, not just the current task. That is the most general case, and the three assumptions below are what cut it down to something estimable.

### 2.3 Assumptions

#### Assumption 10.1: Stability and No Carryover Effects

Assumption 1 requires that the potential outcomes always take on the same value as long as all the profiles in the same choice task have identical sets of attributes.

#### Example 10.3: Violation of assumptions

A violation of assumption 10.1 would be if respondents use the information given in earlier choice tasks as a reference point in evaluating candidates later in the experiment.

What it buys: the response in task k depends only on the profiles in task k. Without it, the K tasks of one respondent are one long, tangled treatment, and with it they become K separate experiments that can be pooled.

> **The data can check this.** The immigration study in [exercise 10.2](exercises.md#exercise-102-immigrant-admission) records the task number. Interacting every attribute with the task number and testing all 88 interactions jointly gives p = 0.44, so there is no sign that responses drift from the first pairing to the fifth.

#### Assumption 10.2: No Profile-Order Effects

Assumption 2 ensures that the ordering of profiles within a choice task does not affect responses. This means that simply shuffling the order in which profiles are presented on the computer screen must not alter the choice.

#### Example 10.3 (cont.)

A violation of assumption 10.2 would be if people evaluate the left profile systematically different than the right profile.

What it buys: the J profiles in a task can be treated as exchangeable, so it does not matter which one is called profile 1.

> **Also checkable, and it fails slightly in one dataset.** In the vacuum cleaner data, the first profile is chosen **52.1%** of the time, binomial p = 0.008. In the restaurant data it is 48.8%, p = 0.08. A pure position bias like this does not bias the AMCE, because attributes are randomized independently of position and the bias averages out like noise. It only becomes a problem if position interacts with attributes, for example if people read the left profile's price more carefully.

#### Assumption 10.3: Randomization of the Profiles

Assumption 3 states that the potential outcomes are statistically independent of the profiles. This assumption holds if the researcher properly employs randomization when assigning attributes to profiles.

This is the one the researcher controls directly. It has a testable implication: the attributes must be independent of each other and of anything about the respondent. Part 1 of exercise 10.2 is exactly that check.

### 2.4 Identification

Under Assumptions 10.1 to 10.3, we can define the unit treatment effect as the difference between the two potential outcomes under those two profile sets, t₁ and t₀.

> π_i(t₁, t₀) = Y_i(t₁) − Y_i(t₀)

Consider a simplified version of the example above with three binary attributes:

| | Restaurant 1 | Restaurant 2 |
| --- | --- | --- |
| Name | HSLU Mensa | Lakesite |
| Prices | Cheap | Expensive |
| Rating | Low | High |

In this case, one row per restaurant:

```
t₀ = | HSLU Mensa  Cheap      Low  |     Y_i(t₀) = | 1 |
     | Lakesite    Expensive  High |               | 0 |
```

Now consider an alternative counterfactual scenario t₁ in which restaurant 1's rating is High instead of Low:

```
t₁ = | HSLU Mensa  Cheap      High |     Y_i(t₁) = | 1 |
     | Lakesite    Expensive  High |               | 0 |
```

In this case π_i(t₁, t₀) = (1, 0) − (1, 0) = **(0, 0)**.

The person picks the Mensa either way, so raising its rating changes nothing for her. Strictly the unit effect is defined without any assumption. What the assumptions do is let it be written in terms of a single task's profiles, t₁ and t₀, rather than the whole sequence t̄. And it is never observed: each respondent sees t₀ or t₁, not both. That is the fundamental problem of causal inference from lecture 5 again.

Unit-level causal effects are generally difficult to identify. Under assumptions 1–3, the ATE is identified as

> ATE = E(Y_ik | T_ik = t₁) − E(Y_ik | T_ik = t₀)

If researchers are interested in the marginal effect of a specific attribute, we can calculate the **Average Marginal Component Effect (AMCE)**.

If all attributes are independently assigned from all other attributes, the AMCE can be estimated using a simple difference in means estimator:

> AMCE(t₁, t₀) = Σᵢ Σⱼ Σₖ Y_ijk · 1{T_ijkl = t₁} / n₁ − Σᵢ Σⱼ Σₖ Y_ijk · 1{T_ijkl = t₀} / n₀

This represents the difference in average choice between treatment condition t₁ and treatment condition t₀. The term 1{T_ijkl = t₁} is an indicator function that is 1 if the variable T_ijkl is set to t₁ and 0 otherwise.

In words: take every profile in the dataset that has level t₁ on attribute l, average its outcome, and subtract the same average for level t₀. n₁ and n₀ are the numbers of such profiles.

**What the AMCE averages over.** Everything else: the other attributes of the same profile, and the entire rival profile, with the weights the randomization used. That makes the AMCE a property of the design as much as of the respondents. If the effect of a good rating is larger for cheap restaurants, an experiment that shows mostly cheap restaurants will report a larger rating AMCE than one that shows mostly expensive ones.

> **The condition in the middle of the slide does the work.** "If all attributes are independently assigned" is not a formality. When the randomization rules out some combinations, the difference in means picks up the attributes that travel together. In the immigration study a doctor's difference in means against a janitor is 0.22, but only about 0.15 of that is the job. The other 0.07 is the education doctors always come with. [Exercise 10.2](exercises.md#the-restriction-and-the-difference-in-means) works through it.

### 2.5 Example 10.2 (cont.)

The share of respondents who choose the vignette with a restaurant with a high rating (T_ijkl = t₁) is 77.5%, while the share is 32.2% for those who were presented a vignette with a restaurant with a low rating (T_ijkl = t₀). Therefore, the estimated causal effect of the rating is **45.3 percentage points**.

This reproduces from the dataset: 77.54% and 32.15%. The slide subtracts the rounded shares, the unrounded effect is 45.39, so **45.4** points.

### 2.6 The regression framework

Often, researchers implement conjoint designs using regressions:

> Y_ijk = α + Σ_{l=1}^{L} Σ_{t ∈ T_l \ {t_l0}} β_lt · 1{T_ijkl = t} + u_ijk

This is a regression of the outcome Y_ijk on a constant and dummies for all treatment conditions T_ijkl.

#### Example 10.2 (cont.)

In our example, this would be:

> Y_ijk = α + β₁ Lakesite + β₂ High Rating + β₃ Expensive + u_ijk

Each attribute contributes D_l − 1 dummies, one per non-baseline level, and t_l0 is the baseline that gets none. Every β is therefore the effect of moving **from the baseline** to that level. Change the baseline and the coefficients change, though the differences between levels do not.

With independently randomized attributes, each β estimates the same AMCE as the difference in means. The two are not numerically identical because in a finite sample the attributes are never exactly uncorrelated, here 0.1086 against 0.1069 for the name. The regression earns its place in two ways: it gives standard errors directly, and when the randomization is restricted it holds the other attributes fixed, which the difference in means cannot.

## 3. Applications

### 3.1 The data

#### Example 10.2 (cont.)

We have now conducted a study in which 5000 individuals chose between two vignettes. The attribute levels were randomly assigned to each vignette and the resulting table looks as follows:

| ID | Vignette | Choice | Name | Price | Rating |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0 | HSLU Mensa | Cheap | Low |
| 1 | 2 | 1 | Lakesite | Expensive | High |
| 2 | 1 | 1 | Lakesite | Cheap | Low |
| 2 | 2 | 0 | Lakesite | Expensive | Low |
| … | … | … | … | … | … |
| 5000 | 1 | 0 | HSLU Mensa | Cheap | Low |
| 5000 | 2 | 1 | Lakesite | Cheap | High |

> **Data note.** The file is `lecture10_restaurant.RData` with one object, `df_conjoint`: 10,000 rows, 5000 respondents with one task of two profiles each. The vignette column is called `rowid`. Every task has **exactly one** chosen profile, so the mean of `choice` is exactly 0.5 by construction, which matters in section 3.2.
>
> The levels are not drawn 50/50. HSLU Mensa is on 70% of the profiles, a low rating on 61% and a cheap price on 59%. That is allowed: identification needs independence between attributes, not equal shares, and the attributes here are independent. One side effect is that 837 of the 5000 tasks (16.7%) pit a profile against an identical copy of itself, where the choice is a coin flip.
>
> **In Python,** `pyreadr` reads the factors but sorts their levels alphabetically. Rating comes back with High as the baseline and every sign flips relative to the slides. [The notebook](exercises.ipynb) restores the R order on load.

### 3.2 The AMCE as a difference in means

The average marginal component effect AMCE(t₁, t₀) defined above can be estimated using simple mean comparisons. For instance, the impact of the name of the restaurant is the difference between the mean of positive decisions for a vignette (choice = 1) for all vignettes with the name "Lakesite" and the respective mean for all vignettes with the name "HSLU Mensa". This is 0.551 − 0.451 = 0.10.

```r
df_conjoint %>%
  group_by(Name) %>%
  summarize(mean_choice = mean(choice))
```

```
  Name       mean_choice
  <fct>            <dbl>
1 HSLU Mensa       0.451
2 Lakesite         0.551
```

> **Slide 17 does not reproduce from the dataset.** The file gives **0.468** for HSLU Mensa and **0.575** for Lakesite, a difference of **0.107**. I tried the full data, each vignette position on its own, the first 100 and 200 rows, the tasks with two different profiles only, and unweighted means over the eight profile types. None gives 0.451 and 0.551.
>
> More decisively, the slide's numbers cannot come from this file at all. With exactly one choice per task the overall mean is 0.5, so the two level means weighted by their shares must average back to 0.5. The data's do: 0.70 × 0.468 + 0.30 × 0.575 = 0.500. The slide's give 0.70 × 0.451 + 0.30 × 0.551 = **0.480**. They would fit only a 50/50 split of the names, so they are most likely from an earlier version of the dataset. The method on the slide is right, the numbers are not this file's.

### 3.3 The regression

Alternatively, we can estimate a linear regression and include D_L − 1 dummies for all attributes.

```r
lm.out <- lm(formula = choice ~ factor(Name) + factor(Rating) + factor(Price),
             data = df_conjoint)
summary(lm.out)
```

```
Coefficients:
                       Estimate Std. Error t value Pr(>|t|)
(Intercept)            0.395215   0.007068   55.91   <2e-16 ***
factor(Name)Lakesite   0.108612   0.009341   11.63   <2e-16 ***
factor(Rating)High     0.457500   0.008724   52.44   <2e-16 ***
factor(Price)Expensive -0.264112  0.008678  -30.43   <2e-16 ***
---
Residual standard error: 0.4063 on 96 degrees of freedom
Multiple R-squared: 0.3661,  Adjusted R-squared: 0.3463
```

The coefficient table reproduces from the dataset to every printed digit, estimates, standard errors and t-values.

> **The last two lines do not belong to this table.** The data gives a residual standard error of **0.4261 on 9996 degrees of freedom** and R² = **0.2741**, adjusted 0.2739. 96 residual degrees of freedom means 100 observations with four coefficients, and the slide's R² and adjusted R² are consistent with each other only at n = 100. The footer is from a smaller run pasted under the full-data coefficients. Standard errors around 0.009 are themselves evidence: with 100 observations they would be roughly ten times larger.

Reading the coefficients. All are relative to the baseline HSLU Mensa, low rating, cheap:

| Coefficient | Reads as |
| --- | --- |
| `factor(Name)Lakesite` 0.109 | being called Lakesite raises the probability of being chosen by 10.9 points |
| `factor(Rating)High` 0.458 | a high rating raises it by 45.8 points, by far the largest effect |
| `factor(Price)Expensive` −0.264 | being expensive lowers it by 26.4 points |
| `(Intercept)` 0.395 | not interpretable on its own, see section 3.5 |

### 3.4 The `cjoint` package

The standard way of implementing a conjoint design is using the `amce` function of the `cjoint` package and then plotting the results. The picture shows the point estimates with 95% confidence intervals.

```r
results <- amce(choice ~ Name + Rating + Price, data = df_conjoint,
                cluster = TRUE, respondent.id = "id")
plot(results, xlab = "Change in Pr(Restaurant Visit)",
     ylim = c(-.3, .3), breaks = c(-.2, 0, .2),
     labels = c("-.2", "0", ".2"), text.size = 13)
```

The figure shows one row per non-baseline level, Lakesite at about +0.11, Expensive at about −0.26 and High at about +0.46, each with a short horizontal interval.

What `amce` actually does, read off the package source (version 2.1.3):

- With the default `design = "uniform"` it fits exactly the `lm` from section 3.3. The point estimates are identical.
- With `cluster = TRUE` the standard errors are clustered by `respondent.id`, with the Stata-style correction M/(M−1) · (N−1)/(N−K).
- Given a `design` object that records restrictions between attributes, it adds the interactions between the restricted attributes and averages over the combinations that are allowed. Without one, it assumes there are no restrictions. That matters in [exercise 10.2](exercises.md#the-restriction-and-the-difference-in-means).

**Why cluster.** A respondent's choices are not independent observations. In a forced choice between two profiles the two outcomes always sum to one, so they are perfectly negatively correlated, and across several tasks the same person's tastes show up repeatedly. Here clustering leaves the name's standard error at 0.0093 and makes the other two slightly **smaller**, 0.0078 instead of 0.0087 for the rating. A negative within-cluster correlation shrinks the clustered variance, so the usual intuition that clustering always widens the intervals does not hold here.

> **The `ylim` argument on the slide does nothing.** In `cjoint` 2.1.3 the argument of `plot.amce` is `xlim`. `ylim` is swallowed by `...` and ignored, which is why the slide's figure runs past 0.4 and still shows the rating estimate at 0.46 even though `ylim` says ±0.3. The package's own demo uses `xlim = c(-.3, .3)`. Had the argument worked, a ±0.3 window would have cut off the largest effect in the figure.

### 3.5 Reading an AMCE in a forced choice

This is the part the slides leave implicit and the exam is likely to test.

**It is a change in the probability of being chosen against a rival.** The restaurant AMCE of 0.46 does not say that a high rating makes people 46 points more likely to visit a restaurant. It says a highly rated profile is 46 points more likely to win the comparison against a randomly drawn rival. How that translates into visits outside the survey depends on what the real alternatives are.

**For a binary attribute, AMCE + 0.5 is the head-to-head win rate.** When both profiles share the attribute's level, that attribute cannot decide anything and each wins half the time. All the information is in the contested pairs. If level t₁ beats t₀ in a share q of those, the difference in means works out to exactly q − 0.5, whatever share of profiles carry t₁. The vacuum cleaner data shows it: CleanR beats a Top Cleaner rival in 89.2% of contested pairs, and the AMCE is 0.39. [Exercise 10.1](exercises.md#what-the-amce-means-in-a-forced-choice) has the derivation.

**The intercept means little.** 0.395 is the fitted choice probability of an all-baseline profile, cheap low-rated HSLU Mensa, averaged over whatever rivals it met. Since every task has exactly one winner, the outcome averages 0.5 by construction, and the intercept is set by that constraint as much as by preferences.

**Effects of different attributes are on one scale.** That is the payoff of the design. A 26-point price penalty and a 46-point rating bonus are directly comparable, which no pair of separate experiments would allow.

### 3.6 Example 10.1: Global climate cooperation

#### Example 10.1: Global climate cooperation

Michael Bechtel and Kenneth Scheve carried out survey experiments on 8,500 citizens in the United States, France, Germany, and the United Kingdom to find out what features of an agreement were important to the public in order to support climate treaties (Bechtel and Scheve 2013). Let us watch a short video that summarizes the results.

The underlying conjoint experiment is the following. Each respondent compares two agreements that differ in six features:

| Feature | What it says |
| --- | --- |
| Number of participating countries | how many countries participate in the agreement |
| Costs to average household per month | how much the implementation of the agreement will cost a household per month |
| Share of emissions represented by participating countries | how much of global emissions the participating countries are responsible for |
| Distribution of costs from implementing the agreement | how the costs of the agreement are distributed between countries |
| Sanctions for missing emission reduction targets | whether and how missing emission reduction targets will be sanctioned |
| Monitoring: emission reductions will be monitored by | who monitors emission reduction efforts |

Two outcomes are collected per pair: a choice ("Which agreement do you prefer?") and a rating of each agreement on a scale from 1 (definitely vote against) to 10 (definitely vote in favour). Both formats from section 2.1 at once.

The results, read off the figure on slide 22. Every effect is a change in the probability of supporting the agreement, relative to the baseline level listed first:

| Feature | Baseline | Effects (approximate) |
| --- | --- | --- |
| Costs to average household | 0.5% of GDP | 1%: −0.10 · 1.5%: −0.17 · 2%: −0.26 · 2.5%: −0.33 |
| Distribution of costs | only rich countries pay | proportional to current emissions: +0.07 · to history of emissions: +0.05 · rich more than poor: +0.06 |
| Number of participating countries | 20 of 192 | 80: +0.09 · 160: +0.16 |
| Emissions represented | 40% | 60%: +0.02 · 80%: +0.05 |
| Sanction | none | low: +0.03 · medium: −0.02 · high: −0.05 |
| Monitoring by | your government | independent commission: +0.06 · United Nations: +0.02 · Greenpeace: about 0 |

Three things stand out:

- **Cost dominates.** Going from the cheapest to the most expensive agreement cuts the probability of support by 33 points. No other feature comes close in either direction.
- **Broad participation is the strongest positive.** An agreement covering 160 countries gains 16 points over one covering 20, more than any choice about who pays.
- **Sanctions are not monotone.** A small sanction helps, a large one hurts. People want enforcement but not if it costs them noticeably, a pattern a yes/no question about sanctions would have flattened into one number.

---

## Key terms

| Term | Meaning |
| --- | --- |
| Conjoint / vignette experiment | respondents evaluate profiles whose attributes are randomized, to separate the effect of each attribute |
| Profile | one alternative shown to a respondent, a bundle of attribute levels |
| Attribute | a feature that varies across profiles, e.g. price |
| Level | one value of an attribute, e.g. cheap or expensive |
| Choice task | one comparison of J profiles |
| Choice-based conjoint | outcome is which profile is chosen |
| Rating-based conjoint | outcome is a rating of each profile |
| Stability and no carryover (10.1) | the response to a task depends only on that task's profiles |
| No profile-order effects (10.2) | the position of a profile on the screen does not matter |
| Randomization of the profiles (10.3) | attributes are assigned at random, independently of potential outcomes |
| Unit treatment effect | π_i(t₁, t₀) = Y_i(t₁) − Y_i(t₀), never observed |
| AMCE | average change in the outcome when one attribute moves from t₀ to t₁, averaged over all other attributes and the rival profile |
| Baseline level | the level without a dummy, every coefficient is relative to it |
| Restricted randomization | some combinations of levels are ruled out, which breaks the difference-in-means estimator |
| Clustered standard errors | standard errors that allow a respondent's outcomes to be correlated |

## References

From the slides:

- Bechtel, Michael M., and Kenneth F. Scheve (2013). Mass Support for Global Climate Agreements Depends on Institutional Design. _Proceedings of the National Academy of Sciences_ 110(34): 13763–13768.
- Hainmueller, Jens, Daniel J. Hopkins, and Teppei Yamamoto (2014). Causal Inference in Conjoint Analysis: Understanding Multidimensional Choices via Stated Preference Experiments. _Political Analysis_ 22(1): 1–30.

My additions:

- The `cjoint` package source, version 2.1.3, for what `amce` estimates, how it clusters and the `xlim` argument. The CRAN mirror is at github.com/cran/cjoint.
- The checks of assumptions 10.1 and 10.2, the slide 17 and 18 reconciliation and the forced-choice identity in section 3.5, all run in [the notebook](exercises.ipynb).
