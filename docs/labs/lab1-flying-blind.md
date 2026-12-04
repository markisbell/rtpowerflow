# Lab 1 — Flying blind: why a distribution grid needs measurements

**Scenario:** `Lab 1 - Blind grid` · **Duration:** about 90 minutes ·
**Read first:** [README](README.md) (grid, limits, how to operate the simulator)

## Learning objectives

After this lab you can

- describe how PV feed-in and EV charging overload cables *inside* a feeder,
- explain why a measurement at the station (and a fuse at the feeder head)
  cannot see such an overload,
- judge what a state estimation is worth when it has only a station
  measurement to work with.

## Background

Low-voltage grids were built for one-directional supply and were never
metered: the operator knew the yearly energy of each customer, not the state
of the grid. Protection is an NH fuse at the head of each feeder. With many PV
systems and chargers, power no longer only flows from the station outwards —
it also flows *between* customers of the same feeder.

In this lab nothing is measured at first. You are the only one who can see the
truth: the **Power flow** perspective shows the complete solved power flow. A
real operator never has this view. Use it as the reference against which you
judge what the operator can know.

## Setup

1. **File → Load scenario → Lab 1 - Blind grid.** The clock starts at 10:00
   on the clear day (`2026-05-01`), no meter is installed.
2. Perspective **Power flow**. Pause the simulation.

---

## Task 1 — Get to know the grid (10 min)

Explore the map in the *Power flow* perspective.

1. Find the station, the feeder head `L43`, the cabinets `cab5`, `cab4`,
   `cab6` and the cable `L12`. Click the elements to read their ratings.
2. Note: rated power of the transformer, rated current of `L12`, rated
   current of a house service cable.
3. Where are the PV systems (☀️), where are the chargers (🔌)? Sketch the main
   feeder with the position of `L12`, the six fast chargers and the estate.

## Task 2 — The true day (20 min)

Let the simulation run from 10:00 to 22:00 in the *Power flow* perspective.
Pause at the three times below (use the *Time* slider to go back if you
missed one) and fill in the table. Read cable values by clicking the cable.

| True values | 12:30 | 15:00 | 20:30 |
|---|---|---|---|
| Highest cable loading (%) and which cable | | | |
| Current in `L12` (A) | | | |
| Current in the feeder head `L43` (A) | | | |
| Transformer loading (%) | | | |
| Lowest / highest voltage (V) | | | |
| Exchange with the MV grid (kW, import + / export −) | | | |
| Total load / total generation (kW) | | | |

Then pin the daily graphs of `L12` and `L43` (Ctrl+click on the cable):

4. During which periods is each of the two cables above 100 %?
5. Is the transformer ever overloaded? Is the voltage ever outside
   207 … 253 V — where and when?
6. The day has three critical episodes. Name them and state for each one what
   causes it and in which direction the power flows through `L12`.

## Task 3 — What the operator sees: nothing (5 min)

Switch to the **Measured** perspective, then to **Estimate**.

7. What is displayed? Why can no estimate be computed?

## Task 4 — The classic: a measurement at the station (20 min)

Install what a "digital secondary substation" has: **Metering → Substations**
(a transformer measurement and a meter at the LV busbar). Stay in the
*Measured* perspective, run the day again and note at the same three times:

| Measured at the station | 12:30 | 15:00 | 20:30 |
|---|---|---|---|
| Transformer loading (%) | | | |
| Active power through the transformer (kW) | | | |
| Busbar voltage (V) | | | |

8. Compare with Task 2. At which of the three times would the operator
   become suspicious, at which not at all?
9. At 12:30 the station is lightly loaded although `L12` is overloaded.
   Explain this with a power balance of the main feeder (generation behind
   `L12`, consumption in front of it).
10. The feeder is protected by an NH fuse at its head (cable `L43`, 225 A
    rated). Use your currents from Task 2: would the fuse protect `L12` at
    12:30? Would it at 20:30?

## Task 5 — State estimation with the station measurement only (20 min)

Switch to the **Estimate** perspective. The estimator now distributes what
the station measures over the customers, using its standard assumptions.
Run the day once more and fill in:

| Estimated | 12:30 | 15:00 | 20:30 |
|---|---|---|---|
| Highest cable loading (%) and which cable | | | |
| Loading of `L12` (%) | | | |
| Lowest / highest voltage (V) | | | |
| Shown estimation error max \|ΔV\| (V) | | | |

11. For each time: does the estimate raise an alarm? Is it the right cable?
12. Why is the estimate useless at 12:30 but roughly right about the feeder
    head in the evening? What information is the estimator missing?
13. Even in the evening the estimate is wrong about `L12` and about the
    lowest voltage. Why?
14. *Optional.* Open **Metering → Estimation policy…** and allow PV and EV
    pseudo-measurements. Does the estimate at 12:30 become usable? Set the
    policy back afterwards.

## Task 6 — Conclusions (10 min)

15. Summarise in a table which of the three episodes is visible (a) without
    any measurement, (b) to the fuse, (c) in the station measurement,
    (d) in the estimate based on the station measurement.
16. Cables carry no measurement devices. Which quantities, measured where,
    would let the operator reconstruct the loading of `L12`? Propose a
    metering concept with as few devices as possible — you will test it in
    Lab 2.

## To hand in

The three filled tables, your feeder sketch and the answers to questions
4–13, 15 and 16.
