# Lab 2 — Seeing: smart meters, state estimation and manual congestion management

**Scenario:** `Lab 2 - Smart meters and state estimation` · **Duration:** about
90 minutes · **Requires:** Lab 1 · **Read first:** [README](README.md)

## Learning objectives

After this lab you can

- place smart meters so that a state estimation reveals an overload on an
  unmetered cable, and explain why some placements work and others do not,
- explain the difference between **TAF 7** data (15-minute mean of the active
  power) and **TAF 9/10/14** data (voltage, P, Q, current every minute) and
  show what each of them hides or reveals,
- relieve an overload by hand — curtailing feed-in or shifting load — on the
  basis of the estimate, and judge the limits of doing this manually.

## Background

Lab 1 showed three overload episodes on the clear day:

| Episode | Time | Overloaded | Seen from the station? |
|---|---|---|---|
| A — midday, inside the feeder | 10:49 – 14:30 | `L12` | no |
| B — afternoon PV export | 14:30 – 16:00 | `L12`, `L18`, `L20`, `L43` | only near the station, exaggerated |
| C — evening charging | 18:55 – 21:00 | `L43`, `L20`, `L18`, `L12`; voltage below 207 V | only near the station, exaggerated |

A smart-meter gateway (SMGW) at a house connection can deliver data in
different tariff application cases (TAF):

- **TAF 7** — the metered load profile: one value per quarter of an hour, the
  **mean active power** of the finished interval. No voltage, no reactive
  power. This is what the standard rollout delivers.
- **TAF 9/10/14** — grid-state data: **voltage, P, Q and current every
  minute**. This is what a grid operator would like to have.

Cables carry no measurement. Their loading has to be *computed* from what is
measured at the nodes — that is the job of the state estimation.

## Setup

1. **File → Load scenario → Lab 2 - Smart meters and state estimation.**
   The station is metered (transformer + LV busbar), nothing else. Clear day,
   10:00, all devices in TAF 9/10/14 mode.
2. Perspective **Estimate**. Keep the *Power flow* perspective as your
   reference for the truth — switch back and forth as needed.

---

## Part A — Where to measure (35 min)

You place meters step by step and check each time whether the estimate finds
the overload of `L12`. Place a meter with **right-click on the node → Place
meter**. After each step jump to 12:15 with the *Time* slider, let the
simulation run to 12:30, pause, and note the values; then do the same for
20:15 → 20:30.

| Step | Meters (in addition to the station) | Est. `L12` at 12:30 (%) | Est. highest voltage at 12:30 (V) | Est. `L12` at 20:30 (%) | Est. highest cable loading at 20:30 (%) |
|---|---|---|---|---|---|
| 0 | none | | | | |
| 1 | the cabinet `cab6` (centre of the estate) | | | | |
| 2 | remove `cab6`; meter three fast chargers: `load8`, `load9`, `load10` | | | | |
| 3 | all six fast chargers: add `load6`, `load11`, `load12` | | | | |
| 4 | *Metering → All nodes* | | | | |
| — | **Truth** (*Power flow* perspective) | | | | |

1. Step 1 adds a voltage measurement in the middle of the estate. What does
   it improve, what not? Why is a voltage not enough to determine the current
   in `L12`?
2. Three of six chargers are not enough, all six are. Explain with the power
   balance of the main feeder: which quantity is still free for the estimator
   in step 2, and what pins it down in step 3?
3. Step 3 uses six meters, step 4 sixty-two. Compare the results. What
   follows for an economical metering concept? Which customers should be
   metered first?
4. In step 3 no PV system is metered, and yet the estimate of the PV-driven
   overload is right. What does the estimator know about the unmetered PV
   systems? Would the result be as good if the PV systems differed strongly
   in size and orientation?

## Part B — 15-minute data or 1-minute data? (30 min)

Use the full rollout (**Metering → All nodes**) so that the only difference is
the data resolution. Switch all devices with **Metering → TAF7** or
**Metering → TAF9/10/14**. After switching to TAF 7 a device delivers nothing
until its first quarter of an hour is complete — therefore always jump at
least 20 minutes before the period you want to observe.

**B1 — The evening ramp (clear day).** Run 18:30 → 20:45 twice, once per
mode, in the *Estimate* perspective. To catch the time of the first alarm,
use a step duration of 1 s between 18:45 and 19:35.

| | Truth | Estimate, TAF 9/10/14 | Estimate, TAF 7 |
|---|---|---|---|
| Time at which a cable first exceeds 100 % | | | |
| Highest cable loading at 19:30 (%) | | | |
| Highest cable loading at 20:30 (%) | | | |
| Lowest voltage at 20:30 (V) | | | |
| Is the violation of the 207 V limit visible? | | | |

5. How late does the TAF 7 view raise the alarm? Explain the delay from the
   way a TAF 7 value is formed.
6. Why does the TAF 7 estimate miss the undervoltage even when the load has
   become steady?

**B2 — Broken cloud.** Set the *Day* slider to `2026-05-06` and run
10:30 → 14:30, again once per mode. Pin the daily graph of `L12`
(Ctrl+click): in the *Estimate* perspective it overlays the truth, the
measured values and the estimate.

| 10:30 – 14:30 | Truth | Estimate, TAF 9/10/14 | Estimate, TAF 7 |
|---|---|---|---|
| Highest loading of `L12` (%) | | | |
| Roughly how many separate overload excursions? | | | |
| Time of the first indication above 100 % | | | |

7. Describe what the TAF 7 curve does to the excursions. When the TAF 7 view
   does show more than 100 %, is `L12` overloaded *at that moment*?
8. A cable heats up slowly (thermal time constant of tens of minutes), a
   voltage limit is violated instantly. For which of the two problems is the
   15-minute mean an acceptable description, for which not?
9. Give one task of a grid operator for which TAF 7 data are fully
   sufficient, and one for which they are useless.

Set the *Day* slider back to `2026-05-01` and the meters back to
**TAF9/10/14** before Part C.

## Part C — Clearing the overload by hand (25 min)

You are the operator. With the full 1-minute rollout you see everything in
the *Estimate* perspective. Clear the overload of `L12` between 10:45 and
16:00 with the two means the simulator offers at each house (Ctrl+click the
house to pin its section in the side panel; the sliders are there, confirm
with **Apply**):

- **curtail feed-in** — reduce the size (kWp) of a PV system,
- **shift load** — move the start of an EV charging window (1–4 h duration).

10. Work out a remedy that keeps `L12` at or below 100 % for the whole
    period, with as little lost PV energy as possible. Document every
    intervention (house, old value, new value) and verify the result by
    running 10:30 → 16:15.
11. Estimate the PV energy your remedy gives away on this day. How much of it
    would have been necessary if you had been able to curtail only while the
    cable is actually overloaded?
12. Which of your interventions also help in the evening (episode C)?
13. Now imagine the cloudy day of Part B2 and 15-minute data. Could you do
    the same job by hand? What would be needed instead? (→ Lab 3)

## To hand in

The three filled tables, the list of interventions from question 10 and the
answers to questions 1–13.
