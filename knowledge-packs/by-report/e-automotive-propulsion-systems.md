---
type: Reference
title: "E. Automotive Propulsion Systems - Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic"
description: "This report opens Volume 2 of Stunspot's Guide to Automotive Systems (Report E) by reframing automotive propulsion as a coupled five-path energy-conversion chain (Energy, Torque, Heat, Control, and Failure)."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - propulsion
  - internal
  - combustion
  - e-pwr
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
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report E (10 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "E"
x-cd-artifact-id: "E-PWR"
x-cd-volume: "Volume 2. E-J — Automotive Systems Operating Domains: Where the Real Work Happens"
---
# E. Automotive Propulsion Systems - Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic

## 1. Abstract

This report opens **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report E**) by reframing automotive propulsion as a coupled **five-path energy-conversion chain** (Energy, Torque, Heat, Control, and Failure). Moving past brochure horsepower and simplistic "ICE vs. EV" tribalism, Report E establishes the propulsion primitive set; dissects spark-ignition, compression-ignition, rotary, forced-induction, hybrid (P0–P4 and series/parallel/power-split), battery-electric (SiC vs. IGBT, PMSM vs. WRSM, multi-loop BTMS), and PEM fuel-cell architectures; maps drivetrain parasitic losses, blended braking arbitration, and Class B high-voltage safety (ISO 6469-3 / UNECE R100); translates marketing slogans into governing equations; and packages operational analysis into the reusable `E-PWR` Energy-Conversion Record.

---

## 2. Inherited Foundations and the Five-Path Propulsion Thesis

**Inherited from Volume 1 (`A-RML`, `A-DCV`, `B-PHY`, `C-ARC`, `D-EVO`):** Propulsion hardware lives inside a multi-role physical vehicle governed by thermodynamic limits, frozen platform packaging hardpoints, and era-specific emissions/fuel regulations.

**Governing Thesis:** *A powertrain is not an engine or motor; it is an energy-conversion chain linking a stored energy carrier to tire contact-patch force across five inseparable pathways:*

```text
+--------------------+
|   Energy Carrier   |  (Gasoline, Diesel, H2, Lithium-Ion Cell Chemistry)
+---------+----------+
          |  Path 1: Energy Path (Density, Chemistry, Conversion Efficiency)
          v
+--------------------+
| Conversion Device  |  (ICE, Rotary, PEM Fuel Cell, Traction Motor)
+---------+----------+
          |  Path 2: Torque Path (Coupling, Gearbox, Differential, Half-Shafts)
          v
+--------------------+
|  Drivetrain / Gear |  (Manual, Planetary Auto, CVT, DCT, EV Reduction)
+---------+----------+
          |  Path 3: Heat Path (Coolant Loops, Oil Film, Chiller, Thermal Rejection)
          v
+--------------------+
|  Cooling & Fluids  |  (Radiators, Oil Coolers, Heat Pump, BTMS Valves)
+---------+----------+
          |  Path 4: Control Path (ECU/BMS/Inverter Arbitration & Feedback)
          v
+--------------------+
|  ECU & Actuators   |  (Injection, Spark, VVT, SiC/IGBT Gate Drivers, CAN-FD)
+---------+----------+
          |  Path 5: Failure Path (Thermal Saturation, Wear, Chemical Decay, DTCs)
          v
+--------------------+
|  Degradation Mode  |  (LSPI, DPF/SCR Fouling, Cell Fade, Isolation Faults)
+--------------------+
```

Adopt a **mechanism-first lens**:
- An **ICE** is simultaneously an air pump, heat engine, pressure vessel, chemical emissions reactor, and lubrication-dependent friction machine.
- A **turbocharger** is not a bolt-on horsepower button; it is an exhaust-enthalpy recovery and charge-densification strategy.
- A **hybrid** is a load-shaping and energy-recovery network designed to confine a combustion engine inside its narrow BSFC efficiency island.
- A **BEV** is a high-voltage electrochemical, semiconductor-switching, electromagnetic, and low-temperature thermal-management system.

---

## 3. The Propulsion Primitive Set

Colloquial power claims must be converted into standardized physical primitives with consistent units and dimensions:

| Primitive Term | Formula / Unit | Dimension | Operational Consequence |
|---|---|---|---|
| **Energy Carrier** | Gasoline, diesel, H2, Li-ion | Physical medium | Fixes refueling speed, tank/pack mass, and downstream conversion hardware. |
| **Energy Density** | Wh/kg or MJ/L | `[L²·T⁻²]` or `[M·L⁻¹·T⁻²]` | Governs mass and volume penalty for target range (liquid fuel ~12,000 Wh/kg vs. Li-ion pack ~150–200 Wh/kg). |
| **Power Density** | W/kg or W/L | `[L²·T⁻³]` or `[M·L⁻¹·T⁻³]` | Sets hardware packaging size for peak output. |
| **Thermal Efficiency (`η_th`)** | `η_th = W_ind / Q_in` | Dimensionless | Fraction of input fuel heat converted into indicated cylinder work; sets base waste heat load. |
| **Mechanical Efficiency (`η_m`)** | `η_m = BMEP / IMEP` | Dimensionless | Ratio of shaft output to indicated work; captures friction, pumping, and accessory losses. |
| **Brake Thermal Efficiency (`η_b`)** | `η_b = η_th · η_m` | Dimensionless | Net shaft efficiency (~35–42% modern SI/hybrid; ~42–46% heavy CI). |
| **BSFC** | `g / (kW·h)` | `[L⁻²·T²]` | Fuel mass consumed per unit brake work (mass cancels: inverse of specific energy `[L²·T⁻²]`); lowest in mid-high load, low-mid RPM "efficiency island." |
| **Air-Fuel Ratio (AFR) & Lambda (`λ`)** | `λ = AFR_actual / AFR_stoich` | Dimensionless | Gasoline stoich ~14.7:1 (`λ = 1.0`). Lean (`λ > 1`) elevates NOx; rich (`λ < 1`) cools combustion but creates CO/soot. |
| **Compression / Expansion Ratio (`r_c`, `r_e`)** | `(V_d + V_c) / V_c` | Dimensionless | Higher `r_c` raises efficiency but narrows SI knock margin; Atkinson/Miller uses `r_e > r_c` for extra expansion work. |
| **Volumetric Efficiency (`η_v`)** | `m_dot_air / (ρ_air · V_dot_disp)` | Dimensionless | Breathing effectiveness; limits naturally aspirated peak torque; forced induction drives `η_v > 1.0`. |
| **BMEP** | `BMEP = (P_b · n_R) / (V_d · N)` (Pa or bar) | `[M·L⁻¹·T⁻²]` | Displacement-normalized torque pressure (`n_R = 2` for 4-stroke, `N` in rev/s). Directly indicates cylinder structural stress. |
| **Mean Piston Speed (`v_p`)** | `v_p = 2 · L_stroke · N` (m/s, `N` in rev/s) | `[L·T⁻¹]` | Primary mechanical wear and inertial stress ceiling (`> 20 m/s` requires forged/race-grade reciprocating internals). |
| **Boost Pressure** | bar or kPa (gauge) | `[M·L⁻¹·T⁻²]` | Forced-induction intake pressure above ambient; raises charge density and combustion thermal load. |
| **Exhaust Enthalpy** | J/kg or kJ/s (`[L²·T⁻²]` or `[M·L²·T⁻³]`) | Specific energy / Power | Thermal + kinetic exhaust stream energy harvested by a turbocharger turbine. |
| **Intercooling (`ΔT`)** | `K` or `°C` | `[Θ]` | Charge-air temperature drop after compression; restores air density and knock margin. |
| **Fuel Injection Pressure** | bar or MPa | `[M·L⁻¹·T⁻²]` | Governs spray droplet size and vaporization speed (PFI 3–6 bar; GDI 200–500 bar; Diesel CR up to 2,500 bar). |
| **Catalyst Light-Off** | `~250–300 °C` | `[Θ]` | Minimum substrate temperature for efficient catalytic conversion; dominates cold-start emissions. |
| **Lubricant Viscosity & HTHS** | Kinematic: `mm²/s (cSt)`; HTHS: `mPa·s` | `[L²·T⁻¹]`; `[M·L⁻¹·T⁻¹]` | Kinematic viscosity sets pumping drag; HTHS (`150 °C`, `10⁶ s⁻¹` shear) sets bearing hydrodynamic film survival. |
| **Torque & Power Curves** | `T = f(ω)` (N·m); `P = T · ω` (W) | `[M·L²·T⁻²]`; `[M·L²·T⁻³]` | Torque governs acceleration per gear; power governs continuous work rate, grade climb, and top speed. |
| **Tractive Effort (`F_t`)** | `F_t = (T_e · N_g · N_f · η) / r_w` (N) | `[M·L·T⁻²]` | Net longitudinal force delivered at the tire contact patch. |
| **Stall Speed** | RPM (`rev/min`) | `[T⁻¹]` | Max engine RPM with torque converter turbine locked; governs hydraulic launch torque multiplication. |
| **SOC / SOH / C-Rate** | `%`; `%`; `h⁻¹` (`I / C_nom`) | Dimensionless; `[T⁻¹]` | SOC sets available power/regen; SOH tracks irreversible fade; C-rate drives quadratic `I²·R` cell Joule heating. |
| **Inverter Phase Current (`I_RMS`)** | Amperes (`A`) | `[I]` | Directly drives electromagnetic motor torque below base speed. |
| **Motor Base Speed & Field Weakening** | RPM (`[T⁻¹]`); `i_d` (`[I]`) | `[T⁻¹]`; `[I]` | Speed where back-EMF matches bus voltage; above base speed, negative `i_d` weakens flux to trade torque for speed. |
| **HV Isolation Resistance** | `Ω/V` (`R_iso / V_bus`) | `[I⁻¹]` | Minimum chassis-to-HV isolation per ISO 6469-3 / UNECE R100 (`(V/I)/V = 1/I`): `>= 100 Ω/V` (DC bus), `>= 500 Ω/V` (AC bus). |

---

## 4. Internal Combustion Architectures, Forced Induction, and Aftertreatment

### ICE Architectural Comparison

| Parameter | Gasoline Spark-Ignition (SI) | Diesel Compression-Ignition (CI) | Rotary (Wankel) |
|---|---|---|---|
| **Ignition Mechanism** | Spark plug discharge | High-compression auto-ignition | Spark plug discharge |
| **Load Control** | Intake airflow throttling (or VVL) | Unthrottled fuel mass modulation | Intake airflow throttling |
| **Geometric Compression Ratio** | `9.5:1 – 12.5:1` (up to `14:1` Atkinson/VCR) | `15.0:1 – 22.0:1` | `9.0:1 – 10.0:1` |
| **Combustion Chamber** | Pent-roof / hemispherical | Bowl-in-piston | Elongated moving epitrochoid |
| **Fuel Delivery Pressure** | PFI `3–6 bar`; GDI `200–500 bar` | Common Rail up to `2,500 bar` | Port / Direct `3–150 bar` |
| **Typical Redline Speed** | `6,000 – 8,000 RPM` | `4,000 – 4,500 RPM` | `8,000 – 10,000 RPM` |
| **Typical Peak BMEP** | `9.5–12.5 bar` (NA); `18–26 bar` (Turbo) | `20–28 bar` (Turbo) | `8.0–10.0 bar` (NA) |
| **Aftertreatment Chain** | TWC + GPF (strict PM markets) | DOC + DPF + SCR + DEF | High-temp catalyst / thermal reactor |
| **Signature Failure Mode** | Knock / LSPI / GDI intake valve deposits | EGR/DPF soot plugging / SCR crystallization | Apex seal wear / housing chatter / high oil burn |

- **SI Trade-off:** Broad rev band, smooth NVH, and simple stoichiometric TWC cleanup, penalized by part-load throttling losses (mitigated via VVT/VVL Atkinson-Miller cycles or Nissan-style multi-link VCR `8:1–14:1`).
- **CI Trade-off:** Unthrottled part-load efficiency and high low-RPM BMEP, penalized by heavy blocks (150–220 bar peak cylinder pressure), diffusion-burn speed ceiling, and expensive, duty-cycle-sensitive exhaust aftertreatment.
- **Wankel Trade-off:** Exceptional compactness, power density, and smoothness, penalized by high surface-area-to-volume heat loss, sliding apex-seal lubrication wear, and high raw HC emissions.

### Forced Induction: Compressor Maps and Downsizing Stress

```text
[Exhaust Enthalpy] --> [Turbine Wheel] ==shaft==> [Compressor Wheel]
                                                         | (Near-adiabatic compression)
                                                         v
                        [Combustion Chamber] <--- [Charge Intercooler] (ΔT drop restores density)
```

- **Surge Line (left boundary):** Low mass flow + high pressure ratio stalls compressor blades, causing violent pressure reversals that hammer thrust bearings.
- **Choke Line (right boundary):** Inlet air velocity hits Mach 1 (`M = 1`), capping mass flow while heat rejection skyrockets.
- **Efficiency Island (center, ~75–80%):** Operating outside this island overheats the charge, overwhelms the intercooler, and erodes knock margin.
- **Response Hardware:** Electronic wastegates control boost ceiling; **VGTs** accelerate low-RPM exhaust flow (ubiquitous in diesels; requires nickel superalloys above `950 °C` in gasoline); **twin-scroll housings** isolate non-overlapping exhaust pulses (e.g., `1–4` and `2–3` on an I4); **e-turbos** add an electric shaft motor for instant spool and high-load enthalpy harvesting.
- **Downsizing Structural Tax:** Pushing small SI blocks to `18–22+ bar` BMEP concentrates thermal and pressure stress onto piston ring lands, cylinder decks, and hydrodynamic bearings, elevating **Low-Speed Pre-Ignition (LSPI)** risk under low-RPM high-load lugging.

### Fuel Injection, Ignition, and Exhaust Aftertreatment

- **PFI vs. GDI:** PFI washes intake valves and gives homogeneous mixing with low soot, but suffers port wall-wetting transient lag. GDI's in-cylinder latent heat of vaporization cools the charge (enabling `+1.0–1.5` higher compression ratio), but leaves milliseconds for vaporization—producing localized rich pockets, fine soot (requiring GPFs), and unwashed intake valves prone to oil-vapor carbon coking unless supplemented by dual PFI+GDI.
- **Common Rail Diesel:** Up to `2,500 bar` piezoelectric injectors fire up to 5 discrete pulses per cycle (pilot, main, post) to smooth pressure rise, cut NVH, and manage active DPF regeneration.
- **Spark Timing & EGR:** Optimal spark locates peak cylinder pressure ~`12–15° ATDC`. Cooled EGR introduces inert CO2/H2O to absorb heat, lowering peak flame temperature and curbing thermal NOx.
- **Diesel SCR Chemistry (ISO 22241 DEF: 32.5% high-purity urea in deionized water):**
  - Thermolysis: `(NH2)2CO -> NH3 + HNCO`
  - Hydrolysis: `HNCO + H2O -> NH3 + CO2`
  - Standard SCR Reduction: `4NO + 4NH3 + O2 -> 4N2 + 6H2O`
  - **Crystallization Failure:** Below `150–200 °C` exhaust temperature (short trips, chronic idling), incomplete decomposition polymerizes urea into sticky solid **biuret (`~160 °C`)**, **cyanuric acid (`~175 °C`)**, and melamine—fouling injectors, spiking backpressure, and triggering forced thermal regeneration (`> 350–400 °C`) or ECU derate.

### Cooling and Lubrication Regimes

- **Boundary Lubrication:** Microscopic asperity contact during cold starts or extreme load; relies on sacrificial anti-wear chemistry (e.g., ZDDP).
- **Mixed Lubrication:** Partial fluid film sharing load with surface asperities.
- **Hydrodynamic Lubrication:** Full pressurized oil wedge separating surfaces; friction becomes purely viscous shear. Ultra-thin `0W-8`/`0W-12` oils cut fuel drag but require strict **HTHS viscosity** floors (`150 °C`) so films do not rupture under high BMEP bearing loads.
- **Active Thermal Loops:** Electronic thermostats and variable-flow pumps hold coolant stagnant on cold start for rapid warm-up and catalyst light-off, then open full radiator flow plus under-piston oil squirters under towing/track loads.

---

## 5. Hybrid Powertrains: Load-Shaping and Energy Recovery

Hybrids decouple combustion engine speed/load from instantaneous road demand so the ICE operates inside its peak BSFC island while electric machines absorb transients and braking energy.

### P0–P4 Architecture Taxonomy

| Position | Physical Location | Coupling | Typical Voltage & Class | Capabilities & Physical Constraints |
|---|---|---|---|---|
| **P0** | Front End Accessory Drive (FEAD) | Belt (soft coupling) | `12–48 V` Micro / Mild Hybrid | Smooth start-stop, low torque fill, modest regen; belt slip caps torque transfer. |
| **P1** | Crankshaft nose / flywheel | Direct rigid spline | `48 V` (modern ISG MHEV) or `100–400 V` (legacy IMA HEV) | Zero belt slip, stronger assist; permanently coupled so ICE friction drags during coast/regen. |
| **P2** | Between ICE and transmission input | Disconnect clutch (`K0`) + launch clutch | `200–400 V` Full / Plug-in Hybrid | Engine-off EV launch/coasting, direct highway gear efficiency; tight axial packaging. |
| **P3** | Transmission output / ahead of final drive | Gear mesh or chain | `200–400 V` Full / Plug-in Hybrid | High-efficiency regen and shift torque fill; cannot charge stationary via ICE alone without P0/P1 partner. |
| **P4** | Independent non-ICE axle (e-Axle) | Integrated reduction gear | `200–400 V` Through-the-Road AWD HEV/PHEV | Electric AWD, strong rear regen, EV launch; adds **sprung** mass to chassis/subframe (only in-wheel hub motors add unsprung mass). |

### Series, Parallel, and Power-Split Topologies

- **Series:** ICE drives generator only; zero mechanical link to wheels. Ideal for low-speed stop-and-go, penalized at sustained highway speed by double electromechanical conversion losses (`mech -> elec -> mech`).
- **Parallel:** ICE and motor both mechanically drive transmission; high highway efficiency, constrained engine speed decoupling.
- **Power-Split (Series-Parallel):** Planetary gearset splits engine power continuously across mechanical and electrical branches (e.g., Toyota Hybrid Synergy Drive), eliminating stepped friction clutches and delivering documented 300,000+ mile taxi durability.
- **Case Study — GM Gen 1 Voltec (`4ET50`, 2011–2015 Chevrolet Volt) Four-Mode Output-Split:** Uses one planetary gearset, three clutches (`C1`, `C2`, `C3`), and two electric machines (`Motor A`, `Motor B`):

```text
[Engine] --[C3]--> [Motor A] --[C2]--> [Ring Gear (R)] <--[C1]-- [Case Ground]
                                             |
                      [Motor B] ------> [Sun Gear (S)]
                                             |
                                      [Planet Carrier] --> [Final Drive / Wheels]
```

| Mode | C1 (Ground R) | C2 (A-to-R) | C3 (ICE-to-A) | ICE | Motor A | Motor B | Mechanism |
|---|---|---|---|---|---|---|---|
| **CD1 (Single-Motor EV)** | Engaged | Open | Open | Off | Freewheel | Primary Traction | Motor B drives Sun; grounded Ring drives Carrier. |
| **CD2 (Dual-Motor EV)** | Open | Engaged | Open | Off | Assist Traction | Primary Traction | Motor A drives Ring to lower Motor B speed and high-RPM losses. |
| **CS1 (Series Hybrid)** | Engaged | Open | Engaged | On | Generator | Sole Traction | ICE spins Motor A as generator; Motor B propels vehicle. |
| **CS2 (Output Power-Split)** | Open | Engaged | Engaged | On | Speed Ctrl / Gen | Traction / Assist | ICE splits torque mechanically to Ring and electrically via Motor A. |

*(Note: GM Gen 2 Voltec `5ET50`, 2016–2019, evolved to two planetary gearsets and two clutches to extend electric torque split across wider speeds.)*

---

## 6. Battery-Electric and Fuel-Cell Architectures

### Traction Inverters: Silicon IGBT vs. SiC MOSFET

| Parameter | Silicon IGBT | Silicon Carbide (SiC) MOSFET |
|---|---|---|
| **Bandgap** | `1.12 eV` | `3.26 eV` (wide bandgap) |
| **Switching Speed** | Hundreds of ns to µs (minority-carrier tail current) | Tens of ns; eliminates diode reverse-recovery spikes |
| **Switching Loss** | High | Up to ~70–78% lower switching energy |
| **Conduction Profile** | Fixed saturation drop (`~1–2 V`); efficient at very high current (`> 700 A`) | Resistive (`R_DS(on)`); exceptionally efficient at light/partial road loads |
| **Typical Switching Freq.** | `< 10 kHz` (often `5–8 kHz`) | `10–20 kHz` (enables smaller passives & lower motor harmonic loss) |
| **System Impact** | Lower BOM cost baseline | ~3–5% real-world drive-cycle range gain (highest in urban/partial load) |

Hybrid phase-leg inverters pair SiC MOSFETs (light/medium cruising) with Silicon IGBTs (high-current launch/grade loads) to capture both efficiency and BOM economics.

### Traction Motor Topologies: PMSM vs. WRSM (EESM)

- **Permanent Magnet Synchronous Motor (PMSM):** Rotor embeds neodymium-iron-boron (`NdFeB`) rare-earth magnets—delivering top power density and low-speed torque. Above base speed, continuous rotor magnet flux generates rising back-EMF, requiring negative d-axis **field-weakening** stator current (`i_d`) that burns `I²·R` copper heat at highway speeds and carries rare-earth supply risk.
- **Wound Rotor / Externally Excited Synchronous Motor (WRSM / EESM):** Replaces magnets with DC-excited copper rotor coils fed via sealed carbon slip rings (e.g., BMW Gen 5 eDrive) or brushless rotating transformers (e.g., Mahle). Modulating rotor field current eliminates high-speed field-weakening drag and rare-earth dependency, trading off slightly lower low-speed power density and exciter packaging/brush-dust containment.

### Multi-Regime BEV Thermal Management (BTMS)

```text
                       +--------------------------+
                       |   HVAC Refrigerant Loop  | (Compressor + Heat Pump)
                       +------------+-------------+
                                    |
               +--------------------+--------------------+
               v (Battery Chiller)                       v (Cabin Condenser)
   +-----------------------+                 +-----------------------+
   | Low-Temp Battery Loop | (20–45 °C)      | Passenger Cabin Loop  |
   +-----------+-----------+                 +-----------+-----------+
               ^                                         ^
               | (3-way / 4-way Directional Valve Matrix)| (Waste Heat Recovery)
   +-----------+-----------+                 +-----------+-----------+
   | Mid-Temp Inverter Loop| (60–85 °C)      | Motor Stator Loop     | (70–90 °C)
   +-----------------------+                 +-----------------------+
```

- **Serial Mode (Cold Climate):** Multi-way valves merge loops so motor/inverter waste heat preheats the battery pack (`25–40 °C` ideal window) and feeds the heat pump, slashing resistive PTC draw.
- **Parallel Mode (Hot Climate / DC Fast Charge):** Valves isolate the battery loop onto the refrigerant **chiller** to cool cells below ambient while the radiator independently cools the inverter and motor.

### PEM Hydrogen Fuel Cells (FCEVs)

```text
[700 bar Type IV H2 Tank] --> [PEM Stack] --DC--> [Boost DC/DC] --> [Inverter & Motor]
  Anode:   2H2 -> 4H+ + 4e-        |                    ^
  Cathode: O2 + 4H+ + 4e- -> 2H2O  v (Water Vapor)      | (Transients & Regen)
                                                  [1.5–10 kWh Li-Ion Buffer]
```

- **Storage Physics:** Type IV carbon-fiber 700 bar tanks hold `~41.5 g/L` (`4.97 MJ/L`) and refuel in 3–5 minutes; cryogenic LH2 (`-253 °C`, `70.9 g/L`, `8.50 MJ/L`) suffers unavoidable thermal boil-off during parked storage.
- **Transient & Purity Constraints:** Air compressors take seconds to spool, requiring a `1.5–10 kWh` battery buffer for acceleration and regen. Trace CO, sulfur, or ammonia irreversibly poisons platinum anode catalysts (requiring ISO 14687 Grade D `>= 99.97%` H2).
- **Well-to-Wheel Reality:** Electrolysis + 700 bar compression + distribution + stack conversion nets **`~25–35%` well-to-wheel efficiency**, versus **`~75–85%`** for direct BEV grid charging.

---

## 7. Drivetrain Logic, Blended Braking, and High-Voltage Safety

### Transmission Topologies

| Architecture | Launch Coupling | Gearset | Primary Parasitic Losses | Typical Efficiency | Duty-Cycle Fit |
|---|---|---|---|---|---|
| **Manual** | Dry friction clutch | Parallel constant-mesh shafts | Oil splash, seal drag | `> 95%` | Driver engagement, low-cost global markets |
| **Planetary Auto** | Torque converter + lockup | Nested epicyclic sets | Hydraulic pump, wet-clutch drag | `86–94%` | Towing, heavy vehicles, smooth refinement |
| **CVT** | Torque converter / wet clutch | Variable V-pulleys + steel belt/chain | High clamping pump pressure, belt friction | `80–88%` | Low-to-moderate torque urban/commuter cars |
| **DCT** | Dual wet or dry clutches | Odd/even split shafts | Wet-clutch churning / mechatronics | `90–94%` (wet); `> 95%` (dry) | Rapid shifts (`< 0.2 s`), performance & efficiency |
| **Single-Speed EV** | Direct spline | Single helical reduction (`~8:1–10:1`) | High-RPM tooth mesh, bearing/windage | `97–98%` | BEVs (wide motor torque band) |

- **Differentials:** Open diffs split torque `50:50` (limited by the lowest-grip wheel); mechanical/helical LSDs lock across speed deltas; active clutch torque-vectoring differentials overdrive the outside rear wheel to induce turn-in yaw; dual-motor e-Axles vector torque electronically at millisecond bandwidth.

### Blended Braking Arbitration (5-Path View)

```text
Control Path : [Pedal Stroke/Force Sensor] --> [Brake Control Unit (BCU)] --> [Arbitration Split]
                                                                                     |
Energy Path  : +--[Regen Allowed (SOC < 95%, T_cell > 10°C)]--> [Inverter/Motor] --> [Battery Charge]
               +--[Excess Demand / Cold / Full SOC / ABS]-----> [Electro-Hydraulic Pump] --> [Calipers]

Torque Path  : [Motor Generating Torque] + [Friction Caliper Torque] --> [Wheel Hub Deceleration]
Heat Path    : [Battery I²R + Inverter Heat] + [Rotor/Pad Friction Heat] --> [BTMS / Ambient Air]
Failure Path : [Slip/Ice Trigger -> Regen Cut <10ms -> 50Hz Hydraulic ABS/ESC] | [Hydraulic Fallback]
```

- **Haptic Decoupling:** Brake-by-wire uses a passive/active **pedal feel emulator** so the driver feels consistent stroke resistance even as the BCU continuously varies the regen-to-friction split.

### Class B High-Voltage Safety (`350–800 V DC`, ISO 6469-3 / UNECE R100)

```text
Isolation Monitor : [BMS Pulse Injection] --> [Chassis Leakage Check] --> [>=100 Ω/V DC | >=500 Ω/V AC]
Interlock (HVIL)  : [Low-Voltage Continuity Loop] --> [Connector Open?] --> [Instant Contactor Open]
Active Discharge  : [Crash / HVIL Fault] --> [Inverter Bleed] --> [DC-Link Capacitors < 60 V in < 5 s]
Pack Lockout      : [Pyrofuse + Main Contactors Open] --> [HV Energy Contained Inside Pack]
```

- **Service Insulation Testing Rule (Aligned with Reports N & O):** Match megohmmeter test voltage strictly to OEM specification and nominal bus architecture: use **`500 V DC`** for nominal `300–400 V` architectures (applying `1,000 V DC` across connected inverter components can punch through SiC/IGBT gate oxides and leave latent semiconductor failure); apply **`1,000 V DC`** only on `800 V` architectures or fully isolated wiring harnesses per OEM procedure.

---

## 8. Duty-Cycle Stress Signatures and Failure-Mode Map

### Duty-Cycle Stress Matrix (`A-DCV` Binding)

| Duty Cycle | Dominant Stress Vector | ICE Impact | Hybrid / BEV Impact |
|---|---|---|---|
| **Highway Commute** | Steady thermal equilibrium, low transients | Ideal; oil reaches temp, passive DPF regen succeeds | Higher aerodynamic drag (`v³`), reduced regen opportunity |
| **Urban Short-Trip** | Cold starts, low exhaust temp, frequent stops | Severe: fuel dilution, moisture sludge, DPF/SCR fouling | Ideal: high regen recapture, minimal cold mechanical wear |
| **Last-Mile Delivery** | Up to 150 stops/day, constant idle, heavy 12V draw | Starter/ring-gear/park-pawl fatigue, EGR coking | Ideal electrification fit; watch HV contactor cycling |
| **Police Patrol** | 8–10 hr idle punctuated by instant WOT pursuit | Carbon buildup + thermal shock to head gaskets & turbos | Strong hybrid idle savings; verify battery thermal buffer |
| **Heavy Towing** | Sustained peak load, high aero drag, grade climb | Cooling stack saturation, ATF shear, diff heat | Severe BEV range drop; requires robust BTMS chiller |
| **Track Use** | Continuous redline, high lateral G, extreme brakes | Oil aeration/starvation, knock/LSPI, coolant boil | Rapid battery/inverter thermal derating without track BTMS |

### Propulsion Failure-Mode Map

| Subsystem | Component | Root-Cause Mechanism | Lived Symptom / Metric | Preventive & Repair Discipline |
|---|---|---|---|---|
| **ICE** | Pistons / Rings | **LSPI** (fuel-oil droplet auto-ignition under low-RPM high boost) | Violent knock, shattered ring lands, zero compression | Use **low-calcium, magnesium-balanced API SP / ILSAC GF-6** oils; avoid low-RPM high-gear lugging. |
| **ICE** | Cylinder Head | Thermal distortion breaching head gasket seal | Coolant-in-oil emulsion, white sweet exhaust, misfires | Maintain cooling loops; monitor delta-T and pressure-test early. |
| **ICE** | Turbocharger | Bearing oil starvation / post-shutdown oil coking | High-pitched whine, blue smoke, sluggish boost | Use full-synthetic high-HTHS oil; honor auxiliary pump / hot cooldown. |
| **ICE** | DPF / SCR | Soot overload; urea crystallization `< 200 °C` | Derate/limp mode, high exhaust delta-P (`> 10 inH2O`) | Match diesel to highway duty; verify DEF dosing & active regens. |
| **Hybrid** | Inverter | Thermal-cycle fatigue cracking IGBT/MOSFET wire bonds | HV isolation/phase DTCs, sudden propulsion loss | Service inverter low-temp coolant loop on schedule. |
| **Hybrid** | e-CVT / Pack | Carrier thrust wear; elevated heat accelerating SEI growth | Planetary whine, rapid SOC swings, reduced EV assist | Change e-CVT fluid periodically; avoid storing at 100% SOC in extreme heat. |
| **BEV** | Battery Pack | Thermal gradient driving cell imbalance & capacity fade | Throttled DC fast charge, abrupt SOC drops under load | Keep BTMS healthy; periodic full balance charge where OEM-specified (especially LFP). |
| **BEV** | HV Bus / Motor | Isolation breach (moisture/chafe); inverter `dv/dt` bearing EDM fluting | HV fault lockout (contactors refuse closure); high-pitched motor whine | Inspect HV cable routing; verify shaft grounding brushes / ceramic bearings. |
| **Drivetrain** | Auto / CVT / DCT | Lockup shudder; clamping pressure drop; mechatronic contamination | RPM flare, missed odd/even gears, oxidized/metallic fluid | Change transmission fluid/filters on severe-duty schedule (ignore "lifetime fluid" marketing). |

---

## 9. Claims Translation, Failure Modes & Assistant Imitation Patterns

### Propulsion Claims Translation Layer

| Marketing / Consumer Claim | Engineering Translation | Governing Formula / Metric |
|---|---|---|
| **"Downsized turbo is overstressed."** | Elevated BMEP raises peak cylinder pressure and thermal flux, shrinking ring-land and bearing margins. | `BMEP = (P_b · n_R) / (V_d · N)` |
| **"Diesels last forever."** | Low piston speed preserves iron bottom ends, while EGR/DPF/SCR aftertreatment dominates modern failure cost. | `v_p = 2 · L_stroke · N` (`N` in rev/s) + exhaust `T_regen` |
| **"Hybrids are too complex to be reliable."** | Power-split load-shaping eliminates starter/clutch wear and absorbs up to 70% of braking energy via regen. | `η_b = η_th · η_m` + regen fraction |
| **"EVs need zero maintenance."** | Deletes oil/exhaust service while concentrating cost in tires, BTMS coolant, brake rust-seizure, and pack impact risk. | Tire load sensitivity + BTMS service intervals |
| **"CVTs are inherently garbage."** | Steel-belt CVTs have lower torque/thermal headroom and fail fast when clamping pressure drops or fluid shears. | `η_CVT = P_out / P_in` + line-pressure stability |

### Misconceptions to Reject Automatically
1. **Fewer moving parts ≠ lower total ownership risk:** BEVs replace diffuse mechanical wear with concentrated electrochemical and structural-pack replacement risk.
2. **Turbocharging ≠ inherent unreliability:** Modern water-cooled housings, aux after-run pumps, and API SP synthetics deliver long life when un-tuned and maintained; failures stem from oil neglect or over-boost tuning.
3. **Manual ≠ universally more durable:** Dry friction clutches remain vulnerable to operator slip abuse under grade launches or towing, whereas properly cooled planetary automatics handle high launch slip hydraulically.
4. **Propulsion AWD ≠ shorter braking distance:** AWD multiplies forward tractive launch across four contact patches (at a weight and driveline-drag penalty); it adds zero braking traction over 2WD on identical tires.

### Assistant Imitation Patterns (Before / After)

#### Pattern 1: Advising on Oil Selection for a Turbocharged GDI Engine
- **Naive:** *"Run a thicker high-calcium oil so the detergent package keeps carbon off the turbo and prevents pre-ignition."*
- **Canon (`E-PWR`):** *"Do the opposite on calcium: high calcium detergent levels actively promote Low-Speed Pre-Ignition (LSPI) in high-BMEP turbo-GDI engines. Specify an **API SP / ILSAC GF-6** low-calcium, magnesium-balanced synthetic meeting the OEM HTHS viscosity floor, keep short severe-duty change intervals to control fuel dilution, and avoid heavy throttle lugging below 2,000 RPM in tall gears."*

#### Pattern 2: Recommending a Modern Diesel for an Urban Commuter
- **Naive:** *"Get the turbodiesel—diesels have cast-iron durability and easily go 300,000 miles with great MPG."*
- **Canon (`A-DCV` + `E-PWR`):** *"Check the duty cycle first. On short 8-mile urban commutes, exhaust temperatures stay below the `200 °C` SCR urea hydrolysis window and `550 °C` passive DPF regeneration threshold—guaranteeing urea crystallization, DPF soot plugging, and EGR fouling long before the iron block wears out. A power-split hybrid or BEV matches urban stop-and-go thermodynamics; reserve modern emissions-equipped diesels for sustained highway or towing duty."*

---

## 10. Compact RAG-Ready Artifact: `E-PWR` Energy-Conversion Record

```yaml
artifact_id: E-PWR
owning_report: Report E (Automotive Propulsion Systems)
purpose: Trace any powertrain question across all five physical conversion paths before recommending hardware, service, or diagnosis.
fields:
  architecture: <SI-NA | SI-Turbo-GDI | CI-CR | Rotary | HEV-P0..P4 | Power-Split | BEV | FCEV>
  duty_cycle_ref: <A-DCV profile>
  path_1_energy: <carrier density, C-rate / AFR / lambda, well-to-wheel or BSFC island fit>
  path_2_torque: <BMEP / base-speed knee / transmission coupling & parasitic loss>
  path_3_heat: <coolant/oil/BTMS loop limits, HTHS / T_exhaust / cell 25-40C window>
  path_4_control: <ECU/BMS/BCU arbitration, regen blending, knock/SOC derating>
  path_5_failure: <dominant wear/chemical/isolation failure mode & verified prevention>
  hv_safety_gate: <N/A | ISO 6469-3 >=100 Ohm/V DC & >=500 Ohm/V AC; OEM-matched test V>
```

---

## 11. Boundary Discipline, Source Tradeoffs & Doctrine Capsule

- **Boundary Discipline:** Report E governs energy storage, conversion, thermal rejection, drivetrain torque transmission, and HV propulsion safety. Tire/suspension dynamics belong to **[Report F](./f-automotive-chassis-and-vehicle-dynamics-systems.md)**, electrical buses/UDS fault trees to **[Report H](./h-automotive-electrical-electronic-and-software-systems.md)**, lifecycle emissions to **[Report L](./l-automotive-energy-transition-and-environmental-systems.md)**, and full diagnostic workflows to **[Report N](./n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** When OEM efficiency claims conflict with field reliability data, inspect **duty-cycle mismatch** (test cycle vs. real `A-DCV`), **HTHS/aftertreatment margins**, and **thermal derating duration** (peak 10-second power vs. continuous 30-minute power).

> **Doctrine Capsule (`E-PWR`):** *Never evaluate a powertrain by peak brochure output or moving-part count. Trace the energy carrier through all five paths—Energy, Torque, Heat, Control, and Failure—against the vehicle's real duty cycle (`A-DCV`), and treat thermal management and lubrication/isolation margins as the true governors of durability.*

---

## 12. What Report E Gives the Canon

- **To [Report F](./f-automotive-chassis-and-vehicle-dynamics-systems.md) (`F-DYN`):** Drivetrain torque delivery, motor instant-torque profiles, and electro-hydraulic blended braking handoffs.
- **To [Report H](./h-automotive-electrical-electronic-and-software-systems.md) (`H-EES`):** High-voltage inverter switching (`dv/dt`), BMS isolation monitoring, and powertrain ECU control loops.
- **To [Report L](./l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`):** Well-to-wheel propulsion efficiencies (ICE vs. HEV vs. BEV vs. 700 bar H2 FCEV).
- **To [Report M](./m-automotive-performance-motorsport-and-modification-systems.md) (`M-BLD`):** BMEP/piston-speed ceilings, compressor surge/choke limits, LSPI chemistry, and BTMS thermal derating envelopes.
- **To Reports N & O (`N-DFM`, Unified Execution):** Harmonized ISO 6469-3 HV isolation thresholds (`100 Ω/V` DC / `500 Ω/V` AC), OEM-matched insulation test voltage discipline, and five-path fault triage.

---

## 13. Primary Anchor Bibliography

- Heywood, J. B. (2018). *Internal Combustion Engine Fundamentals* (2nd ed.). McGraw-Hill Education.
- Robert Bosch GmbH. (2022). *Bosch Automotive Handbook* (11th ed.). Wiley.
- ISO 6469-3:2021. *Electrically propelled road vehicles — Safety specifications — Part 3: Electrical safety*. International Organization for Standardization.
- UNECE Regulation No. 100 (Rev. 3). *Uniform provisions concerning the approval of vehicles with regard to specific requirements for the electric power train*. United Nations Economic Commission for Europe.
- ISO 22241-1:2019. *Diesel engines — NOx reduction agent AUS 32 — Part 1: Quality requirements*. International Organization for Standardization.
- ISO 14687:2019. *Hydrogen fuel quality — Product specification* (Grade D PEM fuel cell vehicles). International Organization for Standardization.
- API 1509 / ILSAC GF-6A & GF-6B. *Engine Oil Licensing and Certification System* (Sequence IX LSPI protection specifications). American Petroleum Institute.
- SAE J1349. *Engine Power Test Code — Spark Ignition and Compression Ignition — As Installed Net Power Rating*. SAE International.
- Miller, M. A., Holmes, A. G., Conlon, B. M., & Savagian, P. J. (2011). *The GM "Voltec" 4ET50 Multi-Mode Electric Transaxle* (SAE Technical Paper 2011-01-0887). SAE International.
- Ehsani, M., Gao, Y., Longo, S., & Ebrahimi, K. (2018). *Modern Electric, Hybrid Electric, and Fuel Cell Vehicles* (3rd ed.). CRC Press.
