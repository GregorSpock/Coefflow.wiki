# Distributions

**Pack:** Distributions · **Version:** 1.0.0 · **Toolbar tabs:** Continuous, Discrete

Fifteen probability distributions. Each gives probabilities and quantiles, a table of the distribution, or random draws from it. They have **no inputs**: drop one on the canvas, type its settings, and use its output like any other table.

## How every distribution works

All fifteen modules share one panel and one output.

### Ports

| Port | Name | Contents |
|---|---|---|
| Out 1 | Distribution | **Table** mode: for a continuous distribution `x`, `density` and `cdf` at 201 evenly spaced points across the likely values; for a discrete one `k`, `probability` (P(X = k)) and `cdf` (P(X <= k)) for each likely k. **Sample** mode: one column of random draws, named after the distribution (e.g. `student_t`) |

### Panel

| Control | Options | Default |
|---|---|---|
| Mode | **Table** (probabilities) / **Sample** (random draws) | Table |
| View | **Chart** / **Data** (only changes what the panel shows) | Chart |
| Set box | The parameters plus the extra settings below, as `name = value, ...` | The distribution's defaults |

### Extra settings in the Set box

| Setting | Meaning |
|---|---|
| `x = value` | Gives P(X <= x) and P(X > x) for a continuous distribution, or P(X = x), P(X <= x) and P(X >= x) for a discrete one, and how many sd x is from the mean. The chart shades the area up to x |
| `q = probability` | Gives the value below which that share falls (the quantile). For a discrete distribution, the smallest k with P(X <= k) >= q |
| `size = n` | How many draws Sample makes (default 100, at most 1,000,000) |
| `seed = n` | A whole number that makes Sample draw the same values every run |

Parameter names are case-insensitive and most have **aliases** (e.g. `mu` for `mean`). The panel always shows the mean and sd, and the note explains any setting it can't use.

### Common uses

| Task | Set box |
|---|---|
| Two-sided 5% critical value of a t test with 30 df | Student t: `df = 30, q = 0.975` |
| p value of a chi-square statistic of 7.8 with 2 df | Chi-Square: `df = 2, x = 7.8` (read P(X > x)) |
| 5% critical value of an F(2, 100) | F: `df1 = 2, df2 = 100, q = 0.95` |
| A reproducible random 0/1 treatment for 500 rows | Bernoulli, Sample mode: `p = 0.5, size = 500, seed = 1` |
| Simulated incomes | Lognormal, Sample mode: `mu = 10, sigma = 0.8, size = 1000` |

Sample output can be joined to other data or fed to [Histogram](Graphs-Plus#histogram) or [Summary Stats](Descriptives#summary-stats).

---

## Continuous distributions

| Module | Parameters (default) | Aliases | Rules | Sample column |
|---|---|---|---|---|
| [Normal](#normal) | `mean` (0), `sd` (1) | mean: mu · sd: sigma | sd > 0 | `normal` |
| [Student t](#student-t) | `df` (5) | nu, degrees | df > 0 | `student_t` |
| [Chi-Square](#chi-square) | `df` (3) | k, degrees | df > 0 | `chi_square` |
| [F](#f) | `df1` (3), `df2` (30) | d1, d2 | both > 0 | `f` |
| [Exponential](#exponential) | `rate` (1) | lambda, lam, λ | rate > 0 | `exponential` |
| [Uniform](#uniform) | `low` (0), `high` (1) | low: min, a · high: max, b | low < high | `uniform` |
| [Lognormal](#lognormal) | `mu` (0), `sigma` (1) | | sigma > 0, -700 <= mu <= 700 | `lognormal` |
| [Gamma](#gamma) | `shape` (2), `scale` (1) | shape: k, alpha · scale: theta | both > 0 | `gamma` |
| [Beta](#beta) | `a` (2), `b` (5) | a: alpha · b: beta | both > 0 | `beta` |

### Normal

The bell curve, set by its mean and standard deviation. `q = 0.975` with the defaults gives 1.96.

### Student t

A bell curve with heavier tails than the normal, set by its degrees of freedom. It is the distribution of a regression coefficient's t statistic, with df = observations minus coefficients; the more df, the closer it is to the standard normal. With 1 df it has no mean, and with 2 or fewer its sd is infinite. `df = 30, q = 0.975` gives 2.04.

### Chi-Square

The sum of df squared standard normals; only positive values. The distribution of many test statistics (Breusch-Pagan, likelihood ratio, Brant, Lipsitz), with df the number of restrictions. Use `x =` a statistic to get its p value, P(X > x).

### F

The ratio of two chi-squares each divided by its df: df1 the numerator (restrictions) and df2 the denominator (observations minus coefficients). The distribution of the F test that several coefficients are all zero.

### Exponential

The waiting time between events that happen at a steady rate. Its mean is 1 / rate, and it has no memory: having waited already doesn't change how much longer the wait will be.

### Uniform

Every value between low and high equally likely. Sample draws are handy for random assignment: a draw below 0.5 puts a row in one group.

### Lognormal

A variable whose log is normal, with mu and sigma the mean and sd of the log. Positive with a long right tail, like incomes, prices and firm sizes. `q = 0.5` gives the median, e to the power mu.

### Gamma

A flexible distribution of positive values with mean shape x scale. A whole number shape is the waiting time until that many events at rate 1 / scale; shape 1 is the exponential.

### Beta

Values between 0 and 1, such as shares and rates, with mean a / (a + b). `a = b = 1` is the uniform, and the larger a and b the more it bunches around its mean.

---

## Discrete distributions

| Module | Parameters (default) | Aliases | Rules | Sample column |
|---|---|---|---|---|
| [Binomial](#binomial) | `n` (10), `p` (0.5) | n: trials | 0 <= p <= 1 | `binomial` |
| [Poisson](#poisson) | `lambda` (3) | lam, mean, rate, λ | lambda > 0 | `poisson` |
| [Bernoulli](#bernoulli) | `p` (0.5) | | 0 <= p <= 1 | `bernoulli` |
| [Geometric](#geometric) | `p` (0.3) | | 0 < p < 1 | `geometric` |
| [Neg Binomial](#neg-binomial) | `mean` (3), `alpha` (0.5) | mean: mu · alpha: dispersion | both > 0 | `neg_binomial` |
| [Hypergeometric](#hypergeometric) | `population` (50), `successes` (10), `draws` (5) | population: pop, total · successes: good · draws: n, sample | whole numbers; successes and draws <= population | `hypergeometric` |

For discrete distributions `x` must be a whole number, and the chart highlights the bars up to x.

### Binomial

The number of successes in n independent trials that each succeed with probability p, such as heads in 10 coin flips.

### Poisson

The number of events in a fixed stretch of time or space when they happen independently at a steady rate, such as patents filed by a firm in a year. Its variance equals its mean, so data with a variance well above its mean is **overdispersed**: see Neg Binomial.

### Bernoulli

A single trial: 1 with probability p, else 0. The binomial with n = 1, and the distribution of the Y in a logit or probit. Sample mode makes a quick random treatment dummy.

### Geometric

The number of trials up to and including the first success, such as job applications until the first offer. Values start at 1 and the mean is 1 / p.

### Neg Binomial

Counts like the Poisson's but more spread out. Variance = mean + alpha x mean²; alpha near 0 gives back the Poisson. This is the **NB2** form used in negative binomial regression.

### Hypergeometric

Successes when drawing without putting back, such as how many of 5 firms picked from 50 are exporters when 10 of the 50 are. Unlike the binomial, each draw changes the chances for the next.
