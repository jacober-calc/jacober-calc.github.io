---
title: Following 27 through the Collatz sequence
description: A worked DM32 experiment with key sequences, stack results, a trajectory plot, and downloadable reference data.
date: 2026-09-13
test_article: true
tags:
  - DM32
---

# Following 27 through the Collatz sequence

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-09-13">13 September 2026</time> · [Experiments](../sections/experiments.md)</p>

A calculator program can be small enough to follow instruction by instruction and still produce a surprising result. The [collatz32 project](https://github.com/jacober-calc/collatz32) is a good example: start with a positive integer, repeatedly apply two simple rules, and record how long the journey takes.

This walkthrough uses the published program's examples. It also gives us a useful test of Notes from the Stack's calculator notation, result tables, figures, and downloadable data.

## Two rules, a long journey

For an even number, divide by two. For an odd number, multiply by three and add one. Starting at six gives:

```text
6 → 3 → 10 → 5 → 16 → 8 → 4 → 2 → 1
```

There are **eight transitions**, and the highest value is **16**. Starting at 27 takes **111 transitions** and reaches **9,232**. Those are useful reference cases because the input, step count, and peak can all be checked independently. The project's [worked examples](https://github.com/jacober-calc/collatz32#6-example-calculations) document both runs.

<figure markdown="1">

![Collatz trajectory from 27: the values rise and fall, peak at 9,232, and reach 1 after 111 steps.](../images/articles/collatz-27.svg){loading=lazy}

<figcaption>The trajectory from 27. Figure from the collatz32 repository; the horizontal axis counts transitions.</figcaption>
</figure>

## Try it on the DM32

!!! warning "Use a separate calculator state"
    The published program clears variables and statistics at the beginning and end of a run. Save anything you need in another state before trying it. Load the project's `COLLATZ.d32` statefile and use its operating instructions.

With Flags 1 and 2 clear, enter `27`, then press **XEQ**{.button} followed by **Z**{.button}. When it finishes, the stack reports:

| Register | Displayed value | Meaning |
| --- | ---: | --- |
| T | <kbd>0</kbd> | Cleared top level |
| Z | <kbd>27</kbd> | Starting number |
| Y | <kbd>9232</kbd> | Highest term |
| X | <kbd>111</kbd> | Number of transitions |

The downloaded state uses FIX 6. Whole-number formatting makes this experiment easier to read; changing the display format does not change the integer calculation.

=== "Run to the result"

    Leave Flags 1 and 2 clear. Enter the starting number and execute **Z**{.button}. This is the quickest way to compare the final step count and peak with the table below.

=== "Watch each term"

    Set Flag 1 before starting. The program pauses briefly on each term. Try six first: watching 27 this way takes nearly two minutes.

=== "Step by hand"

    Set Flag 2 before starting. Each **R/S**{.button} continues to the next stop. Clear the flag afterward; these flags remain set until you change them.

## Keep a few reference cases

| Starting number | Steps to reach 1 | Highest term |
| ---: | ---: | ---: |
| 6 | 8 | 16 |
| 7 | 16 | 52 |
| 27 | 111 | 9,232 |
| 97 | 118 | 9,232 |
| 871 | 178 | 190,996 |

[Download the reference cases as CSV](../downloads/collatz-reference.csv){download="collatz-reference.csv" .article-download}

The CSV contains ordinary numbers without thousands separators, ready for a desktop spreadsheet or a small verification script. It is an exchange file for this article, not a Sheets47 import file.

??? example "An independent Python check"

    This reference implementation counts transitions and includes the starting value when finding the peak. It follows the calculator program's convention of taking one full cycle when the starting value is 1.[^one]

    ```python
    def collatz(start):
        if not isinstance(start, int) or start < 1:
            raise ValueError("Use a positive whole number")
        value, steps, peak = start, 0, start
        while True:
            value = value // 2 if value % 2 == 0 else 3 * value + 1
            steps += 1
            peak = max(peak, value)
            if value == 1:
                return steps, peak

    print(collatz(27))  # (111, 9232)
    ```

## What this experiment tells us

A useful report includes the starting number, flags, display format, and expected stack. That makes a surprising output easier to reproduce than a screenshot alone. The calculator listing and the Python check also expose the counting convention instead of leaving “steps” ambiguous.

The article is a finite experiment; it makes no claim about every possible starting integer. For the complete calculator listing and its arithmetic limits, use the [collatz32 README](https://github.com/jacober-calc/collatz32/blob/main/README.md).

**Related:** [RPN on the TI-84 Plus CE](rpnce-stack-on-the-ce.md) · [A graphical worksheet on the DM32](sheets47-a-graphical-worksheet.md)

[^one]: Starting at 1, the calculator runs `1 → 4 → 2 → 1`, returning three steps and a peak of four. See the project's [important notes](https://github.com/jacober-calc/collatz32#72-important-notes).
