---
title: Development Notes
description: Calculator application design, implementation decisions, and development evidence.
hide:
  - toc
---

# Development Notes

Notes on building calculator applications: interface choices, implementation structure, and the evidence behind the current state of a project.

**[Undo should remember what saved means](../articles/undo-that-remembers-a-save.md)**

A worksheet can look restored while its formula or saved-state marker is wrong. Follow a small undo sequence and the memory limits behind useful edit history.

**[A graphical worksheet on the DM32](../articles/sheets47-a-graphical-worksheet.md)**

Inside Sheets47's development: a visible grid, formula editing, and a shared calculation engine. Screenshots and a small worksheet make the design concrete.

**[A measurement is more than a number](../articles/a-measurement-is-more-than-a-number.md)**

What should survive a register recall? Follow a measurement through conversion and arithmetic, and see why preserving the unit matters as much as the number.

Looking for a particular calculator? [Browse by hardware](../hardware.md).
