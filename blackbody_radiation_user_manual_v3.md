# Blackbody Radiation Lab — User Manual

**Physics 5600: Thermal Physics**  
**Student handout** • Companion to `blackbody_radiation_lab.html` (revised December 2026, version 2)

## 1. Purpose

Investigate thermal radiation as a continuous spectrum, and learn why its shape depends on the spectral coordinate. By the end of the lab, you should be able to:

- Test Wien's displacement laws and the Stefan–Boltzmann law.
- Distinguish spectral radiant exitance from total radiant exitance.
- Transform a spectral density correctly between wavelength and frequency.
- Interpret visible-light fractions, temperature scaling, and blackbody colors.
- Explain the Rayleigh–Jeans and Wien limits and the ultraviolet catastrophe.
- Use logarithmic and dimensionless representations to compare sources that span many orders of magnitude.

## 2. Getting started

1. Open the HTML file in a modern browser, or open the instructor's hosted link. The lab is self-contained; no installation or network connection is needed once the HTML is loaded.
2. Begin with **Reset lab**. The default reference is the Sun (5772 K).
3. Move **Temperature**, enter a temperature in kelvin, or select a reference-temperature button. The available range is 2.725–15,000 K.
4. Select both **Wavelength (Mλ)** and **Frequency (Mν)** in the plot controls. Try the 3000 K and Sun cases before undertaking the investigations.

### Controls

| Control | Purpose |
|---|---|
| Temperature / reference buttons | Set the blackbody temperature; examples include the cosmic microwave background (CMB), Earth (effective and surface), human skin, incandescent bulb, Sun and Sirius A. |
| Plot | Independently show wavelength and frequency spectra. |
| Quantity | Show spectral exitance, power per logarithmic interval, or dimensionless Planck shapes. |
| Normalize each to its Planck peak | Compare relative shapes; normalized height no longer represents absolute emitted power. |
| Peak markers and probes | Show peak and probe readouts. Enter a physical coordinate or drag on a plot. **Follow this peak** makes that probe track the peak. |
| Link probes (same photon) | Associate the two probes by the reciprocal wavelength–frequency transformation. |
| Spectrum bands / Shade area under curve | Indicate spectral regions and highlight the area under the active spectrum where appropriate. |
| Rayleigh–Jeans / Wien approximation | Overlay the two limiting approximations on the Planck result. |
| Auto-fit axes / Fit curves / Fit this plot | Automatically rescale both plots, fit the curves, or fit one plot. Turn off auto-fit for comparisons on fixed axes. |
| Log x / Log y, zoom ± | Change either axis to a logarithmic scale or zoom horizontally/vertically. Log axes require positive bounds. |
| Set axis limits | Enter minimum and maximum x and y values for an individual plot; select **Apply limits**. Limits use units for the selected quantity. |
| Save current curve / Clear | Save up to five distinct temperatures and compare them with the current one. Colors and dash styles remain fixed; remove saved curves or clear the comparison when no longer needed. |
| Compare corresponding spectral intervals | Enable **Highlight interval**, select wavelength or frequency, enter bounds, and choose **Apply interval**. **Visible band** and **Around peak** provide shortcuts. |
| CSV data | Select physical spectra or displayed curves and units, then **Export CSV**. |

The probe can retain a physical coordinate that is outside the displayed range. A missing marker is not evidence that the probe coordinate was lost; adjust the view before reading it. Turn off **Follow this peak** when comparing emission at fixed wavelength or frequency.

### Reading the outputs

- $M_\lambda$: spectral radiant exitance per wavelength interval. The physical axes use μm and MW m$^{-2}$ μm$^{-1}$.
- $M_\nu$: spectral radiant exitance per frequency interval. The physical axes use THz and MW m$^{-2}$ THz$^{-1}$.
- $M=\sigma T^4$: total radiant exitance (W m$^{-2}$), irrespective of graph limits.
- Fraction of total emitted power: integrated over a specified wavelength or reciprocal frequency band, divided by $M$.
- Apparent color: an illustrative CIE-based sRGB display color, normalized and gamut-clipped. It is not a measure of brightness or a calibrated prediction of human perception.

The visible-power convention is 380–750 nm (0.380–0.750 μm); ultraviolet is below 380 nm and infrared is above 750 nm. The visible RGB calculation uses a separate color-matching wavelength range. Earth's 255 K effective radiating temperature and 288 K mean surface temperature are different physical concepts. The CMB is a radiation field, not an emitting surface.

## 3. Physics reference

Planck's law for radiant exitance from a blackbody, integrated over the outward hemisphere, in SI units:

$$
M_\lambda(\lambda,T)=\frac{2\pi hc^2}{\lambda^5}\frac{1}{e^{hc/(\lambda k_BT)}-1},
\qquad
M_\nu(\nu,T)=\frac{2\pi h\nu^3}{c^2}\frac{1}{e^{h\nu/(k_BT)}-1}.
$$

Here $h$ is Planck's constant, $c$ the speed of light, and $k_B$ Boltzmann's constant. Spectral radiance for an isotropic blackbody surface is $B=M/\pi$ in the corresponding representation. $M_\lambda$ and $M_\nu$ are densities with respect to different variables; their numerical values and units are not interchangeable.

Useful conversions:

$$
\nu(\mathrm{THz})=\frac{299.792458}{\lambda(\mu\mathrm m)},
\qquad
1\ \mathrm{MW}=10^6\ \mathrm W.
$$

For corresponding positive intervals,

$$
\int_{\lambda_1}^{\lambda_2}M_\lambda\,d\lambda
=\int_{c/\lambda_2}^{c/\lambda_1}M_\nu\,d\nu.
$$

For dimensionless plots define $x=h\nu/(k_BT)=hc/(\lambda k_BT)$. For logarithmic-interval plots use the quantities $\lambda M_\lambda$ and $\nu M_\nu$. The physical power is the area when integrated with respect to $\ln\lambda$ or $\ln\nu$ (not the linear spectral coordinate).

## 4. Guided investigations

These numbers follow the HTML's **Guided investigations** list. Keep a record of settings, units, and measurements. Predict before measuring.

### BB1. Doubling temperature

Save the 3000 K curve. Set 6000 K. Use unnormalized physical spectra and fit both curves. Record peak positions in both coordinates, peak heights and total exitance.

| Quantity | 3000 K | 6000 K | Ratio (6000/3000) |
|---|---:|---:|---:|
| Peak wavelength (μm) | | | |
| Peak wavelength-density height | | | |
| Peak frequency (THz) | | | |
| Peak frequency-density height | | | |
| Total exitance (W m$^{-2}$) | | | |

Explain the reported factors of 2, 32, 8 and 16 using Planck's law.

### BB2. Different peak positions

Select Sun (5772 K); show both physical spectra with peak markers. Calculate $c/\nu_{\max}$ in μm and compare with $\lambda_{\max}$. Compare the physical integrated powers. Explain the difference in peaks without suggesting that photons have two different energies.

### BB3. Visible light

Choose Incandescent bulb (2700 K), then Sun. Record visible, infrared and ultraviolet fractions. Compare where the peaks lie. Explain why a hot filament emits so much infrared. Distinguish a radiant-energy fraction from optical efficiency in lumens per watt or electrical-to-light efficiency.

### BB4. Earth and Sun

Save Earth (surface) at 288 K and Sun. Show both on log x and log y, then compare using **Normalize each to its Planck peak** on physical plots. Record the two wavelength peaks and estimate the ratio of peak heights with normalization off. Discuss how thermal imaging and visible sunlight relate to the spectra. What information does normalization hide?

### BB5. Fixed-wavelength comparison

Turn off **Follow this peak**. At Earth surface temperature, enter $\lambda=10\ \mu$m in the wavelength probe; save the curve. Change to 5772 K without moving the probe (fit ranges or use log axes if necessary). Record both spectral exitances and their ratio from the probe table. Repeat at another wavelength. Can the cooler ideal blackbody ever exceed the hotter one at the same wavelength?

### BB6. Zoom and integrated power

At fixed temperature, record $\sigma T^4$. Zoom on both axes and change axis limits; record it again. Contrast total exitance with the shaded visible portion of a graph. Does changing what is plotted change the radiation?

### BB7. Fixed versus automatic axes

At 3000 K use fit, turn off **Auto-fit axes**, and increase temperature gradually. Observe peak displacement, height and any off-scale warning. Re-enable auto-fit. Which display better communicates absolute changes? Which better shows shape at each temperature? Explain how both views can be useful.

### BB8. Reciprocal intervals

Select Sun. Enable linked probes. In **Compare corresponding spectral intervals**, enable highlight and enter 0.4–0.7 μm in wavelength. Record the converted frequency endpoints, two integrated powers, fraction and relative numerical difference. Repeat using the frequency coordinate. Why are both integrals equal, although widths and density peaks differ?

### BB9. Limiting forms

Use a representative temperature such as 3000 K; enable both approximation curves. With logarithmic axes, compare on both sides of the peak. Identify which side satisfies $x\ll1$ or $x\gg1$. Explain the classical ultraviolet catastrophe. Do not interpret the approximation curves as independent added sources.

### BB10. Universal curves

Save 3000, 6000 and another temperature. Select **Dimensionless Planck shapes**. Examine the separate wavelength and frequency shapes as functions of $x$. Compare the peaks in $x$. Explain the collapse and why a reduced curve is not automatically a density per unit $x$.

### BB11. Logarithmic intervals

Select **Power per logarithmic interval**. Link the probes and choose a photon coordinate, e.g. $\lambda=1\ \mu$m. Compare the plotted quantities $\lambda M_\lambda$ and $\nu M_\nu$ there. Verify equality and compare peak coordinates on both plots after reciprocal conversion. Explain how to integrate this representation for power.

### BB12. Cosmic microwave background

Save Sun and select CMB (2.725 K). Use log axes and, if needed, manual ranges that include both peaks. Record both CMB peak coordinates, compare them with Sun, then switch to dimensionless plots. Explain why CMB is a microwave observation and why the dimensionless curves still coincide. What does the illustrative color display mean at this temperature?

## 5. Export and report

Use **Physical spectra (original units)** for numerical calculations and comparisons across temperatures; use **Displayed curves and units** to document a transformed representation. The latter can include normalized or dimensionless values; do not integrate those as physical densities. Physical exports use finite plotting ranges/sampling (fitted physical ranges in dimensionless mode), not an exact integral over $0<\lambda,\nu<\infty$.

For a notebook, inspect column headers and units before plotting. Keep the wavelength and frequency density columns on their own axes. If plotting in Python, use an appropriate numerical integral and unit conversion; for finite-range or sparse data, differences from $\sigma T^4$ are expected.

Suggested submission: the BB1 table, one log-scale comparison plot, BB8 reciprocal-band results, and a short explanation for each investigation. Include axis representation, temperature, and whether curves were normalized. Round to the precision supported by the simulation.

## 6. Troubleshooting and model limits

- A temperature-dependent peak can lie outside fixed limits: fit or expand the range. A probe may remain outside the view after a temperature change.
- Log y cannot display zero; negative or zero axis limits are invalid in log mode.
- This is an ideal opaque emitter with emissivity one. Real stars, skin, filaments, atmospheres and detectors are not perfectly described by a single blackbody temperature.
- Apparent RGB color and visible fraction are not the same observable. At low temperature the visible emission is negligible even though infrared or microwave radiation is nonzero.
- At a fixed distance the flux from a real source additionally depends on area, geometry, absorption and distance. This lab reports power per emitting area, not total luminosity.
