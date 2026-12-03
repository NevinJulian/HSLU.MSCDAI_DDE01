# Lecture 11: Implementation of an experiment

**Date:** 10 Dec 2026 (onsite) · **Lecturer:** Lukas Schmid · [Exercises](exercises.md) · [Notebook](exercises.ipynb)

## Contents

1. [The implementation process](#1-the-implementation-process)
2. [Design of the study](#2-design-of-the-study)
3. [Ethics application and pre-registration](#3-ethics-application-and-pre-registration)
4. [Baseline survey](#4-baseline-survey)
5. [Randomize treatment](#5-randomize-treatment)
6. [Conduct treatment and collect ex post data](#6-conduct-treatment-and-collect-ex-post-data)
7. [Key terms](#key-terms)

The slides give definition 11.1 and examples 11.1 to 11.5. The reproduced power calculations, the reading of the slide 6 figure, the power check of the pre-analysis plan, the exact comparison of the three randomization schemes and the two name corrections on slide 10 are my additions, sources at the end. Slide numbers are the ones printed in the footer.

The previous ten lectures were about analysing an experiment once the data exist. This one is about everything that has to happen before: how big the experiment must be, who has to approve it, what gets written down in advance, and how the coin is actually flipped. Most of these decisions cannot be repaired after the fact, which is why they come first.

---

## 1. The implementation process

The typical process of a randomized experiment looks as follows:

1. Design of study
2. Ethics application and preregistration
3. Conduct baseline surveys
4. Randomize treatment
5. Conduct treatment
6. Collect ex post data

The order matters. Steps 1 and 2 happen before a single outcome exists, which is what makes pre-registration credible. Step 3 comes before step 4 because stratified randomization needs the baseline covariates to form the strata. And the baseline survey usually also delivers the standard deviation the power calculation in step 1 should have used, so in practice a pilot or earlier study fills that gap.

## 2. Design of the study

Since every observation is typically very expensive, one has to make tough decisions:

- Power calculations
  - How many subjects/observations are needed overall?
  - How many subjects will be treated (typically expensive)?
  - How many treatments will be given?
- Not only money, but also conceptual issues affect design choices
  - Are there potential spillover effects?
  - At what level does the randomization take place?
- Experiments are challenging. More often than not, experimenters run pilot studies

Spillovers and the level of randomization are the same question from two sides. If treated students tell their untreated classmates about the gym, the control group is contaminated ([lecture 4](../04-threats-to-internal-validity/notes.md#34-spillover-effects)), and the usual fix is to randomize at a higher level, whole classes or schools, so that units who interact share a treatment status. That fix costs power, because the effective sample size is closer to the number of clusters than to the number of people.

Every additional treatment arm splits the same budget further. Section 3.3 shows what that does to the pre-analysis plan of the gym study.

### 2.1 Power calculations

Remember from [lecture 7](../07-comparing-two-treatments-ii/notes.md#35-errors-in-hypothesis-testing) that hypothesis testing is not error-free and that we can distinguish two types of errors:

| | Do not reject H₀ | Reject H₀ |
| --- | --- | --- |
| **H₀ true** | ✓ | **Type I error** |
| **H_A true** | **Type II error** | ✓ |

The goal of power analysis is to reduce the likelihood of a type II error, i.e., not detecting a treatment effect which in reality exists. This requires a lot of data. We often denote the probability of type I error with α and the probability of type II error with β. There is a tradeoff between type I and type II error.

Four quantities are tied together, and fixing any three determines the fourth:

| Quantity | Chosen how | Typical value |
| --- | --- | --- |
| α, the type I error rate | by convention | 0.05 |
| power = 1 − β | by convention | 0.80 |
| d, the effect size | from theory, earlier studies or a pilot | the hard part |
| n, the sample size | the unknown | follows from the other three |

The tradeoff on the slide holds for a **fixed** n: lowering α makes it harder to reject, so more true effects are missed. Increasing n is the lever the researcher controls that lowers both at once.

### 2.2 Example 11.1: Sample size and standard errors

Consider an example of the impact of exercising on academic performance. Let us assume that we know that the true effect is 10. We sample 20, 100, 500, 1000, and 2000 observations and then calculate the estimated treatment effect with a 95% confidence interval. What do you observe?

The figure, read off the slide:

| n | Estimate | 95% CI |
| --- | --- | --- |
| 20 | 8.8 | [6.1, 11.5] |
| 100 | 9.4 | [8.3, 10.5] |
| 500 | 9.75 | [9.3, 10.25] |
| 1000 | 10.35 | [10.0, 10.7] |
| 2000 | 9.95 | [9.7, 10.2] |

What to observe:

- **The intervals shrink with the square root of n.** The slide does not say how the data were generated, but every half-width fits 1.96 · σ · √(4/n) with σ ≈ 2.9, the standard error of a difference in means with n/2 per arm. A hundred times the data gives a tenth of the width, not a hundredth.
- **The estimates converge on 10**, from 8.8 at n = 20 to 9.95 at n = 2000.
- **At n = 20 the interval runs from 6 to 11.5.** An effect of 10 would be detected, barely. An effect of 4 with the same noise would not, and that is a type II error.
- **The n = 1000 interval only just reaches 10.** That is not a flaw of the large sample. Every 95% interval misses the truth one time in twenty regardless of n, and with five intervals the chance that at least one misses is 1 − 0.95⁵ = 23%. A narrow interval is more precise, not more often right.

### 2.3 Cohen's d

The question is how many observations are required to detect a certain effect. For this, we need to introduce a new concept, namely Cohen's d.

#### Definition 11.1: Cohen's d

Cohen's d is a standardized measure of effect size that expresses the difference between two group means relative to the standard deviation.

> d = (x̄_treated − x̄_control) / σ̂

whereby σ̂ is the standard deviation of the entire sample.

#### Example 11.2: Cohen's d

The standard deviation of the math score is 50 and our assumed mean difference between the treatment and control group is 10. Therefore, Cohen's d is 0.2.

Why standardize: a power calculation does not care whether the effect is 10 points on a scale with sd 50 or 2 points on a scale with sd 10. Both are d = 0.2 and need the same sample. Cohen's own rule of thumb calls 0.2 small, 0.5 medium and 0.8 large. Most real interventions in education and economics sit at or below 0.2.

> **Which standard deviation.** The slide uses the sd of the entire sample. The more common choice is the pooled **within-group** sd, because the whole-sample sd also contains the treatment effect itself. For small effects the difference is negligible: in [exercise 11.1](exercises.md#exercise-111-income-and-job-performance) the two are 99.73 and 99.43 and give d = 0.1771 and 0.1776. Before the experiment you have neither, only a guess from earlier data, and that guess is usually the weakest input of the whole calculation.

### 2.4 Example 11.3: Power calculation

We can use the package `pwrss` in R to calculate the required sample size for a specific Cohen's d (`d`), probabilities of type I and II errors (`alpha` and `power = 1 − β`), one- or two-sided tests (`alternative`), and information whether the samples were independent or paired.

```r
power.t.student(d = 0.10,
                power = 0.80,
                alpha = 0.05,
                alternative = "two.sided",
                design = "independent")
```

```
+--------------------------------------------------+
|             SAMPLE SIZE CALCULATION              |
+--------------------------------------------------+
Student's T-Test (Independent Samples)
---------------------------------------------------
Results
---------------------------------------------------
  Sample Size            = 1571 and 1571  <<
  Type 1 Error (alpha)   = 0.050
  Type 2 Error (beta)    = 0.200
  Statistical Power      = 0.8
```

Reproduced exactly: the unrounded answer is 1570.73 per group, rounded up to 1571, with achieved power 0.8001.

**"1571 and 1571" is per group.** The experiment needs 3142 people. The official solution to the exercise trips over exactly this and reports the wrong total, see [exercise 11.1](exercises.md#solution-2-the-sample-size).

What the function does, read off the package source (version 1.3.3): it computes power from a noncentral t distribution with noncentrality d / √(1/n₁ + 1/n₂) and n₁ + n₂ − 2 degrees of freedom, counting rejections in both tails, and searches for the n that reaches the target power. statsmodels' `TTestIndPower` does the same calculation and gives the same 1570.73.

The normal approximation is the formula worth remembering, because it shows how the inputs move n:

> n per group ≈ 2 · (z₁₋α/₂ + z₁₋β)² / d²

With α = 0.05 and power 0.8 the bracket is 1.96 + 0.84 = 2.80, so n ≈ 15.7 / d². For d = 0.1 that is 1570, one short of the exact answer.

| Change | n per group | Why |
| --- | --- | --- |
| d = 0.2, power 0.8, α = 0.05 | 394 | baseline of exercise 11.1 |
| d halved to 0.1 | 1571 | n grows with 1/d², so four times as many |
| power raised to 0.9 | 527 | z₁₋β grows from 0.84 to 1.28 |
| power raised to 0.95 | 651 | z₁₋β grows to 1.64 |
| α lowered to 0.01 | 586 | z₁₋α/₂ grows from 1.96 to 2.58 |

The effect size dominates everything else. Being too optimistic about d by a factor of two leaves the study with a quarter of the sample it needs.

## 3. Ethics application and pre-registration

### 3.1 Ethics approval

Research in the social sciences involves human subjects, and research with human subjects needs to respect ethical guidelines. Many research institutions have institutional review boards (IRBs) that must approve a research proposal involving human subjects. The guidelines are often similar to those set out in the Belmont Report:

- **Respect for persons:** individuals need to give informed consent to participate in the research project. Some groups need particular protection (e.g., children).
- **Beneficence:** researchers should avoid knowingly doing harm. The overall benefits of the project for society should be weighed against the risks for participants.
- **Justice:** the allocation of risks and benefits between different groups should be fair. It should not be that one group takes all the risks and the other group all the benefits.

> **Two names on slide 10 are misspelt.** It is the **Belmont** Report (1979, US National Commission for the Protection of Human Subjects), not "Belmot", and the second principle is **Beneficence**, not "Benefice". A benefice is a church office. Worth writing correctly on the cheat sheet.

Justice is the principle randomization itself runs into. Withholding a treatment believed to help from a control group needs a reason, and the usual ones are that its effect is genuinely unknown, that there is not enough of it for everyone anyway, or that the control group gets it later. The gym study in section 3.3 gives the second reason for its sub-treatments: limited funding meant only some treated students could be offered a personal trainer or the bonus.

### 3.2 Pre-registration

A pre-analysis plan (PAP) should avoid cherry-picking among alternative ways of calculating the results. Researchers have discretion over what outcomes to use (pass/fail vs. test scores), what estimation strategy to use (linear regression vs. logit), and what subgroup analyses to conduct (gender, age, etc.). The PAP should give answers to the following questions:

- Description of the sample to be used in the study
- Key data sources
- Hypotheses to be tested throughout the causal chain (including subgroup analysis)
- Specify how variables will be constructed (e.g., in logarithms or levels)
- Specify the treatment effect equation to be estimated
- Plan for how to deal with multiple outcomes and multiple hypothesis testing
- Procedures to be used for addressing survey attrition

Each item closes one door that would otherwise stay open until the results are known:

| Item | The temptation it removes |
| --- | --- |
| Outcomes and their construction | trying test scores, then pass/fail, then logs, and reporting the one that works |
| Treatment effect equation | adding and dropping controls or interactions until p < 0.05, the model selection problem from [lecture 9](../09-comparing-more-than-two-treatments-ii/notes.md#33-estimating-the-full-model) |
| Subgroups | discovering after the fact that the effect is "concentrated among women over 30" |
| Multiple outcomes | twenty outcomes at α = 0.05 produce one significant result by chance, the [Bonferroni](../08-comparing-more-than-two-treatments-i/notes.md#3-bonferroni-correction) problem |
| Attrition | deciding how to treat drop-outs once you know which choice helps, see [lecture 4](../04-threats-to-internal-validity/notes.md#33-attrition) |

None of these choices is wrong on its own. The problem is making them after seeing the data, because then the reported p-value no longer means what it says.

### 3.3 Example 11.4: Pre-analysis plan

Let us look at the pre-analysis plan of the article "Exercise Improves Academic Performance" (Cappelen et al. 2026). The three slides show excerpts of the registered plan:

| Section | What it fixes |
| --- | --- |
| Intervention | treated students get a free gym card (SIB-card) for spring 2016. Within the treatment group, 100 also get two hours with a personal trainer (PT), 200 a bonus of 1,000 NOK for visiting the gym at least twice a week in at least seven of eleven weeks (Bonus), 100 only the card (Card) |
| Primary outcomes | Completed Study Points per semester, and Grade Average weighted by study points on a 1 to 6 scale, excluding pass/fail courses |
| Design | between-subject encouragement design, randomized by computer at the individual level, not clustered, outcomes from administrative records |
| Sample | 782 planned: 400 treatment, 382 control |
| Power | minimum detectable effect 0.2 sd of Grade Average, assuming a control mean of 4 and sd 1 |

Three things worth seeing in it:

- **It is an encouragement design.** The treatment is the gym card, not exercise. Nobody can be made to train, so what gets estimated is the effect of the offer, and students who do not use the card are still counted as treated. That is the non-compliance problem from [lecture 4](../04-threats-to-internal-validity/notes.md#32-non-compliance), fixed in advance as part of the design.
- **The power claim holds for the pooled treatment only.** 400 against 382 at d = 0.2 has power 0.797, essentially the 394 per arm of exercise 11.1. But a 100-person sub-treatment against the 382 controls has only **43%** power at d = 0.2 and needs 0.31 sd to reach 80%. The Bonus arm of 200 needs 0.25. Anything the paper says about one sub-treatment against another rests on much thinner power than the headline.
- **Plan and reality can be compared.** The balance table in [lecture 6](../06-comparing-two-treatments-i/notes.md#35-balance-of-covariates) is from the same study and reports 778 students, 398 treated and 380 control. Four fewer than planned, and a reader can check that because the plan was public before the data were.

### 3.4 Why cherry-picking happens

One reason for cherry-picking results is that null results are harder to publish. Therefore, p-values exhibit bunching (spikes) just below 0.01, 0.05, and less pronounced below 0.1.

The histogram on slide 15 shows the p-values of initial journal submissions (Brodeur, Cook and Heyes 2020, as shown in Brodeur et al. 2023). Without manipulation the density would decline smoothly from zero. Instead there are visible jumps just left of the 0.05 and 0.10 lines, with lower bars just right of them. Near 0.01 the density is high anyway, so the effect is harder to see there by eye.

This is in line with survey evidence by Chopra et al. (2024) who asked researchers to rate a paper's publication potential, its quality, and its importance. They show that researchers perceive studies with null results to be less publishable. In their table 3, telling researchers that a study found a null result lowers its perceived chance of publication by **14 percentage points**, and its rated quality and importance by about a third of a standard deviation, with the study otherwise identical.

The two pieces of evidence fit together. Journals and referees reward significance, so authors have a reason to find it. A pre-analysis plan is the commitment device that removes the option, which is why journals and funders increasingly ask for one.

## 4. Baseline survey

- Before the treatment is assigned and distributed, randomized control trials typically involve baseline surveys.
- Collect important information about everybody in the study.
- It allows you to perform balance tests to determine whether the randomization of the treatment has worked.
- It also helps us to perform subgroup analysis. Example: impact of the program for those who were unemployed before the treatment.

Two more uses the slide leaves out:

- **Stratification.** The strata in section 5.3 have to be formed from variables known before the randomization. The baseline is where they come from.
- **Precision.** Controlling for the baseline value of the outcome in the final regression removes much of the noise, often more than any other covariate, because last year's grades predict this year's grades better than anything else does.

The rule from [lecture 6](../06-comparing-two-treatments-i/notes.md#35-balance-of-covariates) applies here too: only **pre-treatment** variables belong in a balance test or a stratification. A variable measured after the treatment can have been changed by it.

## 5. Randomize treatment

We can distinguish three randomization types: the Bernoulli assignment, the completely randomized design, and the stratified randomized experiment.

### 5.1 Bernoulli assignment

We flip a coin for each individual in the population with probability q.

Every unit is assigned independently. The number of treated units is therefore itself random, Binomial(N, q), and nothing stops the coin from treating everyone or no one. With N = 8 and q = 0.5 that happens in 2 of 256 cases, and then no treatment effect can be estimated at all.

### 5.2 Completely randomized design

```
T C C T T C T C
```

- Start with N = 8 and say we want to have N_t = 4
- Randomly pick four from {1, 2, 3, 4, 5, 6, 7, 8}: 1, 4, 5, 7
- Draws are not independent from each other: knowing 1 is treated means 2 is less likely to be treated.

With N = 8 and N_t = 4, unit 2 is treated with probability 4/8 before you know anything, and 3/7 once you know unit 1 took one of the four places. The group sizes are fixed, so the degenerate draws of section 5.1 cannot happen.

### 5.3 Stratified randomized experiment

- In a stratified design, we form blocks (strata) based on the covariates and randomize within groups
- Goal 1: Avoid "bad randomizations" where covariates are related to treatment assignment by chance, particularly in small samples.
- Goal 2: Increase statistical power
- Goal 3: Perform subgroup analysis within the groups
- Completely randomized assignment within each block.

Goal 1 is guaranteed, by construction, for the variables you stratify on. **Goal 2 is not.** Stratification lowers the variance of the estimate only to the extent that the strata differ in the outcome. If the stratifying variable predicts the outcome, comparing like with like removes that part of the noise. If it does not, nothing is gained, and in very small samples the restriction can even cost a little. [Exercise 11.2](exercises.md#solution-4-the-advantage-of-stratification) is such a case: with eight restaurants and a quality indicator that explains 6% of revenue, the stratified estimator has a standard deviation of 1.63 against 1.54 for complete randomization, worked out exactly over every possible assignment.

Goal 3 follows from goal 1. If each stratum is itself a small completely randomized experiment, a subgroup effect within it is just as clean as the overall effect.

| | Bernoulli | Complete | Stratified |
| --- | --- | --- | --- |
| Number treated | random | fixed | fixed within each stratum |
| Can treat nobody / everybody | yes | no | no |
| Balance on the strata variable | by chance | by chance | guaranteed |
| Possible assignments, N = 8 | 2⁸ = 256 | C(8,4) = 70 | C(4,2)² = 36 |
| `randomizr` function | `simple_ra` | `complete_ra` | `block_ra` |

> **Stratified sampling is not stratified randomization.** [Lecture 3](../03-sampling/notes.md#32-stratified-sample) used strata to decide **who is in the sample**. Here they decide **who is treated**. The same idea, a different step. The exercise sheet mixes the two: it asks for `strata_rs`, which is `randomizr`'s stratified *sampling* function. In `randomizr` 2.0.1 it is a thin wrapper that calls `block_ra` with two conditions, 0 and 1, so it does the same thing, but `block_ra` is the function the slides use and the one that says what is meant.

### 5.4 Example 11.5: Randomization types

Suppose we have a sample of 1,000 individuals with 500 men and 500 women. Let us generate this dataset in R:

```r
df <- tibble(id = c(1:1000),
             gender = c(rep("male", 500), rep("female", 500)))
```

We then want to use a Bernoulli assignment, which can be implemented using `simple_ra(N, prob)` from the package `randomizr`. We set a seed such that the randomization is reproducible:

```r
set.seed(1234)
df$treatment <- simple_ra(N = 1000, prob = 0.5)
sum(df$treatment)
```

A complete randomization can be implemented using the command `complete_ra(N, prob)`:

```r
set.seed(1234)
df$treatment <- complete_ra(N = 1000, prob = 0.5)
sum(df$treatment)
```

When we want to randomize within gender, we can use `block_ra`:

```r
set.seed(1234)
df$treatment <- block_ra(blocks = df$gender)
df %>% tabyl(gender, treatment)
```

```
 gender   0   1
 female 250 250
    male 250 250
```

The slide prints only the last output because it is the only one fixed by design. The complete randomization always gives 500. The Bernoulli sum depends on the draw: across draws it has mean 500 and standard deviation √(1000 · 0.25) = 15.8, so anything from about 470 to 530 is unremarkable.

`block_ra` without a `prob` argument assigns half of each block, which is why the call needs no 0.5. The seed makes a draw reproducible within R, but the same seed gives a different draw in Python, so [the notebook](exercises.ipynb) cannot reproduce R's vectors, only their properties.

## 6. Conduct treatment and collect ex post data

- After the experiment has been conducted, data on outcomes is collected
- Various practical points have to be considered
  - Outcome variable should have variation
  - Questions should be phrased so that people understand
  - Time and place of the survey should be such that recall is maximized
  - Length of survey should be appropriate
- In addition to survey outcomes, researchers might also look for administrative data (e.g., earnings)
- Other non-survey outcomes: direct observation, random spot checks, biomarkers, standardized tests

"Outcome variable should have variation" is a power statement in disguise. An outcome that nearly everyone scores the same on, or that hits a ceiling, cannot move. The flu vaccination exercise in [lecture 9](../09-comparing-more-than-two-treatments-ii/exercises.md#solution-4-is-there-a-positive-interaction-and-is-it-significant) showed this: with one cell at 100% vaccinated, a positive interaction could not have been detected however real it was.

Administrative data has two advantages over a survey beyond accuracy. Nobody has to remember anything, and nobody can refuse to answer, so the attrition problem largely disappears. The gym study measures both of its outcomes from university records for that reason.

---

## Key terms

| Term | Meaning |
| --- | --- |
| Pilot study | small trial run to test procedures and estimate the inputs of the power calculation |
| Type I error, α | rejecting a true H₀, chosen by convention |
| Type II error, β | not rejecting H₀ although the effect exists |
| Power | 1 − β, the probability of detecting an effect that exists |
| Power calculation | finding the n that gives the target power for a given d and α |
| Cohen's d | mean difference divided by the standard deviation |
| Minimum detectable effect (MDE) | the smallest effect a given design detects with the target power |
| IRB | institutional review board, approves research with human subjects |
| Belmont Report | 1979 report setting out respect for persons, beneficence and justice |
| Informed consent | participants agree knowing what the study involves |
| Pre-analysis plan (PAP) | outcomes, specification, subgroups and tests fixed before the data are seen |
| Publication bias | significant results are more likely to be published |
| p-hacking | choosing among analyses until p < 0.05 |
| Baseline survey | data on all participants collected before randomization |
| Bernoulli assignment | independent coin flip per unit, number treated is random |
| Completely randomized design | a fixed number of units drawn for treatment |
| Stratified (block) randomization | complete randomization within groups formed from baseline covariates |
| Encouragement design | the treatment is an offer or nudge, not the behaviour itself |
| Administrative data | records collected for other purposes, e.g. grades, earnings |

## References

From the slides:

- Brodeur, Abel, Scott Carrell, David Figlio, and Lester Lusher (2023). Unpacking P-hacking and Publication Bias. _American Economic Review_ 113(11): 2974–3002.
- Brodeur, Abel, Nikolai Cook, and Anthony Heyes (2020). Methods Matter: p-Hacking and Publication Bias in Causal Analysis in Economics. _American Economic Review_ 110(11): 3634–3660.
- Cappelen, Alexander W., Gary Charness, Mathias Ekström, Uri Gneezy, and Bertil Tungodden (2026). Exercise Improves Academic Performance. _Journal of Political Economy_ 134(1).
- Chopra, Felix, Ingar Haaland, Christopher Roth, and Andreas Stegmann (2024). The Null Result Penalty. _Economic Journal_ 134(657): 193–219.

My additions:

- National Commission for the Protection of Human Subjects of Biomedical and Behavioral Research (1979). _The Belmont Report._
- Cohen, Jacob (1988). _Statistical Power Analysis for the Behavioral Sciences._ 2nd edition. Source of the 0.2 / 0.5 / 0.8 convention.
- The `pwrss` source, version 1.3.3, for how `power.t.student` computes, and the `randomizr` source, version 2.0.1, for what `strata_rs` and `block_ra` do. CRAN mirrors at github.com/cran/pwrss and github.com/cran/randomizr.
- The read-off of the slide 6 figure, the pre-analysis plan's power and the exact enumeration of the randomization schemes, all run in [the notebook](exercises.ipynb).
