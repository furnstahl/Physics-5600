# Ideal Gas Laboratory: User Manual

For `ideal_gas_lab_v4.html`

## What the lab does

The lab simulates up to 800 molecules bouncing in a small box. You can measure pressure from wall collisions, do work with a piston, watch gases mix and reach equilibrium, and study random fluctuations. Measurements appear beside the predictions of kinetic theory.

Open the HTML file in a web browser. It needs no installation or internet connection.

## Quick start

1. The page opens with 120 heavy and 80 light molecules at 300 K.
2. Under *Experimental gas laws*, click **Apply constraints & start new series**. This fixes the volume and the number of molecules.
3. Wait for a few points to appear. Each point averages 10 ps, which takes 2 seconds at 1× speed.
4. Move the **Temperature** slider and wait for more points. Repeat for three or four temperatures.
5. Read the fit below the graph. It gives a slope and a value of Boltzmann's constant.

## Controls on every tab

| Control | What it does |
|---|---|
| **Pause / Run** | Stops and starts the motion |
| **Step** | Advances 0.1 ps while paused |
| **Speed** | At 1×, one second on the clock is 5 ps in the gas. Choose 0.2× to 10× |
| **Reset experiment** | Starts over but keeps your recorded rows. **Undo reset** brings the old run back |
| **Pressure unit, Temperature unit** | Change the units on readings and graphs. CSV files always use kPa and K |
| **Random seed** | The same seed, settings, and actions give the same motion. Reset after entering a seed |

**Keyboard:** click the chamber or reach it with Tab. The space bar pauses. Where the wall can move, the left and right arrows move it 0.1 nm, or 1 nm with Shift.

An asterisk after a reading means the current sample is not finished.

## Ideal gas law

Study how *P*, *V*, *N*, and *T* are related.

### Two views

- **Full lab:** all the variables and gas laws.
- **Temperature–pressure:** a simpler view with 40 heavy molecules at fixed volume. You can also couple the gas to a heat bath.

### Three pressures

| Reading | Meaning |
|---|---|
| **Wall momentum flux** | Measured from molecules hitting the walls |
| **Ideal gas law** | *Nk*<sub>B</sub>*T*/*V* |
| **With molecular size** | Prediction for molecules that take up space |

The measured pressure is about 6% above ideal at the starting settings. This is not an error. The molecules have a size, so their centers cannot reach the walls and they crowd one another. To remove the effect, set **Molecular size** to **Point particles**.

### Doing a gas-law experiment

1. Choose a relationship from the menu.
2. Click **Apply constraints & start new series**.
3. Change the free variable. For *P* vs *N*, use the + and − buttons.
4. Wait for complete samples. Samples that break the constraints are left out.
5. Read the fit.

*V* vs *T* cannot give an independent value of *k*<sub>B</sub>, because the page calculates the volume from the ideal gas law.

### Escape valve

**Open escape valve** lets molecules leave through a slit in the top. A panel compares each species' escape rate with theory and checks Graham's law. For a clean test, hold the temperature constant and use few molecules. In a crowded chamber the gas streams out and escapes faster than predicted.

## P–V work

Move the piston and follow the energy.

1. Choose a **Process**:
   - **Insulated (adiabatic):** no heat flows.
   - **Isothermal:** a heat bath keeps the temperature nearly constant.
   - **Isobaric:** heat is supplied to hold *Nk*<sub>B</sub>*T*/*V* constant.
2. Set the **Piston speed**. Use 0.02 nm/ps or less for a nearly reversible process.
3. Set the **Target piston position**, or drag the wall.

Slow processes take time. Halving the volume at 0.02 nm/ps takes about 50 seconds at 1×, so use 10×.

**Reading the graph:** the blue curve is *Nk*<sub>B</sub>*T*/*V*. The red steps are the average pressure on the piston, and the area under them is the work. The dashed curves are ideal and finite-size references.

**Signs:** *Q* is heat into the gas and *W* is work done on the gas, so Δ*U* = *Q* + *W*.

**Zero energy balance & path** makes the current state the new starting point. If you change the process or the temperature, the reversible column shows dashes until you zero again. *Q* and *W* keep adding up, which is what you need for a cycle.

## Energy

Compare speeds and kinetic energies with the Maxwell–Boltzmann distribution.

- **Average over time** smooths the histograms. The average restarts when the number of molecules or the total energy changes.
- **Start hot–cold mixture** mixes heavy molecules at 300 K with light ones at 1200 K. Watch their temperatures meet.
- Turn off **Intermolecular collisions** to see what happens without them.
- **Injection temperature** sets the temperature of molecules you add.

## Diffusion

1. Set the number, mass, radius, and temperature for each side.
2. Click **Prepare / reset partition**.
3. Click **Remove partition**.

Solid curves are measured and dashed curves are predicted. The table lists the mean free path and diffusion coefficient.

**At the starting settings this is mostly free flight, not diffusion.** The mean free path is a large fraction of the box. For true diffusion, use 400 molecules on each side with a radius of 200 pm.

The predictions assume equal temperatures and equal numbers on the two sides.

## Fluctuations

Measure how much a small gas varies about its average.

1. Choose an ensemble: **Microcanonical** (isolated, fixed energy) or **Canonical** (heat bath).
2. Set the number of molecules and the temperature, then click **Prepare new ensemble**.
3. Click **Collect samples quickly**.
4. Choose an observable and compare the measured spread with the ideal value.

**Check the "Independent samples" column.** Samples taken close together are alike, so 1,000 samples may hold only a few dozen independent ones. A note appears when there are too few. Collect more samples or use a longer interval.

**Finite-size scaling** draws separate random samples at seven sizes from 10 to 800 molecules. It shows the relative spread falling as 1/√*N*.

## Saving your work

- **Record state** adds the current values to a table, and **Export CSV** saves that table.
- Most panels have their own export button for gas-law series, time series, P–V paths, mixing, temperatures, escape, and fluctuations.
- **Copy link to this setup** prepares a fresh gas with the same settings and seed. It does not restore collected data.

## Common questions

**Why does the measured pressure jump around?** It comes from a limited number of wall hits. Choose a longer **Collision sample**.

**Why did my new points not appear?** The gas no longer matches the series. Read the note above the graph, then apply the constraints again.

**Why is a control gray?** The current constraint or process fixes that variable.

**Why does a fast compression take more work?** The piston hits molecules before the gas can adjust. The process is irreversible.

**Why is the simulation slower than the speed I chose?** With many hot molecules, 10× can be more than the computer can handle. The physics is still correct.

## Limits of the model

- Molecules are smooth hard spheres that do not attract one another.
- They do not rotate or vibrate, so *C*<sub>V</sub> is (3/2)*k*<sub>B</sub> per molecule. The heavy molecules have the mass of N₂, but real N₂ stores more energy.
- The box is only a few nanometers wide, so fluctuations are far larger than in everyday gases.
- Predictions with molecular size agree with the simulation to about 1% in ordinary conditions and about 3% in the most crowded chamber.

## For instructors

- Each tab has its own **Guided investigations** at the bottom of the page. **Model and definitions** describes the method.
- You can prepare a link by editing the address. For example, add this to the end of the page address:

  `?tab=explore&proc=isothermal&piston=0.02&speed=10&seed=42`

- Tab names for links are `ideal`, `idealFocus`, `explore`, `energy`, `diffusion`, and `fluct`.
- Links point to wherever the page was opened. Host the file on a website before sharing links; a link made from a file on your computer works only there.
