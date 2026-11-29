---
title: What the last digit on the screen can tell you
description: Separate display formatting from working precision using the DM32, HP-32SII, and rpnCE on the TI-84 Plus CE.
date: 2026-09-27
test_article: true
tags:
  - DM32
  - HP-32SII
  - TI-84 Plus CE
---

# What the last digit on the screen can tell you

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-09-27">27 September 2026</time> · [Guides](../sections/guides.md)</p>

Two calculators can show the same answer while holding different values. They can also show different answers while holding essentially the same value, simply because their display formats differ. Before comparing a result, it helps to separate the calculation from its presentation.

That distinction appears throughout these projects. The [rpnCE README](https://github.com/jacober-calc/rpnCE/blob/main/README.md) describes 14-digit decimal arithmetic with up to 12 displayed digits. The [logistic32 precision discussion](https://github.com/jacober-calc/logistic32/blob/main/README.md) compares the DM32's 34-digit arithmetic with the HP-32SII's 12-digit arithmetic. Those are working-precision differences, not choices between FIX and SCI.

## Three questions to ask about a number

| Question | Example | What it controls |
| --- | --- | --- |
| How many digits participate in arithmetic? | 12, 14, or 34 decimal digits | Rounding during calculation |
| How is the value presented? | FIX 4, SCI, ENG, ALL | The visible representation |
| Has a rounding operation changed the value? | An explicit rounding command | The stored quantity itself |

Selecting a display format normally addresses the second question. An explicit rounding function can address the third. They should not be treated as interchangeable operations.

## Use two thirds as a small inspection exercise

In rpnCE, enter `2`, **ENTER**{.button}, `3`, **÷**{.button}. The value has more useful digits than a four-decimal screen can show. The README's quick start uses **2ND**{.button} **ENTRY**{.button} to inspect the full value through SHOW.

<figure markdown="1">

![rpnCE SHOW example displaying all 14 stored digits of pi above its rounded stack value.](../images/articles/rpnce-full-value.png){.calculator-screenshot loading=lazy}

<figcaption>The guide's SHOW example uses π. The full-value message and the ordinary stack display serve different purposes.</figcaption>
</figure>

=== "FIX 4"

    Two thirds is presented as approximately <kbd>0.6667</kbd>. That is useful for a compact report, but it is not evidence that the stored value has only four decimal places.

=== "More displayed digits"

    A longer display reveals more of the stored approximation. It does not recover the infinitely repeating expansion of two thirds; finite arithmetic still holds a finite number.

=== "Explicit rounding"

    Rounding the stored value to four decimal places changes the input to later calculations. Merely choosing FIX 4 does not establish that this has happened. Check the particular rounding command's documented behaviour.

## A precision model you can reproduce

Consider `(1 + 10⁻²⁰) − 1`. A decimal model retaining 12 or 14 significant digits loses the small increment during the addition. A 34-digit model can retain it. This Python illustration models those precision budgets; it is not a hardware test or a claim about every firmware's intermediate guard digits:

```python
from decimal import Decimal, localcontext

for digits in (12, 14, 34):
    with localcontext() as context:
        context.prec = digits
        result = (Decimal(1) + Decimal("1e-20")) - Decimal(1)
        print(digits, result)
```

The first two models return zero; the 34-digit model preserves `1e-20`. Switching the zero-valued models to scientific display cannot restore information discarded during arithmetic.

## Long calculations magnify the distinction

The logistic map is a stronger example because each new result becomes the next input. A small rounding difference can eventually send chaotic trajectories in different directions. More working precision delays that divergence; displaying six decimals on both calculators does not make their internal arithmetic the same.

Conversely, the [Collatz experiment](collatz-on-the-dm32.md) produces integer results whose readable presentation may need no decimal places at all. A cleaner display is useful, but integer correctness still depends on the calculation and its arithmetic limits.

When reporting a result, include the application and version, input sequence, working modes, and display format. If the disagreement lives in the last few digits, compare a full-value view before concluding that the algorithms differ. Continue with [the logistic-map experiment](logistic-map-order-and-chaos.md) to see why reproducible inputs matter as much as a long display.
