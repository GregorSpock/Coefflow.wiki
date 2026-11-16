# Psych

**Pack:** Psych · **Version:** 0.1.0 · **Toolbar tab:** Psych

The tests and scale tools psychologists use most: t-tests, ANOVA, post hoc and rank tests, correlations, reliability, scale scores, factor analysis and mediation. Results come with effect sizes, and a note that writes each result the way a results section would. The pack's `sample_data/` folder has `psych_survey.csv`, a made-up survey of 180 people to try every module on.

| Module | Use it to |
|---|---|
| [T-Test](#t-test) | Compare two means: two groups, two measures of the same people, or one mean against a value |
| [ANOVA](#anova) | Compare the means of three or more groups, with up to three factors and covariates |
| [RM ANOVA](#rm-anova) | Compare three or more conditions measured on the same people |
| [Post Hoc](#post-hoc) | Find which pairs of groups differ after an ANOVA |
| [Rank Tests](#rank-tests) | Compare groups or measures when the outcome is ordinal or far from normal |
| [Crosstab](#crosstab) | Cross-tabulate two category fields and test whether they are related |
| [Correlations](#correlations) | Correlate every pair of variables, with p values and partial correlations |
| [Normality](#normality) | Check whether variables are normally distributed |
| [Cronbach Alpha](#cronbach-alpha) | Measure how well a scale's items hang together |
| [Scale Score](#scale-score) | Add each person's score on a scale as a new field |
| [EFA](#efa) | Find the factors behind a set of items |
| [Mediation](#mediation) | Test whether X affects Y through a mediator |
| [Means Plot](#means-plot) | Chart the mean of an outcome by group, with error bars |

---

## T-Test

Compares means. Test sets which kind: Groups compares two separate groups, Paired compares two measures of the same people, and 1 sample compares a mean with a value you type.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with the numeric variables to test, and a column naming two groups for a Groups test |
| Out 1 | Test | One row per test with the means, their difference and its confidence interval, t, df, p_value and Cohen's d |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (any) the variables to test and **G** the field naming two groups; for Paired, **1st** and **2nd** | none |
| Test | Click to step through the choices | Groups |
| Welch | Click to step through the choices | On |

### How it works and reading the results

For Groups, click Y on one or more numeric variables and G on the column naming the two groups. Welch is on by default: it doesn't assume the groups vary by the same amount, and is safe to leave on. Turn it off for Student's t-test. For Paired, click 1st and 2nd on the two measures, such as before and after.

The output gives the means, their difference with its 95% confidence interval, t, df, the p value and Cohen's d (with Hedges' g and Levene's test for Groups). The note writes the result the way a results section would. As a rule of thumb d of 0.2 is small, 0.5 medium and 0.8 large.

---

## ANOVA

A between-subjects analysis of variance: tests whether the mean of a numeric outcome (Y) differs between the groups named by one to three factors (F). With two or more factors, Interact adds their interactions. Numeric covariates (C) make it an ANCOVA.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric outcome (Y), one to three columns naming groups (F) and, for an ANCOVA, numeric covariates (C) |
| Out 1 | ANOVA | One row per effect with its sum of squares, df, F, p_value, eta squared, partial eta squared and omega squared |
| Out 2 | Means | The count, mean, standard deviation and confidence interval of Y in each group or combination of groups |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one) the outcome, **F** (one to three) the factors, **C** (any) covariates | none |
| Interact | Click to step through the choices | On |
| SS | Click to step through the choices | Type 3 |
| Show | Click to step through the choices | ANOVA |

### How it works and reading the results

Out 1 has one row per effect with its sum of squares, df, F and p value, and three effect sizes: eta squared (the share of all the variation), partial eta squared (the share once the other effects are set aside) and omega squared (a less optimistic estimate). The note reports each effect and Levene's test of equal variances. Out 2 has the mean of each group; Show switches the panel between the two.

SS chooses the sums of squares. Type 3, as in SPSS, tests each effect after all the others, and is the usual choice with an interaction. Type 2 is better when there is no interaction. With equal group sizes they agree.

A significant factor with three or more groups says that some groups differ, not which: follow it with Post Hoc.

---

## RM ANOVA

A one-way repeated measures analysis of variance: tests whether the mean differs between three or more conditions or time points measured on the same people. The data needs one row per person and one column per condition. Click W on each condition's column, in order.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with one row per person and a numeric column for each condition or time point (W) |
| Out 1 | ANOVA | The effect of the conditions with F, df and p_value as they are and with the Greenhouse-Geisser and Huynh-Feldt corrections, and its effect sizes |
| Out 2 | Means | The count, mean, standard deviation and confidence interval of each condition |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **W** (three or more) each condition's column, in order | none |
| Show | Click to step through the choices | ANOVA |

### How it works and reading the results

Repeated measures assume sphericity: that the differences between every pair of conditions vary by the same amount. Mauchly's test checks it, and the note says which row of the table to report. When it fails, the Greenhouse-Geisser and Huynh-Feldt rows shrink the degrees of freedom to make up for it.

Out 2 has the mean of each condition. Only people with every condition are used.

---

## Post Hoc

Compares every pair of groups after an ANOVA, to see which ones differ. Click Y on the outcome and G on the column naming the groups.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric outcome (Y) and a column naming three or more groups (G) |
| Out 1 | Comparisons | One row per pair of groups with the difference in their means, t, the p_value corrected for the number of pairs, its confidence interval and Cohen's d |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** (one) the outcome, **G** (one) the field naming the groups | none |
| Adj | Click to step through the choices | Tukey |

### How it works and reading the results

Adj sets how the p values are corrected for the number of pairs. Tukey's HSD is the usual choice. Games-Howell (G-Howell) doesn't assume the groups vary by the same amount, so use it if Levene's test in ANOVA was significant. Bonferroni multiplies each p value by the number of pairs, and Holm is a less strict version of it.

Each row gives a pair's difference in means, the corrected p value and confidence interval, and Cohen's d.

---

## Rank Tests

Tests for outcomes that are ordinal or far from normal, which compare ranks rather than means. Design sets the layout of the data, and the test follows from it.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric or ordinal outcome (Y) and a column naming groups (G), or a column for each of two or more repeated measures (W) |
| Out 1 | Test | The test used with its statistic, df, z, p_value and an effect size |
| Out 2 | Ranks | The count, median and mean rank of each group or measure |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | Groups: **Y** and **G**. Repeated: **W** on two or more measures | none |
| Design | Click to step through the choices | Groups |
| Show | Click to step through the choices | Test |

### How it works and reading the results

Groups takes an outcome (Y) and a column naming the groups (G): two groups get the Mann-Whitney U test and three or more the Kruskal-Wallis test. Repeated takes two or more measures of the same people (W), one column each: two get the Wilcoxon signed-rank test and three or more the Friedman test.

Out 1 has the statistic, p value and an effect size: the rank-biserial correlation (-1 to 1) for two groups or measures, epsilon squared for Kruskal-Wallis and Kendall's W for Friedman (both 0 to 1). Out 2 has the median and mean rank of each group or measure.

---

## Crosstab

Cross-tabulates two columns of categories and tests whether they are related, with the chi-square test of independence. Click R on the column for the table's rows and C on the one for its columns.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with two columns of categories, one for the rows (R) and one for the columns (C) of the cross table |
| Out 1 | Test | The chi-square test of independence with its df and p_value, Cramer's V, and for a 2 x 2 table the continuity-corrected and Fisher's exact p values and the odds ratio |
| Out 2 | Cells | One row per cell with its observed and expected count, row and column percentages and adjusted residual |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **R** the field for the table's rows, **C** the one for its columns | none |
| Show | Click to step through the choices | Test |

### How it works and reading the results

Out 1 has chi-square with its df and p value, and Cramer's V, which measures the strength of the relationship from 0 to 1. For a 2 x 2 table it adds the continuity-corrected and Fisher's exact p values and the odds ratio. The note warns when too many cells expect fewer than 5 rows for the chi-square p value to be trusted.

Out 2 has one row per cell with its observed and expected count, percentages and adjusted residual. A residual beyond about 2 either way marks a cell with more or fewer rows than independence would give. Show switches the panel between the two.

---

## Correlations

Correlates every pair of the chosen numeric variables (V), with p values and confidence intervals. Type chooses Pearson's r for straight-line relationships, Spearman's rho for ranks, or Kendall's tau for ranks with many ties.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with two or more numeric variables (V), and optionally numeric variables to control for (C) |
| Out 1 | Pairs | One row per pair of variables with the correlation r, its p_value and confidence interval, and the number of rows used |
| Out 2 | Matrix | The correlations as a square table |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **V** (two or more) the variables, **C** (any) variables to control for | none |
| Type | Click to step through the choices | Pearson |
| Show | Click to step through the choices | Pairs |

### How it works and reading the results

Click C on variables to control for and the results become partial correlations: how two variables relate once the controls are held constant (Pearson and Spearman only).

Out 1 has one row per pair and Out 2 the square matrix. Each pair uses the rows that have both variables. The p values are not corrected for the number of pairs.

---

## Normality

Checks whether numeric variables (V) are normally distributed, as many tests assume. Each gets its skewness and kurtosis, both 0 for a normal distribution, with z scores, and the Shapiro-Wilk test: a p value below 0.05 means the variable departs from normal.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with the numeric variables to check (V), and optionally a column naming groups to check them within (G) |
| Out 1 | Checks | One row per variable, or per variable and group, with its skewness and kurtosis, their z scores, and the Shapiro-Wilk test |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **V** (any) the variables, **G** (optional) a field naming groups | none |

### How it works and reading the results

Click G on a column naming groups to check each variable within each group, which is what t-tests and ANOVA actually assume. Levene's test of whether the groups vary by the same amount is then added to the note.

With large samples the test flags departures too small to matter, so look at a Histogram as well.

---

## Cronbach Alpha

Measures the internal consistency of a scale: how well its items hang together. Click Item on each item, and Rev on those worded in the opposite direction, which are reversed before anything is worked out.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with one row per person and a numeric column for each item of the scale |
| Out 1 | Reliability | Cronbach's alpha with its confidence interval, the standardised alpha, the mean correlation between items and the scale's mean and standard deviation |
| Out 2 | Items | Each item's mean and standard deviation, its correlation with the rest of the scale, and what alpha would be without it |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Item** on each item, **Rev** on those worded in the opposite direction | none |
| Show | Click to step through the choices | Scale |

### How it works and reading the results

Out 1 has Cronbach's alpha with its 95% confidence interval, the standardised alpha and the mean correlation between items. As a rule of thumb, 0.7 or more is acceptable, 0.8 good and 0.9 excellent. Out 2 has each item's correlation with the rest of the scale and what alpha would be without it; the note points out items that run against the scale or weaken it.

A reversed answer becomes the lowest plus the highest answer given to any item, minus itself, so every item should use the same answer scale. Only people who answered every item are used.

---

## Scale Score

Adds each person's score on a scale as a new field: the Mean or the Sum of their answers to its items. Click Item on each item and Rev on those worded in the opposite direction, and type a name for the new field.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with one row per person and a numeric column for each item of the scale |
| Out 1 | Data | The same table with a new field holding each person's scale score |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Item** on each item, **Rev** on those worded in the opposite direction | none |
| Score | Click to step through the choices | Mean |
| New field | Type in the box |  |

### How it works and reading the results

Reversed items are turned round first, as in Cronbach Alpha. Someone who skipped items is scored on the ones they answered, provided they answered at least half; a Sum is then scaled up so it compares with other people's.

---

## EFA

Exploratory factor analysis: finds the small number of underlying factors behind a set of variables or questionnaire items (V), by principal axis factoring.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with one row per person and three or more numeric variables or items (V) |
| Out 1 | Loadings | Each variable's loading on each factor, with its communality (the share of its variance the factors explain) and uniqueness |
| Out 2 | Variance | The variance each factor explains after rotation, as a sum of squared loadings and as a share of the total |
| Out 3 | Eigenvalues | The eigenvalues of the correlation matrix beside those expected from random data, which decide how many factors to keep |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **V** (three or more) the variables or items | none |
| Factors | Click to step through the choices | Auto |
| Rotate | Click to step through the choices | Varimax |
| Show | Click to step through the choices | Loadings |

### How it works and reading the results

Factors sets how many to extract. Auto uses parallel analysis, keeping the factors whose eigenvalues beat those of random data. Rotate turns the factors to make them easier to read: Varimax keeps them uncorrelated, Oblimin and Promax let them correlate, which is often more realistic for psychological traits.

Out 1 has each variable's loading on each factor, and its communality. Loadings of 0.4 or more either way are usually read as the variable belonging to the factor. Out 2 has the variance each factor explains and Out 3 the eigenvalues beside those of random data; Show switches between them. The note gives the KMO measure (0.6 or more is adequate) and Bartlett's test, which should be significant.

---

## Mediation

Tests whether a predictor (X) affects an outcome (Y) through a mediator (M), with optional covariates (C). All must be numeric.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric predictor (X), mediator (M) and outcome (Y), and optionally numeric covariates (C) |
| Out 1 | Paths | One row for each path (a, b, the total effect c and the direct effect c') and for the indirect effect a x b, with its estimate, standard error, p_value and confidence interval |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **X** the predictor, **M** the mediator, **Y** the outcome, **C** (any) covariates | none |

### How it works and reading the results

Path a is the effect of X on M, and b the effect of M on Y with X held constant. Their product is the indirect effect: the part of X's total effect (c) that goes through M. What is left is the direct effect (c').

The indirect effect's confidence interval comes from 5,000 bootstrap resamples. If it excludes zero there is evidence of mediation. The results are the same every run.

---

## Means Plot

Draws the mean of a numeric outcome (Y) for each group (G), with error bars. Click By on a second grouping column to split each group, which shows whether two factors interact: lines that aren't parallel suggest they do.

### Ports

| Port | Name | Contents |
|---|---|---|
| In 1 | Data | A table with a numeric outcome (Y), a column naming groups for the horizontal axis (G) and optionally a second one to split each group by (By) |
| Out 1 | Means | The count, mean, standard deviation, standard error and confidence interval of Y in each group |

### Settings

| Setting | Options | Default |
|---|---|---|
| Roles | **Y** the outcome, **G** the groups along the axis, **By** (optional) a second grouping | none |
| Style | Click to step through the choices | Bars |
| Error | Click to step through the choices | 95% CI |

### How it works and reading the results

Style switches between bars and points joined by lines. Error sets what the error bars show: the 95% confidence interval, one standard error or one standard deviation.

Like every chart, it has a Settings button to change its title, labels, scale and colours, and Export PNG to save it as a picture. The output has the numbers behind the chart.

---

## See also

[[Descriptives]] · [[Ordered]] · [Histogram](Graphs-Plus#histogram) · [[Add-ons]]
