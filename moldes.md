# Moldes · Drafting sewing patterns from measurements

Two trouser pieces can look fine on paper but form a point at the hem when sewn together. I wanted to catch problems like that before cutting fabric.

Moldes is a Python engine for drafting children's clothing patterns. It works independently of [Costura](costura.md), which uses its output to plan sewing projects.

## Checking a seam

Imagine joining the front and back of a trouser leg at the side seam. The two edges of the hem should form a smooth line across the join. The geometry check compares their directions as they would meet after assembly.

| Test case | Expected result |
| --- | --- |
| The edges line up exactly | Accept the join |
| The directions differ by 2° | Accept the small deviation |
| The directions differ by 10° | Flag a visible point |
| One piece rotates on the page along with its seam | Keep the same result |

The last case matters because rotating a pattern piece on paper shouldn't change how the garment fits together.

## What happens when a check fails

The engine validates the measurements and style choices, drafts the outlines and checks the result. A blocking failure still produces a diagnostic drawing and report. It withholds the cutting pieces and fabric layouts so a downstream service can't turn a failed draft into a shopping estimate.

I defined the drafting requirements, chose the architecture and directed AI agents that wrote most of the implementation. The source is private.

[Back to my profile](https://github.com/AnaHristoff)
