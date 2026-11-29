---
title: A chess position you can send as a number
description: Decode Chess960 position 518 on the DM32, inspect its eight-digit layout code, and verify the constraints behind all 960 starts.
date: 2026-10-02
test_article: true
tags:
  - DM32
---

# A chess position you can send as a number

<p class="article-meta" markdown="span"><span class="article-label">Test article</span> <time datetime="2026-10-02">2 October 2026</time> · [Experiments](../sections/experiments.md)</p>

A shuffled chess back rank is awkward to describe over a message. A number is much easier. The [freechess32 project](https://github.com/jacober-calc/freechess32) uses standard Scharnagl numbering to turn an integer from zero to 959 into a Chess960 starting position on the DM32.

The experiment is useful even without playing a game: it connects a compact identifier, a decoding algorithm, and a result that can be inspected one square at a time. It also separates choosing a position randomly from reproducing a particular one.

## Begin with the familiar position

Load the project's `CHESS960.d32` statefile using its instructions. Set a whole-number display for a readable layout code, execute **L**{.button}, and enter `518` at <kbd>S?</kbd>. The published example returns:

| Register | Value | Meaning |
| --- | --- | --- |
| Y | <kbd>518</kbd> | The Scharnagl position number |
| X | <kbd>12345321</kbd> | Piece codes, from file a through h |

The code reads **R N B Q K B N R**, the familiar arrangement. The digits identify piece types rather than square numbers:

| Digit | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Piece | Rook | Knight | Bishop | Queen | King |

If the screen groups the number as `12,345,321`, ignore the separators when decoding it. The meaningful grouping is eight individual file positions.

## Why there are 960 choices

The arrangement follows two constraints: the bishops occupy opposite-coloured squares, and the king stands between the rooks. The decoder constructs valid positions directly instead of shuffling eight pieces and rejecting invalid boards.

First choose one of four squares for each bishop. Then choose one of six empty squares for the queen. The knights occupy two of the five remaining squares, giving ten combinations. The last three squares receive rook, king, rook in that order:

```text
4 light-square choices
× 4 dark-square choices
× 6 queen choices
× 10 knight pairs
= 960 starting positions
```

<figure markdown="1">

![Successive decoding stages for Scharnagl position 518, ending with RNBQKBNR.](../images/articles/chess960-decoding.svg){loading=lazy}

<figcaption>Position 518 decoded one piece group at a time. Figure from freechess32.</figcaption>
</figure>

## Deterministic first, random second

=== "Reproduce a position"

    Execute **L**{.button}, then enter its number. Position `0` should return <kbd>33422151</kbd>, or `BBQNNRKR`. Position `518` should return the traditional back rank. Both are documented examples in the [project README](https://github.com/jacober-calc/freechess32/blob/main/README.md).

=== "Choose a random position"

    Execute **R**{.button}. The program selects a position number, then applies the same decoder. Record the number in Y as well as the layout in X so another person can reproduce the result.

=== "Record the experiment"

    ```text
    Position number: 518
    Layout code: 12345321
    Files: a b c d e f g h
    Pieces: R N B Q K B N R
    ```

    The identifier makes the report portable; the expanded arrangement makes it easy to inspect.

## Check the whole finite space

Unlike an unbounded integer sequence, this decoder has a small, finite input domain. A reference implementation can enumerate all 960 numbers and check that every arrangement contains the right pieces, has opposite-coloured bishops, and places the king between the rooks. It can also check that no two identifiers produce the same back rank.

[Download all 960 reference positions](../downloads/chess960-positions.csv){download="chess960-positions.csv" .article-download}

The CSV contains the position number, letter arrangement, and digit code. It was generated independently from the documented decoding procedure, with the two published examples checked explicitly. It is reference data for comparing outputs, not a claim that the calculator application was run 960 times for this article.

The practical lesson is that a good identifier lets a small calculator share a rich result without sharing its entire state. For another experiment with inspectable inputs and outputs, try [following 27 through Collatz](collatz-on-the-dm32.md).
