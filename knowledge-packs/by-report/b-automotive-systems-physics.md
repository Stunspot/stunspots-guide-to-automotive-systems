---
type: Reference
title: "B. Automotive Systems Physics - Motion, Energy, Traction, Heat, Structure, and Control"
description: "This report establishes the physical grammar of Stunspot's Guide to Automotive Systems (Volume 1, Report B)."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - physics
  - motion
  - energy
  - b-phy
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
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report B (10 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "B"
x-cd-artifact-id: "B-PHY"
x-cd-volume: "Volume 1. A-D — Automotive Systems Foundations: How the Field Becomes Legible"
---
# B. Automotive Systems Physics - Motion, Energy, Traction, Heat, Structure, and Control

## 1. Abstract

This report establishes the **physical grammar** of *Stunspot's Guide to Automotive Systems* (**Volume 1, Report B**). Translating [Report A](./a-automotive-systems-reality-model.md)'s socio-technical ontology into classical mechanics, viscoelastic tire physics, thermodynamics, structural mechanics, acoustics, and control theory, Report B replaces component folklore with a **mechanism-first paradigm**. It codifies the core physics primitives, power-law scaling traps (`v²`, `v³`, `r³`, `F_z^α`), dynamic load-transfer equations, braking thermal capacitance, lithium-ion heat generation, Bredt-Batho closed-section torsion, tire cavity resonance, and limit-state saturation—anchoring downstream volumes through the reusable `B-PHY` Physical Limit Audit Record.

---

## 2. Inherited Foundations and Governing Thesis

**Inherited from [Report A](./a-automotive-systems-reality-model.md) (`A-RML`, `A-DCV`):** Every commercial claim lives inside a Truth Layer, and every reliability or performance claim depends on an active Duty Cycle. Report B operationalizes **Truth Layer 1 (Engineering Reality)**: the physical laws that no marketing copy, software calibration, or regulatory credit can repeal.

**Governing Thesis:** *A vehicle in operation is a unified energy-conversion and force-negotiation system bounded by conservation laws, tire viscoelastic shear, convective heat rejection, structural geometry, and control bandwidth. Every design optimization moves along a physical trade-off frontier rather than escaping it.*

### The Mechanism-First Shift

Components are physical packages; **mechanisms** are the governing physical interactions:
- **Turbocharger** → *Exhaust enthalpy extraction and intake charge densification* (recovers exhaust thermal/kinetic energy to raise intake air density so smaller displacement burns more mass per cycle).
- **Brake Rotor** → *Frictional kinetic-to-thermal converter and transient heat sink* (absorbs ~98% of single-stop energy via rotor mass `m_disc` and specific heat `C_p` before rejecting it by convection/radiation).
- **Tire** → *Load-sensitive viscoelastic shear interface* (generates horizontal forces via adhesion and hysteresis only in the presence of slip, bounded by normal load `F_z` and compound temperature).
- **Crumple Zone** → *Controlled progressive axial plastic buckling* (stretches impact duration `Δt` and displacement `d` so `W = F · d = ΔE_k` keeps peak occupant deceleration survivable).
- **Suspension Arm** → *Kinematic attitude controller and compliant load path* (preserves tire camber/toe geometry across travel while isolating high-frequency vibration through elastomer bushings).

---

## 3. The Vehicle Physics Primitive Set

| Primitive Quantity | Automotive Role | SI Unit | Dimensional Formula |
|---|---|---|---|
| **Mass (`m`)** | Inertial resistance, braking energy multiplier, tire normal-load source, grade penalty | `kg` | `[M]` |
| **Inertia (`I`)** | Rotational resistance about roll (`I_xx`), pitch (`I_yy`), and yaw (`I_zz`) axes | `kg·m²` | `[M L²]` |
| **Force (`F`)** | Longitudinal tractive/braking (`F_x`), lateral cornering (`F_y`), vertical load (`F_z`), crash load | `N` | `[M L T⁻²]` |
| **Torque (`T`)** | Rotational effort; intermediate variable requiring gearing and tire grip to produce acceleration | `N·m` | `[M L² T⁻²]` |
| **Power (`P`)** | Rate of doing work (`P = F·v = T·ω`); governs high-speed acceleration, climb rate, and top speed | `W` | `[M L² T⁻³]` |
| **Energy (`E`)** | Stored chemical/electrochemical capacity or vehicle kinetic energy (`0.5·m·v²`) | `J` (or `kWh`) | `[M L² T⁻²]` |
| **Momentum (`p`)** | Persistence of translational motion (`m·v`); governs crash impulse and trailer sway | `kg·m/s` | `[M L T⁻¹]` |
| **Heat (`Q`, `Q_dot`)** | Thermodynamic inefficiency tax; ultimate limit-state of sustained propulsion, brakes, and batteries | `J` / `W` | `[M L² T⁻²]` / `[M L² T⁻³]` |
| **Stiffness (`k`, `k_t`)** | Elastic deformation resistance of springs, tires, bushings, and BIW torsion (`N·m/deg`) | `N/m` | `[M T⁻²]` |
| **Damping (`c`)** | Controlled velocity-proportional dissipation of oscillatory energy (`F_d = c·ż`) | `N·s/m` | `[M T⁻¹]` |
| **Friction (`μ`)** | Non-linear viscoelastic shear coefficient between tread polymer and road micro/macro-texture | Dimensionless | `[1]` |
| **Pressure (`p`)** | Force per unit area; governs tire contact stress, brake hydraulics, cylinder BMEP, aero loads | `Pa` (`bar`) | `[M L⁻¹ T⁻²]` |
| **Fatigue (`N`)** | Cumulative cyclic damage below yield strength; governs structural and driveline lifespan | Cycles | `[1]` |
| **Control Bandwidth (`f_ctrl`)** | Maximum frequency at which human or ABS/ESC control loops can sense, compute, and actuate | `Hz` | `[T⁻¹]` |

### Translating Report A Duty Cycles into Physical Stress Vectors

```text
+-------------------------------------------------------------------------------+
|                      REPORT A: OPERATIONAL DUTY CYCLE (A-DCV)                 |
+---------------------------------------+---------------------------------------+
                                        |
                                        v
+-------------------------------------------------------------------------------+
|                     REPORT B: PHYSICAL STRESS SIGNATURE (B-PHY)               |
+-------------------+-------------------+-------------------+-------------------+
| Thermal Cycles    | Mechanical Shear  | Vibration Spectra | Chemical Attack   |
| (ΔT, Q_dot, soak) | (Torque, G-loads) | (Hz, amplitude)   | (Salt, dilution)  |
+-------------------+-------------------+-------------------+-------------------+
```

---

## 4. Non-Linear Power-Law Scaling Laws

Linear intuition systematically fails in automotive engineering because dominant vehicle loads follow steep **power-law** relationships (quadratic `v²`, cubic `v³`, cubic `r³`, and sub-linear `F_z^α`), never proportional straight lines.

| Scaling Law | Governing Equation | Power-Law Behavior | Operational Consequence |
|---|---|---|---|
| **Kinetic Energy** | `E_k = 0.5 · m · v²` | Quadratic in speed (`v²`); linear in mass (`m`) | Doubling speed from 60 to 120 km/h **quadruples** braking heat and crash energy. |
| **Aerodynamic Drag Force** | `F_d = 0.5 · ρ · C_d · A · v²` | Quadratic in speed (`v²`) | Dominates road-load resistance above ~80 km/h (`ρ ≈ 1.225 kg/m³` at sea level, 15 °C). |
| **Aerodynamic Drag Power** | `P_d = F_d · v = 0.5 · ρ · C_d · A · v³` | **Cubic** in speed (`v³`) | Maintaining 120 km/h requires **8×** the aerodynamic power of 60 km/h—slashing highway EV range and fuel economy. |
| **Tire Load Sensitivity** | `F_y,max ∝ F_z^α` (`0.7 ≤ α ≤ 0.9`) | Sub-linear in normal load (`μ` falls as `F_z` rises) | Lateral load transfer across an axle causes a **net loss of total axle grip** (outside tire loses more `μ` than inside gains). |
| **Convective Heat Rejection** | `Q_dot = h · A · (T_surface − T_fluid)` | Linear in temperature delta (`ΔT`) | Low-temp EV battery loops (max 40–45 °C in 40 °C desert air) suffer tiny `ΔT`, requiring large radiators or active A/C chillers. |
| **Hollow-Tube Torsion** | `J ≈ 2 · π · r³ · t` (`k_θ = G · J / L`) | **Cubic** in radius (`r³`) for thin walls | Doubling tube diameter at constant mass raises torsional stiffness ~4× (or ~8× at constant wall thickness `t`); geometry beats exotic alloys. |

---

## 5. Tire and Traction Physics: The Viscoelastic Interface

Rubber does not obey constant-coefficient Coulomb dry friction. Pneumatic tires generate grip through two viscoelastic mechanisms:
1. **Adhesion:** Intermolecular bonding between tread elastomer and clean, dry road micro-texture (degraded severely by water film, ice, or dust).
2. **Hysteresis:** Internal viscoelastic energy loss as tread rubber deforms asymmetrically over microscopic road aggregate stones (critical for wet grip).

Because tread polymers are viscoelastic, horizontal force requires relative **slip**:
- **Longitudinal Slip Ratio (`κ`):** `κ = (r_w · Ω / V_x) − 1` (`κ = 0` is free rolling; `κ = −1` is a locked sliding wheel; peak production-tire grip occurs near `|κ| ≈ 0.08–0.15`).
- **Lateral Slip Angle (`α`):** Angle between wheel heading plane and hub travel vector (linear elastic adhesion below ~2–3°; peak force typically 6–10° before sliding decay).

```text
                       [Tire Contact Patch — Top View]
                                      |
                                  Direction
                                  of Travel
                                      ^
                      +---------------+---------------+
                      |   Elastic Adhesion Zone       |  (Front of patch: linear shear)
                      +-------------------------------+
                      |   Viscoelastic Sliding Zone   |  (Rear of patch: grows with slip)
                      +---------------+---------------+
                                      |
                      Centroid of Fy offset rearward by
                      Pneumatic Trail (t_p) -> Self-Aligning Torque M_z = F_y · t_p
```

- **Pneumatic Trail (`t_p`) & Self-Aligning Torque (`M_z`):** Because the lateral force centroid sits behind the wheel center by distance `t_p`, it creates restoring torque `M_z = F_y · t_p`. As slip approaches saturation, the sliding zone advances forward, shrinking `t_p` toward zero—giving the driver tactile steering-lightening warning *before* total breakaway.
- **Camber Thrust:** Inclining a wheel by camber angle `γ` curves the rolling contact path, generating lateral force even at zero slip angle (`F_γ ≈ C_γ · γ` for small angles).
- **The Friction Circle (Ellipse) Constraint:** Combined longitudinal and lateral tire forces cannot exceed available contact-patch traction:
  ```text
  F_x² + F_y² <= (μ · F_z)²
  ```
  Demanding 100% traction for threshold braking leaves zero margin for steering. ABS, ESC, AWD, and torque vectoring redistribute forces *inside* this boundary; software can never manufacture friction outside it.

---

## 6. Dynamic Motion, Load Transfer, and Damping

Because the vehicle's center of gravity (CG) sits at height `h` above the tire-road contact plane, longitudinal (`a_x`) and lateral (`a_y`) accelerations create overturning/pitching moments that redistribute vertical loads (`F_z`).

### Exact Load-Transfer Equations (Consistent SI Units)

With acceleration `a_x` and `a_y` expressed in **`m/s²`** (so `a_x / g` and `a_y / g` are dimensionless g-loads, and vehicle weight `W = m · g` in Newtons):

```text
Longitudinal Load Transfer:  ΔW_x = (W · a_x · h) / (g · L) = (m · a_x · h) / L
  Front axle: W_f = W_static,f − ΔW_x     Rear axle: W_r = W_static,r + ΔW_x
  (positive a_x = forward acceleration; negative a_x = braking)

Total Lateral Load Transfer: ΔW_y = (W · a_y · h) / (g · t) = (m · a_y · h) / t
  (t = track width, L = wheelbase, h = CG height)
```

**Critical Distinction:**
- **Total** steady-state load transfer (`ΔW_x` and total `ΔW_y`) is fixed purely by geometry (`h/L`, `h/t`), mass, and acceleration—stiffer springs or dampers cannot reduce *total* steady-state transfer (they change body roll/pitch angles and transient transfer speed).
- **Axle-to-Axle Distribution** of lateral load transfer (*Total Lateral Load Transfer Distribution*, TLLTD) **is** controlled by front-vs-rear roll stiffness (springs and anti-roll bars). Stiffening the front anti-roll bar shifts more of `ΔW_y` onto the front axle, decreasing total front grip via tire load sensitivity and inducing stable **understeer**; stiffening the rear ARB shifts load transfer rearward toward **oversteer**.

### Suspension Frequency and Damping Ratio

For corner sprung mass `m_s`, wheel spring rate `k_w`, and effective wheel damping coefficient `c_w`:
```text
Undamped Natural Frequency:  f_n = (1 / (2·π)) · √(k_w / m_s)
Damping Ratio:               ζ   = c_w / (2 · √(k_w · m_s))
```
Typical passenger-car ride targets sit around `f_n ≈ 1.0–1.5 Hz` and damping ratio `ζ ≈ 0.25–0.40` (comfort) up to `0.50–0.70` (sport/track). Too low (`ζ < 0.20`) yields underdamped float and secondary oscillations; overdamped (`ζ > 1.0`) transmits harsh impact energy directly into the unibody and unloads tires over bumps.

---

## 7. Propulsion Gearing, Braking Thermodynamics, and Thermal Architecture

### Gearing Multiplication vs. Power Conservation

```text
Tractive Force at Tire:  F_t = (T_e · N_g · N_f · η) / r_w
Power Conservation:      P_wheel = P_motor · η   (where P = T · ω; HP = (T_lbft · RPM) / 5252)
```
Gearing multiplies **torque** (`T_wheel = T_e · N_g · N_f · η`), never **power**. Internal combustion engines have narrow, RPM-dependent torque curves requiring 6–10 gear ratios; electric traction motors deliver flat peak torque from 0 RPM up to base speed (inverter phase-current limited), then enter a **constant-power field-weakening region** (`T ∝ 1/ω`) as rotor back-EMF approaches pack voltage, allowing single-speed reduction gearboxes (~8:1 to 10:1) at the cost of high-speed current/back-EMF limits and intense low-speed axle shear.

**Towing Reality:** Sustained towing is a **thermal and yaw-stability boundary**, not merely a peak-torque test—ICE combustion waste heat (~60–70% of fuel energy) or EV copper losses (`I²·R`) must stay below continuous convective cooling capacity (`Q_dot = h·A·ΔT`), while wheelbase `L`, track `t`, and tongue weight (typically 10–15% of trailer mass) govern trailer-sway damping.

### Braking Energy Dissipation and Heat Partition

```text
Single-Stop Rotor Temperature Rise:  ΔT = (E_bi · p) / (m_disc · C_p,disc)
Heat Partition Coefficient:          p  = (ξ_disc · S_disc) / (ξ_disc · S_disc + ξ_pad · S_pad)
  where thermal effusivity ξ = √(k · ρ · C_p)
Continuous Transient Rotor Heating:  ΔT_t = ((T_brake · ω(t) · p − Q_dot_conv − Q_dot_rad) · Δt) / (m_disc · C_p,disc)
```
For semi-metallic/organic pads against grey cast-iron rotors (`C_p ≈ 460 J/(kg·K)`), **`p ≈ 0.98`** (~98% of heat enters the rotor). When heat generation outruns convection and Stefan-Boltzmann radiation:
1. **Pad Fade:** Binding resins pyrolyze (>350–400 °C street organic pads; >650–800 °C track/ceramic), creating a gas film that collapses `μ` despite a **firm pedal**.
2. **Fluid Boiling:** Hygroscopic glycol-ether brake fluid absorbs water (dropping boiling point from >230 °C dry to <155 °C wet), forming compressible vapor pockets that cause a **spongy/sinking pedal**.
3. **Blended Regenerative Braking (EV/HEV):** Uses motor regeneration first, seamlessly blending electro-hydraulic friction brakes when SOC is near 100%, cells are cold (<10–15 °C, risking lithium plating), deceleration exceeds regen torque, or ABS/ESC intervenes.

### Multi-Regime Thermal Loops and Battery Heat Generation

Modern electrified vehicles partition cooling into three temperature regimes: **High-Temp ICE Loop (90–110 °C)**, **Mid-Temp Inverter/Motor Loop (60–85 °C)**, and **Low-Temp Battery Loop (20–40 °C)**. Lithium-ion cell heat generation obeys Bernardi's simplified energy balance:
```text
Q_dot_gen = I² · R_int − I · T · (dE_oc / dT)
```
where `I² · R_int` is irreversible quadratic Joule heating and `−I · T · (dE_oc / dT)` is reversible entropic heat. During DC fast charging, quadratic Joule heating overwhelms ambient radiators (tiny `ΔT` in summer air), requiring refrigerant-to-liquid **chillers** driven by the A/C compressor.

| Battery Cell Temperature | Physical / Chemical State | System Consequence |
|---|---|---|
| `< 10 °C` | High electrolyte viscosity & internal resistance | Fast-charge and regen throttled to prevent metallic lithium plating on anode. |
| `25 °C – 40 °C` | Optimal electrochemical window | Peak power delivery, fast-charge acceptance, and minimum aging. |
| `> 45 °C` | Accelerated SEI growth & capacity fade | BMS triggers thermal derating; prolonged exposure rapidly shrinks cycle life. |
| `> 60–80 °C` (onset 130–200 °C runaway) | SEI decomposition escalates toward cathode breakdown | Exothermic self-heating cascade; thermal runaway hazard if uncooled. |

---

## 8. Aerodynamics, Closed-Section Structure, and Cavity Acoustics

- **Drag Area (`C_d · A`) Beats Drag Coefficient Alone:** A sleek sedan (`C_d = 0.24`, `A = 2.1 m²` → `C_d·A = 0.50 m²`) faces **25% less drag** than a large SUV with the identical shape coefficient (`C_d = 0.24`, `A = 2.8 m²` → `C_d·A = 0.67 m²` — 34% higher than the sedan).
- **Cooling Drag:** Airflow routed through dense front radiator/condenser cores creates pressure drop and low-momentum turbulent underbody wake, contributing **5%–12%** of total drag—mitigated at highway cruise by Active Grille Shutters (AGS).
- **Open vs. Closed Structural Sections (Bredt-Batho Torsion):**
  ```text
  Open Section (C-Channel — free warping):    K_open   ≈ Σ (b · t³ / 3)
  Closed Section (Hollow Box — shear flow q): K_closed = 4 · A_m² / ∮(ds / t)
  ```
  Because closed-section torsional stiffness scales with the **square of enclosed mean area (`A_m²`)** via continuous shear flow (`q = τ · t`), a thin-walled closed box section delivers **orders-of-magnitude** higher torsional rigidity per unit mass than an open channel of the same metal. Structural adhesive-bonded windshields/rear glass act as shear panels closing open cabin apertures (contributing roughly 30–40% of unibody torsional rigidity).
- **Tire Cavity Resonance:** The toroidal air chamber inside a passenger tire (`~1.5 m` mean circumference) forms an acoustic standing wave at `f_0 = c / (2 · π · R_eff) ≈ 220–230 Hz`, where `c = √(γ · R_specific · T)` (~343 m/s at 20 °C, rising with cavity **temperature**, essentially independent of inflation pressure for an ideal gas). Under vehicle load and rotation, contact-patch flattening splits the mode into fore-aft and vertical components, and wheel rotation introduces a Doppler split of approximately `f_± ≈ f_0 ± f_wheel` (`f_wheel = v / (2π R_rolling)`), transmitting cabin drone that EVs damp using polyurethane foam liners inside the tire carcass.

---

## 9. Limit-State Model and Physics of Claims

### Limit-State Boundaries

| Limit-State | Governing Criterion | Saturation Mode | Corrective / Fail-Safe Action |
|---|---|---|---|
| **Tire Traction** | `F_x² + F_y² > (μ · F_z)²` | Viscoelastic transition to sliding friction | ESC/ABS modulates individual wheel torques/brakes. |
| **Static Rollover** | `a_y / g >= t / (2 · h)` (Static Stability Factor `SSF`) | Catastrophic tip-over before tire slide on high-`μ` pavement | ESC reduces lateral acceleration via front-outside braking. |
| **Brake Thermal** | Rotor > 550 °C or fluid > wet boiling point | Pad resin outgassing (fade) or hydraulic vapor lock | Engine braking / motor regen; cool-down; upgraded fluid/rotors. |
| **Lubrication Film** | High-temp/high-shear (HTHS) viscosity collapse | Boundary metal-to-metal asperity contact | ECU torque/RPM derating; oil cooler & proper HTHS spec. |
| **Suspension Travel** | Full jounce onto rigid bump stops | Instantaneous wheel-rate spike; `F_z` unloads over mid-corner bump | Progressive microcellular bump stops; correct ride height. |
| **Control Bandwidth** | Slip-acceleration rate exceeds `f_ctrl` | Sensor/actuator phase lag; unstable oscillation | Conservative stability fallback maps matched to tire grip. |

### Translating Qualitative Claims into Physical Variables

| Qualitative Claim | Physical Translation | Governing Metric / Equation |
|---|---|---|
| **"Handles well"** | Linear understeer gradient, high yaw damping, progressive pneumatic-trail decay | `K_us = W_f / C_α,f − W_r / C_α,r` (rad/g or deg/g); `M_z = F_y · t_p` |
| **"Tows well"** | High hitch yaw damping + continuous heat rejection >= sustained load heat | `L`, `t`, rear overhang; `Q_dot_cool >= Q_dot_waste` |
| **"Fast EV"** | High low-speed tractive force up to base speed; check continuous thermal derating | `F_t = (T_m · N_g · η) / r_w`; `Q_dot_gen = I² · R` |
| **"Safe structure"** | Controlled front crush distance `d` + rigid survival cell (`s_intrusion ≈ 0`) | `W = F_avg · d = 0.5 · m · v²`; `a_avg = Δv / Δt` |
| **"Feels refined"** | High BIW torsional stiffness + low-frequency modal separation + controlled damping | `k_t >= 25,000 N·m/deg`; `f_n ≈ 1.0–1.5 Hz`; `ζ ≈ 0.25–0.40` |

---

## 10. Ten Physical Misconceptions & Assistant Imitation Patterns

### Core Misconceptions Corrected

1. **"AWD improves braking in snow."** Every modern passenger car brakes on all four wheels via ABS. Braking distance is bounded by tire friction (`μ · F_z`) and longitudinal weight transfer—AWD helps acceleration traction, never braking grip.
2. **"Big brake kits immediately shorten a single emergency stop."** If factory brakes can trigger ABS on dry pavement, single-stop distance is tire-limited. Larger rotors add thermal mass (`m_disc`) and cooling area (`A`) to resist fade across *repeated* high-energy stops.
3. **"Torque accelerates; horsepower only sets top speed."** `P = T · ω`; wheel acceleration depends on power delivered through available gearing (`F_t = P / v`). High-speed acceleration against cubic drag (`v³`) is strictly power-limited.
4. **"Low CG eliminates handling flaws."** Lower `h` reduces total load transfer (`ΔW ∝ h`), but heavy total mass still taxes tire load sensitivity, and mismatched front/rear roll stiffness still creates imbalance.
5. **"Heavier cars always ride better and are safer."** Higher mass increases kinetic energy (`0.5·m·v²`) in crashes and braking, accelerates tire/bushing wear, and creates crash-compatibility harm to lighter road users.
6. **"Stiffer suspension always improves grip."** Excessive stiffness prevents the tire from tracking pavement undulations, momentarily dropping `F_z` toward zero mid-corner. Optimal setup is *as soft as possible, as stiff as necessary*.
7. **"Sticky tires are a free, isolated upgrade."** Higher `μ` transmits proportionally higher forces upstream into rubber bushings (alignment drift), wheel bearings, wet-sump oil pans (starvation), and higher corner-entry brake heat.
8. **"EV instant torque means no high-speed fade."** Above base speed, back-EMF forces field weakening (`T ∝ 1/ω`), while sustained high current drives quadratic `I²·R` heating until BMS/inverter derating cuts power.
9. **"A stiffer, non-deforming car is safer."** Zero deformation drives impact duration `Δt → 0`, spiking deceleration (`a = Δv/Δt`) to lethal organ-shear levels. Only the *occupant cell* must stay rigid while crumple zones sacrifice progressively.
10. **"Torque-vectoring software overcomes bad tires or ice."** Control algorithms allocate force inside `(μ · F_z)²`; when `μ → 0` on ice or hydroplaning water, software cannot create traction.

### Assistant Imitation Patterns (Before / After)

#### Pattern 1: Stopping Distance vs. Brake Fade Audit
- **Naive:** *"Upgrading to 6-piston calipers and 380 mm slotted rotors will significantly shorten your 60–0 mph emergency stopping distance on the street."*
- **Canon-Disciplined (`B-PHY`):** *"On a single cold 60–0 mph emergency stop, a big brake kit rarely shortens stopping distance—if OEM brakes already engage ABS, the tire contact patch (`μ · F_z`) is the binding limit. To shorten a single stop, upgrade **tires** (compound matching ambient temperature). Upgrade **rotor thermal mass and pad temperature range** when facing repeated high-energy stops (track days or mountain towing) where rotor temperature rise `ΔT = (E_bi · p) / (m_disc · C_p)` triggers pad outgassing or brake-fluid boiling."*

#### Pattern 2: Highway EV Speed & Winter Range Check
- **Naive:** *"Driving 80 mph instead of 60 mph is only 33% faster, so it should only cost about 20–30% more energy."*
- **Canon-Disciplined (`B-PHY`):** *"Aerodynamic drag power scales with the **cube of velocity** (`P_d = 0.5 · ρ · C_d · A · v³`). Raising speed by 1.33× from 60 to 80 mph increases aerodynamic power demand by `1.33³ ≈ 2.37×` (and energy per mile by `1.33² ≈ 1.78×` on the aero component alone). Combine that quadratic force rise with higher winter air density `ρ` and cabin heating power, and highway range routinely drops 35–50% below laboratory EPA/WLTP ratings."*

---

## 11. RAG-Ready Operational Artifact (`B-PHY`)

### Physical Limit & Scaling-Law Audit Record (`B-PHY`)

```yaml
artifact_id: B-PHY
owning_report: Report B (Automotive Systems Physics)
purpose: Enforce conservation laws, power-law scaling, unit consistency, and friction/thermal limit states before accepting automotive claims.
fields:
  governing_mechanism: <energy conversion | viscoelastic shear | heat rejection | closed torsion | control loop>
  active_scaling_law: <v² (KE/drag force) | v³ (drag power) | F_z^α (tire load) | I²·R (Joule) | A_m² (closed torsion)>
  binding_limit_state: <Friction_Circle | Thermal_Capacity | Rollover_SSF | Structural_Yield | Control_Bandwidth>
  unit_and_sign_check: <verify consistent SI units (a in m/s² vs g; T in K for radiation/sound)>
  upstream_cascade: <downstream or upstream component stressed if this limit is raised>
```

| Field | Required Content / Check | Operational Purpose |
|---|---|---|
| `governing_mechanism` | Energy conversion, viscoelastic shear, heat rejection, torsion, or control loop | Prevents component-level folklore |
| `active_scaling_law` | `v²` (KE/drag force) \| `v³` (drag power) \| `F_z^α` (tire load) \| `I²·R` (Joule) \| `A_m²` (closed torsion) | Blocks false linear extrapolations |
| `binding_limit_state` | `Friction_Circle` \| `Thermal_Capacity` \| `Rollover_SSF` \| `Structural_Yield` \| `Control_Bandwidth` | Identifies what actually saturates first |
| `unit_and_sign_check` | Verify consistent SI units (`a` in m/s² vs. g; `T` in K for radiation/sound) | Eliminates factor-of-`g` and unit bugs |
| `upstream_cascade` | Downstream or upstream component stressed if limit is raised | Exposes hidden cost of isolated upgrades |

---

## 12. Boundary Discipline, Continuity, and Source Conflict Map

### Canon Handoff Rules (4-Volume Alignment)
- **[Report C](./c-automotive-systems-architecture.md) (Vol. 1):** Converts Bredt-Batho closed sections, CG height, wheelbase, and cooling area into frozen platform hardpoints and interface contracts.
- **Reports E–G (Vol. 2):** Apply `Q_dot = h·A·ΔT` and `I²·R` to propulsion (**E**), tire friction circles and load-transfer distribution to chassis dynamics (**F**), and crash-pulse work-energy plus vibration transmissibility to body/cabin ergonomics (**G**).
- **[Report M](./m-automotive-performance-motorsport-and-modification-systems.md) (Vol. 3) & Reports N–O (Vol. 4):** Bound performance tuning against thermal equilibrium and fatigue (**M**), ground fault isolation in physical measurement (**N**), and translate physical thresholds into field verification gates (**O**).

### Source Conflict Map
- **Steady-State Classical Models vs. Transient Multi-Body Simulation:** Simplified bicycle and steady-state load-transfer equations isolate governing physics cleanly (`h/t`, `h/L`), whereas real chassis exhibit nonlinear bushing compliance (Payne effect), tire transient relaxation length, and aerodynamic pitch sensitivity. **Integration:** Use classical equations to bound claims and detect impossibilities first; escalate to K&C / Pacejka / CFD data for fine calibration.
- **Peak Lab Metrics vs. Continuous Thermal Equilibrium:** Single-pull dyno figures or peak 10%–30% SOC fast-charge rates reflect transient thermal capacitance, not sustained heat rejection. **Integration:** Always ask whether a cited rating is a transient peak or a continuous steady-state equilibrium.

---

## 13. Doctrine Capsule

1. Reason **mechanism-first**, never component-first: ask where force, energy, heat, and slip actually flow.
2. Respect **power-law scaling**: kinetic energy and drag force scale with `v²`; drag power scales with `v³`; Joule heat scales with `I²·R`.
3. Keep units consistent: `ΔW_x = (m · a_x · h) / L` (`a_x` in m/s²); never double-divide by `g`.
4. Never violate the **Friction Circle** (`F_x² + F_y² <= (μ · F_z)²`): software distributes traction, it cannot create it.
5. Distinguish **total lateral load transfer** (fixed by `h/t`, `W`, `a_y`) from **front-to-rear transfer distribution** (tuned by springs and anti-roll bars).
6. Separate **single-stop tire grip** from **repeated-stop rotor thermal capacity** (`p ≈ 0.98` into cast-iron discs).
7. Treat **waste heat** (`Q_dot = h · A · ΔT`) as the final governor of sustained ICE, EV, braking, and towing capability.
8. Audit **cross-sectional geometry** (closed-section Bredt-Batho shear flow `∝ A_m²`) before prescribing exotic materials.

---

## 14. What Report B Gives the Canon

Report B supplies the **Physical Backbone**: consistent primitives, exact power-law scaling equations, tire viscoelasticity, load-transfer physics, braking and battery thermodynamics, structural torsion mechanics, and the `B-PHY` audit hook. With physical law locked in place, **[Report C](./c-automotive-systems-architecture.md)** next maps how those laws harden into **platform hardpoints, spatial packaging, and subsystem interface contracts**.

---

## 15. Primary Anchor Bibliography

- Gillespie, T. D. (2021). *Fundamentals of Vehicle Dynamics* (Rev. ed.). SAE International.
- Milliken, W. F., & Milliken, D. L. (1995). *Race Car Vehicle Dynamics*. SAE International.
- Pacejka, H. B. (2012). *Tire and Vehicle Dynamics* (3rd ed.). Butterworth-Heinemann.
- Heywood, J. B. (2018). *Internal Combustion Engine Fundamentals* (2nd ed.). McGraw-Hill.
- Limpert, R. (2011). *Brake Design and Safety* (3rd ed.). SAE International.
- Bernardi, D., Pawlikowski, E., & Newman, J. (1985). "A General Energy Balance for Battery Systems." *Journal of the Electrochemical Society*, 132(1), 5–12.
- Hucho, W.-H. (Ed.) (1998). *Aerodynamics of Road Vehicles* (4th ed.). SAE International.
- Megson, T. H. G. (2022). *Aircraft Structures for Engineering Students* (7th ed., Bredt-Batho thin-walled closed-section torsion). Butterworth-Heinemann.
- Mohamed, Z., & Wang, X. (2015). "A Study of Tyre Cavity Resonance and Noise Reduction Using Inner Trim." *Mechanical Systems and Signal Processing*, 50–51, 498–509.
- Bosch (2022). *Bosch Automotive Handbook* (11th ed.). Wiley.
