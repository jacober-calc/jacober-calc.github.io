---
title: A graphical worksheet on the DM32
description: Sheets47 development notes on visible cells, formula editing, shared calculation logic, and evidence from host and device testing.
date: 2026-11-12
test_article: true
tags:
  - DM32
  - DM42n
---

# A graphical worksheet on the DM32

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-11-12">12 November 2026</time> · [Development Notes](../sections/development-notes.md)</p>

A stack is useful for a calculation in progress. A worksheet adds something different: named positions on a grid, formulas that refer to those positions, and a visible record of how inputs relate to results. [Sheets47](https://github.com/jacober-calc/sheets47) explores that experience on DMCP5 calculators, targeting DM32 and DM42n hardware. The development guide identifies the current packaged build as prepared for DM32.

The central requirement is a graphical spreadsheet: a cell grid, row and column headings, an active selection, a formula editor, and contextual softkeys. Those requirements are documented in the project's [architecture notes](https://github.com/jacober-calc/sheets47/blob/main/docs/architecture.md).

!!! info "Which branch does this describe?"
    As checked on 29 November 2026, `main` retains the design and feasibility baseline. The public [`dev` branch](https://github.com/jacober-calc/sheets47/tree/dev) documents the 0.1.0 implementation with Spreader, editing, ranges, save/load, and bounded undo/redo. This article describes that development work, not a finished release announcement.

## Let the screen explain the worksheet

These screenshots come from the project's portable application running on a host. They show implemented rendering and commands, rather than the earlier design drawings. They do not establish calculator timing, physical key behaviour, or power consumption. The [screenshot notes](https://github.com/jacober-calc/sheets47/blob/dev/docs/screenshots/README.md) identify their origin.

=== "Worksheet"

    ![Sheets47 host-rendered worksheet showing row numbers, column headings, a selected cell, and six contextual softkeys.](../images/articles/sheets47-worksheet.png){.worksheet-screenshot loading=lazy}

    The grid keeps the selected cell in context. The formula/value preview and the softkey bar provide additional detail without filling every cell with controls.

=== "Range selection"

    ![Sheets47 host-rendered range-selection view with a rectangular selection in the worksheet.](../images/articles/sheets47-range.png){.worksheet-screenshot loading=lazy}

    Range operations belong to a visible rectangle. Relative and absolute references need to behave consistently when formulas are copied or filled.

=== "Cell editor"

    ![Sheets47 host-rendered cell editor showing the formula entry area and editing softkeys.](../images/articles/sheets47-editor.png){.worksheet-screenshot loading=lazy}

    Editing has its own mode. Numeric keys that move around the worksheet enter digits while editing; the interface needs to make that change in meaning clear.

## A small example with visible dependencies

Consider this illustrative worksheet, which is separate from the built-in demo:

| Row | A: Item | B: Quantity | C: Unit cost | D: Total |
| --- | --- | ---: | ---: | --- |
| 1 | Item | Quantity | Unit cost | Total |
| 2 | Cable | 3 | 12.50 | `=B2*C2` |
| 3 | Connector | 5 | 2.40 | `=B3*C3` |
| 4 | Total | | | `=SUM(D2:D3)` |

D2 evaluates to **37.50**, D3 to **12.00**, and the total to **49.50** when displayed with two decimal places. Changing B2 from three to four changes D2 to **50.00** and the total to **62.00**. A small edit exercises entry, dependencies, recalculation, and number formatting together.

The [development user guide](https://github.com/jacober-calc/sheets47/blob/dev/docs/user-guide.md) documents **ENTER**{.button} to commit an edit, **EXIT**{.button}/F6 to cancel, and the <kbd>REF</kbd> and <kbd>FUNC</kbd> pickers for constructing formulas. <kbd>FORMAT</kbd> changes the presentation of populated cells; it does not increase stored precision.

## Keep the worksheet and calculation engine connected

The project places the Spreader engine behind an adapter and keeps platform-specific display, input, and file services separate. This simplified diagram shows the direction of those dependencies:

<figure markdown="1">

![Simplified Sheets47 dependencies: the worksheet calls application commands, which use a spreadsheet adapter and Spreader; platform services connect display, input, and workbook storage to either the calculator or a host implementation.](../images/articles/sheets47-architecture.svg){loading=lazy}

<figcaption>A simplified view of the application layers and the two platform implementations.</figcaption>
</figure>

??? example "Reusable diagram source (Mermaid)"

    Copy this into a Mermaid-compatible editor to adapt the diagram. The image above is an SVG and displays without a diagram-rendering service.

    ```text
    flowchart TD
        UI[Worksheet and cell editor] --> Commands[Application commands]
        Commands --> Adapter[Spreadsheet adapter]
        Adapter --> Engine[Spreader calculation engine]
        Commands --> Storage[Workbook save and load]
        UI --> Platform[Platform services]
        Storage --> Platform
        Platform --> Device[DMCP5 calculator]
        Platform --> Host[Host implementation]
    ```

The host implementation lets the project exercise the same command and rendering paths during development. Device work still needs its own evidence: a passing numerical check does not test a physical key, and a readable host image does not measure battery behaviour.

??? note "Current boundaries worth keeping in the documentation"

    The development guide describes binary64 calculations, a bounded single worksheet, and a limited function set. It explicitly defers Excel/ODS and CSV/TSV interchange, dates, and financial features. A familiar grid should not be read as a claim of full desktop-spreadsheet compatibility.

    Sheets47 runs as a standalone `.pg5` application. It does not inherit C47/R47's calculator registers or arithmetic settings while running. Saved workbooks live under `/SHEETS47`.

## A useful review checklist

These are suggested checks for the illustrative worksheet, not a record of tests performed for this article:

- [ ] Enter both line-item formulas and confirm the total.
- [ ] Change one quantity and check the dependent cells.
- [ ] Cancel an editor draft and confirm the committed value remains.
- [ ] Save, change a value, and inspect the unsaved-change indication.
- [ ] Exercise undo/redo and compare the formulas as well as their results.

This is where a website can complement a repository: show the interface, explain one small scenario, and link the deeper evidence. Continue with the [development guide](https://github.com/jacober-calc/sheets47/blob/dev/docs/user-guide.md), [validation record](https://github.com/jacober-calc/sheets47/blob/dev/docs/validation-0.1.0.md), or the [design report in PDF form](https://github.com/jacober-calc/sheets47/blob/main/docs/reports/2026-11-12-engine-and-application-report.pdf).

**Related:** [RPN on the TI-84 Plus CE](rpnce-stack-on-the-ce.md) · [Follow a Collatz sequence on the DM32](collatz-on-the-dm32.md)
