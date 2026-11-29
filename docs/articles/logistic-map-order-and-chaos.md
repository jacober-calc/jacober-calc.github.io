---
title: One equation, four very different behaviours
description: Explore fixed points, two-cycles, four-cycles, and precision-sensitive trajectories with logistic32 on the DM32 and HP-32SII.
date: 2026-10-29
test_article: true
tags:
  - DM32
  - HP-32SII
---

# One equation, four very different behaviours

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-10-29">29 October 2026</time> · [Experiments](../sections/experiments.md)</p>

The logistic map is small enough to calculate a step at a time:

```text
next = r × current × (1 − current)
```

Keep the starting value fixed and change only `r`. The same instructions can approach one value, alternate between two, cycle through four, or produce a trajectory whose later digits depend strongly on precision. [logistic32](https://github.com/jacober-calc/logistic32) packages those experiments for the DM32, with a listing the README also identifies as suitable for hand entry on the HP-32SII.

## Change one thing at a time

Use a starting value of `0.2`. On the DM32, execute **L**{.button} and answer <kbd>R?</kbd>, <kbd>X?</kbd>, and <kbd>N?</kbd>. Start with 20 iterations, then extend the stable cases to 100 or more.

| Growth parameter r | What to look for after settling | Approximate values |
| --- | --- | --- |
| 2.8 | One fixed point | 0.642857 |
| 3.2 | A two-cycle | 0.513045 and 0.799455 |
| 3.5 | A four-cycle | 0.500884, 0.874997, 0.382820, 0.826941 |
| 4.0 | Precision-sensitive behaviour for this starting value | Inspect a sequence, not one rounded endpoint |

The cycle values are shown to six decimals. A repeated value on a six-decimal display can indicate convergence at that resolution without establishing that the internal numbers are identical.

<figure markdown="1">

![Four logistic-map time series illustrating a fixed point, a two-cycle, a four-cycle, and irregular behaviour.](../images/articles/logistic-time-series.svg){loading=lazy}

<figcaption>Four regimes from the logistic32 repository. The algorithm stays the same while the parameter changes.</figcaption>
</figure>

## Watch the process rather than only the endpoint

=== "Final values"

    Leave Flag 0 clear for a fast run. The final stack contains `r` in T, the initial value in Z, the iteration count in Y, and the endpoint in X. Record all four; the endpoint alone is not a complete experiment.

=== "Visible iteration"

    Set Flag 0 before executing **L**{.button}. Each value is shown briefly. Use a small iteration count so the output is practical to follow. The program clears Flag 0 at the end, so it must be set again for another visible run.

=== "Count neighbouring endpoints"

    For `r = 3.5`, compare runs ending at 100, 101, 102, and 103 iterations. The four endpoints reveal the cycle more clearly than repeating only the 100-step run.

## Keep arithmetic order in the experiment record

Real-number algebra treats `r × x × (1 − x)` and `x × (1 − x) × r` as equivalent. Finite arithmetic rounds intermediate results, so they need not produce identical later chaotic iterates. The calculator's iteration listing multiplies `x` by `1 − x` before multiplying by `r`.

This reference loop preserves that order and specifies a decimal precision:

```python
from decimal import Decimal, localcontext

with localcontext() as context:
    context.prec = 34
    rate = Decimal("3.2")
    value = Decimal("0.2")
    for step in range(1, 41):
        value = (value * (1 - value)) * rate
        print(step, value)
```

[Download the first 40 iterates for all four parameters](../downloads/logistic-reference.csv){download="logistic-reference.csv" .article-download}

The CSV is generated with this 34-digit decimal procedure. It is reference calculation data, not a calculator capture. It includes the initial value as step zero so the indexing is explicit.

## A positive exponent is not a spare decimal digit

The program can also estimate a Lyapunov exponent through **E**{.button}, or combine it with iteration through **A**{.button}. A positive estimate describes separation of nearby trajectories; it is not an error bound on the final displayed number. The finite average includes the initial transient, so its value also depends on the iteration count.

??? note "A special case in the published implementation"

    When the current value is exactly 0.5, the derivative vanishes and its logarithm is undefined as a finite number. The program skips that logarithm term. The README explains why this affects the reported estimate at superstable points. Do not treat every returned finite value as an exact theoretical exponent.

The DM32 and HP-32SII can agree well on stable cycles and later disagree on a chaotic trajectory because their working precision differs. That difference makes this a particularly useful companion to [the display-precision guide](display-digits-and-working-precision.md): more visible digits and more working digits solve different problems.
