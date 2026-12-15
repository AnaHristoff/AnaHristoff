# Costura · From a garment photo to a sewing plan

When I find a pair of trousers I want to sew, a photo helps me describe the style. To decide how much fabric to buy, I need the dimensions of each pattern piece and the width of the fabric.

I designed Costura around that distinction. I use it for my own sewing projects.

## Where AI helps

Claude interprets garment photos and suggests sewing tips. The Python services handle the calculations. [Moldes](moldes.md) drafts the pieces from measurements and construction choices. Costura uses their outlines and quantities to estimate fabric needs and produces a printable plan.

## Why the layout matters

Imagine a 90 cm waistband that has to run across fabric sold at 150 cm wide. With the fabric folded in half, only 75 cm is available. Buying another metre of length won't solve the problem. Cutting the waistband on open fabric could.

That example illustrates why the yardage service considers both open and folded layouts. It estimates space using rectangles around the pieces. This simplifies the calculation, though a person arranging curved pieces by hand may find a tighter fit.

## Keeping the services consistent

The integration tests pass sample patterns from Moldes through Costura's yardage service. For each fabric width, they compare the length estimates and check that both systems reject the same impossible layouts. Agreement catches differences between the implementations. It still takes a physical cutting trial to check how closely an estimate matches actual use.

I chose Python, FastAPI and AWS, defined the requirements and directed AI agents that wrote most of the code. The source is private.

[Back to my profile](https://github.com/AnaHristoff)
