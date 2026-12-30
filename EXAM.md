# Practical exam: dose-response plate prep

## Scenario

You're the new automation engineer at a small biotech. A scientist prepares
dose-response plates by hand, and the results vary from person to person. They
ask you to automate the process on a Hamilton STARlet.

### Their request

- 8 compounds, one per row (A–H), each supplied at **300 µM** with **60 µL** available
- Column 1 must be **100 µM**, followed by **1:3 dilutions** through column 11
- Column 12 is a buffer-only blank
- Every well must end at **100 µL**

### Your equipment

- STARlet with 8 independent channels and no 96-head
- 96-well plates that hold 360 µL per well
- 300 µL tips, 96 per rack, with **only one rack per plate**
- 12 mL of buffer in a trough, of which 2 mL can't be reached (dead volume)

## Part A: Plan the volumes (25 points)

1. How much compound and buffer go into each column 1 well?
2. What volume moves between columns, and what happens to the extra in column 11?
3. Are there enough compound and buffer? Show your numbers.

## Part B: Design the run (25 points)

1. List every robot step in order, in plain English.
2. When do you change tips, and why? Prove that one rack is enough.
3. List what goes on the deck.

## Part C: Build it (30 points)

1. Write Python that calculates the volumes and concentrations.
2. Run your steps in the PyLabRobot simulator.
3. Add two checks that stop a bad run before it starts.

## Part D: Troubleshoot it (20 points)

On the first real run (fictional data), the scientist measures this:

| Column | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Expected (µM) | 100 | 33.3 | 11.1 | 3.70 | 1.23 |
| Measured (µM) | 100 | 40.0 | 16.0 | 6.40 | 2.56 |

1. What pattern do you see?
2. Give two different pipetting errors that could cause it.
3. What test would tell you which one it is?

## Rules

- Open book. 70 points is a pass.
- One free hint per part. Each extra hint costs 2 points.
- Reasoning is graded as well as the answer.
- Each part can be resubmitted once.
