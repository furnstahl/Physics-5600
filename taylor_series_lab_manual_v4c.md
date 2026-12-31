# Taylor Series Lab: User Manual

For `taylor_series_lab_v4.html`

## What the lab does

The lab lets you build Taylor series term by term, measure their errors, and see where and why they fail. It also covers asymptotic series, functions of two variables, and practice questions.

Open the HTML file in a web browser. It needs no installation or internet connection.

## Quick start

1. The page opens with cos(*x*) and its second-order Taylor polynomial.
2. Click **+ Term** several times, or **▶ Build** to add terms automatically.
3. Drag on the main plot to move the probe. The error at that point appears below the plots.
4. Choose **1/(1 + x²)** from the *Function* menu. Add terms and watch the error grow for |*x*| > 1.
5. Look at **In the complex plane** to see why: the poles at ±*i* set the radius.
6. Click **Reset lab** to start again.

## The six tabs

| Tab | Use it to |
|---|---|
| **Approximation & error** | Build series and study their errors |
| **Geometric view** | See where the factor of ½ comes from |
| **Physics investigations** | Launch ready-made physics examples |
| **Asymptotic series** | Study useful series that diverge |
| **Multivariable Taylor** | See gradients and Hessians at work |
| **Predict & test** | Answer practice questions |

## Approximation & error

### Main controls

| Control | What it does |
|---|---|
| **Function** | Choose a built-in function or write your own |
| **Expansion point** | The center *a* of the series |
| **Truncation order** | The highest power kept, from 0 to 18 |
| **▶ Build** | Adds terms from order 0. Click again to pause, and again to resume |
| **Distance displayed** | How far the plot extends on each side of *a* |
| **Displacement h = x − a** | Position of the probe |

### Tolerance

Tick **Shade where the error is within a tolerance**, then enter a percentage or an absolute error. The page shades the region around *a* where the approximation is good enough and lists its limits.

### Error plots

- **vs distance:** on these log–log axes, a power law is a straight line. Its slope is the power of the first omitted term.
- **vs order:** the error at the probe as you add terms. Falling points mean the series is improving there.
- **Compare orders:** up to eight orders at once.

Errors too small for the computer to resolve are left out.

### Lagrange bound

The purple dashed line and the last number box show the largest error that Taylor's theorem allows. The actual error should lie below it. The bound is marked *not available* when the function is singular or undefined between *a* and *x*.

The page finds the largest derivative by sampling the interval, so treat the bound as a very good estimate, not a proof.

### In the complex plane

Crosses mark singularities, and the blue disk shows where the series converges. The disk reaches the nearest singularity. Move the expansion point and watch it change.

## Writing your own function

Choose **Custom function…**, type an expression, and press Enter or click **Apply function**.

- **Variable:** `x`
- **Operations:** `+ - * / ^` and parentheses
- **Constants:** `pi` and `e`
- **Functions:** `sin cos tan sec csc cot exp log log10 sqrt sinh cosh tanh asin acos atan abs`. `log` is the natural logarithm.
- **Shortcuts:** `2x`, `sin^2(x)`, and `|x|` are accepted. Write `2*|x|` with the asterisk.
- **Parameters:** any other name, such as `alpha` or `k`, becomes a slider. You can have up to six.

**Take care with these:**

| You type | The page reads |
|---|---|
| `1/2x` | (1/2)·*x*. For 1/(2*x*), type `1/(2x)` |
| `x2` or `kx` | A single parameter, not a product. The page warns you. Type `x^2` or `k*x` |
| `sin x` | An error. Type `sin(x)` |

Functions such as `sin(x)/x` work at *x* = 0. At a true singularity, such as `1/x` at zero, the page asks you to move the expansion point.

For custom functions the radius of convergence is only an estimate, and sometimes none is given.

## Geometric view

This tab treats an integral as an area function. The rectangle is the first-order term and the triangle is the second-order term.

Click **Halve h** repeatedly to see how much the error falls each time. For the rectangle plus triangle, the factor approaches 8 because the error is proportional to *h*³.

## Physics investigations

Each card launches an example with suitable settings. Open **Questions and interpretation** on a card for things to try and what they mean. The answers are included there, so try the experiment first.

Examples include the pendulum, relativistic kinetic energy, the Boltzmann factor, heat capacity at high temperature, Stirling's formula, and the Sommerfeld expansion.

## Asymptotic series

| Section | What it shows |
|---|---|
| **Optimal truncation** | Adding terms helps at first, then hurts. **Best order** jumps to the best stopping point |
| **Asymptotic behavior** | The difference between *g* → 0 at fixed order and more terms at fixed *g* |
| **Beyond all orders** | Different functions can share the same series |
| **Resummation** | Padé, Borel, and Padé–Borel methods recover good values from divergent series |

## Multivariable Taylor

The three maps show a function, its approximation, and the signed error. Click or drag on any map to move the probe. The solid green arrow is the gradient direction, and the dashed lines are the Hessian's principal directions.

Move the center to see how the local approximation changes. The page tells you whether the center is a minimum, maximum, saddle, or not stationary.

## Predict & test

Each session draws 10 questions at random from 18. Choose an answer and click **Check prediction**. You get one try per question. **Open experiment** then loads the matching setup. **New set of questions** starts over.

## Saving your work

- **Coefficients CSV** saves every coefficient, term, partial sum, error, and bound through order 18.
- **Plot data CSV** saves the function, the polynomial, and the error across the plot.
- **Copy link to this setup** restores the current tab and its settings. For *Physics investigations* and *Predict & test*, it opens only the tab.

## Common questions

**Why does nothing change when I add a term?** That coefficient may be zero. For cos(*x*) about 0, every odd term vanishes.

**Why does the series fail where the function is smooth?** The nearest singularity may be complex. Check the complex-plane plot.

**Why does "Smooth nonanalytic function" never improve?** Every Taylor coefficient at 0 is zero, although the function is not. Its expansion point is fixed at 0.

**What does "below machine precision" mean?** The error is too small for the computer's arithmetic to measure.

## For instructors

- You can prepare a link by editing the address. For example, add this to the end of the page address:

  `?tab=explore&f=rational&n=8&h=1.3&plot=order`

- Function names for links are `cos`, `sin`, `exp`, `log`, `rational`, `geom`, `sqrt`, `pendulum`, `gaussian`, `einstein`, `saddle`, and `flat`.
- Students see different quiz questions, so refer to a question by its topic, not its number.
- Links point to wherever the page was opened. Host the file on a website before sharing links; a link made from a file on your computer works only there.
