# Hamilton serial dilution with PyLabRobot

A learning project: planning, building and testing an 8-channel serial dilution
for a Hamilton STARlet, using [PyLabRobot](https://github.com/PyLabRobot/pylabrobot).

I'm working through it as a practical exam based on a made-up but realistic lab
request. The full brief is in [EXAM.md](EXAM.md).

**Simulation only.** Nothing here has been run on a physical instrument.

## The task

- 8 compounds, one per plate row
- 1:3 dilutions from 100 µM across columns 1–11, with a buffer blank in column 12
- 100 µL final volume in every well
- One rack of 96 tips per plate

## Progress

| Part | Topic | Status | Score |
|---|---|---|---|
| [A](answers/part-a.md) | Plan the volumes | Graded | 18 / 25 |
| [B](answers/part-b.md) | Design the run | In progress | – / 25 |
| [C](answers/part-c.md) | Build it in simulation | Not started | – / 30 |
| [D](answers/part-d.md) | Troubleshoot it | Not started | – / 20 |

## Setup

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv venv --python 3.12
uv pip install -r requirements.txt
```

## How I used AI

Claude wrote the exam brief, set up this repo, and coaches and grades my work.
It also does the arithmetic once I've decided what to calculate. The answers in
`answers/` are my own unless a note there says otherwise, and each graded sheet
records the hints I used.
