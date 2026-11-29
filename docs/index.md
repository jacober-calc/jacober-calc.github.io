---
title: Articles
description: Practical DM32 and DMCP5 articles, development notes, and personal observations by jacober-calc.
hide:
  - toc
---

<div class="article-home" markdown="1">

<div class="calculator-display" markdown="1">

<div class="calculator-display__status"><span>JACOBER-CALC</span></div>

# Notes from the Stack

<div class="article-home__intro" markdown="1">
Practical notes on the DM32, application development, and the things I learn along the way.
</div>

</div>

<nav class="calculator-keys" aria-label="Explore Notes from the Stack">
  <a class="calculator-key" href="hardware/"><span class="calculator-key__shift">CALCULATORS</span><span class="calculator-key__face">Hardware Tags</span></a>
  <a class="calculator-key calculator-key--blue" href="categories/"><span class="calculator-key__shift">ARTICLES</span><span class="calculator-key__face">Categories</span></a>
</nav>

<section class="article-index" id="articles" aria-label="Latest articles" markdown="1">

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-11-29">29 Nov 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [Undo should remember what saved means](articles/undo-that-remembers-a-save.md)

A worksheet can look restored while its formula or saved-state marker is wrong. Follow a small undo sequence and the memory limits behind useful edit history.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="hardware/#tag:dm42n" class="hardware-tag">DM42n</a></li><li><a href="sections/development-notes/" class="article-category">Development Notes</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-11-12">12 Nov 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [A graphical worksheet on the DM32](articles/sheets47-a-graphical-worksheet.md)

Inside Sheets47's development: a visible grid, formula editing, and a shared calculation engine. Screenshots and a small worksheet make the design concrete.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="hardware/#tag:dm42n" class="hardware-tag">DM42n</a></li><li><a href="sections/development-notes/" class="article-category">Development Notes</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-11-04">4 Nov 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [A measurement is more than a number](articles/a-measurement-is-more-than-a-number.md)

What should survive a register recall? Follow a measurement through conversion and arithmetic, and see why preserving the unit matters as much as the number.

<ul class="article-topics"><li><a href="hardware/#tag:ti-84-plus-ce" class="hardware-tag">TI-84 Plus CE</a></li><li><a href="sections/development-notes/" class="article-category">Development Notes</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-10-29">29 Oct 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [One equation, four very different behaviours](articles/logistic-map-order-and-chaos.md)

Keep one equation and change its parameter. Look for fixed points, two-cycles, four-cycles, and the arithmetic details that shape a chaotic trajectory.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="hardware/#tag:hp-32sii" class="hardware-tag">HP-32SII</a></li><li><a href="sections/experiments/" class="article-category">Experiments</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-10-21">21 Oct 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [Higher orbit, slower satellite, longer wait](articles/circular-orbits-and-altitude.md)

Higher circular orbits move more slowly and take longer. Compare three altitudes, trace the units, and distinguish orbital radius from height above the surface.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="hardware/#tag:ti-84-plus-ce" class="hardware-tag">TI-84 Plus CE</a></li><li><a href="sections/experiments/" class="article-category">Experiments</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-10-13">13 Oct 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [Bringing the RPN stack to the TI-84 Plus CE](articles/rpnce-stack-on-the-ce.md)

A short rpnCE tour: follow a calculation through the stack, explore complex values, and see what makes a useful, reproducible result report.

<ul class="article-topics"><li><a href="hardware/#tag:ti-84-plus-ce" class="hardware-tag">TI-84 Plus CE</a></li><li><a href="sections/guides/" class="article-category">Guides</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-10-02">2 Oct 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [A chess position you can send as a number](articles/chess960-from-a-number.md)

Turn a position number into a chess back rank, decode the familiar 518, and explore a downloadable reference set covering all 960 starts.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="sections/experiments/" class="article-category">Experiments</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-09-27">27 Sep 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [What the last digit on the screen can tell you](articles/display-digits-and-working-precision.md)

A longer display and more working precision solve different problems. Compare three calculators, inspect a full value, and reproduce a decimal precision model.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="hardware/#tag:hp-32sii" class="hardware-tag">HP-32SII</a></li><li><a href="hardware/#tag:ti-84-plus-ce" class="hardware-tag">TI-84 Plus CE</a></li><li><a href="sections/guides/" class="article-category">Guides</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-09-13">13 Sep 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [Following 27 through the Collatz sequence](articles/collatz-on-the-dm32.md)

Two simple rules, 111 steps, and a peak of 9,232. Try the DM32 keystrokes, inspect the stack, and download reference data for your own checks.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="sections/experiments/" class="article-category">Experiments</a></li></ul>

</div>

</article>

<article class="article-entry" markdown="1">

<div class="article-entry__meta"><time datetime="2026-09-01">1 Sep 2026</time><span class="article-entry__status">Test article</span></div>

<div class="article-entry__body" markdown="1">

## [Dates are not decimal numbers](articles/dates-are-not-decimal-numbers.md)

Packed dates and clock times look like decimals, but follow different rules. Work through elapsed days, leap years, and an overnight interval.

<ul class="article-topics"><li><a href="hardware/#tag:dm32" class="hardware-tag">DM32</a></li><li><a href="hardware/#tag:hp-32sii" class="hardware-tag">HP-32SII</a></li><li><a href="sections/guides/" class="article-category">Guides</a></li></ul>

</div>

</article>

</section>

<div class="calculator-base"><span>Notes from the Stack</span><span>A personal calculator notebook.</span></div>

</div>
