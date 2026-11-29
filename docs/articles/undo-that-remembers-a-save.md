---
title: Undo should remember what saved means
description: A Sheets47 development walkthrough of edit history, saved-state tracking, memory limits, and checks that distinguish a restored worksheet from a restored screen.
date: 2026-11-29
test_article: true
tags:
  - DM32
  - DM42n
---

# Undo should remember what saved means

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-11-29">29 November 2026</time> · [Development Notes](../sections/development-notes.md)</p>

Undo looks simple when there is only one editable value. A spreadsheet adds formulas, formats, ranges, and a save operation that can happen anywhere in the history. Restoring the last number is not enough if its formula or the worksheet's unsaved-change indication is wrong.

The [Sheets47 development guide](https://github.com/jacober-calc/sheets47/blob/dev/docs/user-guide.md) describes shared edit history for the DMCP5 application targeting DM32 and DM42n. The current packaged build is prepared for the DM32 keymap. The behaviour discussed here comes from the public `dev` documentation; the illustration is host-rendered output, not a new device test.

## A small state sequence explains the requirement

Suppose a worksheet contains `3` in B2, `12.50` in C2, and `=B2*C2` in D2. Save it. D2 displays 37.50 with a two-decimal format. Now change B2 to four, and then to five:

| Action | B2 | D2 | Compared with the saved worksheet |
| --- | ---: | ---: | --- |
| Save the initial worksheet | 3 | 37.50 | Saved |
| Commit the first edit | 4 | 50.00 | Changed |
| Commit the second edit | 5 | 62.50 | Changed |
| Undo once | 4 | 50.00 | Still changed |
| Undo again | 3 | 37.50 | Back at the saved state |
| Redo once | 4 | 50.00 | Changed again |

This is an illustrative scenario to run, not a claim that these actions were performed on a physical calculator for the article. Its value is that the expected state is explicit at every step.

The development guide says that undoing or redoing back to the saved state removes the dirty asterisk without another disk write. Save preserves the current history instead of treating every save as a reason to erase it.

## Restore the worksheet, not a screenshot

<figure markdown="1">

![Sheets47 edit-history view showing undo and redo controls in the host-rendered application.](../images/articles/sheets47-history.png){.worksheet-screenshot loading=lazy}

<figcaption>History controls in the portable application. Source: the project's development screenshot collection.</figcaption>
</figure>

A useful undo record preserves formulas and formats as well as input values. If D2 is restored as the constant `37.50`, it may look correct until the next quantity change exposes the lost formula. Likewise, restoring a number while losing its number format changes the worksheet the user sees.

Sheets47's documented history covers cell commits, formatting, paste, fill, clear, and row changes. Cursor movement, a cancelled editor draft, and a no-op edit do not add a new state. The viewport and clipboard have separate roles and are not rolled backward with the worksheet history.

## Small hardware makes the history budget visible

The guide bounds history by both a state count and a shared source-payload budget: up to eight prior/future states within 64 KiB. Large worksheets may retain fewer steps. That is more honest than promising a fixed number of undo actions regardless of their size.

??? note "What the payload budget does not tell us"

    The source-payload figure is not a measurement of the application's total memory use. Engine storage, rendering, allocator overhead, current workbook state, and other temporary allocations still need space. A host screenshot cannot establish the corresponding heap headroom on a calculator.

    The guide also distinguishes RAM history from persistent workbook storage. History survives normal suspend/resume but is not saved to disk. A process restart and a suspended application are different cases.

## Three boundaries worth testing separately

=== "Commit or cancel"

    Start editing B2, type a new value, then cancel. Confirm that the original formula results and history remain unchanged. Repeat and commit: this time there should be a history step.

=== "Save inside the sequence"

    Save after the first edit rather than at the beginning. Undo away from that state, then redo back to it. Check the asterisk as well as the visible cells. This avoids testing only the simplest possible location of the saved state.

=== "Branch after undo"

    Undo an edit, then make a different edit. Check the resulting worksheet and inspect whether redo still offers a discarded future. Record the expected history policy before treating a button count as sufficient evidence.

## A useful history report

- [ ] Record the formulas before editing, not just their displayed results.
- [ ] State where Save occurred in the action sequence.
- [ ] Check formatting and the dirty indication after each undo or redo.
- [ ] Distinguish a cancelled draft from a committed edit.
- [ ] Identify host output, ARM execution, and physical-device observations separately.

This extends the [graphical worksheet introduction](sheets47-a-graphical-worksheet.md): once the grid is visible and editable, reliable history is part of making that grid trustworthy. The project's [validation record](https://github.com/jacober-calc/sheets47/blob/dev/docs/validation-0.1.0.md) is the appropriate place to look for the evidence behind a particular implementation snapshot.
