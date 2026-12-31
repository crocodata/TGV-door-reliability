# Reliability of a TGV passenger access door: from FMECA to RCM

**English** | [Français](README.fr.md)

> **In one sentence:** I took a train door apart "on paper", component by component, to list everything that can fail, then measured its reliability on 3 years of failure history, calculated the risk of the door opening while the train is running, and built the maintenance plan that follows from it.

A learning project in railway RAMS (reliability, availability, maintainability and safety). The door, the fleet and the failure data are **fictional**, but the approach is the one used in industry (EN 50126, EN 14752, IEC 60812).

| Key figures | |
|---|---|
| Subsystems / components analysed | 7 / 22 |
| Functions studied | 13 (1 main, 12 constraint functions) |
| Failure modes identified | **128** |
| Potentially fatal modes (severity 4) | 43 |
| Modes requiring action | 60 |
| Field failures (fictional) compared with the analysis | 334 over 3 years, 30 trainsets, 480 doors |
| Calculated risk of opening while running | **1.24 × 10⁻⁷ per hour per door** (target: 10⁻⁹) |

---

## Contents

1. [The approach at a glance](#1-the-approach-at-a-glance)
2. [The door studied](#2-the-door-studied)
3. [FMECA: what can fail](#3-fmeca-what-can-fail)
4. [Comparison with field failure data](#4-comparison-with-field-failure-data)
5. [Weibull and Kaplan-Meier: how parts age](#5-weibull-and-kaplan-meier-how-parts-age)
6. [Fault tree: the risk of opening while running](#6-fault-tree-the-risk-of-opening-while-running)
7. [Reliability block diagrams: where to act first](#7-reliability-block-diagrams-where-to-act-first)
8. [RCM: the maintenance plan](#8-rcm-the-maintenance-plan)
9. [Conclusions](#9-conclusions)
10. [Limitations and next steps](#10-limitations-and-next-steps)
11. [Skills demonstrated](#11-skills-demonstrated)
12. [Files](#12-files)

---

## 1. The approach at a glance

Each step answers one question and feeds the next one.

```mermaid
flowchart LR
    A["FMECA<br/>What can happen?"] --> B["Field data<br/>What actually happens?"]
    B --> C["Weibull / Kaplan-Meier<br/>How do parts age?"]
    B --> D["Fault tree<br/>What is the accident risk?"]
    B --> E["Reliability block diagrams<br/>Which block weighs most?"]
    C --> F["RCM<br/>Which maintenance, how often?"]
    D --> F
    E --> F
```

---

## 2. The door studied

A TGV side passenger access door of the **plug-sliding** type: when opening, the leaves first move slightly outwards (they "plug out"), then slide along the car body. When closed, the door is flush with the car body, which makes it airtight and aerodynamic at 300 km/h.

![Door diagram](images/door_diagram.svg)

*If the diagram does not display: [PNG version](images/door_diagram.png).*

**The most feared event:** a door opening while the train is running and a passenger falling out. The train has a "**doors closed loop**": an electrical circuit that only lets the train start if every door reports "closed and locked".

| In scope | Out of scope (interfaces) |
|---|---|
| Drive mechanism, leaves, locks, door control unit (DCU), sensors, retractable step, door wiring | Train control and management system (TCMS), train power supply, car body, platform, internal DCU software (treated as a black box) |

**Situations studied:** train running, stop at a platform (opening, passenger exchange, closing, departure), emergency (evacuation, fire, loss of power), accident, maintenance.

---

## 3. FMECA: what can fail

> **Summary**
> - **Method:** functional analysis (interactor diagram), breakdown into 22 components, functions × components matrix, then severity × occurrence × detection rating according to IEC 60812.
> - **Key result:** 128 failure modes, 43 of them potentially fatal and 60 requiring action.
> - **What I conclude:** the major risks come from **hidden failures** (a sensor reporting "locked" when it is not, an obstacle detection that no longer works), which nothing reveals before the accident.

### 3.1 What the door is made of

The door is broken down into **7 subsystems** and **22 components**. Each FMECA row is about one component only.

```mermaid
graph LR
    P["Passenger access door"]
    P --> C1["C1 Drive mechanism"]
    P --> C2["C2 Leaves and sealing"]
    P --> C3["C3 Locking and isolation"]
    P --> C4["C4 Control and signalling"]
    P --> C5["C5 Safety sensors"]
    P --> C6["C6 Retractable step"]
    P --> C7["C7 Shared components"]
    C1 --> C11["C1.1 Actuator (motor)"]
    C1 --> C12["C1.2 Transmission (lead screw)"]
    C1 --> C13["C1.3 Plug arms and guide rails"]
    C2 --> C21["C2.1 Door leaves"]
    C2 --> C22["C2.2 Windows"]
    C2 --> C23["C2.3 Frame"]
    C2 --> C24["C2.4 Weather seals"]
    C2 --> C25["C2.5 Centre seal"]
    C3 --> C31["C3.1 Mechanical locks"]
    C3 --> C32["C3.2 Isolation (Berne key)"]
    C3 --> C33["C3.3 Inside emergency release"]
    C3 --> C34["C3.4 Outside emergency release"]
    C4 --> C41["C4.1 Door control unit (DCU)"]
    C4 --> C42["C4.2 Open button"]
    C4 --> C43["C4.3 Light and buzzer"]
    C5 --> C51["C5.1 Obstacle detection"]
    C5 --> C52["C5.2 End-of-travel sensor"]
    C5 --> C53["C5.3 Lock sensor"]
    C7 --> C71["C7.1 Power supply"]
    C7 --> C72["C7.2 Wiring"]
    C7 --> C73["C7.3 Connectors"]
```

| Subsystem | What it does |
|---|---|
| **C1 Drive mechanism** | The "muscle": a motor drives a screw that moves the leaves. |
| **C2 Leaves and sealing** | The door itself: panels, windows, frame, seals against water, air and noise. |
| **C3 Locking** | The "padlock": keeps the door closed while running. Also includes the emergency releases and the key used to isolate a faulty door (Berne key). |
| **C4 Control** | The "brain": the DCU receives the driver's commands, drives the motor and manages the passenger button, the light and the buzzer. |
| **C5 Sensors** | The "eyes": detect a trapped passenger, check that the door has reached the end of its travel and that it is locked. |
| **C6 Retractable step** | Bridges the gap between the platform and the train. |
| **C7 Shared components** | The "nerves" and "blood vessels": power supply, cables, connectors. |

### 3.2 How I found the failure modes

A failure mode always comes from **a function** the door must perform.

```mermaid
flowchart TD
    A["1. Define the scope"]
    B["2. List the environment<br/>What does the door interact with?"]
    C["3. Write the functions<br/>What must the door do for each of them?"]
    D["4. Break down the door<br/>7 subsystems, 22 components"]
    E["5. Cross functions with components"]
    F["6. For each intersection:<br/>how can this component make this function fail?"]
    G["Mode → cause → effect → detection"]
    A --> B --> C --> E
    A --> D --> E
    E --> F --> G
```

**Steps 1 and 2: scope and environment.** Passenger, platform, driver, on-board staff, fire brigade, TCMS, electric and pneumatic power, environment (rain, frost, fire), car body, maintenance staff.

**Step 3: functions (interactor diagram).** For each element of the environment, I asked what the door must do towards it.

![Interactor diagram](images/octopus_diagram.png)

Check rule: every element of the environment must be linked to at least one function. This rule made me add **FC13** "Adapt to the power supplied by the train". I took **FC8** "Be maintainable" out of the FMECA: it is a real requirement, but it belongs to the maintainability analysis.

**Steps 4 and 5: the functions × components matrix.** Every ticked cell becomes at least one FMECA row, which ensures that no pair is forgotten.

**Step 6: finding the mode.** For each ticked cell, I go through the classic failure families:

| Family | Question | Example on the lock (stay locked while running) |
|---|---|---|
| Loss of function | Does it not do it at all? | Does not lock |
| Unwanted function | Does it do it when it should not? | Unlocks by itself while running |
| Degraded function | Does it do it badly or halfway? | Bolt not fully engaged |
| Late function | Does it do it too late? | Late unlocking at the platform |
| Intermittent function | Does it do it on and off? | (for a sensor) Flickering signal |

**The 4 rules I set myself**

1. **One row = one component.** If the cause is "DCU failure", the row belongs to the DCU, not to the lock.
2. **Internal causes only.** Failures of other parts are dealt with in their own rows.
3. **Consistent mode and effect.** The effect must follow logically from the mode.
4. **Detection = a means** (sensor, alarm, maintenance check), never another failure.

**A trap avoided: the hidden failure.** A lock sensor can fail in two opposite ways:

- it reports "**not locked**" when the door is locked: the train refuses to start. Annoying, but **safe**;
- it reports "**locked**" when the door is not: the train leaves with an unlocked door. **This is the main feared event**, and nothing reveals it.

These two cases are two separate rows: they have neither the same severity nor the same remedies.

### 3.3 How I ranked the risks

Each mode receives three ratings from 1 to 4:

| Rating | **S** Severity | **O** Occurrence | **D** Detection (*chance of NOT seeing the failure in time*) |
|---|---|---|---|
| 4 | Death or serious injury possible | Several times a month across the fleet | Hidden failure, nothing reveals it |
| 3 | Minor injury, train stopped | Several times a year | Only visible during maintenance |
| 2 | Delay, door isolated | A few times over the fleet's life | Alarm or diagnostics likely |
| 1 | Mere inconvenience | Never expected | Automatic detection that puts the train in a safe state |

**Criticality C = S × O × D** (from 1 to 64).

- C ≥ 16: action required (make the part more reliable or add a detection);
- **S = 4: action required whatever the criticality.** A failure that can kill remains a priority even if it is rare;
- 8 ≤ C < 16: to be monitored;
- C < 8: acceptable.

### 3.4 Most critical items

| Component | Failure mode | S | O | D | C |
|---|---|---|---|---|---|
| Obstacle detection | Does not detect a trapped passenger or object | 4 | 2 | 4 | **32** |
| Lock | Partial locking (bolt not fully engaged) | 4 | 2 | 3 | **24** |
| Obstacle detection | Does not report a thin trapped object | 4 | 2 | 3 | **24** |
| Outside emergency release | Fire brigade cannot open from outside | 3 | 2 | 4 | **24** |
| Lock sensor | Reports "locked" wrongly (hidden failure) | 4 | 1 | 4 | **16** |

---

## 4. Comparison with field failure data

> **Summary**
> - **Method:** matching the 334 failures from 2023-2025 with the FMECA rows, recalibrating the occurrence ratings, Pareto analysis, data quality check.
> - **Key result:** 3 failure types account for 45 % of the total (end-of-travel sensor, motor, gearbox); 6 modes actually observed were missing from the FMECA.
> - **What I conclude:** field data corrects an expert-judgement FMECA, but the data must be challenged before use: 28 motors were replaced for nothing.

What I did:

- **Linked each failure to an FMECA row**, and added 6 rows for observed modes I had not foreseen.
- **Recalibrated the occurrence ratings**: ≥ 12 failures a year across the fleet → O = 4; ≥ 2 a year → O = 3; otherwise O = 2.
- **Ran a Pareto analysis**: a dirty or misadjusted end-of-travel sensor is the leading cause (68 failures, 859 minutes of delay).
- **Checked data quality**:

| Issue found | Consequence |
|---|---|
| The "Component" column shows where the failure *appears*, not where it *comes from* | 28 "motor failures" were power supply faults, 30 "sensor failures" were damaged cables. They had to be reclassified. |
| Unnecessary replacements | The motor was replaced 28 times for a power supply problem (≈ €15,000). A direct saving is possible. |
| Empty or inconsistent fields | One failure with no component or cause, missing durations and costs, automatically generated and wrong comments. |
| No operating hours | Dates alone are not enough for a Weibull analysis: lifetimes are needed (see section 5). |

---

## 5. Weibull and Kaplan-Meier: how parts age

> **Summary**
> - **Method:** rebuilding the lifetime of each part (from installation to failure or to 31/12/2025), in opening cycles; Weibull distribution estimated by regression (Johnson's adjusted ranks, Bernard's median rank) and by maximum likelihood; Kaplan-Meier to check without assuming a distribution.
> - **Key result:** the motor wears out (β ≈ 2.3 to 2.9); the end-of-travel sensor fails almost at random (β ≈ 1.1 to 1.3).
> - **What I conclude:** replacing the motor at a fixed age can be justified; for the sensor, preventive replacement is useless, it must be cleaned and adjusted.

### 5.1 The data

The field data only gives dates. I therefore built a **lifetime table**: one row per part, from installation to removal or to the end of observation. The 2023-2025 failures come from the field data; the 2015-2022 history is fictional. Days are converted into **opening cycles** using each trainset's average number of cycles per day.

A part still in service, or removed for another reason, is **censored**: we only know it lived *at least* that long. These rows must stay in the analysis, otherwise lifetime is underestimated. For the motor, 528 parts out of 590 are censored.

### 5.2 Results

| Component | Failures / parts | β regression | η regression (cycles) | β likelihood | η likelihood (cycles) | Reading |
|---|---|---|---|---|---|---|
| Motor | 62 / 590 | 2.88 | 51,067 | 2.32 | 64,833 | β > 1: wear-out, risk increases with age |
| End-of-travel sensor | 36 / 528 | 1.14 | 261,596 | 1.31 | 192,683 | β close to 1: mostly random failures |
| Lock | 3 / 483 | 3.22 | 120,599 | 3.04 | 152,256 | Only 3 failures: highly uncertain estimate |

Since the data is simulated, I know the true values used to generate it (motor: β = 2.8; η = 65,000). This let me measure the error of each method.

### 5.3 Kaplan-Meier: which estimate to trust?

Kaplan-Meier estimates survival directly from the data, without assuming a distribution. For the motor, at 36,770 cycles (last observed failure):

| Method | Estimated survival |
|---|---|
| Kaplan-Meier (data) | 0.77 |
| Weibull, maximum likelihood | 0.76 |
| Weibull, regression | 0.68 |

**The likelihood estimate matches the data; the regression is too pessimistic.** This is expected with 90 % censoring: the regression relies only on the 62 failures. I therefore use the maximum likelihood estimate from here on. I did not run Kaplan-Meier for the lock: with 3 failures, the curve adds nothing.

---

## 6. Fault tree: the risk of opening while running

> **Summary**
> - **Method:** fault tree of the feared event "door opening while the train is running", quantified with failure rates from the field data and fictional values; mean probability of hidden failures = λ × T / 2 (T = test interval).
> - **Key result:** 1.24 × 10⁻⁷ per hour per door, i.e. about **120 times the target** of 10⁻⁹.
> - **What I conclude:** a short circuit alone can open the door while running. This **single point of failure** accounts for 81 % of the risk: it must be removed by design.

### 6.1 The tree

![Fault tree](images/arbre_defaillance.png)

*The tree is labelled in French; the events are described in the table below.*

The door opens while running through two paths (OR gate):

- **EB1: unlocking wrongly commanded.** Either a short circuit powers the unlocking (E6), or the DCU wrongly commands it (E4) AND the opening inhibit above 5 km/h has failed (E5).
- **EB2: opening through loss of retention.** A force acts on the door (E7: a passenger leaning on it, a pressure wave in a tunnel) AND the lock no longer holds it: broken spring (E1), or worn bolt (E2) AND sensor wrongly reporting "locked" (E3).

### 6.2 Input data

| Event | Description | Type | Q (probability used) |
|---|---|---|---|
| E1 | Broken lock spring | Revealed | 2.0 × 10⁻⁷ |
| E2 | Worn bolt, partial locking | Hidden, T = 876 h | 1.7 × 10⁻⁴ |
| E3 | Lock sensor wrongly reporting "locked" | Hidden, T = 876 h | 2.2 × 10⁻⁴ |
| E4 | DCU commands unlocking while running | Revealed | 1.0 × 10⁻⁶ |
| E5 | 5 km/h opening inhibit failed | Hidden, T = 876 h | 8.8 × 10⁻⁵ |
| E6 | Short circuit powering the unlocking | Revealed | 1.0 × 10⁻⁷ |
| E7 | Force on the door while running | Condition | 0.1 |

Assumptions: for a revealed failure, Q = λ × 1 hour of mission; for a hidden failure, Q = λ × T / 2, with T = 876 h (test at each 2-month preventive visit, as in the RCM). The worn bolt rate comes from the field data; the other values are fictional.

### 6.3 Result and minimal cut sets

A **minimal cut set** is the smallest set of events that together cause the feared event.

| Minimal cut set | Order | Probability | Share of risk |
|---|---|---|---|
| {E6} short circuit | **1** | 1.0 × 10⁻⁷ | **81 %** |
| {E7, E1} force + broken spring | 2 | 2.0 × 10⁻⁸ | 16 % |
| {E7, E2, E3} force + worn bolt + wrong sensor | 3 | 3.8 × 10⁻⁹ | 3 % |
| {E4, E5} wrong DCU command + failed inhibit | 2 | 8.8 × 10⁻¹¹ | < 0.1 % |
| **Feared event ER1** | | **1.24 × 10⁻⁷ /h** | 100 % |

### 6.4 What this tells me

- **A single point of failure dominates.** A first-order cut set leading to a catastrophic event is unacceptable in railways. Unlocking should require two independent conditions, for example by wiring the unlocking power in series with the zero-speed contact. E6 would then become second order.
- **Removing E6 is not enough.** The risk would drop to about 2.4 × 10⁻⁸, still 24 times above the target. The lock branch must also be addressed: two independent locking points (section 7.2) and more frequent tests of hidden failures (section 8).
- **The DCU redundancy works:** the {E4, E5} branch is negligible because two failures are needed.

---

## 7. Reliability block diagrams: where to act first

> **Summary**
> - **Method:** series diagram for the function "open and close at the platform"; parallel diagram (1-out-of-2) for "stay locked while running", with a share of common cause failures (CCF).
> - **Key result:** the end-of-travel sensor accounts for 29 % of the chain's failure rate; a 5 % common cause makes the lock redundancy 20 times less effective.
> - **What I conclude:** the first operational action targets the end-of-travel sensor; redundancy is only worth it if both channels are truly independent.

### 7.1 Series: open and close at the platform

Eight blocks in series, with failure rates from the field data:

| Block | Failures in 3 years | Share of total λ | Rank |
|---|---|---|---|
| End-of-travel sensor | 79 | 29.5 % | 1 |
| Motor | 42 | 15.7 % | 2 |
| Gearbox | 41 | 15.3 % | 3 |
| Wiring harness | 30 | 11.2 % | 4 |
| Power supply | 28 | 10.4 % | 5 |
| Guidance | 19 | 7.1 % | 6 |
| DCU (excluding train network failures) | 18 | 6.7 % | 7 |
| Connectors | 11 | 4.1 % | 8 |

- Chain λ: 3.54 × 10⁻⁵ per hour, i.e. an **MTBF of about 28,000 hours** per door.
- Over one service day (14.4 h): R = 0.9995 for one door, R = 0.992 for the 16 doors of a trainset.
- **Halving the end-of-travel sensor failures reduces the door's failure rate by about 15 %.**

Seals (frozen door), the passenger button, the sensitive edge and the step are not in this diagram: they do not take part directly in the door's movement.

### 7.2 Parallel: stay locked while running

Two locking points, one is enough (1-out-of-2), λ = 5 × 10⁻⁷ per hour, over one year without testing:

| Assumption | Probability of losing the function |
|---|---|
| Independent failures | 6.9 × 10⁻⁶ |
| 5 % common cause failures | 1.4 × 10⁻⁴ |

The common cause (same batch of parts, same wear, same maintenance error) multiplies the risk by **20**.

---

## 8. RCM: the maintenance plan

> **Summary**
> - **Method:** for each mode, the RCM decision logic: is the failure evident? Does it affect safety? Does it affect operations? Then the choice of a task that is both technically feasible and worth doing.
> - **Key result:** 6 modes processed so far, including the most costly ones and two hidden safety failures.
> - **What I conclude:** the sensitive edge test must go from every 2 months to every 35 service days; the end-of-travel sensor should be cleaned, not replaced.

### 8.1 Decisions

| Mode | Consequence | Task | Interval | Rationale |
|---|---|---|---|---|
| Lock: bolt not fully engaged (C3.1-FC1-3) | Hidden, safety | On-condition: check bolt wear | 2 months | Wear is gradual and measurable. With a P-F interval of 6 months (assumption), there are 3 chances to see it; the risk of missing it is 0.1 %. |
| Sensitive edge: does not detect an obstacle (C5.1-FC3-1) | Hidden, safety | Failure-finding test | **35 service days** | No warning sign. A visit every 2 months gives an unavailability U = 1.7 × 10⁻⁴, above the 10⁻⁴ target. |
| End-of-travel sensor: no "closed" signal (C5.2-FC4-2) | Operational | Restoration: cleaning and adjustment | 2 months | Leading failure cause (68 in 3 years). The sensor is dirty or misadjusted, not worn (β close to 1). |
| Motor: does not turn (C1.1-FP1-1) | Operational | Scheduled replacement | see 8.2 | β > 1: wear-out. |
| Transmission: seizing (C1.2-FC2-1) | Operational | Restoration: lubrication | 2 months | 41 failures in 3 years, mainly due to lack of lubrication; lubrication was enough in 21 cases out of 41. |
| Actuator: no longer holds the door in place (C1.1-FC1-1) | Hidden, safety | *To be completed* | | |

### 8.2 At what age should the motor be replaced?

The optimal age minimises the cost per cycle (planned replacement: €514; failure: €1,449 including delay). It depends heavily on the Weibull estimate used:

| Estimate | Optimal age | Saving compared with corrective only |
|---|---|---|
| Regression (β = 2.88; η = 51,067) | 33,700 cycles (about 11 years) | 24 % |
| **Maximum likelihood** (β = 2.32; η = 64,833) | **45,700 cycles (about 15 years)** | **16 %** |

I use the maximum likelihood estimate, which better matches the data (section 5.3). However, this age is beyond the longest observed lifetime (≈ 44,000 cycles): it is an extrapolation, to be confirmed with field data from the coming years.

### 8.3 Is the preventive visit worth it?

Per door and per year: one visit every 2 months costs €117; current failures cost €336 (€1,450 per failure, including delay). **The visit pays off as soon as failures would rise by at least 35 % without it.**

---

## 9. Conclusions

1. **Safety risk is driven by design, not by maintenance.** The short circuit powering the unlocking is a single point of failure (81 % of the risk of opening while running). This is the first recommendation.
2. **Hidden failures are the real danger.** They do not show up in field data: zero recorded failures does not prove they never happen. They are managed through calculated periodic tests, not through history.
3. **Operating costs are driven by three items:** the end-of-travel sensor, the motor and the gearbox. Cleaning and adjusting the sensor, lubricating the gearbox and checking the power supply before replacing a motor are quick wins.
4. **Data must be challenged before it is used.** Without reclassification, the motor would have been judged much less reliable than it is.
5. **The estimation method changes the decision.** On heavily censored data, Weibull regression can bring a replacement forward by several years; Kaplan-Meier helps decide.

---

## 10. Limitations and next steps

**Limitations**

- All data is fictional; some of the fault tree rates are too.
- The 10⁻⁹ per hour target is set for the exercise.
- Lifetimes are converted into cycles using one average per trainset, identical for all its doors.
- Each failure is linked to a single mode (no combined failures in the field data).

**Next steps**

- Complete the RCM for the 60 modes requiring action.
- ✅ Weibull study in Python (notebook 01, `reliability` and `lifelines` libraries): it reproduces the Excel results and adds confidence intervals.
- Predictive maintenance: compare 3 survival models (Weibull AFT, Cox, random survival forest) — in progress.
- Build a Power BI dashboard to monitor field failures.

---

## 11. Skills demonstrated

- **Functional analysis**: scope, external environment, interactor diagram, main and constraint functions
- **FMECA** according to IEC 60812: modes, causes, effects, detection, rating scale, decision thresholds
- **Field data analysis**: matching with the FMECA, Pareto, data quality review
- **Reliability statistics**: Weibull distribution (regression and maximum likelihood), censoring, Kaplan-Meier
- **Safety analysis**: fault tree, minimal cut sets, hidden failures, test intervals
- **Reliability block diagrams**: series, k-out-of-n, common cause failures
- **RCM**: decision logic, on-condition and scheduled tasks, optimal replacement age, cost-effectiveness
- **Railway knowledge**: doors closed loop, EN 50126, EN 14752

---

## 12. Files

*Working files are in French.*

| File | Content |
|---|---|
| `00_cadrage.md` | Scoping note: objective, standards, scope, assumptions |
| `AMDEC_porte_REX_2023-2025.xlsx` | Functional analysis, FMECA, rating scale, field data and summary, lifetimes, parameters, fault tree |
| `Etude_Weibull_Kaplan-Meier.xlsx` | Weibull (regression and maximum likelihood) and Kaplan-Meier for the motor, end-of-travel sensor and lock |
| `Etude_RBD_RCM_porte.xlsx` | Series and parallel reliability block diagrams, RCM, test interval, replacement age, cost-effectiveness |
| `data-science/data/` | Input data for the Python study (CSV): lifetimes, fleet, field data, parameters, Excel reference results |
| `data-science/notebooks/01_weibull_kaplan_meier.ipynb` | Weibull and Kaplan-Meier in Python, confidence intervals, optimal replacement age |
| `data-science/requirements.txt` | Versions of the Python libraries used |
| `images/door_diagram.svg` / `.png` | Door diagram |
| `images/octopus_diagram.png` | External functional analysis (interactor diagram) |
| `images/arbre_defaillance.png` | Fault tree (labelled in French) |

*All data in this repository is fictional and created for learning purposes.*
