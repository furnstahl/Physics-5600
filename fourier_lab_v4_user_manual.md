# Fourier Laboratory — User Manual

**Version 3.2.1**

A browser-based laboratory for exploring Fourier series, Fourier transforms, wave packets, signal processing, and diffraction.

## 1. Getting started

Open the accompanying file `fourier_lab_v3_2_1.html` in a modern web browser. It is a standalone HTML application: no installation, Python environment, account, or Internet connection is needed for the main simulations. If you are using a course website, follow the instructor's link to the running laboratory rather than the GitHub source-code view.

The laboratory opens in **Harmonic synthesis**, showing a square wave and its partial Fourier sum. Select a mode using the tabs at the top of the page.

On a desktop, the main plots are on the left and the controls are in a scrollable panel on the right. Scroll the control panel to find additional settings and coefficients. On a narrow screen, the layout is designed to stack vertically, with the main plot before the controls. Expand **Controls and settings** if the controls are collapsed.

Sliders usually update the plots immediately. Where available, use **+ Add mode** and **− Remove mode** to make one discrete change at a time instead of moving a slider. For fine adjustments, focus a slider and use the arrow keys. Several controls also accept typed numerical values.

### Choose a laboratory mode

| Mode | Main purpose |
|---|---|
| [Harmonic synthesis](#2-harmonic-synthesis) | Build a wave by adding sine and cosine components. |
| [Draw & decompose](#3-draw--decompose) | Draw or enter a function and discover its Fourier components. |
| [Spectral filtering](#4-spectral-filtering) | Remove or modify frequency components and investigate noise. |
| [Sampling & DFT](#5-sampling--dft) | Explore discrete sampling, aliasing, leakage, and frequency resolution. |
| [Fourier transforms](#6-fourier-transforms) | Connect a continuous transform to a discrete Fourier series. |
| [Convolution & correlation](#7-convolution--correlation) | Explore sliding integrals, convolution, correlation, and Fourier products. |
| [Wave packets](#8-wave-packets) | Study localization, phase and group velocities, and dispersion. |
| [2D Fourier transforms](#9-2d-fourier-transforms) | Investigate images, diffraction patterns, and spatial filtering. |
| [Match the wave](#10-match-the-wave) | Practice finding coefficients of a hidden target function. |
| [Investigations & theory](#11-investigations--theory) | Follow structured predict–experiment–explain activities. |

## 2. Harmonic synthesis

### What you are investigating

A real periodic wave of period $L$ can be represented by sine and cosine components:

$$
f(x,t)=c_0+\sum_{n=1}^{N}\left[a_n\cos(n\theta)+b_n\sin(n\theta)\right],
\qquad
\theta=2\pi\left(\frac{x}{L}-\frac{t}{T}\right).
$$

Here $T$ is the fundamental time period, $c_0$ is the mean, and $a_n$ and $b_n$ are coefficients of harmonic $n$. Harmonic $n$ has wavelength $L/n$ and frequency $n/T$. These components propagate at the common speed $L/T$.

### Controls

| Control | Action |
|---|---|
| **Waveform preset** | Choose sine, cosine, square, triangle, sawtooth, rectangular pulse, Gaussian-like bump, mixed harmonics, or zero. |
| **Number of harmonics** | Set the highest retained harmonic $N$, from 1 to 64. Use the add/remove buttons for single steps. A harmonic with zero coefficients contributes nothing. |
| **Period L** | Adjust the spatial period, between 1 and 12. **Exact L** accepts numbers and numerical expressions such as `2*pi`. **2π** sets the exact value directly. |
| **Fundamental time period T** | Set the temporal period. |
| **Play**, **Step +T/40**, **t = 0** | Animate, advance by a single time step, or reset time. Adjust **Time phase t/T** to inspect a particular phase. |
| **Mean c₀** | Set a constant vertical offset. |
| **Zero coefficients**, **Restore preset** | Clear all coefficients or restore those of the selected preset. |
| **Highlight harmonic** | Choose one component to emphasize in the individual-harmonics and representation displays. |
| **Target**, **Two periods** | Overlay the ideal preset and display one or two spatial periods. |
| **Coefficient representation** | Edit sine/cosine coefficients, amplitude/phase, or complex coefficients. |
| **Translation x₀ / L** | Translate the entire wave horizontally without changing the amplitudes of its harmonics. |
| **Coefficient display** | Show both coefficient families or only sine or cosine controls. Hiding a family does not set its coefficients to zero. |

Edit the harmonic coefficients with sliders or number boxes. The preset is a starting point, not a constraint.

### Reading the plots

- **Superposition:** the blue partial sum and, when enabled, the ideal preset target. Watch how the sum changes as modes are added.
- **Individual harmonics:** the contributions of the active harmonics, with the selected one emphasized. Use **Show all active harmonics** to control the display.
- **Complex Fourier vectors:** positive- and negative-frequency phasors are added head to tail at the selected observation point. Their imaginary parts cancel for a real signal. Change **Observation point xobs / L** and the time phase to see how the vectors rotate.
- **Equivalent representations:** gives the coefficients and phase of the selected harmonic.
- **Coefficient spectrum:** displays the translated coefficients of the waveform at zero time phase.

The amplitude-phase and complex forms are related to the real coefficients by

$$
A_n=\sqrt{a_n^2+b_n^2},\qquad
\phi_n=\operatorname{atan2}(b_n,a_n),\qquad
c_n=\frac{a_n-i b_n}{2}\quad(n>0).
$$

The corresponding real harmonic is $A_n\cos(n\theta-\phi_n)$. The negative-frequency coefficient is $c_{-n}=c_n^*$.

For a translation $f(x-x_0)$, $c_n$ acquires a factor $e^{-i 2\pi n x_0/L}$. The coefficient editor still shows the original coefficients. Expand **Translated coefficients (displayed wave at t = 0)** to see the translated ones; **Export original + translated coefficients** saves a CSV containing both.

### Numerical diagnostics and ringing

The displayed RMS of the sum measures the root mean square of the retained terms, including the mean. **Continuous RMS vs. preset** measures the approximation error against the ideal preset when the reference is shown; the Gaussian-like bump instead uses a sampled RMS comparison.

For discontinuous presets, **Gibbs phenomenon at a preset jump** reports the jump magnitude, the first detected overshoot to the right of the jump as a percentage of the full jump, its distance and position, and a comparison with Fejér averaging. Positions are measured in unshifted coordinates. The Fejér entry is only a diagnostic here; use Draw & decompose to plot the averaged approximation.

**Try it:** select **Square wave**, keep $L=6$, and compare $N=1,3,9,25,64$. At $N=9$ the continuous RMS error is about 0.201. At $N=64$ it is about 0.080, yet the first overshoot is still approximately 8.95% of the jump. The ringing moves closer to the discontinuity rather than disappearing in height.

### Listening to a waveform

Set **Tone fundamental (Hz)** and press **Listen to synthesized tone**. The application plays a two-second mathematical waveform using the retained harmonics, with band and volume limits. **Stop sound** ends playback. This audio demonstration has its own fundamental frequency; it does not use the visual time-period slider as an audio frequency.

Compare sine, square, and triangle waveforms at the same audio fundamental. The perceived timbre changes with their harmonic content.

## 3. Draw & decompose

### Supply a function

Choose one of three methods:

1. **Draw:** drag inside **Draw one period of f(x)** with a mouse or touch input. You can draw in either horizontal direction and revise individual segments. Unchanged points retain their previous values.
2. **Preset:** choose **Start from a function** to load a known shape.
3. **Expression:** enter a mathematical expression in **Mathematical function f(x)** and press **Use expression** or Enter.

For drawing, use **Clear** to start from zero, **Undo stroke** and **Redo stroke** to recover previous edits, and **Smooth drawing** to reduce sharp features. Adjust **Drawing vertical range** if needed. The input is sampled at 1,024 equally spaced points on $[-L/2,L/2)$.

For keyboard drawing, focus the plot, use Left/Right to move the cursor and Up/Down to change the local value. Hold Shift to modify a wider region.

### Expressions and adjustable parameters

The expression parser supports:

- Variables: `x`, `a`, `b`, `L`; constants: `pi`, `e`.
- Operators: `+`, `-`, `*`, `/`, `^`; parentheses; decimal and scientific-notation numbers.
- Functions: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`, `exp`, `log`, `ln`, `log10`, `sqrt`, `abs`, `sign`, `floor`, `ceil`, `sinc`.
- `log` and `ln` are natural logarithms; `log10` is base 10; `sinc(x)` is $\sin(x)/x$ with value 1 at zero. Trigonometric arguments are in radians.

Use explicit multiplication, e.g., `2*x`, not `2x`. Use `^` for powers, not Python's `**`. Functions require parentheses. The parser accepts mathematical expressions, not arbitrary program code, comparisons, or piecewise programming syntax.

| Expression to enter | Function |
|---|---|
| `sin(2*pi*x/L)` | One sine harmonic, for any selected period |
| `sin(2*pi*x/L)+0.5*sin(10*pi*x/L)` | Sparse two-mode signal |
| `exp(-a*x^2)*cos(b*x)` | Modulated Gaussian-like function: try positive $a$ |
| `cos(4*pi*x/L+a)` | Cosine with adjustable phase |
| `tanh(a*sin(2*pi*x/L))` | Smooth approximation to a square wave |
| `x^2` | Even polynomial with periodic repetition |

After **Use expression**, the sliders for **Parameter a**, **Parameter b**, and **Period L** update the applied expression live. Set $L$ exactly using **Exact L** or **2π**. Applying an expression that is non-finite or excessively large on the sample grid is rejected; correct the expression and try again.

### Choose how modes are added

The mean $c_0$ is included even when no positive harmonics have been selected. For selected set $S$,

$$
f_S(x)=c_0+\sum_{n\in S}\left[a_n\cos\left(\frac{2\pi nx}{L}\right)+b_n\sin\left(\frac{2\pi nx}{L}\right)\right].
$$

A mode includes **both** the sine and cosine coefficients at the same harmonic number.

| Mode addition order | How it works |
|---|---|
| **Increasing harmonic number** | Include $n=1,2,3,\ldots$. This is the usual Fourier partial sum. |
| **Largest amplitude / mean square first** | Include the largest $A_n=\sqrt{a_n^2+b_n^2}$ first, equivalently the largest $A_n^2/2$. |
| **Manual** | Click a harmonic in the spectrum or use **Manual harmonic** and **Toggle selected mode**. |

Use **Start at mean (N = 0)**, then **+ Add mode** repeatedly. **− Remove mode** removes the latest included harmonic; **Play buildup** automates the additions. The status line lists the included harmonic numbers. With non-consecutive selection, $N$ counts modes rather than identifying the highest frequency.

### Three analysis views

The reconstruction and spectrum remain central throughout the modes below.

- **Reconstruct:** compare the original input, previous approximation, newly added harmonic, and updated approximation. Use the spectrum and numerical results to judge the improvement.
- **Projection:** inspect the residual before and after extracting the newest harmonic, an individual harmonic, and a graphical projection integral. Set **Inspect harmonic** and **Projection basis** (sine or cosine) in the controls. The colored product area illustrates why positive and negative contributions may cancel. The reported coefficient is $(2/L)$ times the signed integral.
- **Decay & convergence:** examine the residual and its decrease with mode count, coefficient decay, a regression slope, and Gibbs overshoot diagnostics. Select **Log-log** or **Semilog** for the decay plot and adjust **Fit from harmonic** and **Fit through harmonic**. Near-zero amplitudes are omitted from the regression.

The drawing is treated as periodic. A large **Boundary mismatch** warns that periodic repetition can introduce a jump at the seam. Enable **Two periods** to see this effect. The mismatch compares the first and last sampled points, not exact one-sided limits.

### Spectrum and diagnostic controls

**Spectrum display** offers signed sine/cosine coefficients, harmonic amplitude, mean-square contribution, or phase in radians. Enable **Show spectrum through n = 64** to see coefficients beyond the included modes. Teal dots identify selected modes; phase is not meaningful for a zero-amplitude harmonic.

Read **RMS residual**, **Captured mean square**, and **Mean square ⟨f²⟩** after each addition. The captured fraction includes the mean, so it is not the usual explained variance with the mean removed. Ordinary orthogonal reconstruction cannot increase its residual when another mode is included, apart from rounding.

Enable **Fejér average** in increasing-frequency order to overlay a smoother approximation. It multiplies the $n$th retained harmonic by $1-n/(N+1)$, leaving the mean unchanged. It suppresses ringing but rounds edges and typically has a greater RMS residual at the same $N$. It is unavailable for non-consecutive mode selection.

In **Decay & convergence**, Gibbs measurements automatically recognize unchanged square, sawtooth, and rectangular pulse presets. For a drawing or expression, select **Specify a jump**, enter its normalized location $x/L$ and left/right plateau values. The measured excess near the supplied jump is not automatically evidence of Gibbs ringing for a sloping or otherwise complicated function.

### First experiment: recover a two-mode signal

1. Enter `sin(2*pi*x/L)+0.5*sin(10*pi*x/L)`.
2. Choose **2π** and apply the expression.
3. Choose **Largest amplitude / mean square first** and **Start at mean (N = 0)**.
4. Predict the next harmonic, then click **+ Add mode** twice.
5. The included modes should be 1 and 5; the RMS residual should be zero to numerical precision, and the captured mean square should be 100%.
6. Repeat in increasing harmonic order. Why must you go as far as $n=5$, even though only two coefficients are nonzero?

### Transfer, listen, and export

- **Use coefficients in synthesis** sends the selected reconstruction into Harmonic synthesis for further editing and animation.
- **Listen to reconstruction** plays the included nonzero oscillatory components at a 220 Hz audio fundamental. If only the mean is included, there is no audible tone; add a nonzero harmonic first.
- **Export coefficients** saves the mean and included coefficients (with zero-filled omitted modes through the highest selected harmonic), amplitude, phase, and mean-square contribution.
- **Export drawing & fit** saves the sampled $x$, input function, partial sum, residual, and Fejér approximation when frequency order permits it. Save this file before replacing work you want to keep. There is no general CSV re-import control.

## 4. Spectral filtering

Use this mode to see how the waveform changes when Fourier amplitudes or phases are modified.

### Procedure

1. Choose **Input**: Square wave, Triangle, Gaussian bump, Mixed harmonics, or **Current drawing** (the function in Draw & decompose).
2. Set **Noise RMS** to add Gaussian noise of the indicated nominal standard deviation. **New noise realization** generates another random sample; the realized RMS may differ slightly.
3. Select the filter and adjust its edge frequencies, expressed as **harmonic numbers** $n$, not Hz.
4. Compare the original, noisy, and filtered signals, amplitude spectra, and phase spectra.

| Filter | Effect |
|---|---|
| Low-pass | Keep harmonics at or below the cutoff, including DC. |
| High-pass | Keep harmonics at or above the lower edge; removes the mean. |
| Band-pass | Keep the range from the lower to the upper edge. |
| Notch / band-stop | Reject the range between the edges. |
| Gaussian low-pass | Smooth gain $\exp[-(n/n_c)^2/2]$. |
| No filter | Retain the 64-harmonic representation without an additional frequency filter. |

With band filters, the upper edge is effectively at least the lower edge.

**Phase and amplitude experiments** allows phase randomization without changing the amplitudes of the retained modes before filtering, or equalization of nonzero amplitudes while preserving their phases. Select **Preserve original coefficients** to isolate the effect of the filter.

The gray curve is clean, orange is noisy input, and blue is filtered output. The green curve in the amplitude spectrum is a scaled filter gain, not another signal spectrum.

### Interpreting diagnostics

- **Input RMS error:** difference between noisy and clean sampled signals.
- **64-mode clean baseline RMS:** error from truncating the clean signal before any filtering.
- **Additional filter/phase RMS vs 64-mode input:** change from modifying the finite-mode input representation.
- **Final RMS vs clean input:** total reconstruction error relative to the clean source.
- **Input mean square** and **Retained mean square:** mean-square content of the sampled input and the filtered function, respectively. Compare the two values; power can be lost through truncation as well as filtering.

**Try it:** use the Gaussian bump with nonzero noise and compare sharp and Gaussian low-pass filtering. Then use the square wave with zero noise and vary the cutoff. Can you reduce RMS error and ringing simultaneously? Remember that **No filter** is not the same as an infinite Fourier expansion.

Use **Listen to filtered tone** to compare the harmonic content audibly, and **Stop sound** when finished.

## 5. Sampling & DFT

### Generate and sample a signal

The signal is composed of up to two sine waves:

$$
s(t)=\sin(2\pi f_1t+\phi)+A_2\sin(2\pi f_2t).
$$

Set **First frequency**, **Second frequency**, **Second-tone amplitude**, **First tone phase**, **Sampling rate**, and **Observation duration**, using Hz, seconds, and radians as indicated. A second-tone amplitude of zero means that tone is inactive.

The gray curve is the continuous signal, the blue dots are the discrete samples, and the orange curve is an aliased signal consistent with the samples. The alias can be signed; a negative alias carries phase information. In the one-sided frequency spectrum, use its absolute frequency.

### Aliasing and the Nyquist frequency

For sampling rate $f_s$, the Nyquist frequency is $f_s/2$. Frequencies separated by integer multiples of $f_s$ produce the same complex discrete-time samples. A signed alias can be mapped into $[-f_s/2,f_s/2)$; the apparent nonnegative frequency is its magnitude.

The **Alias folding diagram** plots that apparent frequency against true frequency, with markers for the active tones.

**Try it:** set $f_1=11$ Hz, $f_s=16$ Hz, and second-tone amplitude to zero. The signed alias is $-5$ Hz, while the one-sided spectrum shows a 5 Hz tone. Change the sampling rate and predict the motion of the apparent-frequency marker. At exactly Nyquist, the samples depend on phase; a sine of phase zero can give all-zero samples.

### Windows and frequency resolution

Select a **Window**: Rectangular, Hann, Hamming, or Blackman. The **Windowed samples** plot shows the window and the data multiplied by it. Tapered windows trade a wider main lobe for reduced sidelobes.

The DFT spectrum is one-sided, normalized using the window's coherent gain. If $M$ samples span an effective duration $T_{\rm obs}=M/f_s$, the unpadded bin spacing is $1/T_{\rm obs}$. Zero padding by a factor $p$ refines the plotted bin spacing to $1/(pT_{\rm obs})$, but does not add new information or improve the ability to resolve nearby tones. The effective duration may differ slightly from the requested duration because the number of samples is an integer.

**Try it:** choose $f_1=6.25$ Hz, $f_s=16$ Hz, 2 seconds, and a rectangular window. Compare no padding with 8× padding, then switch to a Hann window. Finally add a nearby second tone and increase the observation duration. Which change actually improves resolution?

**Sampling diagnostics** provides the sample count, Nyquist frequency, signed aliases, $1/T_{\rm obs}$, plotted bin spacing, and a numerical FFT-versus-DFT check. The latter should be near roundoff; it tests numerical consistency, not whether the original signal was sufficiently sampled.

### Optional microphone spectrum

Scroll to **Optional microphone spectrum**, then click **Start microphone** and grant permission only if you want to use this feature. A live spectrum of the audio input is shown in dBFS versus frequency. This feature needs a browser that permits microphone access in the current secure context (normally HTTPS or localhost). The laboratory analyzes the input locally; it does not record or transmit audio. Select **Stop microphone** to end the session, or leave the tab.

## 6. Fourier transforms

This mode connects a continuous Fourier transform to the discrete spectrum of a periodized function.

The convention is

$$
F(k)=\int_{-\infty}^{\infty}f(x)e^{-ikx}\,dx,\qquad
f(x)=\frac{1}{2\pi}\int_{-\infty}^{\infty}F(k)e^{ikx}\,dk.
$$

Here $k$ is an **angular wave number**, not a frequency in cycles per unit length. If $f$ is repeated by summing copies spaced by $L$, the complex Fourier-series coefficients of the periodic function satisfy

$$
k_n=\frac{2\pi n}{L},\qquad Lc_n=F(k_n).
$$

### Procedure

1. Choose a **Function** and its **Width parameter** $w$.
2. Compare the gray isolated function with the blue periodized function in real space.
3. Increase **Period L**, or click **+ Add modes (larger L)**. The spacing $\delta k=2\pi/L$ decreases; more discrete coefficients sample the same continuous transform in a fixed range.
4. Use **− Increase mode spacing** to reverse this effect. Set **Maximum |k|** to change the shown reciprocal-space range.
5. Adjust **Translation x₀**. The transform is multiplied by $e^{-ikx_0}$, changing its real and imaginary parts but not its modulus.

The continuous real and imaginary curves are compared with discrete stems for $Lc_n$, not unscaled $c_n$. Diagnostics give the mode spacing, the number of displayed samples, $F(0)$, and the mean $c_0=F(0)/L$.

### RMS widths and uncertainty

The **RMS width product** uses standard deviations of normalized $|f|^2$ and $|F|^2$ for the isolated function, not the periodized function or the amplitude profiles. For square-integrable functions with finite variances, $\Delta x\Delta k\geq 1/2$.

| Function | Shape / meaning of $w$ | $\Delta x$ | $\Delta k$ |
|---|---|---:|---:|
| Gaussian | $\exp[-x^2/(2w^2)]$ | $w/\sqrt{2}$ | $1/(\sqrt{2}w)$ |
| Rectangular pulse | Full width $w$ | $w/\sqrt{12}$ | Diverges |
| Two-sided exponential decay | $\exp(-\lvert x\rvert/w)$ | $w/\sqrt{2}$ | $1/w$ |
| Lorentzian | $1/[1+(x/w)^2]$ | $w$ | $1/(\sqrt{2}w)$ |
| Narrow Gaussian (delta limit) | Unit-integral Gaussian of width $w$ | $w/\sqrt{2}$ | $1/(\sqrt{2}w)$ |
| Finite Gaussian comb | Five Gaussian pulses centered at $-4,-2,0,2,4$ | Calculated for full comb | Calculated for full comb |

The Gaussian product is $1/2$; the exponential and Lorentzian products are $1/\sqrt{2}$. The rectangular pulse has a sinc spectrum whose squared magnitude has a divergent second moment. A finite plot of that spectrum does not make its true variance finite. An ideal Dirac delta is not square integrable; the narrow Gaussian is a finite approximant.

**Try it:** select Gaussian, set $w=1$, and then halve it. The real-space RMS width halves, the reciprocal-space width doubles, and the product remains 0.5. Try the other functions, and verify that translating them does not change their widths.

## 7. Convolution & correlation

### Mathematical definitions

For real functions, the operations used here are

$$
(f*g)(x)=\int f(y)g(x-y)\,dy,\qquad
R_{fg}(x)=\int f(y)g(y+x)\,dy.
$$

The corresponding transforms are $F(k)G(k)$ and $F(k)^*G(k)$, respectively, with the convention of Section 6.

### Procedure

1. Choose **Function f** and **Function g** independently: Rectangle, Gaussian, One-sided exponential, or Two bumps.
2. Adjust their widths. The rectangle width is its full width, the Gaussian width is its amplitude parameter, and the one-sided exponential has shape $e^{-x/w}$ for $x>0$.
3. Select **Convolution** or **Correlation**.
4. Select **Linear (zero padded)** or **Circular, period 12**. The circular operation wraps around the interval; linear convolution uses a tail-aware integration domain without circular wrapping.
5. Change **Displacement x**, use the step buttons, or click **Animate overlap**.

The top plot overlays the two functions (with the second shifted and, for convolution, reflected) and their product. The next plot shows the integral versus displacement, with a point at the current lag. Blue is direct quadrature; orange is the Fourier-theorem result; a dotted gray analytical benchmark appears where implemented. The bottom plot shows the real and imaginary Fourier-domain product.

The **Overlap diagnostics** report the current integral, RMS disagreement between direct and transform results, numerical versus analytical RMS where available, and the integration half-domain. The computational grid spacing is $1/32$, using appropriate cell weights for rectangles. The shown lags span $[-6,6)$; lag spacing and displayed extent need not equal the integration-grid extent. Agreement between FFT and quadrature checks consistency, but the analytic benchmark is an independent accuracy check.

**Try it:** choose rectangles of widths 1 and 0.8, linear convolution, and $x=0$. The overlap should be 0.80000. Move $x$ across the support: the result is a trapezoid with plateau for $|x|\leq0.1$ and zero beyond $|x|=0.9$. Try equal widths to get a triangle, and then asymmetric functions to distinguish convolution from correlation.

## 8. Wave packets

This mode adds plane waves of different wave numbers:

$$
\psi(x,t)=\sum_j w_j e^{i[k_jx-\omega(k_j)t]}.
$$

The weights are sampled from an adjustable spectral amplitude envelope and normalized to $\sum_jw_j=1$, giving $\psi(0,0)=1$. This is peak normalization, not normalization of a quantum probability distribution.

### Shape and evolve a packet

| Control | Meaning |
|---|---|
| **Spectral amplitude envelope** | Gaussian, Rectangle, or Raised cosine. |
| **Central wave number k₀** | Center of the spectral distribution. |
| **Amplitude width σₖ** | Sets its breadth; for Gaussian weights it is the standard deviation of the amplitude profile, not of the squared amplitude. |
| **Wave-number grid spacing δk** | Discretization interval; reducing it separates periodic replicas farther apart. |
| **Real-space half-width** | Half-width of the viewing window. |
| **Dispersion relation** | Linear, free particle, stationary, relativistic-like, deep water, or lattice; formulas are shown in the menu. |
| **Linear wave velocity v** | Speed for the linear dispersion relation only. |
| **Play**, **Step**, **t = 0**, **Time t** | Evolve, advance, or reset time. |
| **Envelope**, **\|ψ\|²** | Display the magnitude envelope and/or the squared magnitude. |
| **Show phase, group, and centroid markers** | Show reference positions associated with phase velocity, group velocity, and the numerical centroid. |

The spectrum panel shows discrete component weights, and another plot shows several representative component waves. The **Dispersion relation** plot includes the tangent at $k_0$ when defined. The displayed diagnostic phase and group velocities are

$$
v_{\rm phase}=\frac{\omega(k_0)}{k_0},\qquad
v_{\rm group}=\left.\frac{d\omega}{dk}\right|_{k_0}.
$$

The phase velocity is undefined at $k_0=0$; a dispersion cusp can make group velocity undefined. The group velocity is a local prediction and need not coincide exactly with the centroid of a broad packet.

### Follow the packet

Use **Viewing window (lab-frame x coordinates)** above the main plot:

- **Fixed at x = 0:** stationary observation window.
- **Follow predicted group position:** center the window near $v_{\rm group}t$.
- **Follow centroid of one repetition cell:** center the window on the measured centroid.

The horizontal coordinate remains the laboratory-frame position; this is a moving viewing window, not a change in the equations.

The plots show marker positions in purple (phase), orange (group), and teal (centroid). For equally spaced wave numbers, the magnitude of the envelope repeats with distance $2\pi/\delta k$. The displayed warning when the window is wider than one repeat is important: another peak can be a periodic replica, not a new independent packet.

### Localization and spreading

**Localization and velocities** reports $\Delta k$ from the squared weights and $\Delta x$ from the normalized $|\psi|^2$ in one repetition cell near the predicted group center. A substantial edge-probability warning means this cell may not contain an effectively isolated packet, and the width product becomes sensitive to the periodic truncation. For a continuous rectangular amplitude spectrum, the position variance diverges; a finite-cell width is not a true infinite-domain RMS width.

For a Gaussian amplitude centered on $k_0$ at $t=0$ in the continuous limit,

$$
|\psi(x,0)|=e^{-\sigma_k^2x^2/2},\qquad
\Delta x=\frac{1}{\sqrt{2}\sigma_k},\qquad
\Delta k=\frac{\sigma_k}{\sqrt{2}}.
$$

Thus $\Delta x\Delta k=1/2$.

**Try it:** load the guided **Follow a dispersive packet** investigation or choose Gaussian, $k_0=6$, $\sigma_k=1$, $\delta k=0.1$, and free-particle dispersion. Set $t=0$, enable following the group position, then step forward. For $\omega=k^2/2$, the group velocity is 6, the phase velocity is 3, and the centroid is near 3 at $t=0.5$. The packet spreads: $\Delta x\approx0.7906$ at that time. Under linear dispersion the envelope instead translates without spreading. Use **Reset parameters** to restore the defaults.

## 9. 2D Fourier transforms

### Input and reciprocal-space plots

The laboratory computes a 128×128 two-dimensional discrete Fourier transform (using row and column FFTs). The four panels show the input, centered spectrum, filtered reconstruction, and filtered spectrum.

1. Choose **Input pattern**: Sinusoidal grating, Circular aperture, Square lattice, Double slit, Gaussian, or Blank drawing.
2. Adjust **Orientation** (positive angles are clockwise in the image coordinate system, where vertical coordinates increase downward) and **Spatial frequency / size**. The meaning of the size slider depends on the pattern.
3. Alternatively, draw directly on the input, adjust **Brush radius (pixels)** and toggle **Draw / erase**. Use **Clear**, **Undo**, **Redo**, or **Restore uploaded original** when appropriate.
4. To use an external image, use **Upload image**. The image is converted to a grayscale 128×128 input (with aspect ratio retained within the grid). It is processed locally.

For keyboard drawing, focus the input canvas. The arrow keys move the cursor (Shift increases the step); Space or Enter applies the brush, and E toggles drawing/erasing.

Custom drawings and uploaded images are protected by disabling the geometry sliders. Choosing a different preset explicitly replaces the input; use Undo to recover previous image states.

The center of the reciprocal-space panel is zero frequency (DC). Enable **Show diffraction intensity |F|²** to switch from logarithmic amplitude to logarithmic intensity. The display contrast is scaled separately for each panel, so compare numerical values rather than assuming identical shades correspond to identical magnitudes.

### Spatial filters

Controls operate on reciprocal-space bins, not the units of the one-dimensional laboratory.

| Filter | Effect |
|---|---|
| None | Reconstruct the input from all Fourier coefficients. |
| Low pass | Keep components inside a chosen radius. |
| High pass | Retain components outside the cutoff. |
| Band pass | Retain components between the inner and upper radii. |
| Symmetric notch pair | Remove two neighborhoods at opposite wave vectors. |

With a notch, click a peak in reciprocal space or set **Notch center kₓ** and **Notch center kᵧ**. Use **Notch radius (bins)**, independent of the radial cutoff slider. The matching negative-frequency peak is also removed, preserving conjugate symmetry so the filtered image is real. Leave **Preserve DC with notch** checked to keep the mean brightness.

The readouts report the grid, mean square retained, RMS reconstruction difference, maximum imaginary residue, DC retention, and the input and output means. A substantial reconstruction difference after filtering is expected; a nearly zero imaginary residue indicates a numerically real reconstruction.

**Try it:** choose the sinusoidal grating at 30° with size 6 and apply a symmetric notch centered near $(5,3)$ with radius 2. The peak pair is suppressed and the output mean remains near 0.5 if DC is preserved. The mean square retained is about 67.56% for this setting. Rotate the grating and see the reciprocal-space peak pair rotate. Try a circular aperture or a double slit and compare the patterns.

**Save reconstruction PNG** saves the displayed, contrast-scaled filtered reconstruction as an image. It is not an unscaled numerical FFT data export. All patterns are periodically extended on the grid, so edge discontinuities can create additional spectral features.

## 10. Match the wave

This challenge gives you a target function and asks you to reproduce it by editing Fourier coefficients. It is practice, not a graded assignment recorder.

| Difficulty | Target |
|---|---|
| 1 | One sine harmonic, $n\leq3$ |
| 2 | Two sine harmonics, $n\leq5$ |
| 3 | Sine and cosine terms, $n\leq5$ |
| 4 | Sine, cosine, and mean, $n\leq8$ |
| 5 | Match phases, given the amplitudes |
| 6 | Match amplitudes, given the phases |

1. Select **Difficulty** and inspect the dashed target waveform.
2. Predict the mean, symmetry, and likely harmonic numbers before editing.
3. Adjust coefficients and compare **Your wave** to the target.
4. Monitor absolute and relative RMS error. Success requires an RMS error at most 5% of the target's RMS.
5. Use **Reset guess** for another attempt at the same target or **New target** for a new randomly generated challenge. **Reveal answer** displays the solution if you are stuck.

The guessed harmonics and solution spectrum aid interpretation. In the higher-level challenges, the given amplitudes or phases are locked as appropriate. The **Solved this session** counter is local to the current session; revealing the answer does not earn a successful match.

## 11. Investigations & theory

The guided activities are designed for active learning, not simply following instructions. Each card has a question, an **Open investigation** button, and a collapsible **Reveal explanation** section.

1. Read the question and write a prediction before looking at the simulation output.
2. Click **Open investigation**. The laboratory applies its preset and relevant control settings. This can replace a current drawing or image; use Undo to recover it if needed, or export important work before launching.
3. Change the settings, observe the plots, and record quantitative evidence.
4. Click **Return to investigation** (the banner identifies the activity). It returns you to the originating card without rerunning the preset. Reveal the explanation and reconcile it with your prediction.
5. Return to the laboratory mode using its tab if you want to continue the same experiment. Clicking **Open investigation** again reapplies the preset.

### The eleven linked investigations

| Investigation | Main question to explore |
|---|---|
| Gibbs phenomenon | Does increasing the number of modes remove ringing, or just localize it? |
| Two-mode projection | Does amplitude-ranked addition find a sparse signal more efficiently than frequency order? |
| Decay and smoothness | How are the rate of coefficient decay and function smoothness related? |
| Filtering a discontinuity | Can low-pass filtering improve RMS convergence while ringing persists? |
| Aliasing and folding | Which apparent frequency represents a signal sampled above Nyquist? |
| Leakage versus padding | Does zero padding actually resolve nearby frequencies? |
| Fourier uncertainty | What changes when the width of a localized function is halved? |
| Rectangular overlap | How do the widths of two rectangles determine their convolution? |
| Follow a dispersive packet | Do translation and spreading occur simultaneously? |
| Reciprocal-space grating | How are grating orientation and reciprocal-space peaks related? |
| Phase and amplitude | Can changing phase reshape a signal while preserving its amplitude spectrum? |

The tab also contains extended investigations organized into four stages: orthogonal projections and sparse representations; phase, complex vectors and filtering; sampling, transforms and convolution; and wave packets and two dimensions. These provide additional assignments beyond the eleven linked cards.

## 12. Fourier conventions and interpreting results

The coefficients of a function of period $L$ are

$$
c_0=\frac{1}{L}\int_{-L/2}^{L/2} f(x)\,dx,
$$

$$
a_n=\frac{2}{L}\int_{-L/2}^{L/2}f(x)\cos(2\pi nx/L)\,dx,
\qquad
b_n=\frac{2}{L}\int_{-L/2}^{L/2}f(x)\sin(2\pi nx/L)\,dx.
$$

These are projections onto orthogonal basis functions. The even part contributes to cosine coefficients (and possibly the mean); the odd part contributes to sine coefficients.

Parseval's identity for a square-integrable periodic function reads

$$
\langle f^2\rangle=c_0^2+\frac12\sum_{n=1}^{\infty}(a_n^2+b_n^2).
$$

The RMS projection error is

$$
\epsilon_{\rm RMS}=\sqrt{\langle(f-f_S)^2\rangle}.
$$

For any selected set $S$ of orthogonal modes, the captured mean square is $c_0^2+\tfrac12\sum_{n\in S}(a_n^2+b_n^2)$. Its ratio to the original mean square is the captured fraction. This relation explains the decrease in RMS error when adding any mode with nonzero amplitude.

Several important distinctions recur throughout the laboratory:

- A cutoff of 64 harmonics does not represent all Fourier content. In Draw & decompose, content at higher frequency remains in the sampled residual. In Harmonic synthesis, most presets use analytic coefficients and continuous RMS errors; in Draw and Filtering, coefficients and error diagnostics use sampled data.
- A curve approaching a jump need not converge uniformly. Finite RMS error can be small while local Gibbs ringing remains.
- A log-log decay slope near $-1$ is characteristic of nonzero coefficients of the square wave or sawtooth; a slope near $-2$ characterizes the triangle wave. A smooth periodic function usually has faster decay. A smooth expression with mismatched endpoints is not necessarily smooth after periodic extension.
- The amplitude of a Fourier mode is not its energy. For the real paired sine/cosine harmonic, the contribution to mean square is $A_n^2/2$.
- $k$ is angular wave number, whereas $f$ in Sampling & DFT is cycles per second. A factor of $2\pi$ connects the conventions.
- Fourier uncertainty products use RMS widths of normalized squared magnitudes. A spectral amplitude envelope width is generally different.
- Plots have finite resolution and extent. Use quantitative diagnostics for precision, and do not interpret numerical agreement between two uses of the same finite grid as proof of exact physical accuracy.

Except where the app specifies units (e.g., Hz, seconds, radians, image pixels, or reciprocal-space bins), the laboratory uses dimensionless numerical variables unless you assign physical units consistently.

## 13. Sharing, exports, and assignments

### Sharing laboratory settings

With the desired tab and controls selected, click **Copy settings link** in the header. Paste the resulting URL into an assignment, document, or email. If automatic clipboard access is unavailable, the application presents a selectable URL for manual copying. **About links** explains the constraints.

Version 3.2.1 includes the originating guided investigation in a link when appropriate. Reopening the link restores the supported settings and the activity context, so students can use **Return to investigation**.

For sharing with others, the HTML must be hosted at an accessible shared URL and serve as an executable webpage. A settings link generated from a local file path only works on a computer with that file at the corresponding path. For course deployment, host a known version on a stable web URL. A GitHub Pages URL, if configured, avoids a source-code viewer and may be more convenient than third-party HTML proxy services.

Settings links are **not** full-session saves. They do not reproduce custom cursor drawings, manual mode selections, uploaded images, edited/imported synthesis coefficients, a filter based on the current drawing, or randomized challenge targets. Noise realizations and session counters are also not preserved. The game link sets the difficulty, not the exact target. Valid applied mathematical expressions, ordinary presets and the supported control settings can be shared. The URL itself contains the settings, so do not put sensitive information in shared links.

### Available exports

| Mode | Button | Output |
|---|---|---|
| Harmonic synthesis | Export original + translated coefficients | `fourier_synthesis_coefficients.csv` |
| Draw & decompose | Export coefficients | `fourier_drawing_coefficients.csv` |
| Draw & decompose | Export drawing & fit | `fourier_drawing_and_fit.csv` |
| 2D Fourier transforms | Save reconstruction PNG | `fourier_filtered.png` |

Open CSV files in a spreadsheet or numerical analysis tool. Capture screenshots or record parameter values for tabs with no export button. Exports are for analysis and documentation; they are not general session restore files. Save your data before reloading or replacing a custom input.

### Suggested assignment workflow

For each investigation, record:

- The question and your prediction.
- The chosen preset, expression, and controls (include the period, harmonic order/count, or sampling rate where applicable).
- The plot or numerical measurements that support your conclusion.
- A short explanation of how the Fourier representation accounts for the observations.
- Any numerical limitations (truncation, aliasing, finite-cell effects or divergent variance) relevant to the experiment.

For example, in a Gibbs investigation, compare the overshoot percentage and distance from the jump for several values of $N$. Do not report only the RMS error; the two measures answer different questions.

## 14. Troubleshooting and accessibility

| Symptom | What to check |
|---|---|
| Controls are missing or partially visible | Expand **Controls and settings**; scroll the right-hand panel itself on desktop, or the page on narrow screens. |
| An expression is rejected | Check parentheses, explicit multiplication, supported names, and its domain across the whole sampled period. |
| Your one- or two-mode example has a residual | Use `L` in the trigonometric argument, or set $L=2\pi$ exactly for expressions using `sin(x)`. |
| Clicking Add mode does not change the curve | The added coefficient may be zero; inspect the spectrum or try amplitude-ranked order. |
| Fejér average cannot be selected | Use increasing harmonic number as the mode addition order. |
| Nonzero errors remain at 64 modes | Modes beyond the cutoff, sampling, boundary jumps, or filtering may contribute. |
| A wave packet appears to leave and re-enter | Reduce $\delta k$, use the follow view, and check the repetition distance. |
| Orientation/size sliders in 2D are disabled | A custom drawing or uploaded image is active. Select a preset explicitly to re-enable them. |
| No sound on Draw & decompose | Include a nonzero oscillatory harmonic; a constant mean is silent. Check browser audio support and volume. |
| Microphone does not start | Browser permission, a secure context, and a supported input device are required. This feature is optional. |
| Link does not copy automatically | Select and copy the displayed URL manually. If the state cannot be encoded, use the relevant export or record the controls. |
| Website displays HTML source rather than plots | Open the downloaded standalone file in a browser or the instructor's runnable hosted link. |

Keyboard navigation is available for tabs, ordinary controls and the two drawing interfaces. Use Tab to move through controls; arrows navigate tabs or sliders when focused, and Enter/Space activates buttons. The plots have accessible descriptions and numerical diagnostics, but interpreting detailed canvas geometry may still require the plots or assistance. A formal screen-reader/WCAG audit has not been completed.

Version 3.2.1 passed automated numerical and interface-state regression checks. Desktop browser testing was completed on versions 3.1 and 3.2; live visual verification of the v3.2.1 refinements, mobile/touch behavior, Safari/Firefox, and real-device microphone/audio tests were not completed as part of that release.

---
*Fourier Laboratory v3.2.1 — standalone interactive physics simulation.*
