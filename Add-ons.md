# Add-ons

An **add-on pack** is a folder of extra modules that sits apart from the core modules. Loading a pack adds its modules to the toolbar; removing it takes them away again. Core modules are always there and a pack can't replace one.

> **Packs are Python code** and run with your own permissions, like any program. Only load packs from sources you trust.

## Loading and removing packs

Open **Settings > Add-ons**.

- **Add pack...**: choose the pack's folder anywhere on your computer (unzip it first if it came as a `.zip`). The folder is copied into Coefflow's `addons/` folder, so the original can be moved or deleted afterwards. If a pack with the same folder name is already loaded you are asked whether to replace it. Its modules are checked as it's added, and any that fail are listed.
- **Remove** a pack: its copy in `addons/` is deleted and its modules leave the toolbar. Its modules already on the canvas keep working until the workflow is opened again; after that, workflows using them need the pack again to run.
- Each pack is listed with its name and version.

Every pack in `addons/` is loaded when the app starts and again whenever one is added or removed. Its modules are imported when they're first needed: on the start screen's loading bar with **Load all modules** on, or when you first place one. If a pack or one of its modules fails to load, a message lists the problem and the rest still load.

Coefflow comes with seven packs already loaded: Causal, Descriptives, Distributions, Graphs+, Ordered, Psych and Tables. They are part of Coefflow's download, so updating Coefflow keeps them up to date too. Packs you add yourself are never touched by an update.

Removing one of the seven deletes it from `addons/`, and Coefflow has no other copy to restore it from. To get it back, download Coefflow again with **Code > Download ZIP**, unzip it somewhere else, and use **Add pack...** on the pack's folder inside that copy's `addons/` folder.

## Where the modules appear

Each pack names the toolbar tabs its modules go on. If the tab already exists (for example **Graph**), the pack's modules are added to its end; otherwise a new tab is made.

## All add-on modules

| Module | Pack | Tab | In | Out | Summary |
|---|---|---|---|---|---|
| [IV 2SLS](Causal#iv-2sls) | Causal | Causal | 1 | 3 | Instrumental variables by two stage least squares, with weak-instrument, overidentification and endogeneity tests |
| [RDD](Causal#rdd) | Causal | Causal | 1 | 3 | Sharp or fuzzy regression discontinuity with bandwidth choice and design checks |
| [DiD](Causal#did) | Causal | Causal | 1 | 3 | Difference in differences: 2x2, two-way fixed effects or event study |
| [Summary Stats](Descriptives#summary-stats) | Descriptives | Describe | 1 | 1 | Count, mean, sd, min, quartiles and max of each numeric column |
| [Pearson](Descriptives#pearson) | Descriptives | Describe | 1 | 1 | Correlation matrix of the numeric columns |
| [Normal](Distributions#normal) | Distributions | Continuous | 0 | 1 | Bell curve set by mean and sd |
| [Student t](Distributions#student-t) | Distributions | Continuous | 0 | 1 | t distribution set by df |
| [Chi-Square](Distributions#chi-square) | Distributions | Continuous | 0 | 1 | Chi-square set by df |
| [F](Distributions#f) | Distributions | Continuous | 0 | 1 | F set by df1 and df2 |
| [Exponential](Distributions#exponential) | Distributions | Continuous | 0 | 1 | Waiting times at a steady rate |
| [Uniform](Distributions#uniform) | Distributions | Continuous | 0 | 1 | Every value between low and high equally likely |
| [Lognormal](Distributions#lognormal) | Distributions | Continuous | 0 | 1 | Positive, right-skewed values whose log is normal |
| [Gamma](Distributions#gamma) | Distributions | Continuous | 0 | 1 | Flexible positive distribution set by shape and scale |
| [Beta](Distributions#beta) | Distributions | Continuous | 0 | 1 | Values between 0 and 1, such as shares |
| [Binomial](Distributions#binomial) | Distributions | Discrete | 0 | 1 | Successes in n trials |
| [Poisson](Distributions#poisson) | Distributions | Discrete | 0 | 1 | Counts of events at a steady rate |
| [Bernoulli](Distributions#bernoulli) | Distributions | Discrete | 0 | 1 | A single 0/1 trial |
| [Geometric](Distributions#geometric) | Distributions | Discrete | 0 | 1 | Trials until the first success |
| [Neg Binomial](Distributions#neg-binomial) | Distributions | Discrete | 0 | 1 | Overdispersed counts (NB2) |
| [Hypergeometric](Distributions#hypergeometric) | Distributions | Discrete | 0 | 1 | Successes drawn without replacement |
| [Pie Chart](Graphs-Plus#pie-chart) | Graphs+ | Graph | 1 | 1 | Each category's share of the whole |
| [Histogram](Graphs-Plus#histogram) | Graphs+ | Graph | 1 | 1 | Binned counts of a numeric column, with a normal curve |
| [Box Plot](Graphs-Plus#box-plot) | Graphs+ | Graph | 1 | 1 | Spread and outliers of a numeric column, by group |
| [Ologit](Ordered#ologit) | Ordered | Ordered | 1 | 3 | Ordered logistic regression |
| [Oprobit](Ordered#oprobit) | Ordered | Ordered | 1 | 3 | Ordered probit regression |
| [Brant Test](Ordered#brant-test) | Ordered | Ordered | 1 | 2 | Test of the proportional odds assumption |
| [Lipsitz Test](Ordered#lipsitz-test) | Ordered | Ordered | 1 | 2 | Goodness of fit for an ordered model |
| [Ordinal Assoc](Ordered#ordinal-assoc) | Ordered | Ordered | 1 | 1 | Gamma, tau-b, Somers' D and Spearman's rho |
| [T-Test](Psych#t-test) | Psych | Psych | 1 | 1 | Compare two means: groups, paired or one sample |
| [ANOVA](Psych#anova) | Psych | Psych | 1 | 2 | Between-subjects ANOVA and ANCOVA with effect sizes |
| [RM ANOVA](Psych#rm-anova) | Psych | Psych | 1 | 2 | One-way repeated measures ANOVA with sphericity corrections |
| [Post Hoc](Psych#post-hoc) | Psych | Psych | 1 | 1 | Every pair of groups compared after an ANOVA |
| [Rank Tests](Psych#rank-tests) | Psych | Psych | 1 | 2 | Mann-Whitney, Kruskal-Wallis, Wilcoxon and Friedman tests |
| [Crosstab](Psych#crosstab) | Psych | Psych | 1 | 2 | Cross table with chi-square and Cramer's V |
| [Correlations](Psych#correlations) | Psych | Psych | 1 | 2 | Pearson, Spearman or Kendall, with partial correlations |
| [Normality](Psych#normality) | Psych | Psych | 1 | 1 | Skewness, kurtosis and Shapiro-Wilk |
| [Cronbach Alpha](Psych#cronbach-alpha) | Psych | Psych | 1 | 2 | Internal consistency of a scale |
| [Scale Score](Psych#scale-score) | Psych | Psych | 1 | 1 | Each person's mean or sum on a scale |
| [EFA](Psych#efa) | Psych | Psych | 1 | 3 | Exploratory factor analysis with parallel analysis |
| [Mediation](Psych#mediation) | Psych | Psych | 1 | 1 | Indirect effect with a bootstrap interval |
| [Means Plot](Psych#means-plot) | Psych | Psych | 1 | 1 | Group means with error bars |
| [Reg Table](Tables#reg-table) | Tables | Tables | 1+ | 1 | Regressions side by side, journal style, exported to Excel or LaTeX |

**1+** means the module grows a new input each time you connect one.

## Making and sharing your own

See [[Writing an Add-on]]. Add-on packs you write can be licensed however you like, including privately, under Coefflow's add-on exception.
