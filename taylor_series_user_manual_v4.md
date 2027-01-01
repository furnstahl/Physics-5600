# Taylor Series Lab — User Manual

**Physics 5600: Thermal Physics**  
**Student handout** • Companion to `taylor_series_lab.html` (revised December 2026, version 4)

## 1. Purpose

Explore how local approximations encode the behavior of functions, how convergence differs from finite-order accuracy, and why perturbative expansions in physics can be useful even when divergent. The lab connects Taylor series to classical mechanics, relativity, equilibrium statistical mechanics, numerical approximation, and resummation.

## 2. Opening the lab and choosing an experiment

Open the HTML file in a modern browser or use the instructor's hosted link. The file runs offline. **Reset lab** restores the initial experiment settings. The six tabs are:

1. **Approximation & error** — one-variable Taylor polynomials, custom functions, errors and convergence.
2. **Geometric view** — interpretation of the factor $1/2$ as area.
3. **Physics investigations** — mechanics, relativity, thermal and asymptotic applications.
4. **Asymptotic series** — optimal truncation, limits, nonperturbative terms, Padé and Borel methods.
5. **Multivariable Taylor** — gradients, Hessians, principal directions and error maps.
6. **Predict & test** — prediction questions with linked experiments.

## 3. Approximation & error: controls and mathematics

The Taylor polynomial about $a$ is

$$
P_n(a+h)=\sum_{k=0}^{n}c_k h^k,\qquad c_k=\frac{f^{(k)}(a)}{k!},\qquad h=x-a.
$$

Its truncation error is $R_n=f-P_n$. A local error estimate is $|c_m h^m|$ if $m>n$ is the first nonzero omitted term and the function is analytic near the center. If the necessary derivative is continuous on the segment from $a$ to $a+h$, a Lagrange bound is

$$
|R_n(a+h)|\le \frac{\sup_{t\in[a,a+h]}|f^{(n+1)}(t)|}{(n+1)!}|h|^{n+1},
$$

where the segment is understood irrespective of the sign of $h$.

### Controls

| Control | Use |
|---|---|
| Function | Choose a preset or Custom function. The physics cards open relevant presets. |
| Expansion point and exact center | Select $a$; enter a numerical value for precise custom-center control where provided. |
| Truncation order, − Term / + Term, Build | Display $n=0$ to 18. Build animates the sequence of orders; pause/resume it to follow individual terms. The order dock duplicates these controls close to the plots. |
| Distance displayed / Zoom in / Zoom out | Adjust the displayed range around $a$, independently of the requested displacement. |
| Displacement $h$ | Set the probe relative to the expansion center, or click/drag on the function plot. |
| Show on graph | Show the previous partial sum, newest term, known radius and truncation-error overlay. |
| Error diagnostics | Compare error versus distance, versus order, or multiple orders (log–log power-counting plot). Use the positive/negative displacement selection and leading-term references. |
| Terms table | Read derivatives, coefficients, individual terms at the probe, and partial sums. |
| Accuracy, remainder bounds, and axis limits | Enable sampled accuracy shading; request guaranteed shading where an analytical bound is implemented; optionally estimate a derivative envelope. Set absolute, relative (%) or combined tolerance. |
| Fixed and automatic axes | Use separate function and error limits; **Lock current**, **Apply**, or **Auto-fit**. Error y bounds must be positive in absolute-error units; distance-mode x bounds are positive $\lvert h\rvert$, order-mode bounds are orders. |
| Complex-plane structure and coefficient diagnostics | Inspect known poles/branch points, distance to the nearest singularity, and finite-order root/ratio diagnostics. |

Combined tolerance accepts $|R_n|\le\mathrm{atol}+\mathrm{rtol}|f|$, with relative percentage converted to a fraction. Relative-only accuracy is undefined at zeros of the exact function. Green shading is based on sampled actual errors; blue guaranteed shading requires an analytical derivative bound. A finite sampled derivative envelope is not a proof of a bound.

For an analytic function, the radius of convergence is the distance from the real expansion center to the closest complex singularity of its analytic continuation. For measured coefficients one can use the Cauchy–Hadamard limsup; finite-order estimates (especially for sparse coefficients) are diagnostics, not proofs. Whether the series converges at a boundary point must be checked separately.

### Custom functions

Choose **Custom function…**, type a mathematical expression, and select **Apply function**. Examples:

- `exp(-alpha*x^2)*cos(k*x)`
- `1/(1+x^2)`
- `sin(x)/x`
- `x/(exp(x)-1)`

Use `x`, arithmetic operators `+ - * / ^`, parentheses, `pi`, `e`, and common elementary functions listed in the interface. Angles are radians. `X`, `Pi`, and function names are case-insensitive. For best clarity use explicit multiplication: `1/(2*x)` differs from `1/2x`, which is interpreted as $(1/2)x$. `abs(x)` or `|x|` and `sin(x)^2` or `sin^2(x)` are accepted.

Other identifiers become adjustable parameters (up to six); inspect the parameter names and values after applying the expression. Parameters are held fixed during differentiation. Real-valued Taylor-mode differentiation computes coefficients through order 24 (display order through 18). Analytic removable singularities such as sinc can be handled at zero; true poles, branch-domain violations, and nonanalytic cusps at the center are not legitimate Taylor centers. Blank/omitted samples reflect an undefined real value or numerical limitation, not a zero.

## 4. Geometric view

Select $g(x)=e^x,\sin x$, or $1+x$, a starting point and displacement. The area-change approximation is

$$
\Delta A=\int_a^{a+h}g(t)dt\approx g(a)h+\frac12 g'(a)h^2.
$$

Choose the rectangle (first order) or rectangle plus signed triangle (second order). The **Halve h**, **Double h**, and exact h controls allow precise scaling tests. Compare exact area, contributed rectangle/triangle and error; the log–log panel shows the error for both approximations against local power-law references.

## 5. Guided investigations: Taylor and physics

The following IDs correspond to the questions in **Geometric view**, **Physics investigations**, and related Taylor controls. Use the **Launch experiment** buttons where available. Record the order, center, probe, absolute or relative error, and relevant plots.

### TS1. Geometric factor

At a starting point with nonzero $g'$ and $g''$, use $g=e^x$ and a positive $h$; halve $h$ three times. Record the two errors and ratios after each halving. Why is the signed triangle factor $1/2$? Repeat for $g=1+x$ and explain the result for second order.

### TS2. Pendulum

Launch **Small oscillations of a pendulum**, with $V/(mg\ell)=1-\cos\theta$ at $a=0$, order 2. Turn on measured accuracy shading. Find positive angle thresholds for absolute error 0.01 and relative error 1%, using radians. Compare with the leading omitted term. Which criterion is appropriate for predicting energy near equilibrium? Why might absolute and relative tolerances differ?

### TS3. Nonrelativistic kinetic energy

Launch the relativity example with $x=(p/mc)^2$. Compare $P_1$ and $P_2$ at $x=0.25$. Record exact value and errors; explain the sign of the correction. Set $x>1$, compare error versus order, and interpret using the complex-plane structure.

### TS4. Boltzmann weight

Launch exponential ($x=-\beta\Delta E$). At $x=-0.5$, compare the linear and quadratic approximation with the exact weight. When does order 1 become negative? Does the series fail to converge there? Discuss the temperature/energy regime in which a low-order weight is reliable.

### TS5. Analytic structure

Launch $1/(1+x^2)$, set $a=0$ and compare error versus order at $h=0.7,1,1.3$. Inspect the poles in the complex-plane view. Move to $a=1$, and calculate the new distance to the closest poles. Explain why the series can fail for a real argument even though the real function is smooth.

### TS6. Local power counting

Compare sine and cosine with $a=0,n=2$. Use **Compare orders** or error versus distance. Fit/estimate the slopes on a log–log view close to zero but above floating-point error. Relate each slope to the first nonzero omitted term. Compare measured error, omitted-term estimate and Lagrange bound. Are those three necessarily identical?

### TS7. Smooth but nonanalytic

Select smooth nonanalytic $e^{-1/x^2}$ with its extension at the origin. At $a=0$, increase order and examine errors at nonzero $h$. Explain whether the Taylor series converges and whether it reconstructs $f$. Contrast with its expansion about a nonzero center. Try `sin(x)/x` as a custom removable-singularity comparison.

### TS8. Thermal functions: radius versus usable interval

Launch each of the Einstein oscillator, two-level heat capacity, Fermi–Dirac occupation, Bose–Einstein occupation, and scaled Bose factor. Use order 4 for a consistent comparison; set $a=0$ for regular presets and $a=1$ for unscaled Bose. Select **Relative (%)** at 1%. Estimate the first tolerance boundary on either side of the center, if within the displayed range. Do not use relative-only at a zero. Record known radius from the analytic structure.

| Function | Center | Nearest singularity | Known radius | 1% useful interval for this order |
|---|---:|---|---:|---|
| Einstein $C_V/k_B$ | 0 | | | |
| Two-level $C_V/k_B$ | 0 | | | |
| Fermi occupation | 0 | | | |
| Bose occupation | 1 | | | |
| Scaled Bose factor | 0 | | | |

Compare orders 2, 4 and 6 for the two-level heat capacity. Discuss the classical limit of the Einstein oscillator and the high-temperature limit of the two-level system. Try nonzero centers for regular functions. Why is the useful interval not equal to the radius? Use only $x>0$ for the physical Bose occupation.

### TS9. Sommerfeld expansion

Open **Sommerfeld expansion: degenerate ideal Fermi gas** in Physics investigations. Let $\theta=k_BT/E_F$ and measure energies in units of $E_F$. Select the number integral ($r=1/2$), then energy integral ($r=3/2$):

$$
I_r=\int_0^\infty\frac{\epsilon^r}{e^{(\epsilon-\mu)/\theta}+1}\,d\epsilon .
$$

Compare numerical quadrature and approximations through $\theta^2,\theta^4,\theta^6$. For example, compare $\theta=0.05,0.10,0.20,0.40$. First hold $\mu=1$ fixed, then use **Fixed number (N integral = 2/3)**. Record $\mu$ and the three errors. Estimate local error exponents as temperature decreases and discuss when the expansion ceases to be reliable. What extra constraint distinguishes the two thermodynamic paths?

### TS10. Stirling's formula from Laplace's method

Open the **Stirling's formula from Laplace's method** panel. Compare $n=5,10,50,100$ (or available nearby values). Inspect the exact scaled integrand, Gaussian, and expanded integrand through $1/n$. Record the relative errors from leading Stirling, including $1/(12n)$ and including $1/(288n^2)$. Derive the Gaussian saddle by expanding $n\ln(1+u/\sqrt n)-\sqrt n u$. Why can a good local integrand approximation fail in the tails? Use **Compare divergent log-Γ asymptotic series** to make the connection with optimal truncation.

## 6. Asymptotic series investigations

Select **Asymptotic series**. There are four sub-tabs. Do not confuse the order variable $n$ with the temperature or coupling parameter $g$.

### TS11. Optimal truncation

Use **Optimal truncation** with

$$
F(g)=\int_0^\infty \frac{e^{-t}}{1+gt}\,dt
\sim\sum_{k=0}^\infty(-1)^k k!g^k,\quad g>0.
$$

Select $g=0.1$ and $0.4$, then optionally $0.05,0.2$. Vary order $0\ldots36$, select **Best order**, and compare with geometric $1/(1+g)$. Enable the omitted term. Record best order, minimum error and smallest-term index. Compare the term curves before/after rescaling to $kg$. Explain why the minimum error occurs near optimal order and why the next-term magnitude bounds this particular remainder.

### TS12. Two limits

Open **Asymptotic behavior**. For the factorial integral, exponential, geometric, scaled erfc and scaled Stirling correction, toggle **g at fixed orders** and **Order at fixed g**. For geometric try $g=0.8$ and $1.2$; for divergent series use several small positive g. Explain the two distinct limiting processes. For Stirling the plotted order index counts $g^{2k}$, not $g^k$.

### TS13. Beyond all orders

Open **Beyond all orders**. Compare $F(g)$ and $F_C(g)=F(g)+Ce^{-1/g}$ for several $g$ and amplitudes including 0, positive and negative. Compare the direct difference with $g,g^2,g^5$ and the smallest-term scale. Explain why identical asymptotic power coefficients do not imply identical exact functions. What additional mathematical information might select a unique function?

### TS14. Resummation

Open **Resummation** and choose each method.

1. **Padé:** compare polynomial and rational approximants at the same total order $L+M$ for geometric, exponential and factorial examples. Try $[0/1]$ for geometric and $[1/1]$ for exponential and factorial. Identify any poles.
2. **Borel:** compare alternating and nonalternating factorial coefficients. Examine Borel polynomial order and continued transform, then the integral. Explain the status of positive integration-axis poles and the lateral ambiguity scale.
3. **Borel–Padé:** choose alternating factorial, scaled erfc and scaled Stirling correction; compare the direct polynomial, direct Padé and Borel–Padé at matched physical order. For alternating factorial try $L=0,M=1$; for nonalternating try the same, with and without the principal-value option. Explain why this method can be useful using only finitely many coefficients and why the numerical diagnostics do not prove summability.

## 7. Multivariable Taylor and prediction practice

### TS15. Local curvature and principal directions

On **Multivariable Taylor**, choose each of the four functions. Select center, coupling, order (0–2), display half-width and displacement $(h_x,h_y)$; click/drag any map to set the probe. Read the exact, approximation and signed difference maps (exact/approx share a color scale), gradient, Hessian, eigenvalues and directional slice.

$$
P_2(\mathbf a+\mathbf h)=F(\mathbf a)+\nabla F(\mathbf a)\cdot\mathbf h+
\tfrac12\mathbf h^TH(\mathbf a)\mathbf h.
$$

- Coupled anharmonic potential: set center $(0,0)$, vary coupling $\rho$, and compare principal curvatures and the quartic error.
- Non-Gaussian log likelihood: at $(0,0)$, interpret the local curvature of a maximum and the Gaussian approximation obtained by exponentiating the quadratic. Compare distant tails.
- Rosenbrock valley: center at $(1,1)$; compare approximation near and along the curved valley.
- Nonquadratic saddle: at $(0,0)$ and $\rho=0$, identify the principal curvature signs. Vary $\rho$ and compare.

Explain the mixed term, the role of the gradient away from a stationary point, and how the directional slice reduces the problem to one variable.

### TS16. Predict & test

Use the **Predict & test** tab. Select a prediction before **Check prediction**, read the feedback, and **Open experiment** to test it. Use Previous/Next, Restart practice or Shuffle questions as appropriate. Record the first-attempt score and choose two predictions to justify with equations and an experiment. The questions concern symmetry, centers, convergence, asymptotic order, geometry, mixed derivatives, likelihood curvature, smoothness, saddle points, relativity, removable singularities, heat capacity, remainder bounds, the Sommerfeld number constraint, and Borel–Padé.

## 8. CSV and reproducibility

Select **Primary data** or **Plot data** at the top, then **Export CSV** from the current tab. In the Taylor approximation tab these choices export coefficient/probe data or sampled plot values. In Physics, primary exports Sommerfeld results and plot data exports Laplace/Stirling results; in Borel–Padé, they export a resummation summary or the transform. Other tabs export their numerical experiment data. Open the CSV and check headers and units: order, $x$, displacement, $g$, or temperature parameters need not mean the same thing in different panels.

**Copy settings link** stores many current settings for sharing a reproducible view; it is not a record of answers or a replacement for exported data. For a local HTML URL recipients need access to the same file. Include settings, errors and relevant plots in your report.

## 9. Common difficulties

- The radius of convergence is not a finite-order tolerance band or a real-domain boundary.
- A finite probe value can be outside a zoomed plotting range; zoom out or unlock the axes. Apparent missing/flat lines can be a scale effect.
- Relative error near a zero is ill-conditioned. Prefer absolute or combined tolerances when justified.
- For very small differences, round-off and cancellation can flatten the error plot; do not fit this regime as an asymptotic slope.
- For custom functions, a numerically guessed radius or numerical derivative envelope is not an analytic guarantee.
- Padé approximants may have poles not present in the original real function. Borel continuation and pole prescriptions require care; a principal value is one prescription, not a proof of a unique physical result.
