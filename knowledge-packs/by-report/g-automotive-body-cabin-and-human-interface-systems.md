---
type: Reference
title: "G. Automotive Body, Cabin, and Human Interface Systems - Exterior Design, Interior Ergonomics, Safety Space, Visibility, Comfort, and Meaning"
description: "This report advances Volume 2 of Stunspot's Guide to Automotive Systems (Report G) by analyzing the vehicle as a lived human object: an exterior aerodynamic/crash/sensor boundary, an anthropometric survival and comfort workspace."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - body
  - cabin
  - human
  - g-hmi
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
  - id: canon-c-arc
    resource: "/c-automotive-systems-architecture.md"
    title: "C. Automotive Systems Architecture - Platforms, Packaging, Interfaces, Modularity, and Design Constraint Logic"
  - id: canon-e-pwr
    resource: "/e-automotive-propulsion-systems.md"
    title: "E. Automotive Propulsion Systems - Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic"
  - id: canon-f-dyn
    resource: "/f-automotive-chassis-and-vehicle-dynamics-systems.md"
    title: "F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report G (12 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "G"
x-cd-artifact-id: "G-HMI"
x-cd-volume: "Volume 2. E-J — Automotive Systems Operating Domains: Where the Real Work Happens"
---
# G. Automotive Body, Cabin, and Human Interface Systems - Exterior Design, Interior Ergonomics, Safety Space, Visibility, Comfort, and Meaning

## 1. Abstract

This report advances **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report G**) by analyzing the vehicle as a **lived human object**: an exterior aerodynamic/crash/sensor boundary, an anthropometric survival and comfort workspace, and a real-time Human-Machine Interface (HMI) loop. Replacing showroom aesthetics with quantitative human factors and structural physics, Report G establishes the 45-term Body–Cabin–HMI primitive set; decodes exterior proportion semiotics across 15 body styles; anchors ergonomics in SAE J1100/J4002 H-points, SAE J287 reach, SAE J941 eyellipses, and FMVSS 216a roof-crush tradeoffs; documents NHTSA visual-manual glance limits and Euro NCAP's January 2026 physical-control rules; evaluates ISO 2631-1 vibration (`SEAT%`), EV heat-pump thermodynamics, and SAE J2412/J2020 material aging; and packages practical auditing into the reusable `G-HMI` Record.

---

## 2. Inherited Foundations and Governing Thesis

**Inherited from Volume 1 & Reports E–F (`A-RML`, `A-DCV`, `B-PHY`, `C-ARC`, `E-PWR`, `F-DYN`):** Platform hardpoints, propulsion heat availability, and chassis vibration inputs converge inside the body and cabin—where human cognition, biomechanics, and cultural semiotics decide whether a vehicle is safe, usable, and trusted.

```text
+------------------------------------------+
|         THE BODY SYSTEM BOUNDARY         |
|  Aerodynamic Skin, Crash Shell & Sensors |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
|         THE CABIN WORKSPACE CELL         |
| Survival Cage, Acoustic/Thermal Isolator |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
|     THE HUMAN-MACHINE INTERFACE (HMI)    |
|  Real-Time Control Loop & Mode Handoff   |
+------------------------------------------+
```

**Governing Thesis:** *Exterior form is never cost-free styling, cabin comfort is sustained physiological stress minimization rather than showroom plushness, and HMI quality is measured by eyes-on-road workload reduction—not screen diagonal.*

---

## 3. Core Body–Cabin–HMI Primitive Set

| Category | Key Primitives & Standards | Physical / Lifecycle Consequence |
|---|---|---|
| **Exterior Form & Aerodynamics** | Body Style, Proportion, Stance, **Dash-to-Axle Ratio**, Beltline, Shoulder Line, Greenhouse, Overhang, Roofline, Cowl/Hood Height, Ground Clearance, Wheel-to-Body Ratio, Surfacing, **Shutline** (`<= 3.5 mm`), **Aperture** | Controls `C_d · A` drag area, front/rear crash paths, rollover threshold (`a_y / g >= t / (2h)`), BIW torsional loss around cutouts, wind noise, and brand status signals. |
| **Anthropometry & Access** | **H-Point / SgRP** (SAE J1100; audited via 74.7 kg HPM-II manikin per SAE J4002/VDA 304 within `±6.6 mm X`, `±3.9 mm Z`), **Chair Height (`H30`)**, Pedal Box, Steering Reach, Seat Track (`L23`), Thigh/Lumbar Support, **Step-in (`H5`)**, **Entrance Height (`H11`/`H12`)**, **Lift-over Height**, Cargo Aperture, Flat Load Floor, Child-Seat Couple Distance | Governs joint angles (Hip `L42: 95°–110°`, Knee `L44: 110°–120°`, Ankle `L46 >= 87°`), bolster abrasion, lumbar strain, ingress head-strike risk, and boxy-cargo usability beyond raw liter specs. |
| **Visibility & Reach** | **SAE J941 Eyellipse** (95th-percentile tangent cutoff model), **SAE J1050** binocular A-pillar obstruction, Sightline, Blind Zone, **SAE J287 Control Reach** (`General Package Factor G` synthesizing `H30`, steering wheel geometry `H17`/`L11`/`W9`, and torso angle `L40`) | Sets upward/downward sightlines, intersection pedestrian occlusion (`6°–8°` modern A-pillars), forward hood blind zones (`3–5 m`), and whether restrained drivers can reach controls without leaning off the seatback. |
| **HMI & Cognitive Load** | **Glance Time** (`<= 2.0 s`), **Total Eyes-Off-Road Time / TSOT** (`<= 12.0 s`), **Mode Awareness**, Haptic Feedback, **Tactile Affordance**, Switch Damping, Driver Monitoring System (DMS) | Separates eyes-free muscle-memory control from high-latency menu hunting and ADAS takeover confusion. |
| **Comfort, Materials & Safety** | **ISO 2631-1** Whole-Body Vibration (`4–8 Hz` vertical spinal resonance; `1–2 Hz` horizontal motion sickness), **`SEAT%`**, Acoustic Transmission Loss, Solar Load (`W/m²`), Cabin CO2 (`> 1,500 ppm` induces drowsiness), Perceived Quality vs. **Material Durability** (SAE J2412 / J2020), Restraint Geometry | Decides Year-7 wear vs. showroom polish, EV winter range loss, fatigue over long trips, and anti-submarining belt protection. |

---

## 4. Exterior Form, Aerodynamics, Proportions, and Body-Style Typology

### Aerodynamic Physics and Styling Consequences
Drag force scales quadratically (`F_d = 0.5 · ρ · v² · C_d · A`) and aerodynamic power scales **cubically** (`P_d = 0.5 · ρ · v³ · C_d · A`): cruising at 120 km/h demands **8×** the aerodynamic power of 60 km/h.

- **Upright Grilles & High Hoods:** Project dominance while creating high-pressure stagnation zones, violent boundary-layer separation over the windshield, high cooling-core pressure drop (`Δp_cooling`), turbulent underbody wake, and 3–5 meter low-speed forward ground blind zones. **Active Grille Shutters (AGS)** recover ~5–12% drag at highway cruise.
- **High Beltlines:** Provide deeper door intrusion-beam space for side impacts while shrinking side glass and expanding downward blind zones.
- **Sloped Fastback Rooflines:** Lower wake drag while compressing rear headroom, forcing lowered H-points ("feet-out" posture) that eat rear knee room and truncate tailgate cargo aperture height.
- **Oversized 21"–22" Wheels:** Enhance stance while adding unsprung mass, rotational inertia, tire cost, and harsh high-frequency NVH transmission.

### Semiotic Visual Grammar of Proportions

```text
Longitudinal FR Layout (Prestige Signal):
[Front Axle] -------- Long Dash-to-Axle -------- [Windshield Cowl / Cab-Rearward]

Transverse FF Layout (Space-Efficiency Signal):
[Front Axle] -- Short Dash-to-Axle -- [Windshield Cowl / Cab-Forward]

Dedicated Skateboard BEV (Monovolume Signal):
[Wheel at Corner] - Minimal Overhang - [Long Wheelbase / Pushed-Forward Cowl]
```

Luxury BEV makers sometimes preserve a longer non-functional hood strictly because cultural prestige semiotics still reward longitudinal FR dash-to-axle ratios over pure packaging efficiency.

### Vehicle Style Typology (15 Archetypes)

| Body Style | Packaging Efficiency | Aero (`C_d · A`) | Structural Load Path | Visibility | Social / Cultural Code |
|---|---|---|---|---|---|
| **Sedan** | Moderate (3 isolated boxes) | Excellent (`~0.50–0.65 m²`) | Straight front/rear rails | Good | Executive balance, classical heritage |
| **Hatchback** | High (2-box folding) | Very good (roof spoiler tuned) | Reinforced hatch ring needed | Moderate (thick C-pillars) | Urban agility, rational efficiency |
| **Wagon** | Exceptional (long roof) | Excellent (sedan frontal area) | Reinforced tailgate ring | High (long side glass) | Intellectual utility, active family |
| **Coupe** | Low (cramped rear) | Outstanding | Heavy cant rails if pillarless | Poor rear-quarter | Individualism, athleticism |
| **Convertible** | Very low (top eats trunk) | Moderate (turbulent open) | Compromised; heavy underbody X-braces | Poor rearward | Leisure, seasonal status |
| **Minivan** | Maximum (flat floor, sliders) | Moderate (sloped nose helps) | Heavy sills around huge side doors | Outstanding | Unpretentious family logistics |
| **Crossover** | High (upright H-point) | Moderate (taller `A`) | Good side sills & B-pillars | Moderate (high beltline) | Modern default, all-weather lifestyle |
| **SUV** | High (3-row / towing) | Poor (tall boxy frontal area) | Heavy ladder frame or reinforced unibody | High forward, poor close-front | "Social armor," authority |
| **Pickup** | Asymmetric (cab + open bed) | Abysmal (open-bed wake) | Rigid ladder frame + isolated cab | Poor tall-hood & rear bed | Labor autonomy / luxury status |
| **Commercial Van** | Absolute maximum cube | Poor (flat vertical wall) | Short front crash-box modules | Great front, zero rear glass | Fleet uptime, mobile trade |
| **Sports Car** | Low (2-seat focus) | Outstanding (aero downforce) | Stiff sills & double bulkheads | Low over normal traffic | Driving craft, mechanical identity |
| **Off-Roader** | High boxy utility | Very poor (flat glass, tires) | High-twist frame & heavy axles | Good corners, rear-tire block | Adventure, rugged resilience |
| **Luxury Sedan** | High rear executive room | Excellent (long taper) | Multi-material aluminum/boron BIW | Good | Corporate prestige, refinement |
| **Economy Car** | High per external footprint | Very good (small `A`) | Thin optimized steel crush zones | Good (high glass ratio) | Financial prudence, utility |
| **Enthusiast Special** | Moderate (cooling/balance) | Good (functional splitters) | Braced sills, stiffer bushings | Rear wing may clip mirror | Subcultural mechanical fluency |

---

## 5. Ergonomics, Visibility, Safety Space, and HMI Governance

### Anthropometry & Direct Vision Geometry

```text
          (Windshield Header)
                 +--+
                 |  |   Upward Tangent (SAE J941 95th-Percentile Eyellipse)
                 | /
  Eyellipse (O) <
                 | \
                 |  \   Downward Tangent over Cowl/Hood
                +----+ \
                (Cowl)  \---> Ground Blind Zone (3–5 m on tall hoods)
```

- **Posture Contrast:** Sports cars (`H30: 135–180 mm`) use feet-out posture demanding long seat tracks (`L23`); SUVs/pickups (`H30: 300–350 mm`) use upright command posture that shortens cabin length at the cost of higher CG.
- **Roof-Crush vs. Pillar Vision:** **FMVSS 216a** requires passenger vehicles `<= 6,000 lb GVWR` to withstand **`3.0×` unloaded vehicle weight (UVW)** (`1.5× UVW` for `6,000–10,000 lb`), driving thick boron-steel A-pillars plus curtain-airbag trim that create **`6°–8°` binocular occlusion** under SAE J1050.
- **Cameras Are Aids, Never Substitutes:** Surround-view feeds add `50–150 ms` capture-to-display latency, blind instantly under mud/rain without active washers, and suffer fragile bumper/mirror mounting where a `15 km/h` bump triggers `$500+` ADAS calibrations.

### Passive Survival Architecture & Restraints

```text
Front Impact ---> /\/\/\/\ [Octagonal Crush Rail: ~50% Energy] ---> [3 Parallel Paths Around Survival Cell]
                                                                    |-- Upper Shotgun -> A-Pillar/Roof
                                                                    |-- Main Rail -> Rockers/Tunnel
                                                                    |-- Subframe -> Under Floor Pan
```

- **Work-Distance Law:** `W = F · d = ΔE_k`. Progressive axial buckling lengthens crash duration `Δt` to keep organ deceleration tolerable.
- **BEV Side-Pole Protection:** Because underfloor battery packs cannot crush without thermal runaway risk, BEVs use massive multi-chamber extruded aluminum rocker sills to absorb lateral pole impacts outboard of the cells.
- **Dynamic Restraints:** Pyrotechnic pretensioners fire in `< 10 ms` to remove webbing slack; **torsion-bar load limiters** (`~4.0 kN` typical cap) yield controllably so the chest rides into the airbag without clavicle/rib fracture.

### HMI Workload, Automation Handoff, and the Physical-Control Mandate
- **NHTSA Visual-Manual Distraction Guidelines:** Secondary tasks performed in motion must require **individual glances `<= 2.0 s`** and **cumulative Total Eyes-Off-Road Time (TSOT) `<= 12.0 s`**; failing tasks should lock out while moving.
- **Automation Complacency & Takeover Crisis:** Level 2/3 assistance lets mental models drift into mode confusion. A disengaged driver needs **`5.0–8.0 s`** to re-orient during a Takeover Request (TOR)—traveling `> 240 m` at `110 km/h`. UNECE GSR2 and Euro NCAP therefore pair ADAS with near-infrared **Driver Monitoring Systems (DMS)**.
- **The Touchscreen Backlash:** Consolidating switches onto flat glass was a factory BOM cost cut, not ergonomic progress. *Minimalism is only good when it reduces workload. When it hides common functions behind menus, it is not elegance; it is taxidermied UX wearing a black turtleneck.*
- **Active 2026 Regulatory Floor:** Effective **January 2026**, **Euro NCAP** five-star scoring requires dedicated physical controls (stalks, dials, or buttons) for five core safety functions: **(1) turn signals, (2) hazard lights, (3) windshield wipers, (4) horn, and (5) eCall/SOS**. Parallel **China MIIT** physical-control proposals reinforce this floor (including minimum `10 × 10 mm` physical buttons for key safety/gear functions).

---

## 6. Comfort Physics, Climate Energy, Materials, and Cabin Aging

### Vibration & EV Climate Thermodynamics
- **Seat Vibration (`SEAT%`):** `SEAT% = (a_seat,weighted / a_floor,weighted) × 100`. Target `< 85–90%` across the `4–8 Hz` spinal resonance band. Collapsed or overly soft foam lets the pelvis bottom out onto the steel seat pan, spiking `SEAT% > 120%`.
- **BEV Cabin Heating Trade-off:**
  - **PTC Resistive Heater (`COP = 1.0`):** Simple and reliable, but can cut extreme winter range (`-7 °C` to `-20 °C`) by **50–60%**.
  - **Vapor-Compression Heat Pump (`COP ~1.7–2.2`):** Cuts heating energy substantially, though external condenser frosting below `-10 °C` drops COP by 30–60% without defrost/heat-recovery loops.
  - **Multi-Regime Waste-Heat Recovery:** Scavenging motor/inverter/battery Joule heat via multi-way valves boosts cold-weather COP by ~22–25% and recovers up to ~18–19% winter range.

### Showroom Illusion vs. Year-Seven Durability (SAE J2412 / J2020)
- **Soft-Touch Rubberized Coatings:** Feel lush on Day 1; break down under skin sebum, sunscreen, and cabin heat into sticky peeling film by Year 7.
- **Piano Black Polycarbonate:** High-contrast showroom sparkle that micro-scratches into permanent hazy glare within weeks of normal dust and fingernails.
- **Weathering Benchmarks:** **SAE J2412** (Xenon arc behind glass, `75–100 °C`, up to `2,000 hr`) governs interior color/polymer stability; **SAE J2020** (fluorescent UVA/UVB + condensation) validates exterior embrittlement.

### Cabin Aging & Usability Failure Map

| Subsystem | Component | Root Cause | Lived Symptom | Duty-Cycle Trigger |
|---|---|---|---|---|
| **Seating** | Outer Bolster / Cushion Core | Ingress sliding shear; cyclic foam fatigue | Bolster collapse, leather tears; `SEAT% > 110%` bottoming | High-frequency rideshare/urban ingress; heavy stature |
| **Seating** | Lumbar / Heater Elements | Gear/bladder rupture; resistive wire tensile flexing | Clicking seatback; cold spots / open-circuit DTC | Off-road/high-G use; knee-loading during cleaning |
| **HMI** | Touchscreen / Sliders / Stalks | CTE/UV delamination; sebum on capacitive pads; microswitch oxidation | Screen lag/blackout; erratic sliders; dead wiper/signal detent | High-UV outdoor parking; gloved/soiled fleet hands |
| **Trim** | Piano Black / Door Clips | Low scratch hardness; vibration shearing nylon clips | Hazed console; buzz-squeak-rattle (BSR); loose door panel gaps | Routine cleaning; rough gravel/pothole roads |
| **Access** | Sunroof Drains / Regulators / Struts | Debris plugging drain tubes; cable/gear shear; cold seal leak | Wet headliner/footwell electrical shorts; dropped glass; falling hatch | Tree-canopy parking; toll/rideshare cycles; severe cold |
| **Climate** | Blend-Door Actuator / Blower | Stripped plastic gears; bearing dust infiltration | Loud dash clicking, stuck temp/defrost; loud dash whine | Constant dual-zone cycling; skipped cabin filters |

---

## 7. Trade-Off Grammar, Misconceptions & Assistant Imitation Patterns

### Core Misconceptions Corrected by Physics
1. **Panoramic Glass Roof Weight Physics (Materials Truth):** Soda-lime glass (`~2.5 g/cm³`) is **far less dense** than steel (`~7.85 g/cm³`), *not* denser—yet panoramic glass roofs still add **`~25–45+ kg`** (even more with motorized dual-panel tracks) at the **highest `+Z` point of the vehicle**. Why? Laminated structural roof glass must be **`4–5 mm` thick** (versus `0.7–0.8 mm` stamped roof steel) *plus* perimeter reinforcement rings and motorized rails—raising CG, degrading rollover margin, and admitting heavy solar/thermal load that taxes HVAC and trims BEV range.
2. **Large SUV Mass Physics:** Higher mass increases collision kinetic energy **linearly with mass** (`E_k = 0.5 · m · v²`, quadratic in velocity `v²`), while shifting crash aggressiveness onto smaller vehicles and striking pedestrians higher at chest/head level.
3. **Haptic Touchscreens Don't Eliminate Glance Tax:** Post-touch vibration confirms a hit *after* the driver has already taken eyes off the road to hunt a flat target; only physical contours provide pre-touch eyes-free tactile affordance.
4. **Over-Insulated Cabins Mask Safety Cues:** Stripping out all tire-splash acoustic frequency change can delay driver recognition of wet-asphalt-to-black-ice transitions.
5. **Boxy ≠ Bad Design:** Upright profiles maximize volumetric packaging, flat floors, cargo apertures, and outward direct visibility per square meter of road footprint.

### Claims Translation & Assistant Imitation Patterns

| Commercial Claim | Engineering Translation | Quantitative Threshold |
|---|---|---|
| **"Feels exceptionally premium"** | Stiff BIW, tight shutlines, damped switches, laminated acoustic glass | `k_t >= 25,000 N·m/deg`; shutlines `<= 3.5 mm`; `-3 to -5 dB(A)` glass |
| **"Highly practical"** | Low lift-over, wide rear doors, flat folded floor, boxy aperture | Lift-over `<= 700 mm`; rear door `>= 78°`; floor slope `<= 2°` |
| **"Secure SUV ride"** | Static rollover margin, FMVSS 216a roof strength, crash pulse control | `a_y / g >= t / (2h)`; roof `>= 3.0× UVW` (`<= 6,000 lb GVWR`) |
| **"Terrible infotainment"** | High touch latency, poor SAE J287 reach, deep menus violating glance limits | Latency `>= 150 ms`; glance `> 2.0 s`; TSOT `> 12 s` |

#### Imitation Pattern: Evaluating a Screen-Only Luxury Crossover With a Panoramic Roof
- **Naive:** *"The huge panoramic glass roof and giant 17-inch touchscreen with haptic feedback make this crossover feel ultra-modern, airy, and effortless to drive."*
- **Canon (`G-HMI`):** *"Separate showroom impression from lived ergonomics and physics: burying wipers, hazards, or climate inside screen menus fails the NHTSA `2.0 s` glance test and Euro NCAP's 2026 physical-control baseline—haptics only confirm a tap after your eyes leave the road. Meanwhile, the laminated panoramic roof (`4–5 mm` glass plus reinforcement rails) adds `~25–45 kg` at maximum `+Z` height and raises cabin solar/cold HVAC draw, directly penalizing EV range and roof-drain maintenance over 7+ years."*

---

## 8. Compact RAG-Ready Artifact: `G-HMI` Body, Ergonomics & HMI Audit Record

```yaml
artifact_id: G-HMI
owning_report: Report G (Automotive Body, Cabin, and Human Interface Systems)
purpose: Audit exterior packaging, cabin ergonomics, visibility, material longevity, and HMI workload before praising styling or minimalism.
fields:
  body_style_and_aero: <style archetype, C_d*A / AGS tradeoff, dash-to-axle & overhang effects>
  ergonomic_fit: <H30 posture, SAE J287 reach, H11/H12 ingress, lift-over & boxy cargo aperture>
  visibility_and_safety: <SAE J941/J1050 pillar/hood blind zones, FMVSS 216a, camera latency/washer limits>
  hmi_workload_gate: <5 physical safety controls check (Euro NCAP 2026), <=2.0s glance / <=12s TSOT, DMS/TOR>
  comfort_and_year7_durability: <ISO 2631-1 SEAT%, heat-pump vs PTC HVAC penalty, piano black / soft-touch / drain risks>
```

---

## 9. Boundary Discipline, Source Tradeoffs & Doctrine Capsule

- **Boundary Discipline:** Report G owns exterior aerodynamics/packaging, ergonomics, passive cabin survival, visibility, HMI workload, and interior material aging. Vehicle handling/tires belong to **[Report F](./f-automotive-chassis-and-vehicle-dynamics-systems.md)**, compute/sensor buses and ADAS software stacks to **[Report H](./h-automotive-electrical-electronic-and-software-systems.md)**, crash/homologation statutory matrices to **[Report K](./k-automotive-safety-regulation-and-compliance-systems.md)**, and repair cost valuation to **[Report J](./j-automotive-market-ownership-and-lifecycle-economics.md)**.
- **Source Conflict Rule:** Weigh **measured human-factors standards** (NHTSA glance telemetry, SAE J941/J287/J1100, ISO 2631-1, Euro NCAP 2026 protocols) above showroom journalism and interior-design marketing.

> **Doctrine Capsule (`G-HMI`):** *Judge a body and cabin by Year-Seven ergonomics, direct sightlines, and eyes-free control under fatigue—never by showroom gloss or screen size. Physical controls for safety-critical tasks are not nostalgia; they are human-factors survival hardware.*

---

## 10. What Report G Gives the Canon

- **To [Report H](./h-automotive-electrical-electronic-and-software-systems.md) (`H-EES`):** HMI latency budgets, DMS attention loops, and ADAS sensor-zone vulnerability.
- **To [Report I](./i-automotive-manufacturing-supply-chain-and-quality-systems.md) (`I-MFG`):** Shutline/flushness tolerance targets (`<= 3.5 mm`), BIW aperture reinforcement, and seat/trim quality gates.
- **To [Report J](./j-automotive-market-ownership-and-lifecycle-economics.md) (`J-TCO`):** Exterior ADAS bumper repair inflation, panoramic/trim aging depreciation, and HVAC range economics.
- **To [Report K](./k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`):** FMVSS 216a roof-crush, Euro NCAP 2026 physical-control mandates, UNECE GSR2 DMS, and pedestrian hood-height tradeoffs.
- **To Reports N & O (`N-DFM`, Unified Execution):** Cabin aging checklists (sunroof drains, blend-door actuators, bolster wear, HMI failures) for pre-purchase inspections and test drives.

---

## 11. Primary Anchor Bibliography

- Bhise, V. D. (2012). *Ergonomics in the Automotive Design Process*. CRC Press.
- SAE J1100. *Motor Vehicle Dimensions*. SAE International.
- SAE J941. *Motor Vehicle Drivers' Eye Locations*. SAE International.
- SAE J287. *Driver Hand Control Reach*. SAE International.
- SAE J1050. *Describing and Measuring the Driver's Field of View*. SAE International.
- SAE J4002. *H-Point Machine (HPM-II) Specifications and Procedure for H-Point Determination — Auditing Vehicle Seats*. SAE International.
- VDA 304. *H-Point Determination and Seat Measurement Procedure*. Verband der Automobilindustrie (VDA).
- SAE J2412 & SAE J2020. *Accelerated Exposure of Automotive Interior/Exterior Trim Components*. SAE International.
- NHTSA. (2013; updates through 2016). *Visual-Manual NHTSA Driver Distraction Guidelines for In-Vehicle Electronic Devices* (Docket No. NHTSA-2010-0053). U.S. Department of Transportation.
- Euro NCAP. (2024–2026). *2026 Assessment Protocols — Safe Driving & Human-Machine Interface Physical Control Criteria*. European New Car Assessment Programme.
- ISO 2631-1:1997 / Amd 1:2010. *Mechanical vibration and shock — Evaluation of human exposure to whole-body vibration*. International Organization for Standardization.
- FMVSS 216a (49 CFR § 571.216a). *Roof Crush Resistance — Upgraded Standard*. National Highway Traffic Safety Administration.
