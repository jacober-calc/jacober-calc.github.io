---
title: A measurement is more than a number
description: How rpnCE keeps units attached to stack and register values, and why conversion, arithmetic, and reinterpretation need distinct rules.
date: 2026-11-04
test_article: true
tags:
  - TI-84 Plus CE
---

# A measurement is more than a number

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-11-04">4 November 2026</time> · [Development Notes](../sections/development-notes.md)</p>

The number twelve is easy to store. Twelve feet is a richer object: it has a magnitude, a unit, and rules governing which operations make sense. If an application forgets the unit during a stack roll or register recall, it may still display a perfectly plausible number with the wrong meaning.

The [rpnCE unit guide](https://github.com/jacober-calc/rpnCE/blob/main/docs/guide/15-units.md) documents unit-aware values on the TI-84 Plus CE. The useful design choice is that a unit travels with its value through the stack, registers, and a normal saved session. Conversion is then an operation on a measurement, rather than a label pasted onto a screen line.

## Attaching and converting are different actions

Type `12` and choose <kbd>ft</kbd> from the length units. This attaches a unit to a previously plain value. Choose <kbd>m</kbd> afterward and the application converts the measurement to <kbd>3.6576 m</kbd>.

<figure markdown="1">

![rpnCE guide screenshot showing twelve feet and the equivalent value in metres.](../images/articles/rpnce-unit-conversion.png){.calculator-screenshot loading=lazy}

<figcaption>An existing screenshot from the rpnCE unit guide. The number changes during conversion while the physical length stays the same.</figcaption>
</figure>

Those two actions should not be confused. Attaching metres to a plain `12` means twelve metres. Converting twelve feet to metres means roughly three and two-thirds metres. The buttons can look similar while the value model must keep the distinction clear.

## Addition has a presentation rule too

For compatible unit values, rpnCE converts X to Y's unit before addition or subtraction. That makes the first operand's unit the presentation unit for the result:

| Calculation | Result |
| --- | --- |
| 6 ft + 2 in | 6.1667 ft at four decimals |
| 2 in + 6 ft | 74 in |
| 6 ft ÷ 2 in | 36, a dimensionless ratio |
| 3 kg × 4 | 12 kg |

The first two rows express the same total length. Their different labels reflect operand order, not a disagreement in measurement. Division of compatible quantities can remove the unit because the result answers “how many times as large?”

This behaviour is documented by the guide; it does not imply a complete symbolic system for derived units. In this release, multiplying two unit values does not automatically create an area, and dividing energy by time does not automatically create a power value.

## An error can preserve meaning

=== "Incompatible kinds"

    Metres plus kilograms has no defined conversion. The documented response is <kbd>Err: Unit Mismatch</kbd>, rather than a numeric result with whichever label happened to survive.

=== "Missing meaning"

    Adding a plain `2` to `6 ft` is ambiguous: two what? The application reports <kbd>Err: Data Type</kbd>. The caller needs to supply the missing unit.

=== "Offset and reciprocal scales"

    Temperature and fuel-economy values allow conversion and rounding, but not ordinary arithmetic in this implementation. Fahrenheit/Celsius conversion includes an offset; mpg and litres per 100 kilometres are reciprocal measures. Treating them like simple length ratios would hide important assumptions.

## Storage should preserve the whole value

The guide's register example stores `12 ft` in A, clears X, recalls A, and converts the recalled value to metres. The stored A remains in feet. That sequence checks several boundaries at once: storage, recall, copying, and conversion of the active value.

Conceptually, the saved object needs both parts:

```text
measurement
    magnitude: 12
    unit: feet
```

This sketch explains the required information; it is not the application's on-disk format. The distinction matters when discussing a storage change: preserving the numeric field alone is not enough to preserve the user's work.

## Reinterpretation should be explicit

The <kbd>UVAL</kbd> function deliberately removes a unit while keeping the displayed numeric magnitude. Converting `12 ft` to metres and removing the unit from `12 ft` are therefore different operations. One preserves the physical quantity; the other leaves a plain twelve to be interpreted afresh.

A good test report records the original quantity, the operation, the result unit, and the stored value after recall. That pattern is useful beyond units. [Sheets47's saved-state history](undo-that-remembers-a-save.md) faces a related problem: a feature must preserve the complete meaning of a value or worksheet, not just its current appearance.
