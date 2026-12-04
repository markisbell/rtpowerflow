# Lab 3 — Acting automatically: grid controller and rONT in a fully metered grid

**Scenario:** `Lab 3 - Automatic control and rONT` · **Duration:** about
90 minutes · **Requires:** Labs 1 and 2 · **Read first:** [README](README.md)

## Learning objectives

After this lab you can

- explain how an overload controller in the sense of §14a EnWG (dimming
  controllable loads) and of feed-in management (curtailing PV) works as a
  closed loop, and what its limit and hysteresis do,
- explain what a regulated distribution transformer (rONT) can and cannot do
  for the voltage in a low-voltage grid,
- compare an uncontrolled, a manually operated and an automatically
  controlled grid, and name what the automation requires.

## Background

**Assumption of this lab:** the rollout is complete. Every node carries a
smart-meter gateway that delivers TAF 9/10/14 data (voltage, P, Q, current,
once per minute), and the station is metered. The state estimation therefore
reproduces the true grid state every minute — the operator finally sees what
you saw in the *Power flow* perspective of Lab 1.

Two actuators are available:

- The **grid controller at the station** watches the highest loading in the
  grid. Above its **limit** it throttles in steps of 25 percentage points per
  minute — PV feed-in when the grid is exporting, EV charging when it is
  importing. Once the loading has fallen below the release threshold
  (80 %) it releases again in steps of 5 percentage points per minute.
- The **rONT** is an on-load tap changer on the station transformer
  (± 4 steps of 1.5 %). It keeps the voltage of the LV busbar inside a band
  around its **setpoint** (default 230 V ± 3.5 V) and moves one tap step per
  action.

Both see only what the operator sees — meter readings and the estimate. With
the full rollout that is the truth; you can therefore judge their effect in
the *Power flow* perspective.

The daily graphs always show the *uncontrolled* day. The effect of the
controller and the rONT is visible in the live values and on the map.

## Setup

1. **File → Load scenario → Lab 3 - Automatic control and rONT.** All 62
   nodes and the transformer are metered in TAF 9/10/14 mode. Clear day,
   10:00.
2. Switch between the *Estimate* and the *Power flow* perspective and compare
   a few values. Note the displayed estimation error max |ΔV|.

---

## Part A — The grid controller (35 min)

**A1 — Place and observe.** Right-click the transformer → **Grid controller
@ station**. The controller section in the side panel shows what it sees and
what it does (*sees loading*, *EV charging at*, *PV feed-in at*). Run the day
from 10:00 to 22:00 and note:

| | 10:40 | 12:30 | 15:00 | 17:30 | 19:30 | 20:30 |
|---|---|---|---|---|---|---|
| Controller sees loading (%) | | | | | | |
| PV feed-in at (%) | | | | | | |
| EV charging at (%) | | | | | | |
| True highest cable loading (%) | | | | | | |
| True lowest / highest voltage (V) | | | | | | |

Also note the times at which the controller first intervenes around midday
and in the evening, and when it has fully released again. (For exact times
slow down to a step duration of 1 s shortly before 10:45 and 18:50.)

1. Which lever does the controller pull at midday, which in the evening? How
   does it decide?
2. At the moment of the first intervention the true loading is briefly above
   100 %. Why can a closed-loop controller not prevent this?
3. After the first intervention the PV factor does not return to 100 % for
   hours, although the loading is below the limit. Why? What would happen
   without this behaviour?
4. Click a PV house on the **second** feeder. Is it curtailed? Does it
   contribute to the overload of `L12`? Judge the selectivity of the
   controller.
5. Compare with your manual remedy from Lab 2: how much PV power does the
   controller take away, from whom, and for how long?

**A2 — The limit.** Set the controller's **limit** to 80 % (the release
threshold then moves to five points below the limit, i.e. 75 %) and observe
10:00 → 12:00 and 19:00 → 20:30. Use a step duration of 1 s for a few minutes
to see every control step.

6. Describe the behaviour of the factors and of the cable loading. Explain
   it from the step sizes (− 25 / + 5 percentage points) and the distance
   between limit and release threshold.
7. What do you gain with a limit of 80 %, what does it cost? When would an
   operator choose a limit below 100 %?

Remove the controller and place it again before continuing (this restores the
default limit of 100 % *and* the default release threshold).

## Part B — The rONT (30 min)

**B1 — The voltage problem.** With the controller active, look at the
evening once more (18:00 → 21:00) and note the lowest voltage in the grid
and the busbar voltage at 20:30. From Lab 1 you know the values without any
control.

**B2 — Activate the rONT.** Right-click the transformer → **Activate rONT
(OLTC)**. Its section shows the tap position, the busbar voltage it sees and
the band it holds. Run 17:30 → 21:30, then 10:00 → 16:00.

| Controller + rONT, setpoint 230 V | 12:30 | 15:00 | 20:30 |
|---|---|---|---|
| Tap position | | | |
| Busbar voltage (V) | | | |
| Lowest / highest voltage in the grid (V) | | | |

8. When does the rONT switch, in which direction, and what triggers it? Why
   does it not switch at midday?
9. By how many volts does one tap step move the lowest voltage in the grid?
   Does the rONT change the voltage *difference* between busbar and feeder
   end?

**B3 — The setpoint.** Repeat the evening with a setpoint of **236 V** and
the midday/afternoon with **224 V**; then run the *other* part of the day
with each of the two setpoints.

| Setpoint | Highest voltage 10:00–17:00 (V) | Lowest voltage 18:00–21:00 (V) | Tap positions used |
|---|---|---|---|
| 230 V | | | |
| 236 V | | | |
| 224 V | | | |

10. Which setpoint is best in the evening, which at midday? Is there a single
    fixed setpoint that is good for the whole day?
11. The rONT uses only the busbar voltage. In this grid every node is
    metered. Propose a better control law that uses this information.
12. *Optional (REST API).* The band of the rONT can only be changed through
    the API: `POST http://localhost:8000/ront/<id>/config?deadband=0.005`
    (the id is listed by `GET /ronts`). Run 10:00 → 11:00 and watch the tap
    position. Explain what you see and derive a rule for the smallest
    sensible band. Set the band back to `0.015` afterwards.

## Part C — The automated day (25 min)

**C1 — Comparison.** Controller (limit 100 %) and rONT (230 V) active. Run
the complete clear day once more and fill in the last column; take the other
columns from Labs 1 and 2.

| Clear day, 10:00 – 22:00 | Uncontrolled (Lab 1) | Manual (Lab 2) | Automatic |
|---|---|---|---|
| Highest cable loading (%) | | | |
| Periods with a cable above 100 % | | | |
| Lowest voltage (V) | | | |
| Highest voltage (V) | | | |
| Number of interventions by a person | | | |

**C2 — Broken cloud.** Set the *Day* slider to `2026-05-06` and run
10:00 → 15:00 with the controller.

13. How does the controller cope with the fast changes? Compare the true
    highest loading with the uncontrolled values of Lab 2.
14. *Optional.* Switch all meters to **TAF7** and repeat. What happens to the
    controller, and why? Switch back to **TAF9/10/14** afterwards.

**C3 — Assessment.**

15. List everything the automated operation of this one grid needs
    (measurement, communication, computation, actuators, legal basis).
16. The controller keeps the cables within their limits by curtailing. Name
    two alternatives that would avoid curtailment, and state for each what it
    would cost.
17. Where are the limits of this model? Name at least two effects of a real
    low-voltage grid that the simulation does not represent.

## To hand in

All filled tables and the answers to questions 1–11, 13 and 15–17.
