# Part A: Plan the volumes (25 points)

See [EXAM.md](../EXAM.md) for the scenario and assumptions.

## A1. The dilution step (8 points)

**a) How much buffer goes into each well of columns 2–11 before any compound is added?** (2)

_My answer:_ 100uL

**b) How much liquid moves from each column to the next? Show how you got it.** (4)

_My answer:_ 50uL

**c) What is the largest volume a well reaches during the run, and does it fit?** (2)

_My answer:_ 150uL it fits by more than double.

## A2. The first and last columns (9 points)

**a) How much stock and how much buffer go into each column 1 well? Remember that column 1 gives some of its liquid to column 2 and must still end at 100 µL.** (4)

_My answer:_ 50uL of stock, 100uL of buffer

**b) What is left over in column 11, and what should the robot do with it?** (2)

_My answer:_ 50uL, dispose of it in waste.

**c) Fill in the expected concentration for every column.** (3)

| Column | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| µM | 100 | 33.3 | 11.1 | 3.70 | 1.23 | 0.412 | 0.137 | 0.0457 | 0.0152 | 0.00508 | 0.00169 | 0 |

## A3. Supply check (8 points)

**a) How much of each compound do you need, including dead volume? Is 60 µL enough?** (3)

_My answer:_ 50uL is needed of each compound. 60uL should be enough including dead volume of 5uL. 55uL total.

**b) How much buffer does the whole plate need, including dead volume? Is 12 mL enough?** (3)

_My answer:_ All 12 columns get buffer, so 100 µL × 12 columns × 8 rows = 9,600 µL (9.6 mL).
Adding 2 mL of dead volume makes 11.6 mL, so 12 mL is enough.

**c) How much of each is spare, and which one would worry you more on a real run? Why?** (2)

_My answer:_ Spare: 5 µL of each compound (60 − 55) and 0.4 mL of buffer (12 − 11.6).

I'd worry more about the compound because there's only 5 µL spare.

## Hints used

2 in total: one free (A1), one charged at 2 points (A2). The answer to A1 b) was
given, so that question scored 0 and its extra hint wasn't charged.

## Feedback and score

**Score: 18 / 25** (graded by Claude)

| Question | Points | Comment |
|---|---|---|
| A1 a) | 2 / 2 | Correct. In discussion, pointed out that 100 µL comes from the required final volume, not from the transfer volume. |
| A1 b) | 0 / 4 | 50 µL is correct, but the answer was given. |
| A1 c) | 2 / 2 | Correct, with a sensible margin check. |
| A2 a) | 4 / 4 | Correct after several checks and one hint. |
| A2 b) | 2 / 2 | Correct first time. |
| A2 c) | 3 / 3 | Correct method. Claude did the arithmetic. |
| A3 a) | 3 / 3 | Correct. |
| A3 b) | 2 / 3 | Right method, but the column count needed correcting. |
| A3 c) | 2 / 2 | Good choice, supported by the spare volume. |
| Extra hint | −2 | |

**Strength:** questioning where each number comes from.

**To work on:** turning a ratio such as 1:3 into volumes without help, and
showing the working so someone else can check it.
