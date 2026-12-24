# Volume 2. E-J — Automotive Systems Operating Domains: Where the Real Work Happens

**Contents**

- [E. Automotive Propulsion Systems - Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic](#e-automotive-propulsion-systems---internal-combustion-hybrid-electric-fuel-air-heat-and-drivetrain-logic)
- [F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel](#f-automotive-chassis-and-vehicle-dynamics-systems---suspension-steering-brakes-tires-handling-ride-and-road-feel)
- [G. Automotive Body, Cabin, and Human Interface Systems - Exterior Design, Interior Ergonomics, Safety Space, Visibility, Comfort, and Meaning](#g-automotive-body-cabin-and-human-interface-systems---exterior-design-interior-ergonomics-safety-space-visibility-comfort-and-meaning)
- [H. Automotive Electrical, Electronic, and Software Systems - Sensors, Networks, Control Modules, Diagnostics, ADAS, Infotainment, and Software-Defined Vehicles](#h-automotive-electrical-electronic-and-software-systems---sensors-networks-control-modules-diagnostics-adas-infotainment-and-software-defined-vehicles)
- [I. Automotive Manufacturing, Supply Chain, and Quality Systems - Factories, Suppliers, Materials, Tolerances, Cost Structures, and Production Reality](#i-automotive-manufacturing-supply-chain-and-quality-systems---factories-suppliers-materials-tolerances-cost-structures-and-production-reality)
- [J. Automotive Market, Ownership, and Lifecycle Economics - Buying, Selling, Depreciation, Financing, Insurance, Maintenance Cost, and Residual Value](#j-automotive-market-ownership-and-lifecycle-economics---buying-selling-depreciation-financing-insurance-maintenance-cost-and-residual-value)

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

- **Boundary Discipline:** Report E governs energy storage, conversion, thermal rejection, drivetrain torque transmission, and HV propulsion safety. Tire/suspension dynamics belong to **[Report F](#f-automotive-chassis-and-vehicle-dynamics-systems---suspension-steering-brakes-tires-handling-ride-and-road-feel)**, electrical buses/UDS fault trees to **[Report H](#h-automotive-electrical-electronic-and-software-systems---sensors-networks-control-modules-diagnostics-adas-infotainment-and-software-defined-vehicles)**, lifecycle emissions to **[Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md)**, and full diagnostic workflows to **[Report N](../by-report/n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** When OEM efficiency claims conflict with field reliability data, inspect **duty-cycle mismatch** (test cycle vs. real `A-DCV`), **HTHS/aftertreatment margins**, and **thermal derating duration** (peak 10-second power vs. continuous 30-minute power).

> **Doctrine Capsule (`E-PWR`):** *Never evaluate a powertrain by peak brochure output or moving-part count. Trace the energy carrier through all five paths—Energy, Torque, Heat, Control, and Failure—against the vehicle's real duty cycle (`A-DCV`), and treat thermal management and lubrication/isolation margins as the true governors of durability.*

---

## 12. What Report E Gives the Canon

- **To [Report F](#f-automotive-chassis-and-vehicle-dynamics-systems---suspension-steering-brakes-tires-handling-ride-and-road-feel) (`F-DYN`):** Drivetrain torque delivery, motor instant-torque profiles, and electro-hydraulic blended braking handoffs.
- **To [Report H](#h-automotive-electrical-electronic-and-software-systems---sensors-networks-control-modules-diagnostics-adas-infotainment-and-software-defined-vehicles) (`H-EES`):** High-voltage inverter switching (`dv/dt`), BMS isolation monitoring, and powertrain ECU control loops.
- **To [Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`):** Well-to-wheel propulsion efficiencies (ICE vs. HEV vs. BEV vs. 700 bar H2 FCEV).
- **To [Report M](../by-report/m-automotive-performance-motorsport-and-modification-systems.md) (`M-BLD`):** BMEP/piston-speed ceilings, compressor surge/choke limits, LSPI chemistry, and BTMS thermal derating envelopes.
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

---

# F. Automotive Chassis and Vehicle Dynamics Systems - Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel

## 1. Abstract

This report continues **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report F**) by grounding handling, ride comfort, steering feel, and braking performance in classical mechanics, viscoelastic polymer physics, suspension elastokinematics, and closed-loop control bandwidth. Moving from abstract "sporty" or "planted" adjectives to tire contact-patch truth, Report F pairs load-transfer scaling and Bredt-Batho structural torsion with Pacejka's Magic Formula, Milliken & Milliken's empirical tire load sensitivity, the Weissach Axle and Mazda DTSS passive rear-steer kinematics, Olley's Flat Ride frequency splitting, digressive damper valving, ISO 13674-1 on-center steering metrics, brake rotor heat-partition thermodynamics, and Brake-by-Wire haptic emulation—codified in the reusable `F-DYN` Diagnostic Record.

---

## 2. Inherited Foundations and Socio-Technical Chassis Tensions

**Inherited from Volume 1 & [Report E](#e-automotive-propulsion-systems---internal-combustion-hybrid-electric-fuel-air-heat-and-drivetrain-logic) (`A-RML`, `A-DCV`, `B-PHY`, `C-ARC`, `E-PWR`):** Every acceleration, steering, or braking command terminates at four palm-sized viscoelastic tire contact patches inside a vehicle simultaneously acting as a Safety Envelope, Financed Asset, and Repair Object.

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

- **Boundary Discipline:** Report F governs tires, suspension K&C, steering feel, and braking mechanics. Cabin/ergonomics/ADAS sightlines belong to **[Report G](#g-automotive-body-cabin-and-human-interface-systems---exterior-design-interior-ergonomics-safety-space-visibility-comfort-and-meaning)**, electrical fault diagnostics to **[Report H](#h-automotive-electrical-electronic-and-software-systems---sensors-networks-control-modules-diagnostics-adas-infotainment-and-software-defined-vehicles)**, motorsport modification margins to **[Report M](../by-report/m-automotive-performance-motorsport-and-modification-systems.md)**, and structured shop verification to **[Report N](../by-report/n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** Separate **subjective road-test adjectives** from **objective instrumented baselines** (Milliken/Pacejka tire data, K&C rig compliance, shock-dyno F-V curves, ISO 13674-1 weave hysteresis). Never accept marketing claims that contradict friction-circle or rotor-mass conservation.

> **Doctrine Capsule (`F-DYN`):** *Every chassis judgment starts and ends at the tire contact patch. Total load transfer is geometry; front-to-rear balance is roll stiffness; stopping once is tire adhesion; stopping ten times is rotor thermal mass, pad chemistry, and dry brake fluid.*

---

## 10. What Report F Gives the Canon

- **To [Report G](#g-automotive-body-cabin-and-human-interface-systems---exterior-design-interior-ergonomics-safety-space-visibility-comfort-and-meaning) (`G-HMI`):** Vibration transmission inputs (`f_r`, damper blow-off), EPS/BBW haptic feedback channels, and tire acoustic cues.
- **To [Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`):** ABS/ESC control bandwidths and ADAS crush-zone fragility.
- **To [Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`):** EV mass/torque/regen-bias mechanics behind elevated tire wear and non-exhaust PM emissions.
- **To [Report M](../by-report/m-automotive-performance-motorsport-and-modification-systems.md) (`M-BLD`):** Upstream bushing compliance cascades, anti-Ackermann geometry, rotor heat partition, and ride-frequency aero targets.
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

- **Boundary Discipline:** Report G owns exterior aerodynamics/packaging, ergonomics, passive cabin survival, visibility, HMI workload, and interior material aging. Vehicle handling/tires belong to **[Report F](#f-automotive-chassis-and-vehicle-dynamics-systems---suspension-steering-brakes-tires-handling-ride-and-road-feel)**, compute/sensor buses and ADAS software stacks to **[Report H](#h-automotive-electrical-electronic-and-software-systems---sensors-networks-control-modules-diagnostics-adas-infotainment-and-software-defined-vehicles)**, crash/homologation statutory matrices to **[Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md)**, and repair cost valuation to **[Report J](#j-automotive-market-ownership-and-lifecycle-economics---buying-selling-depreciation-financing-insurance-maintenance-cost-and-residual-value)**.
- **Source Conflict Rule:** Weigh **measured human-factors standards** (NHTSA glance telemetry, SAE J941/J287/J1100, ISO 2631-1, Euro NCAP 2026 protocols) above showroom journalism and interior-design marketing.

> **Doctrine Capsule (`G-HMI`):** *Judge a body and cabin by Year-Seven ergonomics, direct sightlines, and eyes-free control under fatigue—never by showroom gloss or screen size. Physical controls for safety-critical tasks are not nostalgia; they are human-factors survival hardware.*

---

## 10. What Report G Gives the Canon

- **To [Report H](#h-automotive-electrical-electronic-and-software-systems---sensors-networks-control-modules-diagnostics-adas-infotainment-and-software-defined-vehicles) (`H-EES`):** HMI latency budgets, DMS attention loops, and ADAS sensor-zone vulnerability.
- **To [Report I](#i-automotive-manufacturing-supply-chain-and-quality-systems---factories-suppliers-materials-tolerances-cost-structures-and-production-reality) (`I-MFG`):** Shutline/flushness tolerance targets (`<= 3.5 mm`), BIW aperture reinforcement, and seat/trim quality gates.
- **To [Report J](#j-automotive-market-ownership-and-lifecycle-economics---buying-selling-depreciation-financing-insurance-maintenance-cost-and-residual-value) (`J-TCO`):** Exterior ADAS bumper repair inflation, panoramic/trim aging depreciation, and HVAC range economics.
- **To [Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`):** FMVSS 216a roof-crush, Euro NCAP 2026 physical-control mandates, UNECE GSR2 DMS, and pedestrian hood-height tradeoffs.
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

---

# H. Automotive Electrical, Electronic, and Software Systems - Sensors, Networks, Control Modules, Diagnostics, ADAS, Infotainment, and Software-Defined Vehicles

## 1. Abstract

This report continues **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report H**) by treating the modern vehicle as a distributed **cyber-physical control system** operating across `-40 °C` to `+125 °C`, vibration, moisture, road salt, and EMI. Organizing E/E and software engineering into **seven operational paths** (Power, Signal, Network, Control, Diagnostic, Security, and Software Lifecycle), Report H grounds low-voltage power stability and zonal e-fuses, CAN/CAN-FD/LIN/FlexRay/Automotive Ethernet/10BASE-T1S bus physics, network failure cascades, ISO 14229 UDS diagnostic services, oscilloscope injector and feed-pump waveform metrology, ADAS perception-to-calibration fragility, SOME/IP software-defined vehicles, A/B OTA rollback, UNECE R155/R156 cybersecurity, and ISO 26262 functional safety—packaged in the reusable `H-EES` Record.

---

## 2. Inherited Foundations and the Seven-Path Cyber-Physical Paradigm

**Inherited from Volume 1 & Reports E–G (`A-RML`, `B-PHY`, `C-ARC`, `E-PWR`, `F-DYN`, `G-HMI`):** Electronic control modules arbitrate propulsion energy conversion, ABS/ESC tire slip, and driver HMI loops—and are bounded by the same physical packaging, thermal limits, and repair-ecosystem realities.

Trace every E/E design or fault across seven coupled paths:
1. **Power Path:** 12V/48V supply, DC-DC step-down, grounding integrity, sleep/wake states, and zonal e-fuses.
2. **Signal Path:** Analog/digital transduction of temperature, pressure, speed, and spatial reflection under noise and drift.
3. **Network Path:** Differential/switched message-passing media (LIN, CAN, CAN-FD, FlexRay, Automotive Ethernet).
4. **Control Path:** Closed-loop algorithms, sensor fusion, learned NVRAM adaptations, and fallback logic.
5. **Diagnostic Path:** OBD-II emissions monitors, ISO 14229 UDS services, DTCs, freeze-frame snapshots, and oscilloscope metrology.
6. **Security Path:** Secure boot, signed firmware, secure gateways, IDPS, and UNECE R155/R156 CSMS governance.
7. **Software Lifecycle Path:** A/B atomic OTA deployment, version compatibility, cellular sunset risk, and 15-year support horizons.

**Relationship-First Axioms:**
- **Ground is a zero-volt reference, not merely a return wire:** High ground resistance shifts local module references upward and fabricates phantom sensor faults across unrelated circuits.
- **A DTC is a boundary violation, not a parts order:** It records that a monitored parameter breached a programmed envelope; root cause lives in physical power, ground, signal, or mechanical state.
- **A sensor is conditional evidence, never absolute truth:** Every sensor drifts, lags, misaligns, or fouls and must pass plausibility cross-checks.

---

## 3. Core E/E and Software Primitive Set

| Domain | Core Primitives | Operational & Diagnostic Consequence |
|---|---|---|
| **Power & Ground** | **12V Battery**, **Alternator / DC-DC Buck Converter**, **EBS / BSD** (`SoC`, `SoF`, `SoH`), **Load Shedding**, **Ground**, **Voltage Drop** (`V_drop = I · R`), **Parasitic Draw** (`< 50 mA` typical sleep), **Sleep / Wake Event**, **Fuse / Relay / Contactor / e-Fuse** | A dead 12V battery strands a fully charged EV because BMS cannot energize HV contactors. Ground drop `> 0.1 V` under load corrupts analog references; one "babbling" ECU prevents fleet-wide bus sleep. |
| **Physical Interconnect** | **Harness**, **Connector**, **Terminal**, **Splice**, **Shielding** (single-end ground), **Twisted Pair** | Backed-out pins, lost terminal tension, splice oxidation, and untwisted CAN pairs cause intermittent faults that vanish when touched. |
| **Compute & Topology** | **ECU**, **Domain Controller**, **Zonal Controller**, **Central Compute**, **Gateway**, **SOME/IP SOA** (Methods / Events / Fields) | Zonal architectures shorten harnesses and centralize software, while concentrating common-mode crash risk and mixed-criticality scheduling complexity. |
| **Diagnostics & Flashing** | **OBD-II**, **UDS (ISO 14229)**, **DTC**, **Freeze-Frame**, **Live Data**, **Readiness Monitor**, **Bidirectional Control**, **Calibration / Coding**, **Bootloader**, **A/B OTA Rollback** | Freeze-frame captures exact failure state; resetting NVRAM adaptations is mandatory after throttle cleaning or clutch replacement; failed flashes brick ECUs without A/B rollback. |
| **Safety & Security** | **ISO 26262 Functional Safety**, **ASIL A–D** (`f(Severity, Exposure, Controllability)`), **Fail-Safe** vs. **Fail-Operational**, **Limp Mode**, **Secure Boot**, **Signed Firmware**, **Secure Gateway**, **IDPS**, **Right-to-Repair** | **Fail-Safe** transitions to a passive safe state (e.g., an electronic throttle body's dual return springs default to a **near-closed ~5–7° limp-home crack**, never wide open). **Fail-Operational** sustains active steering/braking via redundant compute/power paths. |

---

## 4. Low-Voltage Power Infrastructure and Fault Containment

Even in an 800V BEV, the **12V (or 48V) low-voltage bus** governs wake-up, gateway routing, and HV contactor closure:

```text
[12V Wake Event: Key / Door Handle]
       |
       v
[BCM & VCU Power Up -> BMS Self-Check & HV Isolation Test]
       |
       v
[BMS Closes Pre-Charge Relay (Limits Inrush Current to Inverter Capacitors)]
       |
       v
[DC-Link Capacitor Voltage >= ~95% Pack Voltage]
       |
       v
[BMS Closes Main HV Contactors -> Opens Pre-Charge Relay -> DC-DC Maintains 12V Bus]
```

### Zonal Power Distribution & Solid-State e-Fuses

```text
[12V/48V Supply] --> [Zonal Power Hub / Smart MOSFET e-Fuses]
                        |-- Real-Time Current & Voltage Sensing
                        |-- Microsecond Fault Isolation (< 10 µs vs ms melting fuse)
                        |-- Dynamic Load Shedding (Infotainment -> Heaters -> Aux)
                        +-- Programmatic Reset & Diagnostic Telemetry
```

### Physical Power-Path Failure Diagnostics

| Failure Mode | Mechanism | Symptom | Correct Diagnostic / Repair Move |
|---|---|---|---|
| **Weak 12V Battery** | Lead-plate sulfation / high internal impedance | Flickering cluster, cascading U-codes, EV refuses READY | Check resting OCV (`100% ≈ 12.6–12.8 V`, `50% ≈ 12.0–12.2 V`, discharged `< 11.8–11.9 V`) and load-test under crank/draw. |
| **Corroded Ground** | Salt/moisture oxidation raising `R_path` | Multiple unrelated sensor/ECU DTCs | Loaded voltage drop test across ground (`> 0.1 V` fails); clean to bare metal, torque, seal externally. |
| **Pitted Relay Contacts** | Arcing material transfer on high-current loads | Intermittent fan/pump/starter dropout | Loaded contact voltage drop test (`> 0.2 V` fails); replace relay. |
| **Terminal Tension Loss** | Heat/vibration/probe spreading female pin | Fault disappears when harness wiggled | Pin-drag test with OEM-spec mating male terminal; re-pin terminal. |
| **Fretting Corrosion** | Micro-motion oxide buildup on low-current pins | Intermittent sensor dropout cleared temporarily by re-seating | Replace degraded terminals/seals or apply **OEM-approved contact stabilizer**—never pack insulating dielectric grease directly onto low-current signal contact blades. |
| **Parasitic Draw** | Awake module / faulty switch preventing bus sleep | Overnight dead 12V battery | Measure **millivolt drop across intact fuses** (never pull fuses and wake modules); convert via fuse mV-to-mA chart. |

---

## 5. Sensors, Networks, and Cascading Failures

### Vehicle Network Protocol Comparison

| Protocol | Physical Media & Electrical Levels | Arbitration / Link Mechanics | Typical Bandwidth | Primary Use Cases |
|---|---|---|---|---|
| **LIN** | Single unshielded wire, 12V logic | Master-slave scheduled slots | Up to `20 kbps` | Windows, mirrors, wipers, ambient lights |
| **CAN (Classic)** | Twisted pair; recessive `CAN_H ≈ CAN_L ≈ 2.5 V` (`V_diff = 0 V`), dominant `CAN_H ≈ 3.5 V`, `CAN_L ≈ 1.5 V` (`V_diff ≈ 2.0 V`) | Multi-master non-destructive bitwise ID arbitration | Up to `1 Mbps` | Powertrain, chassis, body control backbone |
| **CAN FD** | Twisted pair; differential signaling | Standard arbitration + accelerated data phase (up to 64-byte payload) | `5–8 Mbps` data | Modern powertrain, chassis, corner radars |
| **FlexRay** | Dual-channel twisted pair | Deterministic static TDMA + dynamic slots | `10 Mbps` / ch | Legacy safety-critical active chassis / by-wire |
| **Automotive Ethernet** | Single twisted pair (`100BASE-T1` / `1000BASE-T1`) | Full-duplex switched, PAM3 + echo cancellation | `100 Mbps – 1+ Gbps` | Zonal backbone, cameras, lidar, DoIP flashing |
| **10BASE-T1S** | Single twisted pair, multi-drop | Physical Layer Collision Avoidance (PLCA) | `10 Mbps` | Edge sensors/actuators replacing CAN/LIN |
| **MOST** | Plastic optical fiber (POF) or copper | Synchronous closed ring (single break kills ring) | `25–150 Mbps` | Legacy premium multimedia/audio rings |

### High-Speed CAN Termination Math (Power Off, Bus Asleep)
Two `120 Ω` end-of-line terminators in parallel give: `R_total = (120 × 120) / (120 + 120) = 60 Ω`.
- **`~60 Ω`:** Healthy parallel termination.
- **`~120 Ω`:** One terminator open/unplugged or broken backbone leg (signal reflections cause intermittent errors at high speed).
- **Open Circuit (`∞ Ω` / OL):** **Both** terminators missing or open circuit to both bus ends.
- **`~0 Ω`:** **Short circuit between `CAN_H` and `CAN_L`** (collapses differential voltage completely and halts all bus traffic).

### Network Causality Cascade
A single damaged front-left wheel speed sensor wire stops pulses to the ABS/ESC module → ABS disables stability control and stops broadcasting vehicle speed on CAN → Powertrain controller disables regenerative braking (cannot verify wheel slip) → ADAS domain controller disables ACC/LKA → EPS drops to fixed limp assist. One physical wire fault generates **five dashboard warning lights and a dozen U-codes** across four modules.

---

## 6. UDS Diagnostics, Waveform Metrology, and the ADAS Stack

### ISO 14229 Unified Diagnostic Services (Core SID Reference)

| SID | Service Name | Operational Function |
|---|---|---|
| **`0x10`** | Diagnostic Session Control | Switch Default, Programming, or Extended diagnostic sessions |
| **`0x11`** | ECU Reset | Command hard/soft reset or key-off emulation |
| **`0x14`** | Clear Diagnostic Info | Erase stored DTCs and freeze-frame records |
| **`0x19`** | Read DTC Information | Query active, pending, permanent, and status-byte DTCs |
| **`0x22` / `0x2E`** | Read / Write Data by Identifier | Query live PIDs/VIN/SW version or write coding DIDs |
| **`0x23` / `0x3D`** | Read / Write Memory by Address | Direct RAM/flash inspection or engineering memory write |
| **`0x27` / `0x29`** | Security Access / Authentication | Seed-key challenge (`0x27`) or PKI mutual authentication (`0x29`) |
| **`0x28`** | Communication Control | Quiet routine bus chatter during high-speed flashing |
| **`0x2F` / `0x31`** | I/O Control / Routine Control | Bidirectional actuator override (`0x2F`) or internal self-tests (`0x31`) |
| **`0x34`–`0x37`** | Download / Upload / Transfer / Exit | Controlled firmware binary transfer and checksum validation |

### Digital Storage Oscilloscope (DSO) Metrology
Scan-tool live data is buffered, filtered, and sometimes substituted with default values; an oscilloscope reads raw electrical truth directly at the component.

```text
Low-Pressure Fuel Injector Voltage & Current Waveform (DSO):

Voltage (V)
  ~70V |                   +   <-- Inductive Flyback Spike (60–80 V; proves healthy coil)
       |                   |
  ~14V |----+              +------ [Open Circuit Supply Voltage]
       |    |              |
    0V |    +--------------+       <-- [ECU Ground Pull-Down / On-Time Pulse Width]
       +----+--------------+------> Time (ms)

Current (A)
  ~0.8A|             _/----+       <-- [Pintle Hump / Knee: proves mechanical valve moved]
       |          __/      |
    0A |----+____/         +------> Time (ms)
```

- **Missing Pintle Hump with Normal Flyback:** Coil is electrically healthy, but the mechanical pintle is seized or plugged.
- **Brushed DC Electric In-Tank Feed/Lift Pump Speed Test:** With a low-amp clamp, measure `Δt` across one full commutator revolution (typically 8 humps for an 8-segment armature): `RPM = 60,000 / Δt (ms)`. Example: `Δt = 10.59 ms -> ~5,666 RPM`. A healthy in-tank electric feed pump runs roughly **`4,000–6,000 RPM`**; `< 3,000 RPM` or a dropped commutator hump reveals worn brushes/dead bar causing intermittent no-start. *(Note: Mechanical camshaft-driven GDI or diesel high-pressure fuel pumps do not use brushed DC armatures and are diagnosed via rail-pressure and control-valve waveforms instead.)*

### ADAS Five-Layer Stack & Calibration Fragility

```text
[1. Sensing]     (Cameras, FMCW Radar, Ultrasonic, Lidar via Ethernet/CAN-FD)
       |
       v
[2. Perception]  (SoC / ML Object Classification & Camera+Radar Sensor Fusion)
       |
       v
[3. Planning]    (Collision Risk, Path Trajectory, Target Selection)
       |
       v
[4. Control]     (EPS Torque & ABS/BBW Braking Commands via CAN/FlexRay)
       |
       v
[5. HMI]         (Cluster/HUD Status, Haptic Alerts, Graceful Degradation & TOR)
```

- **Plausibility & Alignment Precision:** KOEO plausibility checks compare MAP, Baro, and Boost sensors (`> 50 hPa` divergence triggers fault). Geometrically, just **`0.6°`** of forward camera misalignment can cut AEB reaction window by up to **60%** (e.g., `1.5 s -> 0.9 s`), making **static target calibration** (level floor, laser-aligned target boards, OEM-spec windshield optics) and **dynamic road calibration** mandatory after windshield, bumper, suspension, or alignment work.

---

## 7. SDVs, A/B OTA Rollback, Cybersecurity, and Functional Safety

### A/B Atomic OTA Partition Rollback

```text
[Active Partition A: Known-Good Firmware] <--- (Automatic Watchdog Rollback on Fault)
                                                          ^
[Inactive Partition B: Background Download]               |
       |                                                  |
       v                                                  |
[Secure Bootloader: Cryptographic Signature & Hash Check] |
       |                                                  |
       v                                                  |
[Reboot & Partition Swap to B] --> [Runtime Monitor OK?] -+-- NO --> Rollback to A
                                           |
                                          YES --> Commit B Active
```

- **SDV Support-Horizon Gap:** Physical vehicles last 15–20 years while cellular modems (3G/4G sunsets), SoCs, and cloud APIs age out in 5–8 years—creating functional obsolescence of remote services, navigation, and digital keys unless offline fallbacks are preserved.

### Cybersecurity Attack Surfaces & Governance (UNECE R155/R156, ISO/SAE 21434)

```text
[Cloud / Cellular / Wi-Fi] ---> [Telematics Control Unit (TCU)] ---+
[RF Relay / Bluetooth / UWB] -> [Passive Keyless Entry / BCM] -----+--> [Secure Gateway Firewall & IDPS]
[OBD-II / Headlight Harness] -> [Physical CAN Injection Node] -----+           |
                                                                               v
                                                                 [Safety-Critical Control Buses]
```

- **Defense vs. Right-to-Repair:** Secure gateways block unauthorized CAN writes (preventing headlight-harness CAN injection and rogue key cloning) using dynamic PKI/cloud certificates (`UDS 0x29`), while creating tension over independent-shop access to legitimate diagnostics and calibration.
- **ISO 26262 Functional Safety:** HARA combines Severity (`S0–S3`), Exposure (`E0–E4`), and Controllability (`C0–C3`) into **ASIL A–D** (BMS HV isolation, ABS/ESC, EPS, Restraints, and ADAS trajectory control require **ASIL D**).

---

## 8. E/E Failure Modes, Claims Translation & Assistant Imitation Patterns

### Claims Translation Layer

| Colloquial Claim | Engineering E/E Translation | Primary Measurable Variables |
|---|---|---|
| **"Electrical gremlin"** | Intermittent high-resistance ground, terminal pin-fit loss, or low-voltage sag causing erratic plausibility faults. | Ground `V_drop > 0.1 V`, pin drag, resting 12V OCV |
| **"Software is buggy"** | Unhandled state exception, timing overrun, un-reset NVRAM adaptation, or mismatched ECU SW version. | Watchdog reset counters, UDS `0x22` SW IDs, adaptation state |
| **"ADAS fails in bad weather"** | Optical/radar attenuation or missing lane markings forcing graceful degradation handover. | Fusion confidence score, heater/washer state |
| **"Needs dealer-only scan"** | Secure gateway blocks unauthenticated UDS write/calibration commands without PKI token. | Gateway auth tier (`0x27`/`0x29`), OEM portal access |

### Assistant Imitation Patterns (Before / After)

#### Pattern 1: Interpreting `0 Ω` vs. `OL` on a Dead High-Speed CAN Bus
- **Naive:** *"Your multimeter reads `0 Ohms` across pins 6 and 14, which means both 120-Ohm termination resistors are missing or unplugged."*
- **Canon (`H-EES`):** *"Check your circuit physics: missing both 120 Ω terminators yields an **open circuit (`∞ Ω` / OL)**, not `0 Ω`. A reading near `0 Ω` with battery power disconnected proves a direct **short between `CAN_H` and `CAN_L`** (or an internally shorted transceiver pulling the pair together). Unplug branch junctions/modules systematically until resistance jumps back toward `60 Ω` or `120 Ω`."*

#### Pattern 2: Responding to Five Simultaneous Dash Warnings After a Wheel Impact
- **Naive:** *"You have ABS, Traction Control, Regen Braking, Power Steering, and Forward Collision faults—your central computer or gateway has failed."*
- **Canon (`H-EES`):** *"Trace network causality before condemning a controller. All five systems consume the wheel-speed broadcast published by the ABS/ESC module. Pull UDS DTCs with freeze-frames across all modules and inspect the impacted corner's wheel-speed sensor and harness first—a single severed sensor wire routinely cascades into five downstream disable warnings."*

---

## 9. Compact RAG-Ready Artifact: `H-EES` Seven-Path E/E Record

```yaml
artifact_id: H-EES
owning_report: Report H (Automotive Electrical, Electronic, and Software Systems)
purpose: Isolate electrical, network, sensor, ADAS, and software faults from physical layer up before condemning modules.
fields:
  layer_1_power_ground: <12V resting OCV & loaded voltage, ground V_drop (<0.1V), parasitic draw (<50mA), HV pre-charge/contactor state>
  layer_2_physical_bus: <CAN resistance (60 Ohm healthy / 120 Ohm 1-term / OL 0-term / ~0 Ohm short), pin tension, harness chafe>
  layer_3_signal_sensor: <KOEO plausibility match, DSO raw waveform (flyback/pintle/commutator), ADAS optical/radar alignment>
  layer_4_control_software: <DTC + freeze-frame context, UDS SW versions, NVRAM adaptations cleared?, A/B OTA rollback state>
  layer_5_safety_security: <ASIL fail-safe vs fail-operational state, secure gateway auth requirement, CAN-injection/relay risk>
```

---

## 10. Boundary Discipline, Source Tradeoffs & Doctrine Capsule

- **Boundary Discipline:** Report H owns low-voltage power distribution, vehicle networks, sensors/actuators, UDS/DSO diagnostics, ADAS compute/calibration, SDV/OTA lifecycle, cybersecurity, and ISO 26262 safety logic. HV propulsion conversion belongs to **[Report E](#e-automotive-propulsion-systems---internal-combustion-hybrid-electric-fuel-air-heat-and-drivetrain-logic)**, cabin ergonomics to **[Report G](#g-automotive-body-cabin-and-human-interface-systems---exterior-design-interior-ergonomics-safety-space-visibility-comfort-and-meaning)**, statutory cybersecurity/recall regulations to **[Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md)**, and full shop diagnostic discipline to **[Report N](../by-report/n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** Always rank **direct oscilloscope/multimeter physical measurements** over buffered scan-tool PIDs, and **OEM wiring diagrams + freeze-frame causality** over generic DTC parts-cannon guesses.

> **Doctrine Capsule (`H-EES`):** *Diagnose from the bottom up: clean power and sub-0.1 V grounds first, physical bus impedance and pin fit second, raw oscilloscope waveforms and plausibility third, and software/module condemnation last. A DTC is a clue, never a shopping list.*

---

## 11. What Report H Gives the Canon

- **To [Report I](#i-automotive-manufacturing-supply-chain-and-quality-systems---factories-suppliers-materials-tolerances-cost-structures-and-production-reality) (`I-MFG`):** DoIP 100BASE-T1 factory flashing, backed-out pin risk, and `0.6°` EOL ADAS tunnel calibration tolerances.
- **To [Report J](#j-automotive-market-ownership-and-lifecycle-economics---buying-selling-depreciation-financing-insurance-maintenance-cost-and-residual-value) (`J-TCO`):** ADAS sensor calibration economics, windshield optical requirements, and SDV support-horizon depreciation risk.
- **To [Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`):** ISO 26262 ASIL compliance, UNECE R155/R156 CSMS/SUMS obligations, and right-to-repair gateway tensions.
- **To Reports N & O (`N-DFM`, Unified Execution):** Exact CAN impedance triage, loaded ground-drop thresholds, DSO injector/feed-pump signatures, and UDS verification gates.

---

## 12. Primary Anchor Bibliography

- ISO 26262:2018. *Road vehicles — Functional safety* (Parts 1–12). International Organization for Standardization.
- ISO 14229-1:2020. *Road vehicles — Unified diagnostic services (UDS) — Part 1: Application layer*. International Organization for Standardization.
- ISO 11898-1 & 11898-2. *Road vehicles — Controller area network (CAN)*. International Organization for Standardization.
- ISO/SAE 21434:2021. *Road vehicles — Cybersecurity engineering*. International Organization for Standardization / SAE International.
- UNECE Regulations No. 155 & No. 156. *Cyber Security Management System (CSMS) and Software Update Management System (SUMS)*. United Nations Economic Commission for Europe.
- IEEE 802.3bw (`100BASE-T1`), 802.3bp (`1000BASE-T1`), & 802.3cg (`10BASE-T1S`). *Automotive Ethernet Physical Layer Specifications*. IEEE Standards Association.
- AUTOSAR. *SOME/IP Protocol Specification*. AUTOSAR Consortium.
- Robert Bosch GmbH. (2022). *Bosch Automotive Handbook* (11th ed.). Wiley.
- Halderman, J. D. (2020; © 2021). *Automotive Electricity and Electronics* (6th ed.). Pearson.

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

- **Boundary Discipline:** Report I owns factory forming, joining, paint, final assembly, battery cell/pack production, supplier logistics, IATF 16949 quality tools, and warranty-to-recall feedback loops. Collision/TCO valuation belongs to **[Report J](#j-automotive-market-ownership-and-lifecycle-economics---buying-selling-depreciation-financing-insurance-maintenance-cost-and-residual-value)**, statutory recall law to **[Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md)**, lifecycle environmental mining/manufacturing emissions to **[Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md)**, and shop-floor fault isolation to **[Report N](../by-report/n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** Always reconcile owner forums (self-selected high-salience failures) against plant/model-year/VIN traceability and statistical warranty data before generalizing across an entire brand.

> **Doctrine Capsule (`I-MFG`):** *Quality is not an aesthetic slogan or a country of origin—it is statistical process capability (`Cpk`), verified measurement systems (`MSA`), mature supplier PPAPs, and disciplined poka-yoke gates surviving real-world cost pressure.*

---

## 10. What Report I Gives the Canon

- **To [Report J](#j-automotive-market-ownership-and-lifecycle-economics---buying-selling-depreciation-financing-insurance-maintenance-cost-and-residual-value) (`J-TCO`, Vol. 2):** Factory CAPEX/amortization grammar, gigacasting vs. steel collision repair economics, and warranty-reserve math.
- **To [Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`, Vol. 3):** `0.6°` ADAS EOL calibration tolerances, battery leak/isolation testing gates, and NHTSA/UNECE recall isolation mechanics.
- **To [Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`, Vol. 3):** Battery cell dry-room energy overhead (`-40 °C` / `-73 °C`), scrap rates, and embedded manufacturing footprints.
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

---

# J. Automotive Market, Ownership, and Lifecycle Economics - Buying, Selling, Depreciation, Financing, Insurance, Maintenance Cost, and Residual Value

## 1. Abstract

This report closes **Volume 2** of *Stunspot's Guide to Automotive Systems* (**Report J**) by modeling vehicles as **depreciating physical assets, leveraged financial liabilities, insurable risk pools, and commercial productivity tools**. Grounded in retail finance mathematics, fleet cost-per-mile accounting, and empirical collision/degradation data, Report J tracks wholesale market bifurcation (MUVVI & CALE snapshots), dealership floorplan turn-time erosion, EV battery SOH aging versus temporary winter range loss, Thatcham mega-casting versus AAA/Mitchell/IIHS ADAS collision severity, title branding and exact Song-Beverly Lemon Law buyback math, lease Money Factor mechanics and F&I markups, commercial fleet maintenance CPM and KPIs, and collector-market bifurcation—codified in the reusable `J-TCO` Lifecycle Ledger.

---

## 2. Inherited Foundations and Governing Economic Thesis

**Inherited from Volume 1 & Reports E–I (`A-RML`, `A-DCV`, `E-PWR`, `F-DYN`, `G-HMI`, `H-EES`, `I-MFG`):** Every physical design decision—battery chemistry, mega-casting repairability, ADAS bumper placement, factory launch maturity, and duty cycle—converts directly into depreciation, insurance severity, financing cost, maintenance spend, and residual value.

**Governing Thesis:** *Sticker price is the least informative number on the window. True automotive economics is governed by Total Cost of Ownership (TCO): depreciation curve shape, capital carrying cost, sensor/structural collision severity, battery/drivetrain health verification, and holding-time discipline.*

---

## 3. Wholesale Market Bifurcation and Dealership Floorplan Mechanics

### Wholesale Stabilization vs. Powertrain Equity Divergence (2025–Early 2026 Market Snapshot)
Following early-decade supply shocks, U.S. wholesale pricing returned toward normal seasonal depreciation—closing late 2025 at a **Manheim Used Vehicle Value Index (MUVVI)** baseline of **205.5** (`+0.4% YoY`) with early-2026 used EV wholesale values recovering (`+7.9% YoY` in Q1 2026 vs. `+6.0%` non-EV) as new-EV price wars moderated and SOH diagnostics matured.

The **Three-Year-Old Cox Automotive Lease Equity (CALE)** snapshot for MY2021–MY2023 illustrates how new-price cuts and Wright's Law battery cost declines exposed lessors to asymmetric residual losses:

| Powertrain | MY2021 Lease Equity | MY2022 Lease Equity | MY2023 Lease Equity | Historical Residual Pattern |
|---|---|---|---|---|
| **BEV** | `-$4,315` | `-$7,469` | `-$8,760` | Severe 2021–2023 residual drop; wholesale stabilizing in 2025–2026 |
| **ICE** | `+$2,308` | `-$682` | `-$10,000` (lower-bound cohort) | Normalized back toward pre-pandemic seasonal curves |
| **HEV** | `+$3,338` | `+$1,553` | `+$1,331` | Strongest multi-year lease-equity retention |
| **PHEV** | `-$5,256` | `-$6,985` | `-$10,000` (lower-bound cohort) | High sensitivity to incentives and dual-drivetrain complexity |

### Dealership Floorplan Financing & Holding-Cost Erosion
Retail dealerships operate as leveraged inventory trading floors financed via title-backed **floorplan credit lines**:

| Floorplan Parameter | New Inventory | Used Inventory | Specialty / EV Sublimits |
|---|---|---|---|
| **Advance Rate** | `95–100%` of invoice | `75–90%` of wholesale book | Restricted lower advance rates |
| **Interest Pricing** | `SOFR + 200–400 bps` | `SOFR + 200–400 bps` | `SOFR + 300–450 bps` |
| **Aging & Curtailments** | Up to 120 days; curtailments after 90 days | Strict 60–90 days; monthly 10% cash paydowns | Cap ~60 days; rapid curtailment |

```text
Daily Holding Cost:
HC_day = (Monthly Floorplan Interest + Lot Maintenance + Insurance + Overhead) / Active Inventory Days
```

- **Turn-Time Compression Example:** While direct floorplan interest alone averaged `~$7.60–$7.90/day` on new cars in late 2025, full loaded daily holding costs (land, ads, insurance, carry) on used units frequently exceed `$40/day`. On an auction unit budgeted for `$3,000` gross profit, sitting **60 days at `$44.63/day`** burns **`$2,677.80`** in carry, collapsing net gross to **`$322.20`**. Elevated rates (`SOFR + 400 bps`) and ~88 days' supply turned 2021's positive floorplan credit income back into a rising net expense (`+39%` mid-2025), forcing sharp dealers to prioritize **turn velocity** over waiting for top-dollar front-end gross.

---

## 4. Depreciation Physics, Battery SOH, and Collision Economics

### Battery State of Health (SOH) vs. Temporary Cold-Weather Range Loss
While ICE depreciation follows classic curves (`~15–20%` Year 1, `~10–12%/yr` stabilizing), used EV valuation tracks verifiable **Battery State of Health**: `SOH = (Usable_kWh_current / Usable_kWh_nominal) × 100`.

Longitudinal Geotab telematics across 22,700+ fleet EVs (21 makes/models) establish predictable aging rates (baseline average ~`2.3%/yr`, modern thermally managed packs down to `~1.4%/yr`):

| Charging Cohort | DC Fast Charge (DCFC) Share | Mean Annual SOH Fade | Linear 8-Yr Retention | Compound 8-Yr Retention `(1 − r)⁸` |
|---|---|---|---|---|
| **Low-Frequency DCFC** | `< 12%` of sessions | `1.5% / yr` | `88.0%` | `88.6%` |
| **High-Frequency, `< 100 kW`** | `> 12%` of sessions | `2.2% / yr` | `82.4%` | `83.7%` |
| **High-Frequency, `> 100 kW`** | `> 12%` of sessions | `3.0% / yr` | `76.0%` | `78.4%` |

- **Calendar vs. Cyclic Aging:** Hot climates (`> 35%` of days `> 25 °C`) add `~0.4%/yr` SEI calendar fade. Daily `20–80%` SOC extends NMC longevity; LFP chemistry tolerates/requires periodic `100%` BMS top-balancing.
- **Cold Weather ≠ Permanent Damage:** At `-7 °C (20 °F)`, temporary range drops `20–40%` due to `3–5 kW` resistive cabin heating (mitigated by heat pumps) and higher electrolyte viscosity capping peak power/regen. Cold temperatures actually *slow* irreversible chemical calendar aging.

### Collision Economics: Mega-Castings vs. ADAS Calibration Severity
- **Thatcham Research Mega-Casting Finding (Nuanced Engineering Reality):** When designed with modular bolted crush rails and OEM-approved sectioning procedures, mega-castings do *not* automatically total cars on minor impacts:
  - Low-speed (`15 km/h`): zero casting damage; modular bolted rear rail part `~$42 (£31)`.
  - Partial sectioning (Model Y mega-cast vs. Model 3 steel subframe): **`-$2,932 (£2,167)` cheaper**; full sub-assembly swap **`-$702 (£519)` cheaper**; `25 km/h` casting component `~$969 (£716)`.
  - **The Catch:** Cracks in structural zones cannot be conventionally welded—requiring OEM-certified bonding/tooling and ultrasonic/dye-penetrant NDT. Without OEM repair procedures or when labor + parts breach ACV thresholds, total-loss frequency spikes.
- **ADAS Severity Inflation (Mitchell, AAA, IIHS-HLDI):** While AEB cuts rear-end crash *frequency* roughly in half, sensor placement inside crush zones inflates claim *severity*. Mitchell 2025 data showed U.S. BEV average collision severity at **`$6,395`** vs. **`$5,105`** for ICE (averaging `1.70` vs. `1.54` calibrations per estimate). AAA component studies show ADAS share of total repair cost:

| Collision Scenario | Avg. Total Estimate | ADAS Parts + Calibration | ADAS Cost Share | Primary Cost Driver |
|---|---|---|---|---|
| **Frontal Impact** | `$11,708` | `$1,541` | `13.2%` | Forward radar/camera, brackets, dynamic calibration |
| **Side Mirror Strike** | `$1,508` | `$1,067` | `70.8%` | Surround camera, BSM indicator, cross-traffic radar |
| **Rear Bumper Hit** | `$1,698` | `$685` | `40.9%` | Ultrasonic sensors, rear radar mounting alignment |
| **Windshield Swap** | `$1,440` | `$360` | `25.4%` | Camera remount + static optical targeting |

---

## 5. Title Branding, Exact Lemon Law Math, Financing, and Compliance Fees

### Title Branding Valuation Matrix

| Title Status | Legal Trigger | Resale Penalty | Insurance & Financing Reality |
|---|---|---|---|
| **Clean** | No statutory total-loss brand (may still have accident diminished value) | Baseline (`0%`) | Full coverage & standard lending |
| **Salvage** | Total loss exceeding state threshold (commonly ~`75%` of ACV) | `>= 50%` discount | Not road-legal; virtually unfinanceable |
| **Rebuilt** | Repaired & state-inspected former salvage | `20–40%` discount | Many carriers deny comp/collision; restricted short-term loans |
| **Lemon Buyback** | OEM-repurchased statutory warranty defect | `15–40%` discount | Insurable once repaired; permanent disclosure brand |

### Lemon Law Buyback Formula (California Song-Beverly Model)
When an OEM repurchases a qualifying vehicle, the OEM pays off the **outstanding loan balance directly to the lienholder** as a separate disbursement. The **consumer's net cash refund** recovers all cash contributed minus the statutory mileage usage offset (never subtract the loan payoff from the consumer's refund):

```text
Fee_usage  = (Miles_at_First_Repair_Attempt / Statutory_Life_Miles) * Purchase_Price
             (California statutory life = 120,000 miles for passenger vehicles)

Refund_net = (Down_Payment + Monthly_Payments_Made + Collateral_Taxes_and_Fees + Incidentals)
             - Fee_usage
(Separate OEM action: OEM pays Remaining Loan Balance directly to lienholder.)
```

**Worked Example:** Purchase price `$38,500`; first steering-defect repair attempt at `6,200 miles`; buyer paid `$4,000` down, `$9,100` in monthly payments, `$3,775` in collateral taxes & registration fees, and `$340` in defect-related towing:
1. `Fee_usage = (6,200 / 120,000) × $38,500 = $1,989.17`
2. `Total Cash Contributed = $4,000 + $9,100 + $3,775 + $340 = $17,215.00`
3. `Refund_net to Consumer = $17,215.00 − $1,989.17 = $15,225.83` *(plus full OEM payoff of the remaining loan balance; willful violations can add up to 2× civil penalties).*

### Financing & Lease Mathematics (Money Factor & F&I Markups)
- **Money Factor Conversion:** `APR (%) = MF × 2,400`  *(e.g., `MF = 0.00250` equals `6.0% APR`)*.
- **Monthly Lease Components:**
  - `Payment_depreciation = (Cap_Cost − Residual_Value) / Term_Months`
  - `Payment_finance = (Cap_Cost + Residual_Value) × MF` *(charged on the sum because lessor carries the entire asset value)*
  - `Total_Monthly = (Payment_depreciation + Payment_finance) × (1 + Tax_Rate)` *(in monthly-tax states)*
- **Worked Example (`$50,000` MSRP, `50%` residual = `$25,000`, negotiated Cap Cost `$42,000`, `36 mo`, `MF = 0.00250`, `6%` tax):**
  - Depreciation: `($42,000 − $25,000) / 36 = $472.22`
  - Finance: `($42,000 + $25,000) × 0.00250 = $167.50`
  - Base: `$639.72` → With `6%` tax (`$38.38`) = **`$678.10/mo`**.
- **F&I Buy-Rate Markup:** Marking up MF by `+0.00050` (`+1.2% APR`) on `$67,000` (`Cap + Residual`) silently adds **`$33.50/mo`** (`$1,206` extra dealer profit over 36 months).
- **Risk Transfer:** Leasing buys a **put option on residual collapse**—protecting consumers against rapid new-model price cuts (as seen in 2021–2023 EVs) at the cost of perpetual mileage/equity constraints.
- **Fiscal Fee Stacking Example (Illinois + Chicago):** One-time title `$165`, annual state registration `$151`, EV surcharge `+$100`, Chicago wheel tax `$93.52` (`< 4,500 lb`) or `$126.02` (`> 4,500 lb`). Annual recurring compliance jumps from `$244.52` (ICE sedan) to `$377.02` (heavy EV SUV).

---

## 6. Commercial Fleet Accounting and Collector-Market Bifurcation

### Total CPM vs. Maintenance-Only CPM Aging Curve
Total operating Cost-Per-Mile equals `CPM_total = (Fixed_Amortization_Insurance_Fees + Variable_Fuel_Maint_Tires_Driver) / Total_Miles` (often exceeding `$2.00+/mi` for Class 8 tractors when driver labor and fuel are included). Isolating **Maintenance-Only CPM** exposes the non-linear aging cliff:

| Fleet Asset Class | Age 0–5 Yr (Maint. CPM) | Age 5–10 Yr (Maint. CPM) | Age 10+ Yr (Maint. CPM) | Target Best-in-Class Maint. CPM |
|---|---|---|---|---|
| **Class 8 Heavy Truck** | `$0.20` | `$0.48` | `$1.10` | `$0.32 – $0.48` |
| **Transit Bus (Diesel)** | `$0.45` | `$0.68` | `$0.85` | `$0.32 – $0.48` |
| **School Bus** | `$0.30` | `$0.42` | `$0.55` | `$0.28 – $0.38` |
| **Delivery Van (Class 3–5)** | `$0.18` | `$0.34` | `$0.52` | `$0.22 – $0.32` |
| **Electric Transit Bus** | `$0.25` | `$0.32` | `$0.40` | `$0.19 – $0.28` |
| **Refuse Truck** | `$0.38` | `$0.64` | `$0.92` | `$0.42 – $0.58` |

- **The 10-Year Maintenance Cliff:** Fleet units `> 10 years` old run only ~`12%` of total miles yet absorb **`~33.5%`** of maintenance spend; reactive breakdown repairs cost **3× to 9×** planned preventive maintenance.
- **Core Fleet KPIs:** Availability Rate (`Available / Fleet × 100`), Planned-to-Unplanned PM Ratio (`>= 80%` target), Parts Share (`40–60%`), Repeat Repair Rate (`< 5%` within 30–90 days).

### Collector & Enthusiast Market Bifurcation (2025–2026 Snapshot)
While broad market activity cooled (Hagerty Market Rating `~59.01`), collector pricing bifurcated sharply: blue-chip eight-figure exotics and low-production modern classics (Ferrari Enzo, Porsche Carrera GT, documented 1990s JDM icons like the Integra Type R reaching `$212,000` in July 2025, clean C6 Z06, Civic Si) held firm among ultra-high-net-worth and peak-earning Gen X/Millennial buyers, while sub-`$250k` driver-grade classics softened under rising specialist labor, parts scarcity, and storage inflation.

---

## 7. Economic Failure Modes & Assistant Imitation Patterns

| Failure Mode | Typical Error | Canon Repair Move (`J-TCO`) |
|---|---|---|
| **Monthly-Payment Blindness** | Optimizing monthly payment via 84-month high-APR loans or hidden MF markups. | Audit **out-the-door Cap Cost, APR (`MF × 2,400`), total interest, and 5-yr TCO**. |
| **EV Battery Guessing** | Pricing a used EV by odometer alone without checking SOH or DCFC history. | Require **verified BMS/independent SOH report** + climate/DCFC cohort check. |
| **ADAS Insurance Blindspot** | Assuming safety tech always lowers total insurance cost. | Separate crash *frequency* drop from sensor/calibration *severity* spike before buying. |
| **Lemon Math Double-Deduction** | Subtracting remaining loan balance from the consumer's Song-Beverly cash refund. | Pay off lienholder separately; refund `Cash Contributed − Fee_usage` to consumer. |
| **Maintenance vs. Total CPM Confusion** | Mistaking `$0.48/mi` Class 8 maintenance CPM for all-in trucking cost. | Explicitly declare scope: **Maintenance-Only CPM** vs. **Full Operating CPM**. |

### Assistant Imitation Patterns (Before / After)

#### Pattern 1: Auditing a Dealer Lease Quote
- **Naive:** *"A `$678/month` lease on a `$50,000` SUV with a `0.00300` money factor looks reasonable—just ask if they can drop the monthly payment by `$20`."*
- **Canon (`J-TCO`):** *"Convert the money factor first: `0.00300 × 2,400 = 7.2% APR`. If the captive lender's base buy rate is `0.00250` (`6.0%`), that `+0.00050` F&I markup silently adds `$33.50/month` (`$1,206` over 36 months) on `$67,000` of Cap + Residual. Negotiate **three numbers separately**: (1) Cap Cost before fees, (2) base buy-rate Money Factor, and (3) exact Residual %, ignoring the monthly payment until those three lock."*

#### Pattern 2: Evaluating a Rebuilt-Title Used EV Priced 25% Below Market
- **Naive:** *"A 25% discount on a rebuilt-title EV is a steal if it drives straight and charges."*
- **Canon (`J-TCO` + `I-MFG`):** *"A `25%` discount sits at the shallow end of the standard `20–40%` rebuilt-title liquidity penalty, leaving zero margin for EV-specific structural risk. Require: (1) full pre-repair salvage photos confirming zero battery-tray or structural casting fracture (NDT if mega-cast), (2) verified BMS SOH report, (3) OEM-certified ADAS calibration receipts, and (4) written comprehensive/collision insurance + financing quotes **before** making an offer."*

---

## 8. Compact RAG-Ready Artifact: `J-TCO` Lifecycle Economics Ledger

```yaml
artifact_id: J-TCO
owning_report: Report J (Automotive Market, Ownership, and Lifecycle Economics)
purpose: Convert purchase, lease, fleet, insurance, or resale questions into transparent total-cost and risk math.
fields:
  transaction_structure: <cash | loan (APR/term) | lease (Cap Cost, Residual %, MF*2400 buy rate vs quote)>
  depreciation_and_residual: <powertrain equity curve, title status (clean/rebuilt/lemon), launch-year & collector factors>
  asset_health_driver: <ICE major service cliff | EV verified SOH %, DCFC share, climate penalty>
  insurance_and_repair_severity: <ADAS calibration exposure, mega-casting NDT/sectioning path, local registration/EV fees>
  cpm_and_exit_gate: <Maint-Only CPM vs Total CPM (or 5-yr TCO), 10-yr maintenance cliff, walk-away price ceiling>
```

---

## 9. Boundary Discipline, Source Tradeoffs & Doctrine Capsule

- **Boundary Discipline:** Report J owns depreciation, financing/lease math, floorplan economics, collision/insurance severity, title branding, Lemon Law recovery math, fleet CPM, and collector valuation. Regulatory compliance mandates belong to **[Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md)**, environmental/subsidy transition economics to **[Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md)**, and pre-purchase physical/OBD inspection execution to **Reports N & O**.
- **Source Conflict Rule:** Date every market index or repair-severity figure explicitly (`2025–early 2026` MUVVI/CALE/Mitchell/Hagerty snapshots) and never extrapolate short-term wholesale spikes or promotional subsidies as permanent structural law.

> **Doctrine Capsule (`J-TCO`):** *Price the whole lifecycle, not the monthly payment. Verify SOH, title provenance, ADAS insurance severity, and buy-rate financing separately—and never let sunk cost or holding time hide an aging maintenance cliff.*

---

## 10. What Report J Gives the Canon

- **To [Report K](../by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`, Vol. 3):** Actuarial link between regulatory ADAS mandates, crash-frequency reduction, and collision-severity inflation.
- **To [Report L](../by-report/l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`, Vol. 3):** EV depreciation volatility, SOH resale confidence, registration fee surcharges, and fleet electrification CPM triggers.
- **To Reports N & O (`N-DFM`, Unified Execution, Vol. 4):** Direct financial math feeding **Template 8 (Ownership Cost Forecast)**, **Template 10 (Buy/Walk-Away Synthesis)**, and **Template 2 (Repair Priority / Total-Loss Triage)**.

---

## 11. Primary Anchor Bibliography

- Cox Automotive / Manheim. (2025–2026). *Manheim Used Vehicle Value Index (MUVVI) & Three-Year-Old Cox Automotive Lease Equity (CALE) Reports*.
- Geotab. (2024–2026). *EV Battery Health Longitudinal Telematics Analysis* (22,700+ fleet vehicles).
- Thatcham Research. (2024–2025). *Mega-Casting Repairability and Collision Structural Assessment Study*.
- Mitchell International. (2025). *Plugged-In: EV Collision Insights Report*.
- AAA (American Automobile Association). (2023–2024). *Advanced Driver Assistance Systems (ADAS) Repair Cost Analysis*.
- IIHS / HLDI (Insurance Institute for Highway Safety / Highway Loss Data Institute). *Collision Claim Frequency vs. Severity Analyses for AEB-Equipped Vehicles*.
- California Civil Code § 1793.2–1793.22 (*Song-Beverly Consumer Warranty Act* — Statutory Mileage Offset & Repurchase Formula).
- ATRI (American Transportation Research Institute). *An Analysis of the Operational Costs of Trucking*.
- Hagerty Valuation Tools / Hagerty Insider. (2025–2026). *Hagerty Market Rating & Collector Vehicle Valuation Indices*.
