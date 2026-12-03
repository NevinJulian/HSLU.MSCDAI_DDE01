# Lecture 10: Exercises

[Back to notes](notes.md) · [Notebook](exercises.ipynb)

> The solutions below are my own, checked against the official `Design of Experiments - Exercise Solutions.html`. Every table the official solution prints reproduces exactly. The `amce` estimates come from the notebook, which reimplements `cjoint::amce` from the package source: same regression, same clustered standard errors. The official text skips two questions and is loose on a third, flagged as they come up.

Setup, with paths relative to `coding_tasks/` like the course R files:

```r
library(tidyverse)
library(janitor)
library(cjoint)

load("Data/Out_Data/lecture10_vacuum_cleaner.RData")
load("Data/Out_Data/lecture10_immigration.RData")
```

> **Two problems in the course code files.** The R exercise file loads `lecture10_vacuum_cleaner.Rdata` with a lowercase `d`. That works on Windows, which ignores case in file names, and fails on Linux.
>
> The Python files are further off. The lecture codes have no lecture 10 section at all, and the exercise file has no exercise 10.1. Its exercise 10.2 fits a **logit** and plots the coefficients as an "AMCE proxy". Logit coefficients are changes in log-odds, not in probability, so they are not AMCEs and do not belong on the R plot's axis. It also reads the data with `pyreadr`, which sorts factor levels alphabetically, so its baselines become 4th grade, broken English, child care provider and escape persecution instead of the R ones. [The notebook](exercises.ipynb) fixes both.

---

## Exercise 10.1: Vacuum cleaner

Your firm has developed a new vacuum cleaner. Before launching the product, you want to study the impact of the following product categories on people's purchase intentions: color (blue vs. red), name (Top Cleaner vs. CleanR), and price (1000 vs. 800 Swiss Francs).

> **Numbering.** The sheet has two questions numbered 4, the friend's restriction on slide 24 and the result graph on slide 25. They are solutions 4 and 5 below. The official solution answers only the graph, under "4.)", and says nothing about the friend's idea.
>
> **Data.** Not given on the sheet, but the data behind the graph is in the repo as `lecture10_vacuum_cleaner.RData`, object `df_conjoint`: 8000 rows, 4000 respondents with **one** task of two profiles each. The `.csv` and `.rds` copies hold the same rows.

### Solution 1: the attributes

**Color, name and price.** The sheet calls them "product categories". In conjoint terms they are attributes, the features that vary from one profile to the next.

### Solution 2: the attribute levels

| Attribute | Levels | Baseline in the graph |
| --- | --- | --- |
| Color | blue, red | blue |
| Name | Top Cleaner, CleanR | Top Cleaner |
| Price | 1000 CHF, 800 CHF | 1000 CHF |

Each attribute has D_l = 2 levels, so there are 2 × 2 × 2 = **8** possible profiles.

### Solution 3: the three assumptions in this context

| Assumption | Means here | Would be violated if |
| --- | --- | --- |
| 10.1 Stability and no carryover | the choice between two cleaners depends only on those two cleaners, and would be the same whether this comparison came first or last | someone who saw an 800 CHF cleaner in an earlier task now treats 1000 CHF as expensive |
| 10.2 No profile-order effects | swapping which cleaner is on the left and which on the right does not change the choice | people pick the left-hand cleaner more often whatever its features |
| 10.3 Randomization of the profiles | color, name and price of each cleaner are drawn at random, independently of each other and of anything about the respondent | red cleaners are mostly shown to younger respondents, or the friend's rule in part 4 is applied |

The official solution states 10.3 as "the attribute levels are randomized". The word that matters is **independently**, which is exactly what part 4 breaks.

What the data says about each:

- **10.1 cannot fail in this dataset.** Each respondent makes a single choice, K = 1, so there is no earlier task to carry over from. It becomes a real concern only with several tasks per respondent, as in exercise 10.2.
- **10.2 fails slightly.** The first profile is chosen 52.1% of the time, binomial p = 0.008. Because the attributes are randomized independently of position, a pure position bias like this adds noise but does not bias the AMCEs.
- **10.3 holds.** The levels are not drawn 50/50, CleanR is on only 30% of the profiles, but chi-squared tests of each pair of attributes give p = 0.28, 0.42 and 0.23. Independence is what identification needs, equal shares are not.

### Solution 4: Top Cleaner always at 1000

**The effects of name and price can no longer be told apart.**

Under the friend's rule only two of the four name–price combinations exist. Every Top Cleaner costs 1000 and every CleanR costs 800, so any difference in choices between the names is also a difference between the prices. In the regression the CleanR dummy and the 800 dummy are the same column. R's `lm` reports `NA` for one of them, and no estimator can do better, because the data contains no information about either effect alone.

All that can be estimated is the bundle: CleanR-at-800 against Top Cleaner-at-1000. Keeping only the allowed combinations from the real data shows what that does:

| | Estimate |
| --- | --- |
| "Name effect" with only the two allowed combinations | 0.645 |
| Name effect in the full design | 0.398 |
| Price effect in the full design | 0.256 |
| Their sum | 0.654 |

The restricted design would have credited the name with what the lower price did. And the question the firm actually needs answered, whether the CleanR brand can carry the higher price, is the one combination the design never shows.

Strictly, the profiles are still randomized, so it is not assumption 10.3 in its narrow form that fails. What fails is the condition behind the difference-in-means estimator, that attributes are assigned independently of each other, and beyond that there is **no overlap**: no profile ever shows one name at both prices. Compare exercise 10.2, where some combinations are also ruled out but every job still appears alongside several education levels, so its effect can be estimated where the comparison exists. Restrictions are survivable when they are partial. This one is total.

### Solution 5: the result graph

```r
results <- amce(choice ~ Name + Color + Price, data = df_conjoint,
                cluster = TRUE, respondent.id = "id")

plot(results, xlab = "Change in Pr(Purchase)",
     ylim = c(-.3, .3), breaks = c(-0.2, 0, 0.2, 0.4),
     text.size = 13, color = "black", mex = 3)
```

| Level (vs. baseline) | AMCE | 95% CI |
| --- | --- | --- |
| CleanR (vs. Top Cleaner) | **+0.398** | [0.379, 0.417] |
| 800 CHF (vs. 1000 CHF) | **+0.256** | [0.237, 0.275] |
| Red (vs. blue) | **+0.159** | [0.139, 0.178] |

- Calling the cleaner **CleanR** instead of Top Cleaner raises the probability that it is chosen by about **40 percentage points**, the largest effect of the three.
- The **lower price** of 800 CHF raises it by about **26 points**.
- A **red** cleaner is about **16 points** more likely to be chosen than a blue one.
- All three intervals are far from zero. The name matters more than a 200 CHF price cut.

Every coefficient is relative to the baseline level of its attribute and averaged over the other two attributes and over the rival cleaner.

> **The official solution is loose on the numbers.** It gives CleanR as "over 40 percentage points", red as "slightly below 20" and 800 as "slightly above 20". The estimates are 39.8, 15.9 and 25.6. The ranking is right and 40 is inside the CleanR interval, but red and price are each 4 to 6 points off, which is the difference between reading 0.16 and 0.20 off the axis.

> **`ylim` does nothing here either.** In `cjoint` 2.1.3 the argument is `xlim`, see [the notes](notes.md#34-the-cjoint-package). With ±0.3 actually applied, the CleanR estimate at 0.40 would be off the chart.

### What the AMCE means in a forced choice

The graph's label says "Pr(Purchase)", but nobody bought anything. Each respondent picked one of two cleaners, so an AMCE is a change in the probability of being chosen **over a rival**, not of buying.

That gives the numbers a concrete reading. Split the pairs by whether the two cleaners carry the same name:

| Name | Rival's name | Profiles | Chosen |
| --- | --- | --- | --- |
| Top Cleaner | Top Cleaner | 3952 | 0.500 |
| Top Cleaner | CleanR | 1675 | 0.108 |
| CleanR | Top Cleaner | 1675 | **0.892** |
| CleanR | CleanR | 698 | 0.500 |

When both carry the same name the name decides nothing and each wins half the time. In the contested pairs CleanR wins **89.2%**. And 0.892 − 0.5 = **0.392**, which is the AMCE.

That is not a coincidence. If CleanR is on a share p of profiles and wins a share q of contested pairs:

> P(chosen | CleanR) = (1 − p) · q + p · ½
>
> P(chosen | Top Cleaner) = (1 − p) · ½ + p · (1 − q)
>
> difference = q − ½

The share p cancels. **For a binary attribute in a paired forced choice, AMCE + 0.5 is the share of head-to-head contests the level wins**, regardless of how often it was shown. It is also why the lopsided 70/30 randomization does no harm.

---

## Exercise 10.2: Immigrant admission

Hainmueller, Hopkins, and Yamamoto (2014) asked respondents to act as immigration officials and to decide which immigrants they would choose for admission. Respondents evaluated a total of five pairings. In this exercise, we will focus on six attributes: gender, education level, employment plans, profession (Job), language skills, and reasons for applying. These attributes were then randomly chosen to form immigrant profiles. The data are in `lecture10_immigration.RData`.

> **Data note.** Object `df_immigration`, 13,960 rows: 1396 respondents × 5 pairings × 2 profiles. Outcome `Chosen_Immigrant`, respondent `CaseID`, pairing `contest_no`.
>
> **The file has five attributes, not six.** Employment plans is not in it, and the official code models five too. The file is an exact column subset of `immigrationconjoint`, the replication data that ships with the `cjoint` package. The original has nine attributes, and the four dropped are country of origin, job experience, job plans and prior entry. Dropping country of origin has a consequence, see [the end](#a-second-restriction-the-file-hides).

### Solution 1: language skills and gender

```r
df_immigration %>%
  tabyl(`Language Skills`, Gender) %>%
  adorn_percentages("all") %>%
  adorn_pct_formatting(digits = 1)
```

```
           Language Skills female  male
            fluent English  12.9% 12.8%
            broken English  12.5% 12.2%
  tried English but unable  13.0% 12.0%
          used interpreter  12.7% 11.9%
```

Every cell sits close to **12.5%**, which is 100% / 8 cells, what uniform and independent draws produce. The two attributes look independently randomized. A chi-squared test agrees, p = 0.41.

Independence is the property being checked, not the 12.5% itself. Had gender been drawn 60/40, the cells would be 15% and 10% and the design would still be fine, as long as every language level had the same 60/40 split.

### Solution 2: education and job

```r
df_immigration %>%
  tabyl(Education, Job) %>%
  adorn_percentages("all") %>%
  adorn_pct_formatting(digits = 1)
```

| Education | janitor | waiter | child care | gardener | fin. analyst | constr. | teacher | programmer | nurse | scientist | doctor |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| no formal | 2.1 | 2.0 | 2.1 | 1.8 | **0.0** | 2.0 | 2.0 | **0.0** | 2.1 | **0.0** | **0.0** |
| 4th grade | 1.9 | 2.0 | 2.3 | 2.0 | **0.0** | 2.0 | 2.1 | **0.0** | 2.1 | **0.0** | **0.0** |
| 8th grade | 2.1 | 2.2 | 2.0 | 2.0 | **0.0** | 1.8 | 2.0 | **0.0** | 2.1 | **0.0** | **0.0** |
| high school | 1.7 | 2.0 | 2.3 | 2.0 | **0.0** | 2.1 | 2.1 | **0.0** | 2.1 | **0.0** | **0.0** |
| two-year college | 1.3 | 1.2 | 1.4 | 1.2 | 1.2 | 1.3 | 1.4 | 1.2 | 1.4 | 1.3 | 1.3 |
| college degree | 1.4 | 1.4 | 1.2 | 1.4 | 1.1 | 1.3 | 1.2 | 1.4 | 1.3 | 1.2 | 1.2 |
| graduate degree | 1.2 | 1.5 | 1.2 | 1.4 | 1.2 | 1.4 | 1.3 | 1.3 | 1.2 | 1.4 | 1.5 |

**The researchers restricted the randomization.** Financial analyst, computer programmer, research scientist and doctor never appear with less than a two-year college education, because such profiles would be implausible.

Two consequences the official solution does not mention:

- **The shares change.** Low-education profiles draw from 7 jobs and high-education ones from 11, hence cells of about 2.0% and 1.3%. Each high-skill job appears on 490 to 550 profiles against 1630 to 1760 for the others.
- **Education and job are no longer independent.** The condition behind the difference-in-means estimator on slide 12 fails for exactly these two attributes. The section after solution 3 shows what that costs.

### Solution 3: the full model

```r
results <- amce(Chosen_Immigrant ~ Gender + Education + `Language Skills` +
                  Job + `Reason for Application`,
                data = df_immigration,
                cluster = TRUE,
                respondent.id = "CaseID")

plot(results,
     xlab = "Change in Pr(Immigrant Preferred for Admission to U.S.)",
     ylim = c(-.3, .3),
     breaks = c(-.2, 0, .2),
     labels = c("-.2", "0", ".2"), text.size = 13,
     plot.theme = theme_bw())
```

| Attribute | Level (vs. baseline) | AMCE | SE |
| --- | --- | --- | --- |
| Gender | male (vs. female) | −0.027 | 0.008 |
| Education | 4th grade (vs. no formal) | +0.032 | 0.015 |
| | 8th grade | +0.057 | 0.015 |
| | high school | +0.119 | 0.016 |
| | two-year college | +0.155 | 0.016 |
| | college degree | **+0.178** | 0.017 |
| | graduate degree | +0.170 | 0.016 |
| Language skills | broken English (vs. fluent) | −0.058 | 0.012 |
| | tried English but unable | −0.127 | 0.012 |
| | used interpreter | **−0.161** | 0.012 |
| Job | waiter (vs. janitor) | −0.010 | 0.017 |
| | child care provider | +0.010 | 0.017 |
| | gardener | +0.008 | 0.017 |
| | financial analyst | +0.041 | 0.027 |
| | construction worker | +0.035 | 0.017 |
| | teacher | +0.064 | 0.017 |
| | computer programmer | +0.052 | 0.026 |
| | nurse | +0.081 | 0.017 |
| | research scientist | +0.113 | 0.025 |
| | doctor | **+0.136** | 0.025 |
| Reason for application | seek better job (vs. reunite with family) | −0.041 | 0.009 |
| | escape persecution | −0.001 | 0.014 |

**The most important characteristics are education and English.** Ranking the attributes by the spread between their best and worst level, baseline included at 0:

| Attribute | Spread |
| --- | --- |
| Education | 0.178 |
| Language skills | 0.161 |
| Job | 0.145 |
| Reason for application | 0.041 |
| Gender | 0.027 |

- **Education** raises the chance of admission steadily up to a two-year college and levels off after that. A college degree is worth 18 points over no formal education.
- **Language** is the mirror image. Each step away from fluent English costs more, down to 16 points for an applicant who needed an interpreter.
- **Job** matters mostly at the top: doctor +14, research scientist +11, nurse +8. The low-skill jobs are indistinguishable from janitor.
- **Reason** and **gender** matter little. Seeking a better job costs 4 points against family reunification, being male 3.

The official solution shows the plot and gives no answer to "what are the most important characteristics".

### The restriction and the difference in means

Slide 12 says the difference in means estimates the AMCE **if all attributes are independently assigned**. Education and job are not. Three estimators side by side:

- the naive difference in means
- the additive regression above, which is what `amce` fits when it is not told about the restriction
- what `amce` estimates when it is given a `design` object recording the restriction: interact education and job, then average each conditional effect over the levels where the comparison is possible

| Level | Difference in means | Additive (course code) | Restricted design |
| --- | --- | --- | --- |
| two-year college | 0.176 | 0.155 | 0.149 |
| college degree | 0.199 | 0.178 | 0.175 |
| graduate degree | 0.192 | 0.170 | 0.179 |
| financial analyst | **0.123** | 0.041 | 0.057 |
| computer programmer | **0.137** | 0.052 | 0.073 |
| research scientist | **0.192** | 0.113 | 0.130 |
| doctor | **0.223** | 0.136 | 0.151 |

Every other level differs by less than 0.01 across the three columns.

**The difference in means is badly wrong for exactly the restricted levels.** A doctor scores 0.22 above a janitor, but a doctor always has post-secondary education and a janitor usually does not, so about 0.07 of that gap is education. The post-secondary education rows are inflated for the mirror-image reason: educated profiles can be doctors.

**The additive regression removes most of the bias,** because it holds education fixed when estimating the job effect. It still assumes the job effect is the same at every education level. The restricted estimator compares a doctor with a janitor only at the three education levels where both occur, and moves the four high-skill jobs up by 0.015 to 0.021. The attribute ranking does not change, though job draws level with language, so the course's simpler call is a fair approximation here. The naive difference in means is not.

In R, the restricted version needs a design object. `cjoint` ships one for the original nine-attribute study, so this runs on the package's own data. I could not run R where I worked, so this call is copied from the package demo with the shipped design substituted, and the numbers in this section come from the notebook:

```r
data(immigrationconjoint)
data(immigrationdesign)

amce(Chosen_Immigrant ~ Gender + Education + `Language Skills` + `Country of Origin` +
       Job + `Job Experience` + `Job Plans` + `Reason for Application` + `Prior Entry`,
     data = immigrationconjoint, cluster = TRUE, respondent.id = "CaseID",
     design = immigrationdesign)
```

It will not run on the course file, because `amce` checks that every attribute in the design object is in the data, and the course file is missing four of them.

### A second restriction the file hides

The original study had a second restriction, and the course file hides it. **"Escape persecution" was only allowed for immigrants from China, Sudan, Somalia and Iraq.** Both the design object shipped with `cjoint` and the original data confirm it: the other six countries have zero persecution profiles.

Country of origin was dropped from the course file, but its effect was not. Those four are the least favoured countries in the study. Relative to India, an additive model with country included puts Iraq at −0.11, Somalia at −0.05, Sudan at −0.04 and China at −0.02, while the other five are between 0 and +0.05. Every persecution profile therefore carries one of the four country penalties, and the course model has no way to separate the two.

| | Escape persecution vs. reunite with family | SE |
| --- | --- | --- |
| Course file, five attributes | −0.001 | 0.014 |
| Original data, all nine attributes, country restriction handled | **+0.055** | 0.017 |

**The conclusion flips.** From the course file, the reason for application looks irrelevant for refugees, p = 0.93. Compared like with like, an applicant fleeing persecution is 5.5 points **more** likely to be admitted, clearly significant.

The general rule: leaving an attribute out of the model is harmless only if it was randomized independently of the attributes you keep. Country of origin was not, so dropping it reintroduced exactly the confounding the experiment was designed to remove.
