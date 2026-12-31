# Plinko Lab (The Galton Board): User Manual

For `plinko_v3.html`

## What the lab does

Balls fall through rows of pegs. At each peg a ball goes right with probability *p* or left with probability 1 − *p*. After *n* rows, the bin number *k* is the number of right turns. The lab shows how these independent choices build a binomial distribution and compares your sample with theory.

Open the HTML file in a web browser. It needs no installation or internet connection.

## Quick start

1. Click **Trace one ball**. The page draws its path, lists its turns (such as LRRLR), and tells you how many paths lead to that bin.
2. Click **Drop balls** to drop 1,000 more. The histogram builds up directly below the bins.
3. Compare the blue bars with the orange dots, which are the exact probabilities.
4. Tick **Expected scatter (±1 SD)** to see how large a mismatch is normal.
5. Click **Clear data** to start a new sample, or **Reset all** to restore every setting.

## Setting up a run

| Control | What it does |
|---|---|
| **Rows, n** | The slider covers 1 to 30. Type any value up to 1000, or use the 100, 300, and 1000 buttons |
| **Right-turn probability, p** | Any value from 0 to 1 |
| **Balls per drop** | 1 to 10,000. Repeated drops add to the same sample |
| **Animate** | Untick to get results at once |
| **Speed** | 1 to 10. With 12 rows, 1,000 balls take about 55 s at speed 1, 11 s at 5, and 5.5 s at 10 |

The board is drawn for up to 30 rows. Above that, balls go straight into the histogram and animation is off.

An animated drop draws at most 100 balls. In a drop of 10,000, each ball you see stands for 100. Every ball is still sampled independently.

### While balls are falling

- **Pause** and **Resume** stop and continue the run.
- **Finish now** lands all the remaining balls immediately.

### Changing settings

Changing the rows, the probability, or the seed starts a new sample. If you did this by accident, click **Undo** in the notice that appears. The notice disappears once you drop more balls. **Reset all** cannot be undone.

## Reading the histogram

- **Vertical:** fraction of balls or number of balls. **Log scale** makes the tails visible and turns the normal curve into a parabola.
- **Horizontal:** right turns *k*, or displacement *x* = 2*k* − *n*. Displacement counts each right turn as +1 and each left turn as −1, as in a random walk.
- **Range** (above 30 rows only): all bins, or the mean ± 5 SD.

### What you can show

| Option | Meaning |
|---|---|
| **Exact binomial** | Exact probability of each bin |
| **Expected scatter (±1 SD)** | Normal variation of each bin's count for your sample size |
| **Normal approximation** | Good when *np* and *n*(1 − *p*) are both large. A note appears if either is below 5 |
| **Poisson approximation** | Good when *p* is small. A note appears if *p* is above 0.1 |
| **Mean and ±1 SD** | Green lines for the model, and a dark triangle for the sample mean |
| **Number of paths C(n,k) in bins** | How many different paths end in each bin |
| **Previous run** | Outline of the last run, to compare settings |

## Reading the statistics

- **Sample mean** and **Sample SD** describe your balls. **Model mean** and **Model SD** come from *np* and √[*np*(1 − *p*)].
- **Standard error of the mean** estimates how far the sample mean may be from the true mean. It shrinks as 1/√*N*.
- **Relative width, σ/n** shows how narrow the distribution is compared with the number of rows.
- **χ²** measures the total mismatch between your sample and the exact binomial. Bins expecting fewer than 5 balls are combined. If the model is right, the p-value falls below 0.05 in roughly 1 run out of 20.

The **Convergence of the sample mean** plot shows the running average against the number of balls. The shaded band is ±σ/√*N*. Leaving the band for a while is normal.

## Repeating a run

Enter a **Random seed** (a whole number) to get the same results every time. The same seed, *n*, *p*, and number of balls always give the same sample. It does not matter whether you animate or how you divide the drops.

If you leave the box empty, the page picks a seed and shows it.

## Saving your work

- **Copy link to this run** recreates the exact sample, up to 1,000,000 balls.
- **Export CSV**, under *Numerical distribution and CSV export*, saves *k*, *x*, count, observed fraction, and exact probability for every bin.

## Common questions

**Why don't the bars match the dots exactly?** Random samples scatter. Turn on the expected scatter. About two-thirds of the bars should be within ±1 SD.

**Why is theory missing on the count axis?** Predicted counts need a sample size. Drop some balls first.

**Why is "Trace one ball" gray?** It needs the board, which is drawn only for 30 rows or fewer.

**Why doesn't the animation start?** If your device is set to reduce motion, **Animate** starts unticked. Tick it to turn animation on.

## Limits of the model

Each turn is independent, with the same probability at every peg. On a real board, successive bounces are partly related, so its results can differ.

## For instructors

- The section **Guided investigations** has nine activities. **The physics behind the board** covers microstates, random walks, diffusion, and the large-*n* limit.
- Give the whole class one seed for identical results, or a different seed to each student to study the scatter.
- You can prepare a link by editing the address. For example, add this to the end of the page address:

  `?n=12&p=0.5&seed=42&balls=1000&bars=1`

- Links point to wherever the page was opened. Host the file on a website before sharing links; a link made from a file on your computer works only there.
