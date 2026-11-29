---
title: Dates are not decimal numbers
description: A practical datetime32 guide to date entry, elapsed days, leap years, and the difference between clock notation and decimal hours.
date: 2026-09-01
test_article: true
tags:
  - DM32
  - HP-32SII
---

# Dates are not decimal numbers

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-09-01">1 September 2026</time> · [Guides](../sections/guides.md)</p>

The decimal point on a calculator can do two very different jobs. Sometimes it separates the whole and fractional parts of a number. Sometimes it is a convenient way to pack a date or time into a register. Confusing those jobs produces plausible-looking answers that are quietly wrong.

[datetime32](https://github.com/jacober-calc/datetime32) makes the distinction explicit. Dates use `M.DDYYYY`; times use `H.MMSS`. Its statefile loads on the DM32, while the README also documents keying the listing into an HP-32SII. The input conventions are part of the program, rather than a general rule for every calculator date application.

## Read the fields before doing arithmetic

| Entry | Meaning in datetime32 | What it does not mean |
| --- | --- | --- |
| `3.152024` | 15 March 2024 | A month plus a decimal fraction |
| `12.252024` | 25 December 2024 | Twelve and a quarter years |
| `8.30` | 08:30 | 8.3 decimal hours |
| `9.1530` | 09:15:30 | 9.153 hours |

Trailing zeros matter to the meaning of the fields even when the screen suppresses them. `8.30` represents half past eight because the digits after the point encode minutes, not tenths of an hour.

## Count elapsed days, not printed dates

The project's first worked example finds the interval between 1 January and 4 July 2024:

<p class="key-sequence">1.012024 <strong class="button">ENTER</strong> 7.042024 <strong class="button">XEQ</strong> <strong class="button">N</strong></p>

The result is <kbd>185</kbd> days. Subtracting the two packed entries as ordinary decimal numbers would not count calendar days. Internally, the program converts each date to a day number and subtracts those numbers. See its [theory and worked examples](https://github.com/jacober-calc/datetime32/blob/main/README.md).

There is also a counting decision to make: an elapsed interval of 185 days is different from counting both the starting and ending calendar dates. The latter would give 186 dates. Neither convention should be left implicit when sharing a result.

=== "Add days"

    Enter `3.152024`, **ENTER**{.button}, then `90` and execute **D**{.button}. The expected date is <kbd>6.132024</kbd>: 13 June 2024. The day of week is returned in Y.

=== "Subtract days"

    Enter `12.252024`, **ENTER**{.button}, then `45`, change its sign, and execute **D**{.button}. The expected result is <kbd>11.102024</kbd>: 10 November 2024.

=== "Find the weekday"

    Enter `7.201969` and execute **W**{.button}. The result is <kbd>0</kbd>, the program's code for Sunday. Its weekday numbering runs from Sunday = 0 through Saturday = 6.

## A leap-year check with a purpose

February makes a useful boundary test because it checks more than the input format:

| From | To | Elapsed days |
| --- | --- | ---: |
| 1 February 2024 | 1 March 2024 | 29 |
| 1 February 2025 | 1 March 2025 | 28 |
| 1 February 2000 | 1 March 2000 | 29 |

!!! note "Keep the documented date range in view"
    The program's formula is documented as exact from 1 March 1900 through 28 February 2100. It is not a general-purpose implementation of every Gregorian century rule. February 1900 is outside that range; adding more display digits cannot repair a calendar model used beyond its domain.

## Clock time needs conversion too

For a shift from 08:30 to 17:15, execute **T**{.button} with `8.30` in Y and `17.15` in X. The expected output is <kbd>8.4500</kbd>: eight hours and 45 minutes, or **8.75 decimal hours**. Ordinary subtraction of the packed entries would give `8.85`, which is not a valid elapsed time in this notation.

For an overnight interval, the README's convention is to add 24 to the following day's ending hour before running the program. Thus 06:30 on the next day is entered as `30.30`. A start of `22.30` then gives eight elapsed hours.

The useful habit is to state the representation with the value: “8.4500 in H.MMSS” is far less ambiguous than “8.45 hours.” For another case where the display can conceal the meaning of a number, continue with [display digits and working precision](display-digits-and-working-precision.md).
