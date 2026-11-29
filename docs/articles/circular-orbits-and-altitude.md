---
title: Higher orbit, slower satellite, longer wait
description: Compare circular orbits with orbitcalc32 and Orbit CE, keeping altitude, radius, units, and model assumptions explicit.
date: 2026-10-21
test_article: true
tags:
  - DM32
  - TI-84 Plus CE
---

# Higher orbit, slower satellite, longer wait

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-10-21">21 October 2026</time> · [Experiments](../sections/experiments.md)</p>

A higher circular orbit takes longer to complete, even though the satellite moves more slowly. Those two changes reinforce each other: the path is longer and the speed along it is lower. A few calculator runs make the relationship easier to inspect than a formula alone.

The [orbitcalc32 project](https://github.com/jacober-calc/orbitcalc32) calculates circular orbits on the DM32 from several alternative inputs. [Orbit CE](https://github.com/jacober-calc/basicCE/tree/main/programs/orbit) explores the same model on the TI-84 Plus CE through TI-BASIC. Their interfaces and constants need not be identical, so the comparison starts by making the model explicit.

## Altitude is not distance from the centre

Let `H` be height above the reference surface, `R` the body's reference radius, and `μ` its gravitational parameter. The orbital radius is `r = R + H`. For a circular orbit:

```text
speed = √(μ / r)
period = 2π √(r³ / μ)
```

The radius in these expressions is measured from the body's centre. Doubling an altitude of 407 km does not double the orbital radius, because Earth's roughly 6,378 km reference radius still contributes to both cases.

An exact scaling comparison is easier to state: **doubling orbital radius divides speed by √2 and multiplies period by 2√2**, provided the central body stays the same. Doubling altitude generally does neither.

## Three runs around the same Earth

The following reference values use the DM32 listing's constants: `R = 6378137 m` and `μ = 3.9860044188 × 10¹⁴ m³/s²`. They were calculated independently from the circular formulas, not captured from hardware.

| Height above the reference surface | Circular speed | Period |
| ---: | ---: | ---: |
| 407 km | 7,664.601 m/s | 92.704 min |
| 1,000 km | 7,350.139 m/s | 105.119 min |
| 2,000 km | 6,897.555 m/s | 127.198 min |

[Download the orbit comparison](../downloads/circular-orbits.csv){download="circular-orbits.csv" .article-download}

<figure markdown="1">

![The orbitcalc32 reference chart showing circular speed and revolutions per sidereal day decreasing as Earth-orbit altitude increases.](../images/articles/circular-orbits.svg){loading=lazy}

<figcaption>The broader altitude comparison from orbitcalc32. The table above isolates three points using the listing's Earth constants.</figcaption>
</figure>

## Match the model before comparing the programs

=== "DM32: orbitcalc32"

    With Flag 0 clear, execute **H**{.button}, enter the altitude in kilometres at <kbd>H?</kbd>, and press **R/S**{.button}. The program first displays revolutions per sidereal day. Press **R/S**{.button} again to inspect the stack: circumference in T, height in Z, speed in Y, and period in X.

    The displayed speed is in metres per second and the period in minutes. Flag 0 selects the custom-body prompts; clear it when returning to the Earth defaults.

=== "TI-84 Plus CE: Orbit CE"

    Choose the body and the calculation from known height or speed. Read the metric units shown by the program. Its CUSTOM option takes mass, radius, and gravitational constant, while orbitcalc32's custom-body calculation uses a gravitational parameter.

    The [archive guide](https://github.com/jacober-calc/basicCE/blob/main/programs/orbit/README.md) identifies the imported CE program as not hardware-tested. Its availability in the repository is separate from device qualification.

## A round trip is a useful check

On the DM32, calculate the 407 km orbit from height, then use the returned speed as the input to the velocity initiator. The height should return close to the starting value. Re-entering only the rounded number printed in a short table introduces an extra rounding step, so compare using enough digits.

This checks the agreement of two routes through the same model. It does not independently verify the physical constants or establish that a real satellite follows a perfect circle.

!!! note "What the calculation leaves out"
    These examples use an ideal circular orbit around one body. They do not describe atmospheric drag, orbital manoeuvres, or a changing eccentric orbit. Matching the formula and units is the first comparison; interpreting a real trajectory is a separate problem.

A result becomes much easier to share when it includes the body, altitude convention, constants, and units. For the related distinction between a displayed approximation and the value being used in arithmetic, see [what the last digit can tell you](display-digits-and-working-precision.md).
