# Blackbody Radiation Lab: User Manual

For `blackbody_radiation_lab_v3.html`

## What the lab does

The lab plots the light emitted by an ideal blackbody at any temperature from 2.5 K to 15,000 K. You can see the same spectrum per unit wavelength and per unit frequency, compare temperatures, and measure peaks, totals, and the power in any band.

Open the HTML file in a web browser. It needs no installation or internet connection.

## Quick start

1. Click **Sun** under *Source temperature*. Read the peak wavelength, peak frequency, and total exitance.
2. Click **Save current curve**, then set the temperature to 4000 K. Both curves appear on both plots.
3. Drag the dashed probe line on either plot. The table under the plot compares the two curves at that point.
4. Click **Lock axes** and move the temperature slider. The curve now grows, shrinks, and shifts on a fixed scale.
5. Click **Reset lab** to start again.

## Setting the temperature

- **Type a value** and press Enter for an exact temperature. Decimals are allowed. Values outside the range are changed to the nearest limit, and a message says so.
- **Use the slider** for quick changes. It is logarithmic, so equal distances are equal ratios.
- **Use a preset:** cosmic background, Earth's surface, human skin, incandescent bulb, Sun, or Sirius A.

## Controlling the plots

| Control | What it does |
|---|---|
| **Plot** checkboxes | Show the spectrum per unit wavelength, per unit frequency, or both |
| **Linear / Log–log** | Change both axes. Use log–log for very different temperatures or for approximations |
| **Normalize each curve to its peak** | Scale every curve to a height of 1, to compare shapes and peak positions |
| **+ and −** by each plot | Zoom one axis of that plot |
| **Fit axes now** | Fit both plots to all the curves |
| **Lock axes** | Keep the axes fixed while the temperature changes |

Next to each plot title you will see *auto-fit*, *axes locked*, or *zoomed*.

If a curve is off scale or too small to see, a notice appears with a button that fixes it.

### What you can show

- **Peak and probe:** the peak marker, probe line, and probe readings.
- **Spectrum bands:** ultraviolet, visible, infrared, and microwave regions.
- **Shade area under curve:** this area is the emitted power, but only on linear axes that are not normalized.
- **Rayleigh–Jeans** and **Wien approximation:** the two limiting forms at the current temperature.
- **Link probes and show matching intervals:** see below.

## Using the probes

Each plot has its own probe. Drag on the plot or use the slider under it. Tick **Follow peak** to keep the probe at the peak.

The probe keeps its wavelength or frequency when you change the temperature. If that value is outside the plot, the reading says so.

With **Link probes and show matching intervals** on, both probes mark the same light, with *ν* = *c*/*λ*. An orange strip on each plot covers the same range, from 5% below to 5% above the probe. The strips differ in width and height, but the area listed for each is the same.

## Comparing temperatures

You can save up to five curves. Each keeps its own color and dash pattern. Use **Remove** to delete one or **Clear** to delete all of them.

## Color and power

- **Apparent color** shows the color of the glow, not its brightness. Below about 800 K the glow is too faint to see, so no RGB values appear.
- **Where the power goes** lists the fractions in the ultraviolet, visible, and infrared. "Infrared and longer" includes microwaves.
- **Choose your own band** gives the fraction and the power between any two wavelengths in nanometers.

## Saving your work

- **Export CSV** saves 1,001 points per plotted spectrum over the range currently shown. Values are in physical units even if the plot is normalized. The approximations are not included.
- **Copy link to this setup** restores the temperature, saved curves, axis type, approximations, and probe positions. It does not restore zoom, locked axes, or the custom band.

## Reading the numbers

| Quantity | Unit |
|---|---|
| Total exitance, σ*T*⁴ | W m⁻² |
| Spectral exitance, *M*<sub>λ</sub> | MW m⁻² μm⁻¹ |
| Spectral exitance, *M*<sub>ν</sub> | MW m⁻² THz⁻¹ |

Exitance is power leaving each square meter of surface into all outward directions. To get radiance per steradian, divide by π.

A power of ten in an axis title applies to every number on that axis.

## Common questions

**Why don't the two peaks agree?** *M*<sub>λ</sub> and *M*<sub>ν</sub> are densities over different variables. The peak wavelength is not *c* divided by the peak frequency. For the Sun, the wavelength peak is 0.502 μm, but the frequency peak corresponds to 0.883 μm.

**Why does the curve hardly change when I change *T*?** The axes are refitting. Click **Lock axes**.

**Why can't I see the Earth's curve beside the Sun's?** Its peak is about 3 million times lower. Use **Log–log**, or normalize the curves.

**Why is "Save current curve" gray?** That temperature is already saved, or you have five curves. The message below the button says which.

## Limits of the model

- Every source is treated as an ideal blackbody. Real objects have an emissivity below 1.
- The Sun's 5772 K is its effective temperature, and its real spectrum has absorption lines.
- 288 K is the Earth's average surface temperature. Seen from space, its effective temperature is about 255 K.
- Colors are approximate and depend on your screen.

## For instructors

- The section **Guided investigations** at the bottom of the page has nine activities.
- You can prepare a link for a class by editing the address. For example, add this to the end of the page address:

  `?T=3000&saved=6000&scale=log&rj=1&wien=1`

- Links point to wherever the page was opened. Host the file on a website before sharing links; a link made from a file on your computer works only there.
