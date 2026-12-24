---
type: Reference
title: "I. Automotive Manufacturing, Supply Chain, and Quality Systems - Factories, Suppliers, Materials, Tolerances, Cost Structures, and Production Reality"
description: "This report advances Volume 2 of Stunspot's Guide to Automotive Systems (Report I) by tracing how engineering design intent survives—or fails—high-volume industrialization."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - manufacturing
  - supply
  - chain
  - i-mfg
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
  - id: canon-d-evo
    resource: "/d-automotive-systems-evolution.md"
    title: "D. Automotive Systems Evolution - Design Eras, Technology Diffusion, Cultural Meaning, and Industrial Change"
  - id: canon-e-pwr
    resource: "/e-automotive-propulsion-systems.md"
    title: "E. Automotive Propulsion Systems - Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic"
  - id: canon-f-dyn
    resource: "/f-automotive-chassis-and-vehicle-dynamics-systems.md"
    title: "F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel"
  - id: canon-g-hmi
    resource: "/g-automotive-body-cabin-and-human-interface-systems.md"
    title: "G. Automotive Body, Cabin, and Human Interface Systems - Exterior Design, Interior Ergonomics, Safety Space, Visibility, Comfort, and Meaning"
  - id: canon-h-ees
    resource: "/h-automotive-electrical-electronic-and-software-systems.md"
    title: "H. Automotive Electrical, Electronic, and Software Systems - Sensors, Networks, Control Modules, Diagnostics, ADAS, Infotainment, and Software-Defined Vehicles"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report I (8 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "I"
x-cd-artifact-id: "I-MFG"
x-cd-volume: "Volume 2. E-J — Automotive Systems Operating Domains: Where the Real Work Happens"
---
# I. Automotive Manufacturing, Supply Chain, and Quality Systems - Factories, Suppliers, Materials, Tolerances, Cost Structures, and Production Reality

## 1. Abstract

This report advances **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report I**) by tracing how engineering design intent survives—or fails—high-volume industrialization. Separating marketing slogans from factory-floor statistics, Report I codifies manufacturing primitives (`Takt`, `FPY`, `Cp`/`Cpk`, `RSS` tolerance stack-ups, `MSA`/`Gauge R&R`), the 10-layer Manufacturing Truth Model, primary metal-forming and joining physics (cold/hot stamping `22MnB5`, HPDC gigacasting tradeoffs, forged grain flow, RSW/SPR/FDS), paint-shop electrochemistry, final-assembly torque/DoIP/ADAS calibration controls, clean-dry-room EV battery production (`-40 °C` Li-ion / `-73 °C` sulfide SSB dew points, smart-adjust TIM, helium accumulation leak testing), JIT/JIS frozen-zone logistics, IATF 16949 / AIAG-VDA quality governance, launch-ramp maturity curves, and traceability-driven recall isolation—packaged in the reusable `I-MFG` Record.

---

## 2. Inherited Foundations and the Industrialization Imperative

**Inherited from Volume 1 & Reports E–H (`A-RML`, `B-PHY`, `C-ARC`, `D-EVO`, `E-PWR`, `G-HMI`, `H-EES`):** A CAD model is a hypothesis; a vehicle's real field durability is produced by die wear, furnace quench rates, weld penetration, dry-room humidity, connector click-audits, supplier batch discipline, and end-of-line metrology.

```text
[ Designed Quality ]         <-- Nominal CAD geometry, ideal specs & tolerances
         |
         v
[ Process Capability (Plant) ] <-- Tooling wear, thermal drift, Cpk, Gauge R&R
         |
         v
[ Manufactured Quality ]     <-- First-pass yield (FPY), actual tolerance stack-up
         |
         v
[ Field / Lifecycle Quality ] <-- Road salt, UV, duty cycle, warranty, recalls
```

**Governing Thesis:** *Brilliant engineering with weak process capability fails in the field; conservative engineering on mature, capable tooling delivers quiet, multi-decade durability.*

---

## 3. Manufacturing Primitive Set and Truth-Layer Model

### Core Operational, Statistical, and Quality Primitives
- **Takt Time vs. Cycle Time:** `Takt = Net Available Work Time / Customer Demand`. If station cycle time exceeds takt (e.g., 60 s), it triggers line stoppage or off-line rework (which bypasses automated poka-yoke tracking and seeds secondary defects).
- **Throughput, Yield, Scrap Rate & First-Pass Yield (FPY):** Percentage of vehicles completing assembly with zero off-line rework—the cleanest single indicator of plant health.
- **Process Capability (`Cp` and `Cpk`):**
  - `Cp = (USL − LSL) / (6 · σ)` (potential spread relative to tolerance width)
  - `Cpk = min( (USL − μ)/(3 · σ), (μ − LSL)/(3 · σ) )` (accounts for mean drift `μ`; `Cpk >= 1.33` standard, `>= 1.67` safety-critical characteristics)
- **Tolerance Stack-Up:** Worst-Case `Σ T_i` vs. statistical Root-Sum-Squares `RSS = √(Σ T_i²)`.
- **MSA & Gauge R&R:** Quantifies gauge repeatability + operator reproducibility (`< 10%` excellent, `10–30%` marginal, `> 30%` unacceptable—making `Cpk` claims statistically meaningless).
- **APQP, PPAP, DFMEA, PFMEA, Control Plan, Poka-Yoke, Andon:** Five-phase launch governance linking design risks → process risks → inline inspection & automatic reaction plans (`Prototype -> Pre-Launch Ppk >= 1.67 -> Production Control Plan`).
- **Traceability, Lot Control, ECO, Deviation Permit:** 2D laser-etched data-matrix codes isolate bad material lots to narrow VIN windows instead of full-fleet recalls.

### The Manufacturing Truth-Layer Hierarchy (Top = Noise, Bottom = Evidence)
1. **Marketing Quality** (*"Precision-crafted"* slogans) → 2. **Engineering Intent** (CAD) → 3. **Process Capability** (`Cpk`, die wear) → 4. **Supplier Reality** (Tier 1–3 batch variation) → 5. **Line-Worker Execution** (ergonomics, shift fatigue) → 6. **Plant Quality Evidence** (SPC, torque-angle logs, EOL tests) → 7. **Warranty & TSB Evidence** (field escapes) → 8. **Regulatory Defect Evidence** (NHTSA/UNECE recalls) → 9. **Independent Repair-Shop Evidence** → 10. **Long-Term Owner Reality**.

---

## 4. Primary Structural Processes, Joining, Paint, and Final Assembly

```text
Primary Structural & Mechanical Process Families:
  +-- Stamping  : Cold sheet forming (springback) & Hot-stamping 22MnB5 (900°C quench)
  +-- Casting   : HPDC aluminum blocks/towers & 6,000–9,000+ ton structural gigacasting
  +-- Forging   : Plastic deformation aligning continuous grain flow along principal stress
  +-- Machining : Micron-tolerance bores, cross-hatch honing, zero-burr cleanliness
```

### Metal Forming & Material Physics
- **Cold Stamping:** Splits if tension exceeds UTS; wrinkles or "oil-cans" if blank-holder tension is too low. UHSS exhibits severe elastic **springback** requiring over-bent dies and periodic laser-clad refurbishment.
- **Hot Stamping / Press Hardening (`22MnB5`, `30MnB5`, `37MnB5`):** Al-Si pre-coated boron steel heated to `~900 °C` (austenite, zero springback) and die-quenched at **`> 27–50 °C/s`** into fully martensitic **`1,500–2,000 MPa`** UTS pillars/roof rails. **Soft-Cell dies** insulate local zones to stay ductile for crash folding.
- **HPDC & Gigacasting Trade-Offs:** `6,000–9,000+ ton` presses (`> 90,000 kN`) inject `> 200 kg` of proprietary heat-treatment-free Al-Si-Mg alloy (heat-treating 1.5 m+ castings causes severe warpage).
  - *Factory Gains:* Eliminates dozens of stamped parts, ~100+ spot welds, and multi-part weld stack-up distortion; cuts body-shop footprint (~47% in studies), labor, and sheet offal scrap (`4–8%` remeltable runners vs. `18–24%` stamping scrap).
  - *Process & Field Costs:* Introduces gas/shrinkage porosity risk (mitigated via vacuum venting + X-ray/CT inspection), **shorter die life (`~100,000` shots vs. `> 500,000` for mild-steel stamping dies)**, high press CAPEX, and strict field repair boundaries (cannot be conventionally straightened or blindly fusion-welded; restricted to OEM-zoned procedures—limited MIG welding only in designated low-stress zones or `<= 30 mm` with reinforcement plates in restricted zones, zero welding in high-stress suspension mounts, plus OEM bolted/bonded sectioning or full casting replacement—see Reports A, J, and K).
- **Forging vs. Machining Grain Flow:** Forging aligns crystalline grain continuously along component contours and heals ingot voids, delivering far higher fatigue endurance on crankshafts, rods, and knuckles than cut-grain machined bar stock or isotropic castings.

### Mixed-Material Joining & Structural Material Matrix

| Material Class | Key Properties | Processing / Joining Constraints | Tooling & Repair Reality |
|---|---|---|---|
| **Mild Steel (`DC04`)** | `140–250 MPa` yield, high ductility | Deep draw; ideal for Robotic Spot Welding (RSW) | Long die life (`> 500k` shots); straightforward body-shop straightening |
| **UHSS (`DP` / `MS`)** | `600–1,700 MPa` UTS | Severe springback; adaptive RSW current profiles | Faster die wear; heat-sensitive in collision repair |
| **Boron PHS (`22MnB5`)** | `1,500–2,000 MPa` quenched | Formed at `900 °C`; laser / mechanical joining | High furnace CAPEX; **zero field straightening—replace only** |
| **Aluminum Sheet (`5xxx`/`6xxx`)** | `150–300 MPa`, low mass | Grain-direction tear risk; requires **SPR**, **FDS**, or laser + epoxy isolation | High raw/tooling cost; galvanic isolation required against steel |
| **Cast Aluminum (`Al-Si-Mg`)** | `180–280 MPa`, high integration | HPDC vacuum control against porosity; welding strictly OEM-zoned only | Giga Press CAPEX, `~100k` die life; zone-limited weld, bonded section, or replace |
| **Magnesium (`AZ91D`/`AM60B`)** | `~1.8 g/cm³` (33% lighter than Al) | Thixomolding/warm HPDC; galvanic fastener isolation | Chip flammability hazard in grinding; concentrated raw supply |

- **Joining Quality Controls:** RSW (ultrasonic weld checks + destructive chisel peel), Laser welding (optical melt-pool tracking), Structural adhesives (bead-width vision + oil-free cure), Self-Piercing Rivets / SPR (set height + force-displacement), Flow-Drill Screws / FDS (spindle force/torque profiles).

### Paint Shop & Final Assembly Controls

```text
Paint Shop Chain:
[Alkaline Clean] -> [Zinc Phosphate Conversion] -> [Cathodic E-Coat: 15–40 µm, 190°C Bake]
  -> [PVC Seam Sealers] -> [Primer Surfacer -> Waterborne Basecoat -> PU Clearcoat]
  -> [Hollow Cavity Paraffin Wax Injection & Wave-Scan Metrology]

Final Assembly Chain:
[JIS Cockpit/Seat/Glass Install] -> [Chassis/Battery "Marriage"]
  -> [DC Electric Torque-Angle Fasteners & Harness Click-Audits (clips <= 150 mm)]
  -> [Parallel ECU Flashing via DoIP 100BASE-T1 Ethernet]
  -> [EOL Functional Test & Laser-Aligned ADAS Static Target Tunnel (0.6° tolerance)]
```

- **Torque-Angle Control:** Smart DC wrenches catch cross-threading (target torque hit at too little angle) and bolt yielding (excess angle without torque rise), locking MES progression until corrected.
- **Harness Discipline:** Clipped at `<= 150 mm` intervals away from sharp flanges and exhaust heat; terminal click-audits and insertion-force monitoring prevent **backed-out pins**.
- **DoIP Flashing:** `100 Mbit/s` DoIP over Ethernet flashes up to 10 ECUs in parallel (`~20%` faster than CAN/CAN-FD) within strict line takt time.

---

## 5. EV Battery Industrialization (Chemical Refinery + Cleanroom)

```text
[Twin-Screw Slurry Mix] -> [Slot-Die Coating & 80m Dry Oven] -> [Calendering] -> [Slitting (Burr-Free)]
                                                                                          |
[Vacuum Dry] -> [Winding/Stacking (Dry Room)] -> [Electrolyte Fill] -> [Formation (SEI)] -> [Aging & Grading]
                                                                                          |
[3D Smart-Adjust TIM Dispense (0.5–3.0 mm)] -> [Busbar Weld] -> [IP67 & Helium Leak Test + Hi-Pot]
```

- **Dry-Room Dew-Point Physics:** Trace moisture reacts with `LiPF6` salt to form corrosive **hydrofluoric acid (`HF`)**, destroying the SEI layer and seeding swelling/runaway. Li-ion assembly requires **`-40 °C` (`-40 °F`) dew point**; next-gen sulfide solid-state cells demand **`-73 °C` (`-100 °F`)** to prevent lethal **hydrogen sulfide (`H2S`)** gas formation. Human workers shed `1,500–2,000 grains/hr` of moisture, requiring sealed dry-suits, airlocks, and positive pressure.
- **Smart-Adjust TIM Dispensing:** 3D optical gap scanning measures `0.5–3.0 mm` cell-to-tray tolerance stack-ups and modulates Thermal Interface Material volume coordinate-by-coordinate—preventing both insulating air voids and costly squeeze-out stress.
- **Helium Accumulation Leak Testing:** IP67 pack enclosures test to `~5 × 10⁻³ mbar·L/s`; internal glycol cooling plates test to **`~10⁻³ mbar·L/s` (~`0.06 sccm`)**. Vacuum helium accumulation with mass spectrometry eliminates thermal-drift noise that ruins ordinary pressure-decay tests on high-mass plates.

---

## 6. Supply Chain, IATF 16949 Governance, Cost Grammar, and Recalls

```text
[OEM Final Assembly Plant (MES Sequence Broadcast)]
        ^  JIS (2–4 hr frozen zone, 30–100 km radius: seats/cockpits) & JIT
        |
[Tier 1 Integrators (Brake Modules, Cockpits, HVAC, ADAS ECUs)]
        ^  Subcomponents (Harnesses, PCBs, Motors)
        |
[Tier 2 Component Makers]
        ^  Raw Stampings, Cast Brackets, Forgings
        |
[Tier 3 Raw Materials (Steel Coils, Aluminum Ingots, Silicon Wafers, Lithium/Cathode)]
```

- **JIS Error Cascade:** Sequencing the wrong trim color can halt a 60-car/hr line at **`€5,000–€15,000` per minute** of downtime.
- **Platform Commonality & Dual-Sourcing:** Shared modular platforms amortize CAPEX across body styles, but force base trims to carry worst-case structural weight and magnify a single supplier defect into a **multi-million-unit cross-brand recall**. Dual-sourcing duplicates tooling CAPEX to buy resilience against Tier 2/3 shocks.
- **Three Classic IATF 16949 / VDA 6.3 Audit Failures:**
  1. **The Dead Control Plan:** Binder sits in the quality office while operators run informal floor workarounds.
  2. **The MSA-Free Control Plan:** Reporting `Cpk >= 1.67` using gauges with Gauge R&R `> 30%` (measuring gauge noise, not part quality).
  3. **The RPN-Orphan:** High-severity PFMEA risks missing from the Control Plan due to disconnected spreadsheets.
- **Launch-Ramp Maturity Curve:** First 6–12 months of an all-new platform/plant suffer shim adjustments, supplier yield noise, software bugs, and operator learning curves; Year 2–5 builds on mature tooling consistently deliver higher real-world reliability (**Platform-Year Premium**).
- **Value Engineering vs. Durability Vandalism:** Value engineering removes redundant parts/weight while preserving design margins; durability vandalism strips corrosion coatings, cooling headroom, or UV stabilizers to hit quarterly BOM targets—exploding warranty reserves later.

### Field-Escape to Recall Isolation Loop

```text
[Field Defect Escape] -> [Dealer Scan / Repair Order] -> [OEM Warranty Analytics Spike]
        |
        v
[Part Return & 5-Why Root Cause] -> [Plant/Supplier Containment] -> [2D Code VIN Isolation]
        |
        +---> [Safety / Compliance Risk?] -- YES --> [Mandatory Regulatory Recall (NHTSA/UNECE)]
        +----------------------------------- NO  --> [Voluntary Service Campaign / TSB]
```

---

## 7. Failure-Escape Matrix, Misconceptions & Assistant Imitation Patterns

### Factory-to-Field Quality-Escape Map

| Process | Primary Factory Defect | Physical Cause | Plant Gate | Escaped Field Symptom |
|---|---|---|---|---|
| **Stamping** | Springback / splits / oil-canning | Elastic recovery / bad blank force | Inline optical scan | Uneven shutlines, wind noise, edge paint chips |
| **Casting** | Gas/shrinkage porosity / cold shuts | Turbulent fill / low die temp | Vacuum venting + X-ray/CT | Crash fracture, coolant seepage, knuckle crack |
| **Forging** | Surface laps / cut grain | Die shear / bad preform | Magnetic particle / UT | Crankshaft or steering knuckle fatigue snap |
| **Machining** | Bore ovality / micro-burrs | Thermal distortion / dull tool | Air gauge / profilometry | Oil burn, blow-by, plugged valve-body gallery |
| **Welding / Joining** | Cold weld / SPR height / missing epoxy | Low current / worn die / oil film | Dynamic resistance / UT / vision | Body creaks, water leak, galvanic paint bubble |
| **Paint Shop** | Solvent pops / thin e-coat / orange peel | Flash bake / low bath voltage | Magnetic film / wave-scan | Premature hem rust, clearcoat peeling |
| **Final Assembly** | Backed-out pin / bad torque / `0.6°` ADAS | Unseated lock / tool drift / target error | Click-audit / angle MES / tunnel | Intermittent gremlins, AEB reaction lag |
| **Battery Plant** | Separator burr / TIM void / coolant leak | Dull slitter / fixed dispense / bad weld | Aging OCV drop / 3D TIM / He test | Cell self-discharge, fast fade, thermal runaway |

### Three Manufacturing Fallacies Debunked
1. **The Hand-Built Fallacy:** Human hands cannot match six-axis robotic repeatability on structural welds, adhesive beads, or panel geometry; handcraft adds value in low-volume upholstery, not structural tolerances.
2. **National Origin Stereotypes:** Quality tracks localized `Cpk`, PPAP supplier discipline, design margins, and poka-yoke—not a flag on the plant roof.
3. **The Complexity Fallacy:** *Uncontrolled* complexity fails; *managed, PFMEA-validated* modular complexity achieves high reliability.

### Assistant Imitation Patterns (Before / After)

#### Pattern 1: Advising on Buying Year-One vs. Late-Cycle Models of a Vehicle
- **Naive:** *"Always buy the all-new redesign—newer technology and modern factories always mean better build quality than an older generation."*
- **Canon (`I-MFG`):** *"Apply the Launch-Ramp Maturity Curve. An all-new platform or greenfield plant starts with unstabilized die springback, fresh Tier 2/3 supplier PPAP ramps, immature software calibrations, and operators still building muscle memory—producing higher early warranty claims and TSBs. Unless a specific new safety or powertrain feature is mandatory for your duty cycle, Years 2–4 of a mature platform systematically carry higher First-Pass Yield and lower field-escape risk."*

#### Pattern 2: Interpreting a High Recall Count for a Brand
- **Naive:** *"Brand X issued twelve safety recalls this year, so its factories must be falling apart compared to Brand Y with almost none."*
- **Canon (`I-MFG`):** *"Separate defect frequency/severity from traceability and transparency. A large recall count can reflect platform-sharing blast radius OR strong 2D traceability and proactive warranty analytics catching narrow VIN lots early. Compare **severity and affected VIN count** alongside independent field warranty/TSB rates—an absence of recalls on a model with widespread owner complaints often signals weak monitoring or delayed containment rather than superior quality."*

---

## 8. Compact RAG-Ready Artifact: `I-MFG` Manufacturing & Quality-Escape Record

```yaml
artifact_id: I-MFG
owning_report: Report I (Automotive Manufacturing, Supply Chain, and Quality Systems)
purpose: Evaluate build quality, launch risk, supplier fragility, and repairability from industrial process capability rather than brand stereotypes.
fields:
  launch_maturity: <Year-1 greenfield/new-platform ramp | mid-cycle stabilized | late-platform mature>
  process_risk_nodes: <hot-stamping / HPDC gigacasting porosity / dry-room battery / DoIP-ADAS EOL>
  quality_gate_health: <Cpk >= 1.33/1.67 backed by Gauge R&R <10-30%, active PFMEA-to-Control-Plan linkage>
  supply_and_blast_radius: <Tier 2/3 single-source bottleneck, JIS frozen-zone exposure, shared-platform recall scope>
  factory_vs_field_tradeoff: <BOM/assembly cost-down vs durability vandalism & collision/service access cost>
```

---

## 9. Boundary Discipline, Source Tradeoffs & Doctrine Capsule

- **Boundary Discipline:** Report I owns factory forming, joining, paint, final assembly, battery cell/pack production, supplier logistics, IATF 16949 quality tools, and warranty-to-recall feedback loops. Collision/TCO valuation belongs to **[Report J](./j-automotive-market-ownership-and-lifecycle-economics.md)**, statutory recall law to **[Report K](./k-automotive-safety-regulation-and-compliance-systems.md)**, lifecycle environmental mining/manufacturing emissions to **[Report L](./l-automotive-energy-transition-and-environmental-systems.md)**, and shop-floor fault isolation to **[Report N](./n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** Always reconcile owner forums (self-selected high-salience failures) against plant/model-year/VIN traceability and statistical warranty data before generalizing across an entire brand.

> **Doctrine Capsule (`I-MFG`):** *Quality is not an aesthetic slogan or a country of origin—it is statistical process capability (`Cpk`), verified measurement systems (`MSA`), mature supplier PPAPs, and disciplined poka-yoke gates surviving real-world cost pressure.*

---

## 10. What Report I Gives the Canon

- **To [Report J](./j-automotive-market-ownership-and-lifecycle-economics.md) (`J-TCO`, Vol. 2):** Factory CAPEX/amortization grammar, gigacasting vs. steel collision repair economics, and warranty-reserve math.
- **To [Report K](./k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`, Vol. 3):** `0.6°` ADAS EOL calibration tolerances, battery leak/isolation testing gates, and NHTSA/UNECE recall isolation mechanics.
- **To [Report L](./l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`, Vol. 3):** Battery cell dry-room energy overhead (`-40 °C` / `-73 °C`), scrap rates, and embedded manufacturing footprints.
- **To Reports N & O (`N-DFM`, Unified Execution, Vol. 4):** Factory-escape failure signatures (backed-out pins, cold welds, TIM voids, torque-angle faults) and Year-1 launch-risk screening during pre-purchase inspections.

---

## 11. Primary Anchor Bibliography

- IATF 16949:2016. *Quality management system requirements for automotive production and relevant service parts organizations*. International Automotive Task Force.
- AIAG & VDA. (2019). *Failure Mode and Effects Analysis (FMEA) Handbook* (1st ed.) and AIAG Core Tools (APQP, PPAP, SPC, MSA). Automotive Industry Action Group / Verband der Automobilindustrie.
- Womack, J. P., Jones, D. T., & Roos, D. (1990). *The Machine That Changed the World*. Free Press.
- Ohno, T. (1988). *Toyota Production System: Beyond Large-Scale Production*. Productivity Press.
- Malen, D. E. (2011). *Fundamentals of Automobile Body Structure Design*. SAE International.
- Karbasian, H., & Tekkaya, A. E. (2010). A review on hot stamping. *Journal of Materials Processing Technology*, 210(15), 2103–2118.
- Kwade, A., et al. (2018). Current status and challenges for automotive battery production technologies. *Nature Energy*, 3, 290–300.
- Robert Bosch GmbH. (2022). *Bosch Automotive Handbook* (11th ed.). Wiley.
