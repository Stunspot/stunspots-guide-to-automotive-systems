---
type: Reference
title: "F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel"
description: "This report continues Volume 2 of Stunspot's Guide to Automotive Systems (Report F) by grounding handling, ride comfort, steering feel, and braking performance in classical mechanics, viscoelastic polymer physics, suspension elast."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - chassis
  - vehicle
  - dynamics
  - f-dyn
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
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report F (9 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "F"
x-cd-artifact-id: "F-DYN"
x-cd-volume: "Volume 2. E-J — Automotive Systems Operating Domains: Where the Real Work Happens"
---
# F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel

## 1. Abstract

This report continues **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report F**) by grounding handling, ride comfort, steering feel, and braking performance in classical mechanics, viscoelastic polymer physics, suspension elastokinematics, and closed-loop control bandwidth. Moving from abstract "sporty" or "planted" adjectives to tire contact-patch truth, Report F pairs load-transfer scaling and Bredt-Batho structural torsion with Pacejka's Magic Formula, Milliken & Milliken's empirical tire load sensitivity, the Weissach Axle and Mazda DTSS passive rear-steer kinematics, Olley's Flat Ride frequency splitting, digressive damper valving, ISO 13674-1 on-center steering metrics, brake rotor heat-partition thermodynamics, and Brake-by-Wire haptic emulation—codified in the reusable `F-DYN` Diagnostic Record.

---

## 2. Inherited Foundations and Socio-Technical Chassis Tensions

**Inherited from Volume 1 & [Report E](./e-automotive-propulsion-systems.md) (`A-RML`, `A-DCV`, `B-PHY`, `C-ARC`, `E-PWR`):** Every acceleration, steering, or braking command terminates at four palm-sized viscoelastic tire contact patches inside a vehicle simultaneously acting as a Safety Envelope, Financed Asset, and Repair Object.

- **Mega-Casting vs. Field Repairability:** Consolidating dozens of stamped steel rear-body parts into a single high-pressure die-cast aluminum mega-casting cuts factory cycle time and mass, but low-ductility cast sections can crack under moderate impacts (e.g., ~25 km/h), escalating once-routine sectioning repairs into structural replacements or insurance total losses.
- **Sensor-Dense Crush Zones:** Mounting ADAS radars and cameras in bumper covers and mirrors satisfies Euro NCAP / UNECE GSR2 safety mandates while turning low-speed (~15 km/h) bumper contacts into multi-thousand-dollar replacements plus digital calibrations (CCC collision data shows multi-calibration claims rarely stay under $2,000).
- **Regional Chassis Calibration Profiles:**

| Region | Road & Infrastructure Profile | Regulatory / Market Driver | Typical Chassis Calibration |
|---|---|---|---|
| **North America** | Mixed local pavement, wide straight highways | FMVSS, towing/payload, cabin size | Longer wheel travel, softer low-speed damping, anti-dive/squat control |
| **Europe** | Narrow urban streets, high-speed motorways | UNECE type-approval, Euro NCAP | High BIW torsional stiffness (`k_t >= 25,000 N·m/deg`), taut low-speed damping |
| **China** | Mega-city congestion + modern expressways | NEV mandates, rear-seat executive comfort | Long wheelbases, `1.0–1.2 Hz` ride frequency, high subframe bushing isolation |
| **India** | High pavement variance, severe potholes, monsoon | BS6, Bharat-NCAP, high payloads | Tall tire sidewalls, reinforced links, elevated ground clearance & sealing |

---

## 3. Chassis Physics Primitives and Scaling Laws

```text
                       CG Height (h)
                             o
                            / \
   Deceleration (a_x)      /   \         Deceleration (a_x)
   <----------------------/     \---------------------->
   F_z,front increases    /  L  \        F_z,rear decreases
   by +ΔW_x              +-------+       by -ΔW_x
                     |<--Wheelbase L-->|
```

### Core Dynamic Primitives
- **Mass (`m`):** Resists acceleration, scales braking kinetic energy (`ΔE_k = 0.5 · m · (v_1² − v_2²)`), sets static normal load (`F_z = m · g`), and lowers ride frequency (`f_r ∝ 1/√m`).
- **Moments of Inertia (`I_xx`, `I_yy`, `I_zz`):** Rotational resistance about roll, pitch, and yaw axes; governed by how far mass sits from the CG (`m · r²`).
- **Contact-Patch Forces (`F_x`, `F_y`, `F_z`) & Moments (`M_x`, `M_y`, `M_z`):** Longitudinal, lateral, and normal forces; overturning, rolling-resistance, and self-aligning moments.
- **Stiffness (`k`) & Damping (`c`):** Elastic deformation resistance (BIW `k_t`, spring `K_s`, wheel rate `K_w`) and velocity-dependent kinetic energy dissipation (`F_d = c · z_dot`).
- **Control Bandwidth (`f_ctrl`):** Frequency ceiling (Hz) at which ABS/ESC/torque-vectoring loops sense, compute, and modulate wheel forces before tire slip outruns stability.

### Governing Non-Linear Scaling Laws (Power-Law, Not Linear)
1. **Kinetic Energy (Quadratic in `v`):** `E_k = 0.5 · m · v²`. Doubling speed from 60 to 120 km/h quadruples brake heat rejection and crash energy absorption.
2. **Steady-State Longitudinal Load Transfer:**
   `ΔW_x = (W · (a_x / g) · h) / L`  *(equivalently `m · a_x · h / L`, where `a_x` is in `m/s²` and `a_x / g` is acceleration in `g`)*
   Stiffer springs or dampers alter pitch angle and transient transfer rate—never steady-state `ΔW_x`.
3. **Steady-State Lateral Load Transfer (`ΔW_y,total`) vs. Distribution (TLLTD):**
   `ΔW_y,total = (W · (a_y / g) · h) / t`  *(equivalently `m · a_y · h / t`)*
   Total lateral load transfer across the vehicle is fixed purely by weight, `a_y`, CG height `h`, and track `t`. **Crucially, however, front-to-rear Total Lateral Load Transfer Distribution (TLLTD)** *is* directly controlled by front vs. rear roll stiffness (springs, anti-roll bars, and roll-center heights). Increasing front ARB stiffness shifts a larger share of `ΔW_y,total` onto the front axle; via tire load sensitivity, that reduces front total grip and induces predictable **understeer**.
4. **Structural Torsion — Open vs. Closed Sections:**
   - Open channel (warps freely): `K_open ≈ Σ (b · t³) / 3`
   - Closed box (Bredt-Batho circulating shear flow): `K_closed = (4 · A_m²) / ∮ (ds / t)`
   Because `K_closed` scales with the square of enclosed area (`A_m²`), a closed box tube achieves orders-of-magnitude higher torsional stiffness per kilogram than an open C-channel.

---

## 4. Tire and Contact-Patch Physics

### Viscoelastic Friction: Adhesion, Hysteresis, and Slip
Pneumatic tires do not obey constant Coulomb friction (`F = μN`). They generate shear via:
- **Adhesion:** Intermolecular bonding between tread elastomer and clean dry road micro-texture (sharply degraded by water, dust, or ice).
- **Hysteresis:** Asymmetric viscoelastic energy loss as rubber deforms over road aggregate peaks and rebounds more slowly—generating net shear force even on wet micro-roughness.

Generating force requires contact-patch slip: `V_sx = V_x − r_w · Ω`, with longitudinal slip ratio `κ = −V_sx / |V_x|` (`κ = 0` free rolling; `κ = −1` locked wheel).

### Pacejka's Magic Formula (Core Structure)
Multi-body chassis simulators represent non-linear longitudinal (`F_x`), lateral (`F_y`), and aligning (`M_z`) tire curves via Pacejka's semi-empirical **Magic Formula**:

```text
Y(X) = D · sin( C · arctan( B·X − E · (B·X − arctan(B·X)) ) ) + S_V
where X = x + S_H   (x = slip ratio κ or slip angle α)
```

- **`D` (Peak factor):** Peak force magnitude (depends on `F_z` and camber `γ`).
- **`C` (Shape factor):** Governs curve shape and fall-off past peak (~`1.3` lateral, ~`1.65` longitudinal).
- **`B` (Stiffness factor):** Sets initial slope; the product **`B · C · D`** equals exact **slip stiffness** or **cornering stiffness (`C_α`)** at zero slip.
- **`E` (Curvature factor):** Controls curvature around the peak and post-peak drop-off (`E <= 1`).
- **`S_H`, `S_V` (Horizontal / Vertical shifts):** Capture ply-steer, conicity, and camber-induced offsets at zero slip.

### Empirical Tire Load Sensitivity (Milliken & Milliken, Fig. 2.9)
As vertical load `F_z` increases, peak friction coefficient `μ_max = F_y / F_z` **decreases** sub-linearly:

| Normal Load `F_z` (lbf) | Normal Load `F_z` (N) | Peak Grip `μ_max` (`F_y / F_z`) | Slip Angle at Peak `α` | Peak Lateral Force `F_y` (N) |
|---|---|---|---|---|
| **900** | 4,003 | 1.10 | 5.6° | 4,403 |
| **1,350** | 6,005 | 1.08 | 6.0° | 6,485 |
| **1,800** | 8,007 | 0.97 | 6.7° | 7,767 |

Doubling vertical load (`+100%`) raises peak lateral grip by only **`+76.4%`** (and demands a wider slip angle). Consequently, shifting lateral load unevenly across an axle *always* lowers that axle's combined peak grip—the physical foundation of ARB balance tuning.

### Self-Aligning Torque, Pneumatic Trail, and Camber Thrust
- **Steering Torque Equation:** `M_steering = (t_m + t_p) · cos(θ_caster) · F_y`, combining geometric **mechanical trail (`t_m`)** from caster with viscoelastic **pneumatic trail (`t_p`)** (the distance behind wheel center where `F_y` acts).

```text
Force / Torque ^                 ___________ Peak F_y (~6°–10°)
               |                /           \
               |   _--_        /             \
               |  /    \      /               \
               | /      \    /                 \
               |/  M_z   \  /                   \
               +----------\/---------------------\---> Slip Angle α (deg)
               0    2–4°   6°                    10°
   Note: Self-aligning torque (M_z = F_y · t_p) peaks early (~2°–4°) and falls
   toward zero as sliding spreads forward and t_p collapses before peak F_y.
```

That early drop in steering resistance gives the driver an unmistakable tactile warning *before* front-tire breakaway.
- **Camber Thrust:** For small lean angles, `F_camber ≈ C_γ · γ` (acting toward the lean direction). Wide radial tires exhibit lower camber stiffness than bias-ply designs and diminish rapidly above ~`5°`.

### Polymer Chemistry, Glass Transition (`T_g`), and EV Tire Wear
- **Glass Transition Physics:** An elastomer's **glass transition temperature (`T_g`)** is the molecular threshold where polymer chains freeze from flexible rubber into brittle glass.
  - **Summer Performance (high-styrene SBR):** Actual polymer `T_g` sits around **`-25 °C` to `-15 °C`**, meaning the rubber begins stiffening sharply well above `T_g`—making **`+7 °C (45 °F)`** the practical operational grip threshold below which hysteresis drops rapidly and near/below freezing risks compound cracking.
  - **Winter Tires (high-cis-butadiene, pure `T_g ≈ -110 °C`, high-dispersion silica + resins):** Retain flexible tread compliance well below freezing on snow and ice.
  - **All-Season Tires:** Blended compromise whose compounds harden progressively below roughly `-5 °C (23 °F)`, falling short of dedicated winter or 3PMSF all-weather compounds.
- **EV Tire Wear Mechanics (20–30% faster typical tread wear):**
  1. **Higher Static Mass:** Battery mass elevates vertical load and cornering shear stress across every maneuver.
  2. **Instant 0-RPM Motor Torque:** Rapid torque step-inputs induce continuous high-frequency tread micro-slipping even without audible wheelspin.
  3. **Regenerative Axle-Bias Concentration:** Regardless of whether braking is hydraulic or regenerative, the **tires always transmit 100% of total vehicle deceleration force to the road**. What changes in EVs is *distribution*: while 4-wheel hydraulic braking shares deceleration ~70/30 across all four tires, single-motor EVs concentrate routine regenerative braking shear entirely onto **one driven axle's two tires**, accelerating wear on that axle unless dual-motor torque sharing or regular rotation is used.

---

## 5. Suspension Kinematics, Elastokinematics, Springs, and Dampers

### Kinematics, Compliance, and the Payne Effect
- **Kinematics:** Geometric wheel travel path (camber gain, track scrub, roll-center height).
- **Compliance & Payne Effect:** Carbon-black/silica-filled elastomer bushings soften as dynamic strain amplitude rises—staying stiff for small NVH inputs while deflecting noticeably under high-G cornering or braking, altering live toe and camber.

### Passive Rear-Steer Case Studies
- **Porsche Weissach Axle (928):** Semi-trailing arms normally deflect into **toe-out** under lift-off/braking deceleration, triggering snap lift-off oversteer. Replacing the forward inner bushing with a short pivoting track link forces rearward braking pull to draw the hub's leading edge inboard—generating **`1°–2°` of stabilizing toe-in** within `~0.2 s`.

```text
Conventional Semi-Trailing Arm              Weissach Axle (Porsche 928)
         Chassis                                     Chassis
        /       \                                   /       \
  Bushing A   Bushing B                       Bushing A   Pivoting Link (C)
        \       /                                   \       /
        [Hub Apex]                                  [Hub Apex]
            |                                           |
  Braking/Lift-off pulls hub                 Braking/Lift-off rotates Link C,
  OUTWARD -> TOE-OUT (Oversteer)             pulling hub INWARD -> TOE-IN (Stable)
```

- **Mazda DTSS (FC RX-7):** Asymmetric triaxial hub bushings allow slight **toe-out** below `~0.5 g` (agile turn-in), then bottom out against an internal stop above `~0.5 g`, pivoting force onto a stiffer forward bushing that drives stabilizing **toe-in** at high cornering loads.

### Ride Frequency (`f_r`), Motion Ratio, and Olley's Flat Ride
- **Natural Frequency:** `f_r = (1 / (2·π)) · √(K_w / m_sm)` where wheel rate `K_w = K_s · MR²` and Motion Ratio `MR = Δx_spring / Δx_wheel`.
- **Segment Ride-Frequency Targets:**
  - **Luxury / Soft Passenger Cars:** `1.0 – 1.2 Hz` *(Note: `< 0.8 Hz` induces severe vestibular motion sickness and requires impractical static suspension travel.)*
  - **Standard Passenger Cars:** `1.2 – 1.5 Hz`
  - **Performance Sports Cars:** `1.5 – 2.0 Hz`
  - **Low-Downforce Track / Race Cars:** `2.0 – 2.5 Hz`
  - **High-Downforce Aero Race Cars / F1:** `3.5 – 5.0+ Hz` (platform stability under aero load)
- **Flat Ride Frequency Split (Maurice Olley):** Front wheels hit a bump ahead of rear wheels by `Δt = L / V_x`. Setting **`f_rear ≈ (1.10 to 1.20) · f_front`** lets the faster-oscillating rear catch up in phase with the front, converting fatiguing pitch rocking into comfortable in-phase vertical heave.

### Damper Velocity Regimes and Shock Dyno Mechanics
- **Low-Speed (`0–50.8 mm/s` / `0–2 in/s`):** Controlled by bleed orifices; governs roll, pitch, dive, squat, and steering turn-in feel.
- **Mid-Speed (`50.8–203.2 mm/s` / `2–8 in/s`):** Transition knee from bleed ports to main shim stack.
- **High-Speed (`> 203.2 mm/s` / `> 8 in/s`):** Flexing shim stack blows off pressure over sharp bumps/curbs. **Digressive compression valving** delivers steep low-speed body control and flat high-speed compliance so tires stay planted over expansion joints.
- **Crank Shock Dyno Worked Numbers (`120 RPM`, `r = 40 mm = 0.04 m`):**
  - `ω = (120 / 60) · 2π = 12.57 rad/s`
  - Peak midpoint piston speed: `V_max = ω · r = 0.503 m/s` (`503 mm/s`)
  - Peak sinusoidal acceleration (at stroke reversals): `a_max = ω² · r = 6.32 m/s²`
  - Average acceleration over quarter-cycle (`Δt = 0.125 s`): `a_avg = V_max / 0.125 = 4.02 m/s²`
  - Force-Velocity plots expose **hysteresis** (fluid compressibility/compliance) and **cavitation** (vapor-bubble damping collapse when internal pressure falls below vapor pressure).

---

## 6. Steering Geometry, On-Center Feel, and Braking Thermodynamics

### Ackermann Geometry & ISO 13674-1 On-Center Handling
- **Ackermann Relation:** `cot(δ_o) − cot(δ_i) = w / L`. True Ackermann prevents low-speed tire scrub; track cars often run parallel or **anti-Ackermann** so the heavily loaded outside tire reaches its higher optimal slip angle (`α`) under cornering load transfer.
- **ISO 13674-1 Weave Test (`100 km/h`, `0.2 Hz` sine wave targeting `2 m/s² ≈ 0.2 g`):**
  1. **Abscissa Dead Band (Angle at `M_H = 0`):** Steering play before wheel movement (`> 5°` feels numb/wandering).
  2. **Ordinate Dead Band (Torque at `δ_H = 0`):** Reversal friction (`sticky` center resisting micro-corrections).
  3. **On-Center Stiffness (`dM_H / dδ_H`):** Road-feel slope driven by pneumatic trail `t_p` and rack torsional stiffness.
- **EPS Layouts & Stability:** **Column-Assist (CEPS)** is compact/low-cost with column-joint compliance; **Pinion-Assist (PEPS)** isolates column play; **Rack-Assist (REPS)** uses belt + ball-screw parallel to the rack for high force and direct feel. EPS **stability compensators** apply phase-lead and active damping to prevent servo oscillation—over-damped calibrations erase high-frequency road texture.

### Braking Thermodynamics and Brake-by-Wire
- **Single-Stop Rotor Temperature Rise:** `ΔT = (E_b,i · p) / (m_disc · C_p)` (cast iron `C_p ≈ 460 J/(kg·K)`).
- **Heat Partition Coefficient (`p`):** Using thermal effusivity `ξ = √(k · ρ · C_p)`, `p = (ξ_disc · S_disc) / (ξ_disc · S_disc + ξ_pad · S_pad)`. For standard pads on cast-iron rotors, **`p ≈ 0.98`** (98% of heat goes into the rotor, making rotor thermal mass decisive).
- **Continuous Cooling Balance:** Subtract convective heat loss (`Q_dot_conv`, speed-dependent Nusselt airflow) and radiative loss (`Q_dot_rad = σ · ε · A_disc · (T_disc⁴ − T_amb⁴)`).
- **Two Thermal Failure Modes:**
  1. **Pad Fade (firm pedal, no deceleration):** Interface exceeds `~350–400 °C` (street organic/semi-metallic) or `> 650 °C` (carbon-ceramic); resin pyrolysis forms a friction-destroying gas boundary layer.
  2. **Fluid Boiling (spongy pedal sinking to floor):** Hygroscopic glycol-ether fluid absorbs moisture (e.g., DOT 4 dry `>= 230 °C` drops toward wet `>= 155 °C` at ~3.7% water), boiling into compressible vapor inside the caliper.
- **Brake-by-Wire (BBW) & Two-Layer MPC:** Decoupling pedal from calipers creates a **Haptic Gap** (driver can no longer directly feel fade or boiling). Passive spring/elastomer or active electromagnetic **pedal emulators** reconstruct resistance and inject synthetic fade alerts. An outer-loop Economic MPC (`5–10 s` horizon) maximizes regen; an inner-loop Tracking MPC (`100 Hz`) blends hydraulic fill; slip detection cuts regen in **`< 10 ms`** to hand off to `~50 Hz` hydraulic ABS/ESC.

---

## 7. Upstream Cascade, Diagnostic Matrix & Assistant Imitation Patterns

### The Upstream Performance Cascade
Bolting ultra-high-grip tires (`μ = 1.25` vs. OEM `0.85`) onto an unmodified street chassis can *degrade* stability: higher `F_y` triggers Payne-Effect bushing softening (`~4–5 mm` deflection) → dynamic rear **toe-out** (`~1°+`) → unexpected mid-corner oversteer combined with abrupt pneumatic-trail drop-off (`M_z -> 0`).

### Dynamic Diagnostic Matrix

| Driver Symptom | Operating Context | Physical Root Cause | Verification Protocol |
|---|---|---|---|
| **Dead on-center; highway drift** | `100 km/h`, inputs `< 3°` | Abscissa dead band `> 5°`; rack/column friction | ISO 13674-1 weave plot (`M_H` vs `δ_H`); inspect rack guide & U-joints |
| **Lift-off snap oversteer** | Mid-corner `> 0.6 g` lift/trail-brake | Rear bushing deflection causing dynamic toe-out | Inspect rear toe links/bushings; verify rear static toe-in & K&C compliance |
| **Crash-through / skittish over bumps** | Cornering over expansion joints | Excessive high-speed compression damping (`F_z -> 0`) | Shock dyno high-speed slope (`> 203 mm/s`); verify digressive shim valving |
| **Spongy pedal going to floor** | Repeated hard stops / mountain descent | Brake fluid boiling (compressible vapor in caliper) | Test fluid moisture (`> 3%` = flush); bleed calipers; upgrade wet boiling spec |
| **Rock-hard pedal, poor stopping** | Repeated high-energy track stops | Pad resin pyrolysis (pad fade, `μ` collapse) | Inspect glazed/cracked pads; check rotor thermal paint; upgrade pad temp band |
| **Inner-shoulder tire cord wear** | Heavy EV highway commuting | Excessive static negative camber + slight toe-out | Measure loaded static alignment; inspect inner control-arm bushings |

### Claims Translation & Assistant Imitation Patterns

| Marketing Claim | Engineering Translation | Governing Relation |
|---|---|---|
| **"Flat cornering like a go-kart"** | High roll stiffness cuts body roll angle while increasing load-transfer rate across axles. | `ΔW_y,total = W·(a_y/g)·h / t` + TLLTD |
| **"Software defies physics in the wet"** | Torque vectoring optimizes slip *inside* the friction circle; cannot create grip beyond `μ·F_z`. | `F_x² + F_y² <= (μ · F_z)²` |
| **"Big brakes shorten single-stop distance"** | Bigger rotors raise thermal fade capacity; tires govern any single ABS-capable stop. | `ΔT = (E_b,i · p) / (m_disc · C_p)` |
| **"Low-rolling-resistance tires equal sport grip"** | Lower bulk tread hysteresis cuts `F_rr = C_rr · F_z` at the expense of wet/peak hysteresis grip. | `F_rr = C_rr · F_z` vs. `μ_peak` |

#### Imitation Pattern: Diagnosing "My Brakes Faded — Should I Buy Drilled Rotors?"
- **Naive:** *"Yes, cross-drilled rotors cool faster and give shorter stopping distances."*
- **Canon (`F-DYN`):** *"First separate pedal symptoms: a **long, spongy pedal** means boiled hydraulic fluid (flush with fresh high-wet-boiling-point DOT 4/5.1), while a **firm pedal with weak deceleration** means pad fade (step up to a higher-temperature friction compound). Cross-drilled street iron rotors actually remove rotor thermal mass (`m_disc`, worsening single-stop `ΔT`) and create stress risers for thermal cracking; use blank/slotted high-mass vented rotors with proper cooling ducts."*

---

## 8. Compact RAG-Ready Artifact: `F-DYN` Chassis & Dynamics Diagnostic Record

```yaml
artifact_id: F-DYN
owning_report: Report F (Automotive Chassis and Vehicle Dynamics Systems)
purpose: Trace every ride, handling, steering, and braking question directly to tire contact-patch limits, load transfer, and thermal/compliance margins.
fields:
  symptom_or_goal: <observed dynamic behavior or modification objective>
  tire_envelope: <compound class vs ambient temp (+7C summer floor), wear bias, μ_peak vs F_z>
  load_transfer_balance: <total ΔW_x / ΔW_y geometry vs front/rear TLLTD roll-stiffness split>
  kc_and_damping: <bushing Payne-effect compliance, passive toe steer, f_r & flat-ride split, low/high-speed valving>
  steering_and_braking: <ISO 13674-1 dead band, pneumatic trail, pad fade vs fluid boil, BBW/ABS handoff>
  upstream_cascade_check: <which upstream link/bushing/thermal component becomes the new bottleneck?>
```

---

## 9. Boundary Discipline, Source Tradeoffs & Doctrine Capsule

- **Boundary Discipline:** Report F governs tires, suspension K&C, steering feel, and braking mechanics. Cabin/ergonomics/ADAS sightlines belong to **[Report G](./g-automotive-body-cabin-and-human-interface-systems.md)**, electrical fault diagnostics to **[Report H](./h-automotive-electrical-electronic-and-software-systems.md)**, motorsport modification margins to **[Report M](./m-automotive-performance-motorsport-and-modification-systems.md)**, and structured shop verification to **[Report N](./n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** Separate **subjective road-test adjectives** from **objective instrumented baselines** (Milliken/Pacejka tire data, K&C rig compliance, shock-dyno F-V curves, ISO 13674-1 weave hysteresis). Never accept marketing claims that contradict friction-circle or rotor-mass conservation.

> **Doctrine Capsule (`F-DYN`):** *Every chassis judgment starts and ends at the tire contact patch. Total load transfer is geometry; front-to-rear balance is roll stiffness; stopping once is tire adhesion; stopping ten times is rotor thermal mass, pad chemistry, and dry brake fluid.*

---

## 10. What Report F Gives the Canon

- **To [Report G](./g-automotive-body-cabin-and-human-interface-systems.md) (`G-HMI`):** Vibration transmission inputs (`f_r`, damper blow-off), EPS/BBW haptic feedback channels, and tire acoustic cues.
- **To [Report K](./k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`):** ABS/ESC control bandwidths and ADAS crush-zone fragility.
- **To [Report L](./l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`):** EV mass/torque/regen-bias mechanics behind elevated tire wear and non-exhaust PM emissions.
- **To [Report M](./m-automotive-performance-motorsport-and-modification-systems.md) (`M-BLD`):** Upstream bushing compliance cascades, anti-Ackermann geometry, rotor heat partition, and ride-frequency aero targets.
- **To Reports N & O (`N-DFM`, Unified Execution):** Field symptom-to-physics triage for steering wander, snap oversteer, brake fade vs. fluid boil, and EV inner-edge tire wear.

---

## 11. Primary Anchor Bibliography

- Milliken, W. F., & Milliken, D. L. (1995). *Race Car Vehicle Dynamics*. SAE International.
- Gillespie, T. D. (2021). *Fundamentals of Vehicle Dynamics* (Rev. ed.). SAE International.
- Pacejka, H. B. (2012). *Tire and Vehicle Dynamics* (3rd ed.). Butterworth-Heinemann.
- Wong, J. Y. (2022). *Theory of Ground Vehicles* (5th ed.). Wiley.
- Limpert, R. (2011). *Brake Design and Safety* (3rd ed.). SAE International.
- ISO 13674-1:2010 / 2023. *Road vehicles — Test method for the quantification of on-centre handling — Part 1: Weave test*. International Organization for Standardization.
- Robert Bosch GmbH. (2022). *Bosch Automotive Handbook* (11th ed.). Wiley.
- Dixon, J. C. (2007). *The Shock Absorber Handbook* (2nd ed.). Wiley.
- CCC Intelligent Solutions. (2024–2025). *Crash Course Annual Report* (ADAS sensor replacement and calibration severity trends).
