# Ideal Gas Laboratory — User Manual

**Physics 5600: Thermal Physics**  
**Student handout** • Companion to `ideal_gas_lab.html` (revised January 2027, version 5)

## 1. Purpose

This molecular-dynamics laboratory links particle motion to pressure, temperature, thermodynamic work, equipartition, diffusion, mixing and equilibrium fluctuations. The simulations are classical and three-dimensional (the chamber is drawn in front projection). The heavy and light species have masses 28 u and 4 u. Both carry only three translational velocity components; the heavy species is not a full rotating or vibrating model of an N₂ molecule.

The lab's finite-radius particles approximate hard spheres with elastic collisions. Thus the instrument can measure departures from the ideal gas law, especially at high density. Understanding measurement uncertainty and model limitations is part of the experiment.

## 2. Getting started and shared controls

Open the HTML file in a recent browser (or open the instructor's hosted link). All calculations run locally without external libraries. The five experiment tabs retain separate working states:

| Tab | Main questions |
|---|---|
| Ideal gas law | How do microscopic wall collisions produce pressure? How do N, V and T determine pressure? |
| P–V work | How do moving walls and heat change the energy? What changes in slow versus fast processes? |
| Energy | What do molecular distributions and equilibration reveal about temperature and mass? |
| Diffusion | How do two gases mix, and how do ballistic motion, collisional transport and entropy differ? |
| Fluctuations | How do ensemble choice, system size and temporal correlations affect measured fluctuations? |

Start with **Ideal gas law → Full lab**, then **Reset experiment** if required. Default chamber dimensions in the full gas-law and P–V experiments are 10 × 7 × 5 nm, with width adjustable from 4 to 18 nm; depth is included in the volume. Default full-lab populations are 120 heavy and 80 light particles at 300 K. The Energy, Diffusion and Fluctuations tabs use their own starting conditions. The focused Temperature–pressure view has fixed volume and 40 heavy particles.

### Shared interface

**Finding and scrolling the controls.** In a wide browser window, the experiment controls are in a scrollable sidebar on the right. Place the pointer over that sidebar and scroll using a mouse wheel or trackpad to reach the remaining controls. Keyboard users can Tab to the **Experiment controls** region and scroll with the arrow keys or Page Up/Page Down while the region itself is focused. When a slider is focused, its arrow keys adjust its value instead. In narrower windows, scroll the main page; on phones, the experiment controls appear below the chamber.

**Changing the temperature on startup.** In **Ideal gas law → Full lab**, find **Constraint** and select **Nothing (free variables)** if you want to change the temperature freely. Immediately below Constraint is **Chamber & thermal control**, above Gas composition. Move the **Temperature** slider (20–1500 K in the full lab), or use **Remove heat −25 K** and **Add heat +25 K**. The chamber-width slider is in the same panel. The Temperature–pressure view instead shows a **Thermal control** panel with a 100–1000 K temperature range and fixed chamber volume and particle number.

- **Pause/Run**, **Step**, and **Speed** control simulated time; pauses stop evolution. Speed changes how much simulated time passes per real second, not the selected physical sample interval or piston velocity. The stopwatch reads simulated time in picoseconds.
- **Molecular chamber**: colored particles distinguish species (or tagged/untagged in Fluctuations); opacity encodes depth. The width control or movable wall (when unlocked) changes chamber width. Keyboard users can select the chamber and use space to toggle run/pause, and arrow keys to change width when appropriate.
- **Chamber & thermal control**: change the chamber width and temperature where permitted by the selected constraints or thermodynamic process. The temperature slider and heat buttons change gas kinetic energy (or the thermostat target when a bath is active). Heating by rescaling is an idealized energy input, not a microscopic model of conduction.
- **Gas composition**: add/remove one or 50 particles, up to 800 in the applicable tabs. **Evacuate chamber** removes gas. **Open escape valve** enables particle escape where available. Close the valve for closed-system experiments.
- **Intermolecular collisions**: toggle interparticle elastic collisions, not reflection from the chamber walls. Use **Physical radius scale** and **Apply radius scale** to reduce radii. Zero represents collisionless point particles, with minimum visible drawing size. Radii in the full gas modes scale together, starting from 150 pm (heavy) and 75 pm (light).
- **Display & instruments**: choose pressure unit (atm, bar, kPa, Pa), temperature display (K or °C), collision sample interval, dimensions, velocity vectors, collision counters, stopwatch and impact markers where available. Physical temperature ratios and theory use kelvin; some setup entries explicitly remain in kelvin or kPa.
- **Plot axis limits**: choose a plot, enter limits in its displayed units, **Apply limits**, **Lock current**, or **Auto fit**. Blank bounds are automatic.
- **Reproducibility**: set seed and **Reset with seed**. A seed fixes the initial random stream, but exact reproducibility also needs the same settings and changes at the same simulated times. **Copy settings link** preserves starting settings, not live particle positions or collected data.
- **Experiment data**: **Record state**, **Export CSV** and **Clear**. Reset archives completed trajectories and preserves recorded states; **Previous runs** exports or clears archived datasets. Use specific panel exports for full histories. Save data before starting a new experiment or deliberately clearing records.

### Reading the instrumentation

Instantaneous temperature is derived from the sum of translational kinetic energies:

$$
U=\sum_j \tfrac12 m_jv_j^2,\qquad T=\frac{2U}{3Nk_B}.
$$

The displayed *ideal* pressure is $P_{\rm id}=Nk_BT/V$. The *measured wall pressure* is a momentum-flux estimate based on total normal impulses to the six physical walls divided by area and sampling time. It is noisy for small N or short sample periods. A starred sample is incomplete. The two pressures are not identical observables.

Temperature uses K in formulas. Useful conversions: 1 nm = $10^{-9}$ m; 1 ps = $10^{-12}$ s; 1 nm/ps = 1000 m/s; 1 nm³ = $10^{-27}$ m³; 1 kPa nm³ = $10^{-24}$ J; 1 eV = $1.602176634\times10^{-19}$ J; $k_B=8.617333262\times10^{-5}$ eV/K.

## 3. Ideal gas law: controls, theory and investigations

### Using the tab

Select **Full lab** for composition, piston-width and temperature controls, or **Temperature–pressure** for a focused fixed-N, fixed-V experiment. In the focused experiment, **Couple gas to heat bath** uses an Andersen thermostat: velocities are redrawn stochastically, with adjustable renewal time. The target temperature and instantaneous gas temperature can differ.

In **Constraint**, choose which variables are held fixed. In **Experimental gas laws**, choose P–T, P–V, P–1/V, V–T, or P–N, select **Apply constraints & start new series**, and change the free variable(s). Wait for a complete collision window at each setting. **Record every completed sample** can be enabled for automatic recording, or disable it and use **Record latest sample** to control the dataset. Only compatible windows enter the series. **Show fit**, **Constrain intercept to zero** and fit x bounds configure the model fit. Fit coordinates are canonical (K, kPa, nm³ or the labeled inverse-volume unit). The finite-size curve is a theoretical approximation for the reference composition.

Read **Where does pressure come from?** for collision rate, mean normal impulse and their product. **Set reference to latest sample** supports ratios. **Response over time** plots completed pressure and temperature windows.

### IG1. Microscopic origin of pressure and mass

At fixed $N,V$ and composition, choose 300 K and wait for a complete window (use 10–20 ps, or longer to reduce noise). Set the sample as reference. Increase to 600 K, allow another window and compare ratios of mean speed, collision rate, mean normal impulse and pressure.

Then prepare equal-N pure heavy and pure light samples at the same T and V (unlock N and replace the composition; use small radii to minimize different wall and excluded-volume effects). Compare these observables. Explain how the collision-frequency and impulse changes combine. Which pressure is an independent measurement?

### IG2. Temperature, volume and pressure

1. Choose **P vs T**, apply constraints, and collect values at several temperatures such as 200, 300, 400 and 600 K.
2. Choose **P vs V**, apply constraints, and vary width (e.g. 8, 10, 12, 15 nm); check $PV$.
3. Choose **P vs 1/V** and repeat as a linearized check. Record the actual T for each sample.

For each, compare measured and ideal pressure and estimate $k_B$ from a fit in which appropriate. Compare free-intercept and zero-intercept fits and residuals. Note the selected radius and sample duration. A line through the programmed ideal pressure would not constitute an independent measurement of $k_B$.

### IG3. Other gas laws and fitting

Choose **P vs N** at fixed T and V; vary N while keeping track of species fractions. Test linearity. Where possible use small radii or a single species to isolate the gas-law behavior. Choose **V vs T** at fixed ideal pressure and compare V/T. In **Constraint** choose **Pressure P — adjust volume**, vary N while holding T unchanged, and test V/N. Explain why a relationship imposed algebraically by the lab is not an independent mechanical test of the same equation. The moving-piston experiment addresses mechanical work separately.

Suggested record:

| Relationship | Fixed quantities | Independent variable and units | Measured quantity and units | Fit slope ± uncertainty | Inferred $k_B$ |
|---|---|---|---|---|---|
| P–T | | | | | |
| P–1/V | | | | | |
| P–N | | | | | |

### IG4. Finite-size effects

At 300 K, compare **Ideal gas**, **Wall exclusion only**, **Wall + dilute virial estimate**, **Measured wall pressure**, packing fraction $\eta$, and measured compressibility $Z=P_{\rm wall}V/(Nk_BT)$. Repeat with smaller radii (select scale and **Apply radius scale**) and for different N or volume. Wait for equilibration and complete windows. At radius zero, interparticle collisions vanish.

The center of a sphere of radius $r_i$ cannot approach a wall closer than $r_i$. For independent species in a box of width $w$, height $H$ and depth $D$, the pressure perpendicular to width is

$$
P_x=\sum_i\frac{N_i k_BT}{HD(w-2r_i)}.
$$

The physical wall-area-weighted average gives the wall-only estimate. The lab adds the leading bulk second virial term ($n_d$ denotes number density, not row count):

$$
\eta=\sum_i\frac{4\pi N_i r_i^3}{3V},\quad
B_2=\sum_{i,j}x_i x_j\frac{2\pi(r_i+r_j)^3}{3},\quad
Z_{\rm bulk}\approx1+n_dB_2.
$$

Here mole fractions $x_i=N_i/N$, and $n_d=N/V$. The combined confined-gas estimate neglects higher-density and wall–interaction corrections. Discuss whether the measured discrepancy is sampling error, systematic physical correction, or both.

### IG5. Escape and effusion

For a dilute equilibrium gas with a small aperture, the rate for species i is

$$
R_i=n_iA_i\sqrt{\frac{k_BT_i}{2\pi m_i}}.
$$

Select both species with comparable starting populations and temperatures. The full-gas valve uses an adjustable circular aperture. Its radius control is a physical radius; a finite sphere has a smaller center-accessible area $A_i=\pi\max(0,r_{\rm hole}-r_i)^2$. For a strictly equal-radius comparison in this interface use radius scale zero (collisionless point particles); the two default nonzero radii cannot be independently equalized in the valve experiment. Alternatively retain finite radii and include their area correction.

Open a small valve and inspect **Effusion and escape**. Compare initial density-normalized rates or early cumulative counts with their predicted curves; larger samples improve precision. Record populations, temperature, aperture size, cumulative escaped counts, expected counts and mean escaped energy. Close the valve. What mass dependence is predicted at equal accessible areas, densities and temperatures? What changes during depletion? Is the effusion formula applicable if the aperture is large compared with the mean free path? Discuss effusive cooling.

## 4. P–V work: thermodynamics

### Controls and interpretation

In **P–V work**, width is moved mechanically rather than by coordinate rescaling. Set target width, **Piston speed** (0.005–0.8 nm/ps) and process:

- **Manual heating / piston**: heat and target width independently.
- **Adiabatic (isolated)**: no applied heat, piston moves. Keep valve closed and particle count fixed.
- **Isothermal (thermostat)**: velocity rescaling maintains the selected target kinetic T; heat exchanged is tracked.
- **Isobaric (piston feedback)**: adjust target pressure (kPa) with **Set target**; piston responds to measured impacts. Add/remove heat slowly and allow feedback to settle. Pressure is not exactly constant during noisy transients or at width limits.
- **Isochoric (fixed piston)**: heat at fixed volume.

**Zero energy balance & path** establishes the first-law reference (earlier path is archived when available). **Set curve reference** sets the origin for dashed ideal isotherm and adiabat without zeroing the energy ledger. Use overlay toggles for measured piston, ideal instantaneous pressure, adiabat and isotherm. **Export P–V CSV** includes time-averaged piston and work-weighted pressures.

Closed system sign convention:

$$
\Delta U=Q+W_{\rm on},\qquad W_{\rm on}=-\int P_{\rm piston}\,dV.
$$

The collision ledger computes work directly from changes of kinetic energy at piston impacts. Time-averaged piston pressure counts normal impulses per piston area/time. Displacement-weighted pressure on each moving segment is constructed from the actual collision work divided by displacement, so its area gives that work. For open valve operation escaped kinetic energy must also be subtracted from the energy ledger. Adding or removing particles manually resets the energy reference; do not do it during a closed-system cycle.

### IG6. Adiabatic compression: slow versus fast

Start a closed experiment at width 10 nm, T near 300 K, and known N. Select adiabatic, set curve reference, zero ledger and compress to width 5 nm. Record final T, P, work and residual. Repeat from the same initial state with very different piston speeds (e.g. 0.05 and 0.35 nm/ps; slowest 0.005 is possible if you allow sufficient time). Use run speed to reduce waiting without changing programmed piston speed.

| Piston speed (nm/ps) | Initial/final V | Initial/final T | $Q$ (eV) | $W_{on}$ (eV) | $\Delta U$ (eV) |
|---:|---|---|---:|---:|---:|
| | | | | | |
| | | | | | |

Compare $TV^{2/3}$ and $PV^{5/3}$ for the reversible monatomic ideal reference. Explain why speed and finite radius can affect the comparison. Use small nonzero radii for a dilute collisional test, but ensure the simulation can equilibrate.

### IG7. Piston pressure and rapid expansion

Compare time-averaged piston pressure, work-equivalent pressure and instantaneous ideal pressure along a rapid compression and expansion. Allow re-equilibration after the wall stops and observe pressure traces. Compare the numerical work from the work-weighted integral to the energy ledger and residual. Explain why the ideal-pressure area need not agree in an irreversible process, and why a noisy finite-window piston estimate alone may not integrate exactly to work.

Repeat width changes in **Ideal gas law**, which rescale coordinates without moving a physical piston. Explain why it is not a mechanical first-law experiment.

### IG8. Isothermal, isobaric, isochoric and cycles

At fixed N with the valve closed, set isothermal and compress or expand slowly; compare with the ideal isotherm. Then select isochoric and increase temperature; compare Q and ΔU. Select isobaric feedback, target a stable pressure and add heat in small increments, allowing settling. Compare with the ideal isobaric relationships.

Construct an illustrative cycle without zeroing the ledger between segments: e.g. start at width 10 nm and 300 K, compress isothermally to 7 nm, heat at fixed width to 450 K, expand isothermally at 450 K to 10 nm, cool at fixed width back to 300 K. Use curve reference and zero only at the start of the cycle. Compare net W, Q and ΔU. Identify conditions under which a path approximates reversible textbook calculations. Is an ideal reversible cycle guaranteed by selecting a label in the menu?

## 5. Energy: distributions and equilibration

### Controls and theory

Use **Molecular distributions**, **Maxwell–Boltzmann curves**, and **Thermal equilibration**. Default energy-tab populations are 150 per species. **Injection temperature → Set independently** and its slider allow injection of a hot/cold component. Toggle **Intermolecular collisions**. **Accumulate time-averaged histograms** collects normalized histograms on fixed bins. **Restart histogram** clears the accumulation; inspect any overflow counts after temperature changes. The theoretical curves use the total kinetic temperature (averaged during accumulation), i.e. an equilibrium comparison. Separate species temperatures are essential away from equilibrium.

For a classical 3D Maxwell gas at equilibrium:

$$
\bar v=\sqrt{8k_BT/(\pi m)},\quad v_{\rm rms}=\sqrt{3k_BT/m},\quad
\langle E\rangle=\tfrac32 k_BT.
$$

The energy density is proportional to $\sqrt E\,e^{-E/k_BT}$. Velocity widths depend on mass; the kinetic-energy distribution at common T does not.

### IG9. Equipartition

At equal T, compare mean and RMS speeds for the 28 and 4 u species, and compare their mean kinetic energies and normalized distributions. Record the predicted mass-ratio scaling and measured ratios. In what sense do the two species have the same temperature?

### IG10. Thermal equilibration

Disable collisions. Set independent injection temperature (e.g. 900 K) and add light particles to a cooler gas. Observe each species temperature history with collisions off; then enable collisions and watch exchange of energy. Keep valve closed after injection. Explain what fixes the final temperature and how the equilibration signal differs from instantaneously rescaling all velocities.

### IG11. Distribution shapes and averages

Change equilibrium temperature and compare the speed and kinetic-energy histogram means and widths. At a fixed T accumulate time-averaged histograms only after equilibration. Compare with an instantaneous histogram and Maxwell–Boltzmann curves. Explain why accumulation reduces sampling noise and why sampling correlated snapshots does not create independent samples.

## 6. Diffusion: mixing, transport, entropy

### Controls and theory

In **Initial conditions**, set A (left) and B (right) counts, masses, radii (pm), and temperatures (K). Select **Prepare / reset partition** to apply changes; **Remove partition** begins the experiment. The initial two regions are equal halves. Default width is 14 nm. The density graph uses 14 spatial bins. Mixing graphs show the fraction of A on the right and B on the left; net crossing flow is signed positive to the right, averaged over a sample window. Uniform equilibrium corresponds to about 50% of each species on the opposite side, with fluctuations.

**Species centers of mass**, **Net flow across midpoint** and **Intermolecular collisions** are optional. **Transport theory and mixing entropy** displays approximate mean free paths, tracer diffusion coefficients, MSD and coarse-grained entropy. Enable Fick theory for equal counts and initial T with collisions; set **Common D** to compare a chosen diffusion coefficient or leave blank for the lab's heuristic estimate. The diffusion approximation may fail in a small or collisionless chamber.

### IG12. Mass dependence

Prepare equal counts, equal radii and equal T (e.g. 150 each, 100 pm, 300 K) with different masses. Release partition. Record other-side fractions, density distributions and approximate mixing time. Repeat with equal masses. Does a mass difference change equilibrium fractions or chiefly the time evolution? Explain why a two-species mixture need not follow a simple independent tracer model.

### IG13. Mean free path and diffusion

Vary one of radius, number density, temperature at a time, keeping other settings explicit. Compare mean free path, tracer D estimates and rate of mixing. In dilute kinetic theory an identical hard-sphere gas has

$$
\lambda_{\rm mfp}=\frac1{\sqrt2 n_d\pi d^2},\qquad
D\sim\frac{\bar v\lambda_{\rm mfp}}3 .
$$

The lab estimates species collision rate from mixture cross sections and relative thermal speeds. Study when $\lambda_{\rm mfp}$ is small or large compared with chamber width. Discuss validity of a constant-D Fick equation and the direction of observed changes.

### IG14. Ballistic motion, Fick theory and entropy

Compare collisional mixing with collisions disabled, using the same initial conditions and seed if feasible. Observe MSD from release, and assess the regimes proportional to $t^2$ and $t$ and eventual finite-box saturation. For collisional equal-count, equal-T initial conditions, overlay Fick step-profile theory and try a different common D. Explain why the overlay is not expected to be exact. Describe how the coarse-grained entropy changes.

For distinct ideal species initially separated at the same T and pressure, final mixing entropy is

$$
\Delta S_{\rm mix}=-k_B\sum_iN_i\ln x_i.
$$

The graph instead estimates local composition entropy from finite spatial bins. Compare its late-time value with the ideal expression (for equal 150+150 particles, predict the equilibrium value before running). Explain why the finite-bin statistic need not be monotonic and can fluctuate below the ideal value.

## 7. Fluctuations: equilibrium and sampling

### Controls and ensemble definitions

Choose **Microcanonical (N,V,U fixed)** or **Canonical (N,V,T fixed)**, N and reference temperature, renewal time (canonical only), then **Prepare new ensemble**. The box is fixed at 10 × 7 × 5 nm. Orange particles are a permanently tagged group of $M=\lfloor N/2\rfloor$ molecules, not the particles currently in the left half; both subsets are useful but different observables.

An isolated trajectory has conserved total kinetic energy. The canonical Andersen bath redraws velocities according to the Maxwell distribution and allows total energy to fluctuate. Choose **Sample interval / pressure window**; population and energy observables are recorded at the end of each interval, and pressure uses the average momentum transfer during it. Changing interval clears active statistics (the previous sample set is archived when available). **Collect 200 samples quickly** advances simulated time efficiently; it does not make samples independent.

Read the time series, sample distribution, statistics table, **Time correlations and effective sampling**, and **Finite-size scaling**. The size sweep generates independent ideal-equilibrium samples (not the same correlated molecular trajectory) for different N and both ensembles. Select observable and sample count and **Run size sweep**.

### IG15. Isolated versus canonical total energy

Prepare $N=100,T_{ref}=300$ K, microcanonical. Collect samples, select total energy, record mean and SD. Repeat canonical at the same reference T. Compare histograms and instantaneous ideal-pressure fluctuations. Why does rescaling every step to fix instantaneous temperature not model a canonical bath? Does measured wall pressure have zero variance in the microcanonical ensemble?

### IG16. Number, left-half energy and tagged energy

For both ensembles collect many samples at N=100. Compare left-half population, left-half energy, and fixed tagged-group energy; record means, SDs and relative SDs. Explain the distinction between fluctuating membership and permanently tagged membership. Compare the sample values with ideal reference formulas in the model panel. If discrepancies are substantial, increase duration/interval and inspect correlations.

### IG17. Finite-size scaling

Use the independent **Run size sweep** at several N (e.g. 10 through 800) and sample counts (500, 2000, 10,000). Compare theoretical and measured relative SD curves for population, left-half energy, tagged energy, and total energy. Estimate log–log slopes and explain zero-variance curves that cannot be shown on log axes. Distinguish changing the number of physical particles from collecting more samples of one system.

### IG18. Sampling interval, autocorrelation and pressure

For a fixed ensemble and observable, compare 200 samples collected at short and long intervals, e.g. 0.5–2 ps and 10–20 ps. Record estimated effective sample size, theoretical relative SD, sampled SD, and estimated standard error of the mean (SEM). Repeat for wall pressure and compare with instantaneous ideal pressure. Use the selected observable's autocorrelation plot.

| Ensemble, N | Observable | Interval (ps) | Recorded M | Effective sample size | Sample SD | Ideal SD if known | Estimated SEM |
|---|---|---:|---:|---:|---:|---:|---:|
| | | | | | | | |

Discuss why more rapid real-time collection and longer simulated-time sampling intervals are different. Is the estimated SEM the same as an equilibrium fluctuation? Why is the error of the estimated variance not simply given by that SEM?

## 8. Export and report

Use each panel's export button for its experiment. In particular:
- Gas law series CSV and time-window CSV include measured and ideal pressures, window-average T and collision quantities; the state CSV also records current state.
- P–V CSV records segment volume endpoints, pressures, work/heat/energy and process.
- Energy exports histograms and species-temperature history.
- Diffusion exports fractions, MSD and entropy histories.
- Fluctuations exports samples, autocorrelation and independent-size-sweep values.
- Effusion exports counts and expected counts versus time.
- Archived runs CSV contains previous completed datasets with a type/run identifier and union of columns; blank entries are normal for datasets with different variables.

Inspect headers and canonical units, even if the interface displays non-SI units. In a generic plotting notebook filter by experiment/run and ensemble; do not join incompatible datasets merely because they share a time variable. Include actual seeds, settings, sample durations, whether collisions were enabled, and evidence from appropriate plots and tables. Record observations with uncertainties and distinguish directly measured quantities from those computed by constraint or theory.

## 9. Limitations and troubleshooting

- Wait for complete sample windows. Pausing before completion can leave the instrument without a new reading.
- If controls are out of view, scroll inside the right-hand controls sidebar rather than over the plots. If that does not work, check that you are opening the revised version 5 HTML file in a browser, or narrow the browser window to use ordinary page scrolling.
- If a slider appears locked, check constraints, selected process, or whether the focused view fixes N/V. The measured kinetic T may be outside the thermal-control range during extreme mechanical compression; distinguish measured value from editable target range.
- Short sampling windows, few particles, fast piston motion and large packing fractions increase fluctuations or systematic departures from equilibrium theory.
- In rapid compression the kinetic temperature from total velocities includes directed motion; it is not necessarily a thermodynamic equilibrium temperature.
- Radius changes alter collision physics; at exactly zero radius collisions disappear, so the point gas does not equilibrate by binary scattering.
- The hard-sphere dynamics use discrete adaptive time steps. Predicted dilute virial, Fick and effusion curves have limited validity; disagreement can be scientifically meaningful.
- All temperatures and energies are classical translational quantities. Molecular rotation, vibration, quantum statistics, interactions other than hard-sphere exclusion, and ambient back pressure at escape are absent.
