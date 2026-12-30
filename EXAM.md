# Practical exam: dose-response plate prep

## Scenario

You're the new automation engineer at a small biotech. A scientist tests how
strongly 8 compounds affect an enzyme. For each compound, they prepare a series
of decreasing concentrations (a **dose-response curve**) in a 96-well plate.

They currently do this by hand. It is slow, and the results vary from person to
person. They ask you to automate it on a Hamilton STARlet.

### What the scientist needs

| Requirement | Detail |
|---|---|
| Compounds | 8, one per plate row (A–H) |
| Compound stock | 300 µM, already dissolved in assay buffer |
| Column 1 | 100 µM |
| Columns 2–11 | Each is a 1:3 dilution of the column before it |
| Column 12 | Buffer only (the blank) |
| Final volume | 100 µL in **every** well, including columns 1, 11 and 12 |

### What you have

| Item | Detail |
|---|---|
| Robot | STARlet with 8 independent channels and no 96-head |
| Compound source plate | 96-well plate, compounds in A1–H1, 60 µL each, 5 µL dead volume per well |
| Dilution plate | Empty 96-well plate, 360 µL maximum per well |
| Tips | 300 µL maximum, 96 per rack, **one rack per plate** |
| Buffer | One trough holding 12 mL, with 2 mL dead volume |
| Waste | Tip waste, plus a trough for liquid waste |

### Assumptions

- "1:3" means 1 part sample in 3 parts **total** (1 part sample + 2 parts buffer).
- Buffer goes into the dilution plate before any compound.
- In Parts A–C, pipetting is exact and nothing evaporates.
- The compound must never be contaminated by another compound.

### Key terms

- **Stock:** the starting, most concentrated solution.
- **Diluent:** the liquid used to dilute, here the assay buffer.
- **Dead volume:** liquid that a tip can't reach, so you can't use it.
- **Carryover:** liquid left in or on a tip that ends up in the next well.
- **Blank:** a well with no compound, used to measure the background signal.

---

## Part A: Plan the volumes (25 points)

**Goal:** turn the scientist's request into exact volumes. No code needed.

### A1. The dilution step (8 points)

- a) How much buffer goes into each well of columns 2–11 before any compound is added? (2)
- b) How much liquid moves from each column to the next? Show how you got it. (4)
- c) What is the largest volume a well reaches during the run, and does it fit? (2)

### A2. The first and last columns (9 points)

- a) How much stock and how much buffer go into each column 1 well? Remember that
  column 1 gives some of its liquid to column 2 and must still end at 100 µL. (4)
- b) What is left over in column 11, and what should the robot do with it? (2)
- c) Fill in the expected concentration for every column. (3)

### A3. Supply check (8 points)

- a) How much of each compound do you need, including dead volume? Is 60 µL enough? (3)
- b) How much buffer does the whole plate need, including dead volume? Is 12 mL enough? (3)
- c) How much of each is spare, and which one would worry you more on a real run? Why? (2)

---

## Part B: Design the run (25 points)

**Goal:** describe the run so clearly that a colleague could follow it by hand.

### B1. Step list (10 points)

- a) List every step in order. For each one, give the source, the destination, the
  volume, and whether tips are picked up, kept or dropped. (6)
- b) Where do you mix? Choose a mixing volume and number of cycles, and explain why. (2)
- c) What could go wrong if you mixed too little or too aggressively? (2)

### B2. Tip strategy (9 points)

- a) At which steps do you change tips, and what would happen if you didn't? (4)
- b) Count the tips used at each stage and show whether one rack is enough. (3)
- c) Can any tips safely be reused? Explain your reasoning. (2)

### B3. Deck layout (6 points)

- a) List every item on the deck and what it is for. (3)
- b) Sketch or describe where each one goes, and explain one placement choice. (2)
- c) What must the operator check before pressing start? Give at least three things. (1)

---

## Part C: Build it (30 points)

**Goal:** turn your plan into working Python and run it in simulation.
You'll get a short PyLabRobot lesson before you start.

### C1. The dilution calculator (10 points)

In `dilution.py`, write a function that takes the starting concentration,
dilution factor, final volume and number of points.

- a) Return the transfer volume and the volume column 1 must start with. (4)
- b) Return the concentration of every point. (3)
- c) Make it work for other factors, and test it with at least 1:2 and 1:3. (3)

### C2. The simulated run (12 points)

In `protocol.py`, run your Part B steps with PyLabRobot's simulated STAR backend.

- a) Set up the STARlet deck with the items from B3. (4)
- b) Run the full protocol from start to finish with volume and tip tracking on. (5)
- c) Print the final volume of every well and the number of tips used, and confirm
  that they match your plan. (3)

### C3. Safety checks (8 points)

- a) Add two checks that stop a bad run **before** the robot moves. (4)
- b) Write a test for each one that proves it catches the problem. (3)
- c) Name one problem that your checks and the simulator can't catch. (1)

---

## Part D: Troubleshoot it (20 points)

**Goal:** diagnose a bad run from its data. The data is fictional.

For this run, the scientist prepared column 1 by hand and confirmed that it was
100 µM and had the correct starting volume. The robot then added the buffer to
columns 2–12 and did the serial dilution. The plate reader is calibrated, and all
8 rows show the same result:

| Column | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Expected (µM) | 100 | 33.3 | 11.1 | 3.70 | 1.23 |
| Measured (µM) | 100 | 40.0 | 16.0 | 6.40 | 2.56 |

### D1. Read the data (6 points)

- a) What dilution factor did the robot actually achieve at each step? (3)
- b) Does the error look random or systematic? How can you tell? (2)
- c) Why does the percentage error grow from column to column? (1)

### D2. Find possible causes (8 points)

- a) Give two different pipetting errors that could each explain the pattern. (4)
- b) For each one, calculate the volume the robot would actually have delivered. (4)

### D3. Prove it and fix it (6 points)

- a) What test would tell you which cause is right? Say what result you'd expect
  for each one. (3)
- b) How would you fix it, and how would you confirm that the fix worked? (2)
- c) What would you tell the scientist about the plates already made? (1)

---

## Rules

- Open book. 70 points out of 100 is a pass.
- One free hint per part. Each extra hint costs 2 points.
- Reasoning is graded as well as the answer, so correct working with a small
  arithmetic slip still earns most of the points.
- Each part can be resubmitted once.
