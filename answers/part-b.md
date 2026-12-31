# Part B: Design the run (25 points)

See [EXAM.md](../EXAM.md) for the scenario and assumptions.

## B1. Step list (10 points)

**a) List every step in order. For each one, give the source, the destination, the volume, and whether tips are picked up, kept or dropped.** (6)

_My answer:_

1. Grab 8 tips from the tip rack.
2. Buffer trough: aspirate buffer and dispense 100 µL into each well of columns 1–12.
3. Source plate: aspirate 50 µL of stock.
4. Dilution plate, column 1: dispense 50 µL.
5. Mix: aspirate and dispense 50 µL, twice.
6. Aspirate 50 µL from column 1.
7. Dispense 50 µL into column 2.
8. Repeat steps 5–7 for the remaining columns, ending with column 10 into column 11.
9. Mix column 11, then aspirate 50 µL from it and dispense into liquid waste.
10. Release the tips into tip waste.

Nothing is transferred into column 12, because it is the buffer-only blank.

Tips: change after each compound dispense, so liquid left on the tips doesn't
increase the concentration further down the dilution.

**b) Where do you mix? Choose a mixing volume and number of cycles, and explain why.** (2)

_My answer:_ In each column after the compound or sample is added, before taking liquid for the
next column. 50 µL, 2 cycles.

Why: if you mix too little, the solution won't be homogeneous.

**c) What could go wrong if you mixed too little or too aggressively?** (2)

_My answer:_

- Too little: the solution won't be homogeneous.
- Too aggressively: we could accidentally pull some volume off the wells or create air bubbles.

## B2. Tip strategy (9 points)

**a) At which steps do you change tips, and what would happen if you didn't?** (4)

_My answer:_ After each compound dispense and before mixing, so each column is mixed with new tips.
If we didn't, stock clinging to the tip from the aspiration would increase the concentration
going down the dilution.

**b) Count the tips used at each stage and show whether one rack is enough.** (3)

_My answer:_ Yes, one rack is exactly enough, with no spare tips.

| Stage | Sets of 8 |
|---|---|
| Buffer into columns 1–12, then stock into column 1 | 1 |
| Column 1 → 2, up to 10 → 11 (10 moves) | 10 |
| Mix column 11, then 50 µL to waste | 1 |
| **Total** | **12 sets = 96 tips** |

**c) Can any tips safely be reused? Explain your reasoning.** (2)

_My answer:_ Yes, we can reuse the buffer tips to move the stock into column 1.

## B3. Deck layout (6 points)

**a) List every item on the deck and what it is for.** (3)

_My answer:_

| Item | What it's for |
|---|---|
| Tip rack | 96 clean tips |
| Buffer trough | 12 mL of assay buffer |
| Stock plate | 60 µL of each compound at 300 µM, in A1–H1 |
| Dilution plate | Where the dilution series is made |
| Waste trough | The last 50 µL from column 11 |
| Tip waste | Used tips |

**b) Sketch or describe where each one goes, and explain one placement choice.** (2)

_My answer:_ From left to right:

| 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|
| Stock plate | Buffer trough | Tip rack | Dilution plate | Waste trough | Tip waste |

Reason for one choice: the stock plate is only used once, so it's okay to have it furthest to the edge.
Used tips should not cross over the tip rack, to avoid contamination of new tips.

**c) What must the operator check before pressing start? Give at least three things.** (1)

_My answer:_ The operator must check that:

- the appropriate volumes are loaded for both stock and buffer
- there are enough tips
- the plate is loaded
- the waste has sufficient space for a new run

## Hints used

0. Early checks pointed out problems for me to fix, as described below.

## Feedback and score

**Score: 22 / 25** (graded by Claude)

| Question | Points | Comment |
|---|---|---|
| B1 a) | 6 / 6 | Correct after a check. The first draft had no buffer step, sent compound into column 12 and used one set of tips throughout. |
| B1 b) | 1 / 2 | Right place to mix and the right reason. The volume and number of cycles weren't justified. |
| B1 c) | 2 / 2 | Correct on both undermixing and overmixing. |
| B2 a) | 4 / 4 | Clear rule, with carryover as the reason. |
| B2 b) | 2 / 3 | The plan fits one rack. Claude did the tip count and offered two ways to save a set. |
| B2 c) | 1 / 2 | Correct, but no reason given. |
| B3 a) | 3 / 3 | All six items. Claude wrote the descriptions. |
| B3 b) | 2 / 2 | Good layout and reasons. Revised after Claude pointed out that used tips crossed the clean tips. |
| B3 c) | 1 / 1 | Four sensible checks, including waste space. |

**Strength:** thinking about contamination, from tip changes to the deck layout.

**To work on:** tracing the whole plan step by step before calling it finished,
and backing up choices such as mixing volume with a reason.
