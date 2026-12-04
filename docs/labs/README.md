# Laboratory exercises — observability and control of a low-voltage grid

Three consecutive exercises on **one** grid and **one** day. Each builds on the
previous one:

| Lab | Title | Question | Starting scenario |
|-----|-------|----------|-------------------|
| 1 | [Flying blind](lab1-flying-blind.md) | Why does a distribution grid need measurements? | `Lab 1 - Blind grid` |
| 2 | [Seeing](lab2-smart-meters-and-estimation.md) | What do smart meters and state estimation show — and what is the difference between 15-minute and 1-minute data? | `Lab 2 - Smart meters and state estimation` |
| 3 | [Acting automatically](lab3-automatic-control-and-ront.md) | What can a controller and an rONT do once every node is metered in high resolution? | `Lab 3 - Automatic control and rONT` |

**Deutsche Fassung:** [Laborversuche.pdf](Laborversuche.pdf) (source
[Laborversuche.tex](Laborversuche.tex), build with
`latexmk -pdf Laborversuche.tex`) contains this overview and the three lab
sheets in German, using the labels of the German UI.

Planned duration: about 90 minutes per lab, in groups of two or three.
Reference values and discussion points for the supervisor are in
[instructor-notes.md](instructor-notes.md) — do not hand that file to students.

---

## Preparation

1. Start the simulator (`start_netzsim.bat` on Windows, `./start_netzsim.sh` on
   Linux, or `docker compose up`) and open the UI in a browser.
2. Switch the UI language to **EN** (top right). All menu and label names in the
   lab sheets are the English ones.
3. Load the lab's scenario: **File → Load scenario → Lab *n* - …**. Loading
   resets everything (grid, plants, meters, clock), so you can always start
   over.

The user manual (**Help → User manual (PDF)**, in German) explains every
function; chapters *Beobachtbarkeit und Zustandsschätzung* and *Anlagen und
Regler* are the background reading for these labs.

## The lab grid

A real, street-routed suburban low-voltage grid (catalog name *Suburban LV
grid · 265991*):

- one 20/0.4 kV station (`MS/NS-Station`, **250 kVA**) with LV busbar
  `LV_station`;
- 61 cables, 33 house connections; main cables are rated **225 A**, house
  service cables 107 A;
- **main feeder**: station → cable `L43` (feeder head) → `L20` → cabinet
  `cab5` → `L18` → cabinet `cab4` → **`L12`** (109 m) → cabinet `cab6`. Behind
  `L12` lies a new housing estate with 17 houses;
- a **second feeder** (cable `L0` …) with seven houses.

What is connected (identical in all three labs):

| Plants | Where | Behaviour |
|--------|-------|-----------|
| 22 rooftop PV systems, 12 kWp each | all 17 houses of the estate behind `L12`, plus 5 houses on the second feeder | measured PV day shape (see *Day* slider) |
| 6 fast chargers, 22 kW each | houses `load8`, `load9`, `load10`, `load6`, `load11`, `load12` — on the main feeder **before** `L12` | charge 10:30–14:30, started 6 minutes apart |
| 15 home wallboxes, 11 kW each | 12 houses of the estate, 3 houses on the second feeder | start between 17:00 and 18:30, charge 4 hours |
| 33 household loads | every house | LoadProfileGenerator profiles |

On the map a house with PV carries a ☀️ badge and a house with a charger a 🔌
badge. (The chip in the menu bar reads "☀️ 33" — it counts the PV systems
before the scenario trims them; 22 exist.)

## Limits used in all labs

| Quantity | Limit |
|----------|-------|
| Cable loading | 100 % of the rated current |
| Transformer loading | 100 % of 250 kVA |
| Voltage at every customer | 230 V ± 10 % → **207 V … 253 V** (EN 50160) |

## Working with the simulator

- **Time.** One simulation step is one minute. The scenarios run at
  0.2 s per step: one hour takes 12 seconds, the whole day about five
  minutes. Use **⏸ Pause / ▶ Play**, drag the **Time** slider to jump, and the
  **Step duration** slider to slow down (up to 1 s per step).
- **Speed and the estimate.** One state estimation takes roughly 0.3 – 0.8 s
  of computing time. At 0.2 s per step the estimate — and every controller
  that depends on it — is therefore refreshed only every few simulated
  minutes. Whenever the exact *time* of an event matters (first alarm, first
  controller action), set **Step duration** to 1 s for those minutes: then
  every simulated minute gets its own estimate.
- **Day.** The **Day** slider selects a measured PV day. `2026-05-01` is a
  clear day (the default), `2026-05-06` a day with broken cloud.
- **Three perspectives** (segment in the menu bar):
  - **Power flow** — the ground truth, i.e. the complete solved power flow.
    This is the *teacher's view*: a real grid operator never has it.
  - **Measured** — only what the installed meters deliver. Everything else is
    grey.
  - **Estimate** — the state estimation (WLS) computed from the meters, the
    grid model and standard assumptions about unmetered customers.
- **Elements.** Click a node, cable or transformer for its live values;
  **right-click** for the action menu (*Daily profile*, *Place meter*, …);
  **Ctrl+click** pins the element's section with its daily graph in the side
  panel.
- **Meters.** *Metering* menu for bulk placement (*All nodes*, *Substations*,
  *Clear all*) and for switching all devices between **TAF7** (15-minute mean
  of the active power only) and **TAF9/10/14** (voltage, P, Q and current every
  minute). Single devices are placed through the element menu.
- The day graphs always show the **uncontrolled** day; controllers and the
  rONT act only in the running simulation.

## Files

The three scenario recipes live in `data/scenarios/` (`lab-1-…`, `lab-2-…`,
`lab-3-…`). They differ only in the installed meters.
