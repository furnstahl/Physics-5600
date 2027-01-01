# Galton Board Laboratory — User Manual

**Physics 5600: Thermal Physics**  
**Student handout** • Companion to `plinko.html` (revised December 2026, version 2)

## 1. Purpose

A Galton board is a model of independent binary choices. Every ball encounters $n$ rows. At each row it turns right with probability $p$ and left with probability $1-p$. The final number of right turns $K$ specifies its bin.

In this lab you will explore binomial probabilities, fluctuations and sampling, the central limit theorem, random walks, entropy, and canonical equilibrium for a collection of two-state degrees of freedom.

## 2. Getting started

Open the supplied HTML file in a browser. All sampling and plotting occur locally, without additional software. Start with **Reset all**, then select 12 rows, $p=0.50$, and a batch of 10 balls. Select **Drop balls** and watch the histogram update as balls reach the bottom.

### Board controls

| Control | Function |
|---|---|
| Rows | Numeric input allows 1–1000 rows. The animated-board slider supports 1–26 rows. Above 26, use direct sampling without board animation. |
| Right-turn probability | Slider or precise numeric input for $0\le p\le1$. |
| Batch / Drop balls | Draw 1, 10, 100, 1000, 10,000 or 100,000 independent outcomes. Completed outcomes accumulate until the sample is cleared or parameters change. |
| Trace one ball | Draw one random ball, record its endpoint in the sample, and display its L/R sequence. |
| Pause / Resume | Suspend or continue the active batch; does not discard pending outcomes. |
| Cancel batch | Stop the run and discard its uncollected, pre-sampled outcomes. Landed outcomes remain recorded. |
| Clear data / Reset all | Clear the active sample, or restore the lab's starting settings and data. Save/export important runs first. |
| Animate / Speed | Show representative trajectories and adjust their animation speed. At most 100 trajectories are animated for a large batch; a landing can add a group of independent ball outcomes. |
| Side-by-side on wide screens | Arrange board and distribution together; uncheck to stack. |
| Save previous sample on parameter change | Preserve an existing sample when changing $n$ or $p$, subject to the five-saved-distribution limit. |

The simulation samples the exact binomial distribution (to numerical precision), then generates illustrative paths consistent with outcomes. It is not a model of collisions with real pegs. Changing animation speed does not change the sampling law. A conditional path chosen in the multiplicity panel illustrates a microstate without increasing the random-sample size.

### Distribution graph

| Setting | Meaning |
|---|---|
| Right turns, $k$ | Number of right turns; discrete support $0,\ldots,n$. |
| Fraction, $k/n$ | Fraction of choices that went right. |
| Standardized, $z$ | $(k-np)/\sqrt{np(1-p)}$, defined when variance is nonzero. |
| Walk position, $X$ | $2k-n$ for steps of ±1. |
| Relative frequency | Count in each bin divided by completed sample size $N$. |
| Count | Actual number of collected balls; exact-model overlay is an expected count. |
| Probability density | Divide probability mass by the coordinate's bin spacing, useful when comparing rescaled distributions. |
| Log y | Resolve low-probability tails; zero probabilities cannot be plotted on a logarithm. |
| Exact binomial | The model, independent of sample size. |
| Gaussian | Continuous normal approximation, scaled to the display. |
| Integrated Gaussian bins | Normal probability integrated across a bin's boundaries (continuity correction). |
| Poisson | Rare-right-turn approximation with mean $np$. |
| Mean and ±SD | Show model/sample statistics on the distribution. |
| Expected ±1 SD | Marginal fluctuation of the bin counts, in the selected units, not an error in the exact probability. |

Under **Axis limits and comparison curves**, apply explicit limits, use **Fit curves** or **Auto-fit**, save a distribution, restore a saved sample, or remove saved data. Compare distributions on the same physical axis and vertical representation. The standardized axis is ill-defined for $p=0$ or 1.

### Additional panels

Expand these sections as needed:

- **Statistical fluctuations and convergence**: goodness-of-fit statistic and pooled p-value, running mean, and independent repeated experiments. For repeated experiments, set balls per experiment and number of experiments, then **Run experiments**. This does not add balls to the board sample.
- **Microstates, multiplicity, and entropy**: select a macrostate $k$, inspect paths, use **Most probable bin**, and plot entropy, log multiplicity or log macrostate probability. Enable the Stirling approximation.
- **Canonical two-state system**: choose $\beta\Delta\epsilon$ and apply it as the right-turn probability. Inspect multiplicity, Boltzmann and combined weights; log weights are shifted for shape comparisons.
- **Random walks, drift, and diffusion**: choose ensemble size and **Generate walks**. Compare trajectories and mean/variance versus step number.
- **Thermodynamic limit and Gaussian scaling**: enter comparison row counts, then **Update scaling plots**.
- **Numerical distribution and CSV export**: inspect the bins and export the current physical distribution, all displayed comparisons, or the running mean. Other panels export their own data.
- **Reproducibility and settings**: set seed and clear sample, or generate a new seed. The same fixed seed and same completed sampling sequence reproduce results; repeated experiments and walks have separate streams. Settings links restore controls, not sample counts or saved curves.

## 3. Physics reference

Let $R_i\in\{0,1\}$ indicate a right turn at row $i$. Each $R_i$ is Bernoulli with probability $p$.

$$
K=\sum_{i=1}^n R_i,\qquad
q_k=P(K=k)=\binom nk p^k(1-p)^{n-k}.
$$

Here $n$ is the number of rows (degrees of freedom); $N$ is the number of **balls** sampled. Do not confuse them. One complete L/R sequence is a microstate; $k$ labels a macrostate.

$$
\langle K\rangle=np,\quad \operatorname{Var}K=np(1-p),
\quad \Omega(n,k)=\binom nk,\quad S(k)=k_B\ln\Omega(n,k).
$$

For $N$ independent balls, the mean of the sampled $K$ values has standard deviation $\sigma_K/\sqrt N$. An individual bin count $C_k$ has mean $Nq_k$ and variance $Nq_k(1-q_k)$. The vector of all counts is multinomial.

For a walk after $r$ rows, $X_r=2K_r-r$. For canonical two-state systems with energies $\epsilon_L$ and $\epsilon_R$, define $\Delta\epsilon=\epsilon_R-\epsilon_L$ and $\beta=1/(k_BT)$.

## 4. Guided investigations for thermal physics

### GB1. Microstates, macrostates, and multiplicity

Set $n=4,p=0.5$. Expand the microstates panel. Select each macrostate and enumerate all of its L/R sequences (for example, LLRR is one sequence with $k=2$).

| $k$ | List of paths | $\Omega(4,k)$ | $P(k)$ at $p=0.5$ | $P(k)$ at $p=0.25$ |
|---|---|---:|---:|---:|
| 0 | | | | |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |

Explain why the central macrostate is most probable at $p=0.5$. Change to $p=0.25$. Does multiplicity change? Is the central macrostate still most probable? Trace a conditional path and explain its distinction from a random ball.

### GB2. Sampling and fluctuations

Set $n=12,p=0.5$ (or another stated choice). Enable **Expected ±1 SD** and the exact binomial; use count or relative-frequency view. Compare independent runs of 100, 1000 and 10,000 balls by clearing between them, or record the actual cumulative $N$ if adding progressively. For an occupied central bin and a tail bin, record the count, expected count, and expected fluctuation scale.

| $N$ | $k$ | Observed $C_k$ | Expected $Nq_k$ | Fractional difference $(C_k-Nq_k)/(Nq_k)$ |
|---:|---:|---:|---:|---:|
| | | | | |

What happens to typical fractional deviations as sample size rises? Must the deviation decrease monotonically in every run? Explain anticorrelation between distinct bin counts. Interpret the goodness-of-fit p-value only when $n,p$ are fixed in advance and expected counts are adequately pooled.

### GB3. Law of large numbers and central limit theorem

At $n=12,p=0.5$, inspect **Running sample mean** and its model $\pm\sigma_K/\sqrt N$ band. Run 300–1000 independent experiments with 10 balls per experiment, then 1000 per experiment. Record the measured width of the means and compare it with the width of the individual-ball distribution. Explain what each of the two limit theorems says. Is the shaded band a simultaneous confidence band for all points?

### GB4. Gaussian approximation and tails

For $p=0.5$, compare $n=4,12,100$. Turn on Gaussian and integrated Gaussian bins; log y is useful for tails. At large $n$ turn off animation. Then choose $n=100,p=0.02$ and turn on Poisson. Compare central bins, tails and support. Which approximation is best in which regime? Explain why an approximation can predict positive probability outside the exact support.

### GB5. Diffusion and drift

Open **Random walks, drift, and diffusion**. Set $n=40$ and choose an ensemble size of 500 or more. Generate walks first at $p=0.5$, then $p=0.6$. Record mean position and sample variance near steps $r=10,20,40$. Compare to predictions for $X_r$. Explain the difference between drift of the center and spread around the center.

### GB6. Thermodynamic limit

Compare $n=10,40,100,1000$, holding $p=0.5$. Disable animation; save representative distributions or use **Update scaling plots**. Use $k$, $k/n$, then standardized $z$ and probability-density view. Record theoretical absolute and relative widths. Explain why one grows and the other shrinks. What is held fixed in this limit? How does it differ from increasing the number of balls $N$?

### GB7. Entropy and canonical weights

In **Microstates, multiplicity, and entropy**, choose entropy per degree of freedom and enable Stirling. Compare several $n$ values including 100 or 1000. Plot against fraction $f=k/n$. Locate the entropy maximum.

In the canonical panel vary $\beta\Delta\epsilon$ from zero to positive and negative values (e.g. +1 and −1), and apply as the probability. Record $p$ and the most probable $k$ for $n=100$. Why does changing the energy difference shift probability without changing multiplicity? Show how a quadratic expansion of the log probability near its maximum leads to a Gaussian. Discuss the role of energy and entropy.

## 5. Export and report

Export **Current physical bin distribution** for quantitative analysis. It preserves the original fields `rows,p,k,count,observed_fraction,model_probability`, and includes additional derived fields. Use the running-mean, repeated-means, or walk CSV for their corresponding analyses. The displayed saved-comparison export records multiple series; inspect column labels and group by series.

Include seed, $n,p,N$, coordinate and vertical representation, whether distributions were accumulated or independent, and the relevant plots. For random data give actual values with theoretical comparisons rather than trying to make the sample match the model exactly.

## 6. Interpretation and limitations

- The binomial law is for fixed independent choices. Real boards can have bias, correlations, or mechanical edge effects; these are not in this model.
- At $p=0$ or 1 every ball lands in one bin. Nonzero-variance normal/standardized approximations do not apply.
- Sampling noise in sparsely populated tails can be large even if the exact probability is correct. Zero observations are not proof of zero probability.
- Expected bin error bars are not independent. The chi-square calculation pools neighboring bins until adequate expected counts are reached; the p-value is asymptotic, not a sequential monitoring guarantee.
- Log display may hide empty bins. Use the table for zeros and actual numerical probabilities.
