---
type: Reference
title: "H. Automotive Electrical, Electronic, and Software Systems - Sensors, Networks, Control Modules, Diagnostics, ADAS, Infotainment, and Software-Defined Vehicles"
description: "This report continues Volume 2 of Stunspot's Guide to Automotive Systems (Report H) by treating the modern vehicle as a distributed cyber-physical control system operating across -40 °C to +125 °C, vibration, moisture, road salt, and EMI."
tags:
  - automotive-systems
  - vehicle-engineering
  - automotive
  - electrical
  - electronic
  - software
  - h-ees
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
  - id: canon-g-hmi
    resource: "/g-automotive-body-cabin-and-human-interface-systems.md"
    title: "G. Automotive Body, Cabin, and Human Interface Systems - Exterior Design, Interior Ergonomics, Safety Space, Visibility, Comfort, and Meaning"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039236"
    title: "Stunspot's Guide to Automotive Systems (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report H (9 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Automotive Systems"
x-cd-canon-version: "1.2"
x-cd-report-code: "H"
x-cd-artifact-id: "H-EES"
x-cd-volume: "Volume 2. E-J — Automotive Systems Operating Domains: Where the Real Work Happens"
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

- **Boundary Discipline:** Report H owns low-voltage power distribution, vehicle networks, sensors/actuators, UDS/DSO diagnostics, ADAS compute/calibration, SDV/OTA lifecycle, cybersecurity, and ISO 26262 safety logic. HV propulsion conversion belongs to **[Report E](./e-automotive-propulsion-systems.md)**, cabin ergonomics to **[Report G](./g-automotive-body-cabin-and-human-interface-systems.md)**, statutory cybersecurity/recall regulations to **[Report K](./k-automotive-safety-regulation-and-compliance-systems.md)**, and full shop diagnostic discipline to **[Report N](./n-automotive-failure-modes-and-diagnostic-logic.md)**.
- **Source Conflict Rule:** Always rank **direct oscilloscope/multimeter physical measurements** over buffered scan-tool PIDs, and **OEM wiring diagrams + freeze-frame causality** over generic DTC parts-cannon guesses.

> **Doctrine Capsule (`H-EES`):** *Diagnose from the bottom up: clean power and sub-0.1 V grounds first, physical bus impedance and pin fit second, raw oscilloscope waveforms and plausibility third, and software/module condemnation last. A DTC is a clue, never a shopping list.*

---

## 11. What Report H Gives the Canon

- **To [Report I](./i-automotive-manufacturing-supply-chain-and-quality-systems.md) (`I-MFG`):** DoIP 100BASE-T1 factory flashing, backed-out pin risk, and `0.6°` EOL ADAS tunnel calibration tolerances.
- **To [Report J](./j-automotive-market-ownership-and-lifecycle-economics.md) (`J-TCO`):** ADAS sensor calibration economics, windshield optical requirements, and SDV support-horizon depreciation risk.
- **To [Report K](./k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`):** ISO 26262 ASIL compliance, UNECE R155/R156 CSMS/SUMS obligations, and right-to-repair gateway tensions.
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
