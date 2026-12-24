---
type: Playbook
title: "N. Automotive Failure Modes and Diagnostic Logic - Breakdowns, Wear, Noise, Leaks, Codes, Misfires, Vibrations, Intermittents, and Root Cause Discipline"
description: "This report opens Volume 4 of Stunspot's Guide to Automotive Systems (Report N) by establishing automotive field medicine—disciplined causal reasoning under uncertainty across coupled mechanical, fluid, electrical, network, and hi."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - failure
  - diagnostic
  - logic
  - n-dfm
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-a-rml
    resource: "/a-automotive-systems-reality-model.md"
    title: "A. Automotive Systems Reality Model - Mobility, Machines, Markets, and Institutions as One Causal System"
  - id: canon-b-phy
    resource: "/b-automotive-systems-physics.md"
    title: "B. Automotive Systems Physics - Motion, Energy, Traction, Heat, Structure, and Control"
  - id: canon-e-pwr
    resource: "/e-automotive-propulsion-systems.md"
    title: "E. Automotive Propulsion Systems - Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic"
  - id: canon-f-dyn
    resource: "/f-automotive-chassis-and-vehicle-dynamics-systems.md"
    title: "F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel"
  - id: canon-h-ees
    resource: "/h-automotive-electrical-electronic-and-software-systems.md"
    title: "H. Automotive Electrical, Electronic, and Software Systems - Sensors, Networks, Control Modules, Diagnostics, ADAS, Infotainment, and Software-Defined Vehicles"
  - id: canon-i-mfg
    resource: "/i-automotive-manufacturing-supply-chain-and-quality-systems.md"
    title: "I. Automotive Manufacturing, Supply Chain, and Quality Systems - Factories, Suppliers, Materials, Tolerances, Cost Structures, and Production Reality"
  - id: canon-k-reg
    resource: "/k-automotive-safety-regulation-and-compliance-systems.md"
    title: "K. Automotive Safety, Regulation, and Compliance Systems - Crashworthiness, Emissions, Homologation, Liability, Recalls, and Public Risk"
  - id: canon-m-bld
    resource: "/m-automotive-performance-motorsport-and-modification-systems.md"
    title: "M. Automotive Performance, Motorsport, and Modification Systems - Speed, Durability, Rulesets, Tuning, Aftermarket Engineering, and Competitive Trade-Offs"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report N (8 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "N"
x-cd-artifact-id: "N-DFM"
x-cd-volume: "Volume 4. N-O — Automotive Systems Failure, Diagnosis, and Execution: How Knowledge Becomes Judgment"
---
# N. Automotive Failure Modes and Diagnostic Logic - Breakdowns, Wear, Noise, Leaks, Codes, Misfires, Vibrations, Intermittents, and Root Cause Discipline

## 1. Abstract

This report opens **Volume 4** of *Stunspot's Guide to Automotive Systems* (**Report N**) by establishing **automotive field medicine**—disciplined causal reasoning under uncertainty across coupled mechanical, fluid, electrical, network, and high-voltage domains. Rejecting parts-changing theater and DTC code-swapping, Report N maps the 11-step Symptom-to-Root-Cause progression; codifies the Diagnostic Primitive Set and 12 duty-cycle failure signatures; enforces a 6-phase discriminating-test workflow; clarifies test-method validity limits (loaded voltage drop vs. open-circuit voltage, leak-down vs. compression, dynamic fuel volume vs. static pressure, regulated `0.5 PSI` EVAP vs. boost-pressure smoke testing); corrects Global OBD-II Mode `$06` MIDs and HVIL/isolation safety testing; details fuel-trim isolation, NVH FFT frequency equations, fluid forensics, warning-light cascade literacy, and intermittent "condition hunting"; consolidates a **22-Row Failure-Mode & Diagnostic Workflow Map**; and packages shop-floor troubleshooting into the reusable `N-DFM` Diagnostic Record.

---

## 2. Inherited Foundations and Automotive Field Medicine

**Inherited from Volumes 1–3 (`A-RML`, `A-DCV`, `B-PHY`, `E-PWR`, `F-DYN`, `H-EES`, `I-MFG`, `K-REG`, `M-BLD`):** Modern vehicles are closed-loop cyber-physical systems where a failure in one domain routinely manifests as symptoms or warning cascades in another.

**Governing Thesis:** *A DTC is a digital boundary violation, never a replacement order, and a vehicle that "acts fine after clearing codes" is not fixed. A repair is valid only when the physical failure is reproduced, causally explained to root cause, corrected, and verified under the exact enabling conditions that triggered it.*

### The 11-Layer Clinical Causal Chain

```text
[1. Owner Complaint] -> [2. Verified Symptom] -> [3. Measured Sign] -> [4. Module DTC / Bus Log]
                                                                                   |
[8. Causal Mechanism] <- [7. Failed Component] <- [6. Failure Mode] <- [5. Measured Abnormality]
         |
         v
[9. Root Cause] -> [10. Root + Proximate Repair] -> [11. Enabling-Condition Verification]
```

**Worked Clinical Example (Overnight Dead Battery):**
1. *Complaint:* Intermittent dead battery overnight. 2. *Symptom:* `11.4 V` after 12 hr rest. 3. *Sign:* `250 mA` parasitic draw at 2 hr key-off. 4. *Code:* BCM network stay-awake + active LIN traffic. 5. *Abnormality:* Millivolt drop across intact BCM fuse. 6. *Failure Mode:* Passenger door module fails to sleep. 7. *Failed Component:* Door-latch microswitch. 8. *Causal Mechanism:* Water bridging open switch contacts tells BCM the handle is continuously pulled. 9. *Root Cause:* UV-shrunk window beltline weatherstrip funneling rain onto the latch connector. 10. *Repair:* Replace weatherstrip + latch, clean/restore connector sealing, verify chassis ground. 11. *Verification:* Confirm `< 20 mA` draw and silent LIN bus after a 60-minute sleep cycle.

---

## 3. Diagnostic Primitives, Causal Trees, and Duty-Cycle Signatures

### Essential Diagnostic Distinctions
- **Complaint vs. Symptom vs. Sign:** Subjective owner report vs. reproducible deviation vs. instrumented measurement (`V`, `PSI`, `Hz`, `mA`).
- **Proximate Cause vs. Root Cause vs. Contributing Cause:** Replacing a blown head gasket (proximate) without catching an eroded water-pump impeller (root) or towing overload (contributing) guarantees a comeback.
- **Pending vs. History vs. Permanent DTCs:** Pending = 1st trip breach; History = past active; **Permanent** = non-volatile emissions code erasable *only* by the ECU after passing its own monitor.
- **Commanded vs. Actual vs. Substitution Value:** Never trust scan-tool PIDs blindly—an ECU may display a substituted default (e.g., `80 °C` coolant) on an open sensor circuit.
- **Discriminating Test:** A test with high validity that splits the hypothesis space cleanly (e.g., checking spark on crank-no-start simultaneously validates coils, CKP signal, and ECU ignition drivers).

### Multi-Layer Misfire → Compression → Head Gasket Causal Descent

```text
Misfire (P0300) ---> Ignition | Injector | Vacuum Leak | Bad Fuel | CKP/Wiring | ECU Driver | Timing | Low Compression
                                                                                                               |
Low Compression ---> Burned Valve | Worn Rings | Timing Slip | Cylinder Wall Damage | Head Gasket Breach <-----+
                                                                                              |
Head Gasket Breach -> Overheating (Eroded Pump) | Boost Detonation | Reused TTY Bolts | Head Porosity | Dirty Deck
```

### Physical Failure Mechanisms & 12 Duty-Cycle Signatures (`A-DCV` Binding)
- **9 Physical Mechanisms:** Mechanical Wear, Cyclic Fatigue, Galvanic/Salt Corrosion, Thermal Overloading, Contamination, Flow Restriction, Rotational Imbalance/Misalignment, High Electrical Resistance, Network Bus Fault.
- **12 Duty-Cycle Diaries:**
  - *Short-Trip Urban:* Oil fails to reach `100 °C` (water/fuel dilution, sludge), DPF/GPF soot plugs, chronic 12V sulfation.
  - *Highway Commuting:* Wheel bearing/driveshaft wear, aero seal fatigue; high airflow masks weak fans until idle.
  - *Towing / Heavy Load:* Every `+10 °C` above `100 °C` roughly halves ATF oxidation life; gear pitting and rotor thickness variation (RTV).
  - *Rideshare / Delivery:* Extreme latch/regulator cycle fatigue, valve-body wear from P-R-D cycling, continuous idle cooling stress.
  - *Rental:* Cold-to-WOT shock loading on mounts, bushings, and subframes.
  - *Police Idling:* Thousands of hidden engine hours decoupled from odometer; low-RPM high-amp alternator heat and GDI intake valve carbon.
  - *Winter Salt / Desert Heat / Flood / Off-Road / Track / Storage:* Conductive salt creeping past connector seals; UV-cracked elastomers & accelerated battery calendar fade; crankcase water emulsion & corroded ECU splices; dust-scored bores & torn axle boots; wet-sump lateral oil starvation & boiled hub grease; sulfated batteries, varnished fuel, and dried seals.

---

## 4. Six-Phase Diagnostic Workflow and Test-Method Validity

```text
[I. Neutral Intake] -> [II. Reproduce Symptom] -> [III. Non-Invasive Scan & Visual]
                                                               |
                                                               v
[VI. Repair & Exact-Condition Verify] <--(Confirmed)-- [V. Discriminating Test] <-- [IV. Ranked Hypotheses]
        |                                                       |
   (Fails Verify) ----------------------------------------------+--(Falsified: Revise Hypothesis)
        |
   (Passes: Close)
```

### Instrumentation & Test-Validity Traps
1. **Loaded Voltage Drop vs. Static Open-Circuit Voltage:** A `10 MΩ` DMM draws microamps; a wire corroded down to one copper strand still reads `12.6 V` unloaded (`V_drop = I · R = 0` when `I = 0`). Always test **under full operating load** (`< 0.1 V` ground-drop spec).
2. **Cylinder Leak-Down vs. Compression:** Cranking compression verifies sealing magnitude (affected by starter/battery speed); static TDC `100 PSI` **leak-down** pinpoints *where* air escapes (throttle body = intake valve; tailpipe = exhaust valve; dipstick/oil cap = rings; radiator = head gasket).
3. **Dynamic Fuel Volume vs. Static Fuel Pressure:** A restricted filter holds `45 PSI` at idle yet starves high-load volume—test under load or measure open flow volume (e.g., `~1 L / 30 s` per OEM spec).
4. **Regulated Smoke Pressures:** Limit EVAP smoke tests strictly to **`~0.5 PSI` (`~14 inH2O`)** to avoid rupturing tank pressure sensors and canisters; test turbo/intercooler boost leaks at operating boost pressure (`15+ PSI`) to open pressurized boot splits.

---

## 5. Mode `$06`, Parasitic Draw, EV "No-Ready", Fuel Trims, NVH, and Fluids

### Global OBD-II Mode `$06` (Standardized CAN SAE J1979 MIDs)
Mode `$06` exposes raw self-test values against pass/fail limits—catching borderline degradation *before* a 2-trip MIL sets (for example, a catalyst measuring **`95.5%`** efficiency just barely above a **`95%` minimum pass threshold**, or an OSC ratio hovering just below its maximum fail limit):

| Subsystem | Standardized CAN MID | Measured Parameter | Field Diagnostic Advantage |
|---|---|---|---|
| **Heated O2 Sensor (B1S1)** | **`MID $01`** | Rich-to-lean response / switch rate | Spots lazy/contaminated O2 sensors before DTC sets |
| **Catalyst Monitor (Bank 1)** | **`MID $21`** | Oxygen Storage Capacity (OSC) / switch ratio | Verifies catalyst repair after drive cycle |
| **EVAP Leak & Purge Monitors** | **`MID $39–$3D`** (`$39` = `0.150"` cap off; `$3A` = `0.090"`; `$3B` = `0.040"`; **`$3C` = `0.020"`**; **`$3D` = Purge Flow**) | Vacuum/pressure decay & purge flow rate | Catches borderline `0.020"` pinhole leaks & purge restrictions *(Note: `MID $31` is EGR Bank 1)* |
| **Misfire Cylinder 1 Data** | **`MID $A2`** (`$A1` = General) | Per-cylinder crankshaft speed variation | Isolates intermittent under-load cylinder misfires |

### Non-Invasive Parasitic Draw (Fuse Millivolt-Drop Protocol)
Never pull fuses on networked CAN/LIN vehicles (pulling/reinserting wakes sleeping modules and restarts a 1–2 hour sleep timer).
- **Allowable Draw Guideline:** `I_max (A) ≈ Reserve_Capacity_min / 4,000` (or `Ah / 2,400`, e.g., `100 min RC -> ~25 mA`; general modern ceiling `< 50 mA`).
- **Workflow:** Latch doors/hood shut, move smart keys `> 15 m` away, wait `30–120 min` for bus sleep, probe the tiny exposed top test points on each intact blade fuse in `mV` (`0.0 mV = zero current`; `>= 0.1 mV` converts to `mA` via exact brand/type Mini/ATO/Maxi fuse resistance charts—e.g., `0.3 mV` on a `10A` Mini ≈ `44 mA`).

### ICE No-Start vs. EV/HEV "No-Ready" & HVIL / Isolation Safety
- **ICE:** Separate *No-Crank / Slow-Crank* (cranking voltage `< 9.6 V` at `20 °C` = weak battery; `> 11 V` = starter/cable voltage drop) from *Crank-No-Start* (scope CKP signal first, then spark/fuel/relative compression).
- **EV/HEV "No-Ready":** Always verify **12V battery health under load first** (12V energizes HV contactor coils).
- **HVIL Connector Sequence (Arc-Free Physics):**

```text
CONNECTING:
  Step 1: Longer High-Voltage Power Pins Engage First (Circuit de-energized; no arc)
  Step 2: Shorter Low-Voltage HVIL Pins Engage Second (Loop closes -> BMS closes contactors)

DISCONNECTING:
  Step 1: Shorter Low-Voltage HVIL Pins Disengage First (Loop breaks -> BMS opens contactors in 10–100 ms)
  Step 2: Longer High-Voltage Power Pins Disengage Second (Pins part after power is cut; zero arc)
```

*(If HVIL opens while driving, VCU commands warnings + progressive limp-home derating rather than abrupt propulsion cutoff.)*
- **HV Isolation Testing (Harmonized with Reports E & O, ISO 6469-3 / FMVSS 305):** Isolation must exceed **`>= 100 Ω/V` (DC bus)** and **`>= 500 Ω/V` (AC bus)**. Match megohmmeter test voltage strictly to OEM specification: **`500 V DC`** for nominal `300–400 V` systems (to avoid overstressing IGBT/SiC gate oxides), and **`1,000 V DC`** only for `800 V` architectures or fully isolated wiring harnesses per OEM procedure.

### Fuel Trims, Cooling, NVH FFT Math, and Fluid Forensics
- **Fuel Trim Isolation (`Total Trim = STFT + LTFT`; `> ±10%` abnormal, `±20%` sets P0171–P0175):**
  - *High Positive at Idle (`+22%`), Normal at 2,500 RPM Load (`+3%`):* **Vacuum leak** (unmetered leak dominates tiny idle airflow, then shrinks proportionally as metered airflow increases sharply under throttle).
  - *Normal at Idle (`+2%`), High Positive Under Load (`+25%`):* **Fuel volume starvation or dirty MAF** (demand outstrips supply under load).
- **Cooling Isolation:** IR delta across upper/lower radiator hoses (`90 °C` vs `20 °C` = seized-closed thermostat); heater cold at idle / hot at `3,000 RPM` = eroded water-pump impeller; IR cold bands on radiator = plugged core; chemical CO2 block test (blue → yellow-green) = combustion head-gasket breach.
- **NVH Rotational Frequency Equations (`FFT` Accelerometer Analysis):**
  - Engine 1st Order (`E1`): `f_engine = RPM / 60` (`3,000 RPM = 50 Hz`); Firing (`E2/E4`): `(RPM / 60) · (Cyls / 2)`.
  - Tire 1st Order (`T1`): `R_mile = 63,360 / Circumference_in` → `f_tire = (R_mile · MPH) / 3,600`. Example (`285/75R16`, `C = 103.13"` at `60 mph`): `614.37 rev/mi -> 10.24 Hz` (`T2` ovality/belt separation ≈ `20.5 Hz`).
  - Driveshaft 1st Order (`D1`): `f_driveshaft = f_tire × Axle_Ratio` (`10.24 Hz × 4.56 = 46.69 Hz`).
- **Fluid Forensics & Coolant Electrolysis Nuance:** Milky oil = coolant emulsion; fuel-diluted oil = leaking HPFP shaft seal or stuck injector; burnt black ATF = slipped clutches; brass/copper glitter = thrust washer/bushing wear. *Coolant voltage nuance:* Dissimilar engine metals can create slight natural galvanic open-circuit voltage—never condemn coolant on a DMM spike alone; confirm acidic depletion with **pH / reserve-alkalinity test strips** AND check loaded **engine-to-battery ground voltage drop (`< 0.1 V`)**.
- **Intermittent "Condition Hunting":** Reproduce enabling envelopes via targeted thermal stressing (`<= 80 °C` heat gun / freeze spray), live harness wiggle tests, fine water-mist insulation checks, single-trigger DSO capture, and driver-triggered OBD flight recorders.

---

## 6. Comprehensive 22-Row Failure-Mode and Diagnostic Workflow Map

| System | Failure Mode | Symptom Pattern | Discriminating Test | Classic Trap | Verification Requirement |
|---|---|---|---|---|---|
| **Ignition** | Coil Ground Decay | P0300 misfire, rough idle | Loaded `V_drop` coil ground to Batt `-` | Swapping plugs without testing ground | Zero misfires under full load |
| **Air Control** | Intake Vacuum Leak | P0171; high `+` trim at idle only | Regulated `0.5 PSI` intake smoke test | Condemning MAF sensor blindly | Total trim within `0 ± 5%` at idle |
| **Mechanical** | Blown Head Gasket | Coolant loss, steam, cold idle heat | Chemical CO2 block test | Blaming radiator cap alone | Zero combustion pressure under load |
| **Mechanical** | Low Compression | Steady 1-cyl misfire, low power | Static TDC `100 PSI` leak-down test | Chasing ignition before sealing | Compression variance `< 10%` across cyls |
| **Cooling** | Seized Thermostat | Rapid temp spike, cold lower hose | IR temp delta across housing at `95 °C` | Replacing water pump first | Stable `88–98 °C` under road load |
| **Lubrication** | Low Oil Pressure | Pressure lamp at idle, knock | Mechanical gauge at oil gallery port | Assuming sender failed without checking | Meets spec (e.g., `>= 10 PSI / 1k RPM`) |
| **EV HV** | HVIL Open | No-Ready + interlock DTC | Series loop continuity/signal at BMS | Condemning HV pack for unseated plug | Loop closed; contactors pull in to Ready |
| **EV HV** | HV Isolation Fault | No-Ready; isolation DTC | OEM-spec megohmmeter (`500 V` on 400V; `1,000 V` on 800V/isolated) | Blaming inverter for wet PTC coolant heater | `>= 100 Ω/V` DC & `>= 500 Ω/V` AC |
| **E/E Power** | Parasitic Draw | Dead 12V in 24–48 hr | Non-invasive mV drop across intact fuses | Pulling fuses & waking CAN bus | Total sleep draw `< 20–50 mA` |
| **E/E Charge** | Alternator Fault | Battery lamp, dies driving | Loaded voltage & amp output + ground drop | Replacing good alt over corroded ground | `13.8–14.5 V` under full accessory load |
| **E/E Network** | Warning Cascade | ABS+ESC+ACC+AEB+Regen off | Group DTCs by shared sensor (wheel speed) | Condemning 4 modules for U-codes | All modules green; calibrations pass |
| **Exhaust** | Exhaust Leak | Acceleration tick, CO/fume odor | Low-pressure exhaust smoke (`~5 PSI`) | Misdiagnosing tick as valvetrain lifter | Zero smoke escape under test pressure |
| **Braking** | Master Cyl Bypass | Pedal sinks steadily at stop | **Threaded steel flare block-off plugs** at master cylinder ports *(NEVER clamp rubber brake hoses!)* | Swapping calipers or pinching/crushing braided rubber hoses | Firm pedal under `100 lb` steady force |
| **Braking** | Fluid Boiling | Spongy/floor pedal after descent | Electronic moisture test (`> 3%` = flush) + pad glaze check | Bleeding air without flushing wet fluid | Firm pedal after repeated heat cycles |
| **Suspension** | Suspension Clunk | Bump clunk / turn pop | Loaded pry-bar play check on joints/links | Replacing struts for loose sway links | Zero play & silent over test bumps |
| **Steering** | Steering Wander | Pulls / constant correction | 3D laser alignment (caster/camber/toe) | Condemning rack over low caster | Tracks straight hands-off on flat road |
| **Tires** | Uneven Wear | Inside shoulder / feathering | Inner/center/outer mm tread gauge + align | Blaming tire brand for toe/camber drift | Zero abnormal progression over 1,000 mi |
| **Drivetrain** | Driveshaft Vibr. | Seat vibration at highway speed | Accelerometer FFT matching `D1` Hz | Re-balancing tires repeatedly | `D1` amplitude drops `< 0.05 g` |
| **Transmission** | Shift Flare | RPM spikes during upshift | Fluid level/condition + solenoid shift timing | Condemning trans over low fluid | Clean shift transitions (`<= 150 ms`) |
| **Cabin HVAC** | Weak Cooling | Warm vents, rapid compressor cycle | Recover & weigh charge vs. OEM spec | Swapping compressor over plugged condenser | Vent temp `4–7 °C` stabilized |
| **ADAS** | ADAS Unavailable | ACC/LKA/AEB offline | Check glass clarity + scan offset angles | Replacing radar for bent bracket | Static/dynamic calibration passes road test |
| **Body** | Water Intrusion | Wet carpet, electrical glitches | Exterior hose flow test + check sunroof drains | Blaming door seal for plugged sunroof drain | Cabin bone-dry after 20-min hose test |

---

## 7. Validation Hierarchy, Misconceptions & Assistant Imitation Patterns

```text
[1. Direct Physical / Oscilloscope / Mechanical Gauge Measurement]   (Highest Authority)
                                 ^ overrules
[2. Known-Good Identical-Spec Baseline Vehicle Measurement]
                                 ^ overrules
[3. OEM Factory Wiring Diagrams, Service Specs & Validated TSBs]
                                 ^ overrules
[4. Standardized Global SAE J1979 OBD-II / Mode $06 Definitions]
                                 ^ overrules
[5. Online Owner Forums, Parts-Store Scans & Anecdotal Folklore]     (Lowest Authority)
```

- **Five Diagnostic Misconceptions Rejected:** (1) DTCs never name failed parts; (2) New aftermarket parts are *not* guaranteed good out of the box; (3) Clearing codes destroys freeze-frame forensics without repairing hardware; (4) Low voltage (`< 10.5 V` cranking) cascades phantom U-codes across healthy ECUs; (5) Fluid forensics is mechanical biopsy, not housekeeping.
- **Invasive-Testing Trade-Off:** Use non-invasive thermal imaging (e.g., measuring heater-core inlet/outlet **temperature deltas**) before wrenching brittle quick-connects that risk breaking healthy hardware.

### Assistant Imitation Patterns (Before / After)

#### Pattern 1: Diagnosing a Sinking Brake Pedal with No External Fluid Leaks
- **Naive:** *"Pinch off all four rubber brake hoses with vise-grips—if the pedal turns hard, you know the master cylinder is fine and a caliper is leaking."*
- **Canon (`N-DFM`):** *"Never clamp rubber brake hoses—crushing internal braided reinforcement causes delayed hose ballooning or rupture. Instead, verify zero external leaks at calipers/wheel cylinders/ABS lines, then isolate the master cylinder safely using **threaded steel flare block-off plugs** directly in the master cylinder ports. If the pedal still sinks under steady pressure with ports plugged, internal piston-cup bypass confirms a failed master cylinder."*

#### Pattern 2: Isolating a `P0171` Lean Code (`+21%` Trim at Idle, `+2%` at `2,500 RPM`)
- **Naive:** *"P0171 means a bad oxygen sensor or failing fuel pump—replace the upstream O2 sensor and fuel filter."*
- **Canon (`N-DFM`):** *"Read the fuel-trim slope before buying a single part: the O2 sensor is doing its job reporting lean exhaust, and `+2%` trim at `2,500 RPM` proves fuel delivery keeps up under higher flow. High positive trim concentrated strictly at idle is the textbook signature of **unmetered air (vacuum leak)** downstream of the MAF. Run a regulated `0.5 PSI` intake smoke test to pinpoint the cracked boot, PCV hose, or intake gasket, then verify idle total trim settles within `0 ± 5%`."*

---

## 8. Compact RAG-Ready Artifact: `N-DFM` Field-Medicine Diagnostic Record

```yaml
artifact_id: N-DFM
owning_report: Report N (Automotive Failure Modes and Diagnostic Logic)
purpose: Prevent parts-cannon guesswork by enforcing causal-chain proof, discriminating tests, and enabling-condition verification.
fields:
  neutral_intake: <exact thermal, speed, load, attitude, weather & recent-service history>
  reproduced_symptom_and_codes: <verified sign, active/pending/history/permanent DTCs, freeze-frame, Mode $06>
  ranked_hypotheses: <top 2-3 physical causes ordered by safety, likelihood & non-invasive testability>
  discriminating_test_result: <loaded V_drop / leak-down / smoke / fuel volume / DSO / NVH FFT vs OEM baseline>
  proximate_vs_root_cause: <failed part AND upstream initiating mechanism to eliminate comeback>
  verification_gate: <exact enabling conditions replicated, zero return DTCs, readiness monitors complete>
```

---

## 9. Boundary Discipline, Doctrine Capsule & Continuity to Report O

- **Boundary Discipline:** Report N owns fault isolation, test validity, instrumentation metrology, fluid/NVH forensics, and root-cause verification. System design theory belongs to **Reports A–M**; standardized templates, PPI packets, maintenance planners, shop scripts, and unified multi-lens runtime routing belong to **[Report O](./o-automotive-execution-artifacts-and-practitioner-workflows.md)**.

> **Doctrine Capsule (`N-DFM`):** *Never condemn a component from a fault code, static open-circuit voltage, or owner self-diagnosis. Reproduce the symptom, split hypotheses with a valid discriminating test, separate proximate failure from root cause, and verify the fix under the exact conditions that broke it.*

- **Handoff to [Report O](./o-automotive-execution-artifacts-and-practitioner-workflows.md):** Feeds the 6-phase workflow, Mode `$06` readiness gates, HVIL/ISO 6469-3 safety limits, parasitic-draw millivolt protocol, and 22-row diagnostic map directly into [Report O](./o-automotive-execution-artifacts-and-practitioner-workflows.md)'s **Unified Canon Runtime Architecture** and **Field Execution Templates 1–10**.

---

## 10. Primary Anchor Bibliography

- SAE J1979. *E/E Diagnostic Test Modes* (Global OBD-II Modes `$01`–`$0A`, including Mode `$06` Standardized CAN MIDs). SAE International.
- ISO 15031-5:2015. *Road vehicles — Communication between vehicle and external equipment for emissions-related diagnostics — Part 5: Emissions-related diagnostic services*. International Organization for Standardization.
- ISO 6469-3:2021. *Electrically propelled road vehicles — Safety specifications — Part 3: Electrical safety*. International Organization for Standardization.
- FMVSS No. 305 (49 CFR § 571.305). *Electric-Powered Vehicles: Electrolyte Spillage and Electrical Shock Protection*. National Highway Traffic Safety Administration.
- Halderman, J. D. (2024; © 2025). *Automotive Technology: Principles, Diagnosis, and Service* (7th ed.). Pearson.
- Robert Bosch GmbH. (2022). *Bosch Automotive Handbook* (11th ed. — Diagnostics, Sensors, and OBD). Wiley.
- ASE (National Institute for Automotive Service Excellence). *L1 Advanced Engine Performance, L3 Light Duty Hybrid/Electric Vehicle, and xEV Electrical Safety Standards*.
- Pico Technology / Automotive Oscilloscope Diagnostic Application Notes (Inductive Current Ramps, Relative Compression, CAN Bus & NVH FFT Analysis).
