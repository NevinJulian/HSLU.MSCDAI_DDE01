# Lecture 11: Exercises

[Back to notes](notes.md) · [Notebook](exercises.ipynb)

> The solutions below are my own, checked against the official `Design of Experiments - Exercise Solutions.html`. Every sample size and the regression in exercise 11.1 reproduce exactly in Python. The random draws in exercise 11.2 depend on R's random number generator and cannot be reproduced from Python, so the official draws are taken as given and evaluated against the true effect, which this exercise uniquely makes possible. Two arithmetic slips and one bug in the course's Python file are flagged as they come up.

Setup, with paths relative to `coding_tasks/` like the course R files:

```r
library(tidyverse)
library(pwrss)
library(randomizr)

df_experimental  <- read_csv("Data/Out_Data/lecture11_income_performance.csv")
df_randomization <- read_csv("Data/Out_Data/lecture11_ratings_revenues.csv")
```

---

## Exercise 11.1: Income and job performance

You want to conduct a study on how higher income affects work performance among cashiers. In an experiment, you randomly add 1000 Swiss Francs to the earnings of individuals in the experimental group, but not to those in the control group. You measure performance by the number of items scanned in an hour. The standard deviation of the outcome is 100, and you expect a treatment effect of about 20.

### Solution 1: Cohen's d

> d = 20 / 100 = **0.2**

A small effect by Cohen's convention, and a realistic one for a pay intervention.

### Solution 2: the sample size

```r
power.t.student(d = 0.2,
                power = 0.80,
                alpha = 0.05,
                alternative = "two.sided",
                design = "independent")
```

```
  Sample Size            = 394 and 394  <<
  Type 1 Error (alpha)   = 0.050
  Type 2 Error (beta)    = 0.199
  Statistical Power      = 0.801
```

**394 per group, 788 in total.** The unrounded answer is 393.41, rounded up, which is why the achieved power is 0.801 rather than exactly 0.8.

> **The official solution miscounts the total.** It says "we need a total of 784 individuals (394 treated and 394 control)". 394 + 394 = **788**. Solution 4 then repeats the 784 as its baseline.

### Solution 3: higher power

| Power | n per group | Total | Extra per group |
| --- | --- | --- | --- |
| 0.80 | 394 | 788 | |
| 0.90 | 527 | 1054 | +133 |
| 0.95 | 651 | 1302 | +124 |

**More power costs more observations, and each step costs more per point gained.** Going from 80% to 90% buys 10 points of power for 133 people per group. The next 5 points cost 124 more. In the normal approximation n grows with (z₁₋α/₂ + z₁₋β)², and z₁₋β rises steeply as power approaches 1: 0.84 at 80%, 1.28 at 90%, 1.64 at 95%.

The official totals 1054 and 1302 are right.

### Solution 4: a stricter α

```r
power.t.student(d = 0.2, power = 0.8, alpha = 0.01,
                alternative = "two.sided", design = "independent")
```

**586 per group, 1172 in total**, against 788 at α = 0.05. Lowering the type I error rate from 5% to 1% at the same power needs 49% more people. This is the tradeoff from the slide in numbers: guarding harder against false positives means more data just to keep the false-negative rate where it was.

The official solution writes "1172 vs. 784". The second number should be 788.

### Solution 5: the estimated treatment effect

```r
summary(lm(Y ~ D, data = df_experimental))
```

```
Coefficients:
            Estimate Std. Error t value Pr(>|t|)
(Intercept)  834.240      6.289 132.656   <2e-16 ***
D             17.660      8.894   1.986   0.0476 *
---
Residual standard error: 99.43 on 498 degrees of freedom
Multiple R-squared: 0.007855,  Adjusted R-squared: 0.005863
F-statistic: 3.943 on 1 and 498 DF,  p-value: 0.04762
```

**The raise increases performance by 17.7 items per hour**, significant at the 5% level, p = 0.048. That is close to the 20 that was expected. Reproduces exactly in Python.

### What the question does not ask

**The experiment that was run is smaller than the one that was planned.** The file has 500 cashiers, 250 per group. Part 2 said 394 per group were needed.

| | Value |
| --- | --- |
| Power to detect d = 0.2 with 250 per group | **0.61** |
| Smallest effect detectable with 80% power | d = 0.25, about 25 items |
| 95% confidence interval for the effect | [0.2, 35.1] |
| Significant at α = 0.01, the level from part 4? | no |

So the study had a 61% chance of finding the effect it was designed around. It found one, but only just: the p-value is 0.048, and the interval is consistent with an effect of almost nothing or of 35 items. "Not far from the 20 we suspected", as the official solution puts it, is true of the point estimate and says little, because the data would be nearly as comfortable with 5 or with 30.

The observed effect size is d = 17.66 / 99.73 = **0.177** using the whole-sample standard deviation as on slide 7, or 0.178 with the pooled within-group one. The assumption of a standard deviation of 100 turned out right. The effect came out a little smaller than assumed.

---

## Exercise 11.2: Ratings and revenues

You are interested in the impact of a high restaurant rating on revenues and you conduct an experiment in which you randomize the binary rating variable (1 = high rating, 0 = low rating). We have the following table of eight observations:

| Restaurant | High quality Xᵢ | Yᵢ(0) | Yᵢ(1) | Yᵢ(1) − Yᵢ(0) |
| --- | --- | --- | --- | --- |
| Mensa | 0 | 5 | 7 | 2 |
| Kebab | 0 | 4 | 4 | 0 |
| Pizza Store | 1 | 6 | 7 | 1 |
| Asian | 1 | 3 | 4 | 1 |
| Montagna | 1 | 7 | 8 | 1 |
| Palazzo | 1 | 9 | 11 | 2 |
| Des Alpes | 0 | 8 | 9 | 1 |
| Madison Blue | 0 | 4 | 8 | 4 |

Both potential outcomes are known, so the **true average treatment effect is 1.5**. That turns the exercise from "run a command" into something more useful: every draw can be checked against the truth.

> **Data note.** `lecture11_ratings_revenues.csv` writes the names without spaces (`PizzaStore`, `MadissonBlue`) and its header has a space before `Y_0`. In pandas the column is `' Y_0'` until the names are stripped. The slide spells Madison Blue two ways, the file uses the second.

### Solution 1: Bernoulli assignment

```r
set.seed(1234)
simple_ra(N = 8, prob = 0.5)
```

```
[1] 0 1 1 1 1 1 0 0
```

**Five restaurants treated, three control.** Each restaurant had its own coin flip, so the group sizes are themselves random.

With the observed outcome Yᵢ = Dᵢ · Yᵢ(1) + (1 − Dᵢ) · Yᵢ(0):

| | Mensa | Kebab | Pizza | Asian | Montagna | Palazzo | Des Alpes | Madison |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Dᵢ | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 0 |
| Yᵢ | 5 | 4 | 7 | 4 | 8 | 11 | 8 | 4 |

Estimate: 6.8 − 5.67 = **1.13**. Four of the four high-quality restaurants are treated.

### Solution 2: completely randomized design

```r
complete_ra(N = 8, prob = 0.5)
```

```
[1] 1 0 0 1 1 0 1 0
```

**Exactly four treated, four control**, as the design guarantees. Estimate: 7.0 − 5.75 = **1.25**.

> **The seed carries over.** The official code calls `set.seed(1234)` once, before `simple_ra`, and `complete_ra` continues from wherever the random stream stopped. Running the `complete_ra` line on its own after a fresh `set.seed(1234)` gives a different vector. Set the seed directly before each draw you want to reproduce.

### Solution 3: stratified randomization

```r
strata_rs(strata = df_randomization$High_Quality)
```

```
[1] 0 1 1 0 0 1 1 0
```

**Two treated in each stratum**: Kebab and Des Alpes among the four low-quality restaurants, Pizza Store and Palazzo among the four high-quality ones. Within each stratum it is a complete randomization.

| | Mensa | Kebab | Pizza | Asian | Montagna | Palazzo | Des Alpes | Madison |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Xᵢ | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 |
| Dᵢ | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 |
| Yᵢ | 5 | 4 | 7 | 3 | 7 | 11 | 9 | 4 |

Estimate: 7.75 − 4.75 = **3.0**, double the true effect, despite perfect balance on quality.

Three notes on the call:

- **`strata_rs` is a sampling function.** It belongs to `randomizr`'s stratified random *sampling* family. In version 2.0.1 it calls `block_ra` with conditions 0 and 1, so it does the job, but the function for stratified *assignment* is `block_ra(blocks = df_randomization$High_Quality)`, as on slide 22.
- **The official call has no seed**, so its output cannot be reproduced.
- **The course's Python `strata_rs` is broken.** `Design of Experiments - Exercises.py` runs a Bernoulli draw inside each stratum instead of a complete one, and passes the same seed to every stratum. Seed 1234 happens to give two per stratum. Over a thousand seeds only a third do, and the two strata of four always get the **identical** pattern, including 0 and 0 or 4 and 4. That is not a stratified randomization. The `block_ra` in the lecture-code file is correct.

### Solution 4: the advantage of stratification

**Stratification guarantees balance on the stratifying variable.** In a small sample, complete or Bernoulli randomization can by chance put most high-quality restaurants in one group, and then the comparison mixes the rating effect with the quality difference. With large samples the law of large numbers makes such imbalance unlikely anyway, which is why the advantage matters most when N is small.

That is the official answer, and it is right as far as it goes. With eight units every possible assignment can be listed, so how much it buys can be measured exactly, no simulation:

| | Bernoulli | Complete | Stratified |
| --- | --- | --- | --- |
| Possible assignments | 256 | 70 | 36 |
| Estimator undefined (all in one arm) | 2 | 0 | 0 |
| Mean of the estimates | 1.50 | 1.50 | 1.50 |
| Share with 2 + 2 high quality | 14% | 51% | **100%** |
| Range of the estimates | −2.5 to 5.7 | −1.75 to 4.75 | −1.5 to 4.5 |
| Standard deviation of the estimate | 1.68 | **1.54** | 1.63 |

All three are unbiased. Stratification delivers the balance it promises and cuts off the most extreme draws.

> **It does not make the estimate more precise here.** Slide 20 lists "increase statistical power" as goal 2 of stratification. In this exercise the stratified estimator's standard deviation is **1.63**, slightly **larger** than the 1.54 of complete randomization.
>
> The reason is the covariate. High quality explains only **6%** of the variation in Y(0), means 5.25 and 6.25. The high-quality stratum holds both the lowest earner, Asian at 3, and the highest, Palazzo at 9, so its within-stratum variance is larger than the overall variance. Stratifying on a variable that does not predict the outcome buys balance on that variable and nothing on the outcome, and with strata of four the restriction costs a little precision.
>
> Stratification raises power when the strata differ in the outcome. In large samples it practically never hurts. In a sample of eight with a weak covariate it can, and this exercise happens to be that case. [Lecture 3](../03-sampling/notes.md#32-stratified-sample)'s "stratification cannot hurt" is the large-sample version of the same statement.

The official stratified draw makes the same point from the other side: perfectly balanced on quality, and still the furthest of the three from the truth at 3.0. Balance on X does not mean balance on everything that drives revenue. Here the draw happened to treat Palazzo and Des Alpes, two high earners in their strata, and leave Asian and Madison Blue in control.
