---
title: Bringing the RPN stack to the TI-84 Plus CE
description: A short rpnCE tour covering stack entry, complex values, menu navigation, and the information needed to reproduce a result.
date: 2026-10-13
test_article: true
tags:
  - TI-84 Plus CE
---

# Bringing the RPN stack to the TI-84 Plus CE

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-10-13">13 October 2026</time> · [Guides](../sections/guides.md)</p>

The DM32-inspired theme gives Notes from the Stack its visual starting point, but the projects here span more than one calculator. [rpnCE](https://github.com/jacober-calc/rpnCE) brings an HP-style stack and a menu-driven function library to the TI-84 Plus CE. Its dot-matrix display makes a useful companion to this site's LCD and physical-key notation.

This article follows the published **0.8.0** documentation. Use the [project README](https://github.com/jacober-calc/rpnCE/blob/main/README.md) for the release files and installation procedure appropriate to your calculator.

## Start with a calculation you can inspect

Evaluate `(2 + 3) × 4`. In RPN, the order of entry records the grouping:

<p class="key-sequence">2 <strong class="button">ENTER</strong> 3 <strong class="button">+</strong> 4 <strong class="button">×</strong></p>

The result is <kbd>20</kbd>. There is no separate equals key in this sequence; each operator acts on values already in the stack.

=== "Keystrokes"

    | Input | What happens |
    | --- | --- |
    | `2` **ENTER**{.button} | Separates the first operand from the next entry |
    | `3` **+**{.button} | Adds the operands, leaving five in X |
    | `4` **×**{.button} | Multiplies five by four, leaving twenty in X |

=== "The stack before each operation"

    | Operation | Y | X | Result in X |
    | --- | ---: | ---: | ---: |
    | Add | 2 | 3 | 5 |
    | Multiply | 5 | 4 | 20 |

    X holds the most recently entered operand. The preceding operand is in Y. Tracking those two levels is enough to understand this example.

=== "Display and menus"

    The README's quick start uses **MODE**{.button}, <kbd>FIX</kbd>, then `4` for four decimal places. **MATH**{.button} opens the function menus. The **2ND**{.button} **MODE**{.button} quit sequence saves and exits.

    These are TI calculator keys and rpnCE menu labels. Their typography here identifies their role; it does not imply the TI keyboard has the DM32's shifted layout.

## A complex number occupies one stack level

Version 0.8.0 adds complex values to the same storage system used for real numbers, dates, and unit values. A complex value stays together in one stack level, so a calculation can combine real and complex operands without treating the real and imaginary parts as unrelated entries. The release also offers rectangular and polar display modes. See the [complex-number tutorial](https://github.com/jacober-calc/rpnCE/blob/main/docs/guide/11-complex-numbers.md).

<figure markdown="1">

![rpnCE calculator display showing a complex-number addition from the project's illustrated guide.](../images/articles/rpnce-complex-add.png){.calculator-screenshot loading=lazy}

<figcaption>Complex addition in the rpnCE guide. The image is copied from the project's existing documentation.</figcaption>
</figure>

??? example "Open the animated project demonstration"

    ![Animated rpnCE demonstration of complex arithmetic, register recall, and polar display.](../images/articles/rpnce-demo.gif){.calculator-screenshot loading=lazy}

    This existing project animation shows several operations in sequence. Keep this panel closed if you prefer the still screenshot above.

## Keep the program and resources together

| File or setting | Why it matters |
| --- | --- |
| `RPNCE` program | Runs the calculator application |
| `RPNCEres` | Supplies the matching menus, unit tables, and help content |
| `RPNCEdat` | Stores calculator values, statistics, and modes |
| `RPNCEcfg` | Stores display and DATE settings |

!!! warning "Upgrading from 0.7.0 or earlier"
    The 0.8.0 storage change prevents importing the old stack, private registers, and statistics. Record needed values before upgrading. Follow the project's upgrade notes; quitting 0.8.0 replaces the old saved calculator data. The program and resource appvar must come from the same release.

## Share enough information to reproduce a result

When comparing results, include more than the final number. The following is a small, reusable report template:

```text
Calculator: TI-84 Plus CE
rpnCE version: 0.8.0
Display format: ALL
Inputs: 2 ENTER 3 + 4 ×
Expected X: 20
Observed X:
```

For trigonometry, add the angle mode; for complex work, add the result and rectangular/polar modes. A display such as <kbd>RAD</kbd> carries useful context that can disappear when a result is copied as plain text.

The [user guide](https://github.com/jacober-calc/rpnCE/blob/main/docs/USER_GUIDE.md) provides the fuller operating reference. The point of a short article like this is to connect a reproducible example to the exact project documentation, while keeping the first experiment small enough to follow.

**Related:** [Follow a Collatz sequence on the DM32](collatz-on-the-dm32.md) · [A graphical worksheet on the DM32](sheets47-a-graphical-worksheet.md)
