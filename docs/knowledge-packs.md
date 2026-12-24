---
title: Knowledge Packs
description: Verified pack sizes, canonical source authority, and upload format selection for Stunspot's Guide to Automotive Systems.
---

# Knowledge Packs — Stunspot's Guide to Automotive Systems

This repository is organized for AI/RAG ingestion. The same **v1.2** canon is available in three packaging formats: individual source reports, grouped compiled packs, and a whole-corpus omnibus.

**Canonical source authority:** The 15 individual files in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/by-report) are the canonical source reports. Files in `knowledge-packs/compiled-packs/` and `knowledge-packs/omnibus/` are derived packaging copies deterministically compiled from those source reports. If a compiled pack or omnibus ever disagrees with a source report, the file in `knowledge-packs/by-report/` wins. Avoid indexing multiple pack tiers into the same retrieval store unless deduplication is enabled.

The suitable format depends on your target platform's file limits, retrieval behavior, context-window strength, and need for citation precision. Non-Git users can also [download the latest release ZIP](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) directly.

---

## Recommended Default

Use the **compiled packs** unless you have a specific reason not to.

They preserve major conceptual groupings while avoiding both extremes: fifteen separate files or one single omnibus file. For many AI projects, that four-file set (`397 KB` total) is the best practical balance.

The compiled-pack set covers **Vol. 1 (A–D)**, **Vol. 2 (E–J)**, **Vol. 3 (K–M)**, and **Vol. 4 (N–O)**, matching the full A–O source-report sequence.

---

## Pack Types

| Pack | Files | Verified Size | Path | Best Use |
|---|---:|---|---|---|
| **Source reports** *(Canonical authority)* | 15 | **425 KB** total (`22 KB–42 KB` each) | [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/by-report) | Precise retrieval, selective upload, citation, auditing, editing, and production RAG chunking. |
| **Compiled packs** *(Recommended default)* | 4 | **397 KB** total (`61 KB–150 KB` each) | [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/compiled-packs) | Recommended default for many AI tools: grouped full-canon coverage with low file count. |
| **Omnibus** | 1 | **401 KB** | [`knowledge-packs/omnibus/`](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/omnibus) | One-file import, local archive, broad search, or robust long-context/RAG systems. |

---

## Use and Recovery

1. **Choose the smallest unit that covers your task.** Check your platform's file-size, file-count, and privacy rules before uploading.
2. **Confirm clean ingestion.** Verify that the workspace accepted the entire file without silent truncation.
3. **Run a quick retrieval probe.** Ask one domain-specific question (such as checking a `0.00300` lease Money Factor plus 4 mm pads and no CEL) and confirm the model applies `J-TCO`, `N-DFM`, and Report O's quantitative gates instead of generic advice.
4. **Recover cleanly if upload or retrieval degrades:**
   - Upload rejected or truncated → step down **Omnibus (`401 KB`) → Compiled Packs (`61 KB–150 KB`) → Individual Source Reports (`22 KB–42 KB`)**.
   - Retrieval feels diffuse or ignores the canon → load only the 1–2 matching volumes or reports and name the target Canon ID in your prompt.
   - Duplicate citations appear → remove overlapping pack tiers so only **one** format is indexed.

For the full loading procedure, starter instructions, and troubleshooting table, see [How to Use This Canon](./how-to-use-this-canon.md).

---

## Which Format Should I Upload?

### Use source reports when you need precision

Source reports (`22 KB–42 KB` each) are best when the AI system needs to cite, retrieve, or reason at report-level granularity. They are also the safest format for a production RAG pipeline because each file has a stable topic boundary, Canon ID, and path.

Use source reports for:

- citation-aware answers
- selective upload by task
- document-level provenance
- retrieval indexes
- report editing or review
- tasks that need the narrowest possible report-level citation trail

### Use compiled packs when you need practical coverage with fewer files

Compiled packs (`61 KB–150 KB` each) are best for AI project knowledge slots, NotebookLM-style systems, and long-context workspaces where file count is limited but structure still matters.

Use compiled packs for:

- general automotive reasoning assistants
- model-facing project knowledge
- broad Q&A where citation precision is useful but not strict
- purchase guidance, repair planning, and ownership analysis workflows that need multiple domains at once
- full A–O coverage with fewer files than the source-report set

### Use the omnibus when the system handles large files well

The omnibus (`401 KB`) is the entire canon in one Markdown file. It is convenient, but it can dilute pinpoint retrieval in weaker RAG pipelines.

Use the omnibus for:

- one-file import
- local archive
- full-corpus search
- robust long-context systems
- systems where file-count limits matter more than retrieval precision

---

## Source Reports (`knowledge-packs/by-report/`, 15 files, 425 KB)

The source reports are the canonical individual units of the corpus:

- [A. Automotive Systems Reality Model — Mobility, Machines, Markets, and Institutions as One Causal System](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/a-automotive-systems-reality-model.md) (`42 KB`)
- [B. Automotive Systems Physics — Motion, Energy, Traction, Heat, Structure, and Control](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/b-automotive-systems-physics.md) (`31 KB`)
- [C. Automotive Systems Architecture — Platforms, Packaging, Interfaces, Modularity, and Design Constraint Logic](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/c-automotive-systems-architecture.md) (`33 KB`)
- [D. Automotive Systems Evolution — Design Eras, Technology Diffusion, Cultural Meaning, and Industrial Change](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/d-automotive-systems-evolution.md) (`23 KB`)
- [E. Automotive Propulsion Systems — Internal Combustion, Hybrid, Electric, Fuel, Air, Heat, and Drivetrain Logic](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/e-automotive-propulsion-systems.md) (`38 KB`)
- [F. Automotive Chassis and Vehicle Dynamics Systems — Suspension, Steering, Brakes, Tires, Handling, Ride, and Road Feel](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/f-automotive-chassis-and-vehicle-dynamics-systems.md) (`27 KB`)
- [G. Automotive Body, Cabin, and Human Interface Systems — Exterior Design, Interior Ergonomics, Safety Space, Visibility, Comfort, and Meaning](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/g-automotive-body-cabin-and-human-interface-systems.md) (`25 KB`)
- [H. Automotive Electrical, Electronic, and Software Systems — Sensors, Networks, Control Modules, Diagnostics, ADAS, Infotainment, and Software-Defined Vehicles](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/h-automotive-electrical-electronic-and-software-systems.md) (`24 KB`)
- [I. Automotive Manufacturing, Supply Chain, and Quality Systems — Factories, Suppliers, Materials, Tolerances, Cost Structures, and Production Reality](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/i-automotive-manufacturing-supply-chain-and-quality-systems.md) (`24 KB`)
- [J. Automotive Market, Ownership, and Lifecycle Economics — Buying, Selling, Depreciation, Financing, Insurance, Maintenance Cost, and Residual Value](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/j-automotive-market-ownership-and-lifecycle-economics.md) (`22 KB`)
- [K. Automotive Safety, Regulation, and Compliance Systems — Crashworthiness, Emissions, Homologation, Liability, Recalls, and Public Risk](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`23 KB`)
- [L. Automotive Energy Transition and Environmental Systems — EV Adoption, Hybridization, Fuels, Charging, Batteries, Emissions, and Infrastructure Burdens](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/l-automotive-energy-transition-and-environmental-systems.md) (`23 KB`)
- [M. Automotive Performance, Motorsport, and Modification Systems — Speed, Durability, Rulesets, Tuning, Aftermarket Engineering, and Competitive Trade-Offs](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/m-automotive-performance-motorsport-and-modification-systems.md) (`23 KB`)
- [N. Automotive Failure Modes and Diagnostic Logic — Breakdowns, Wear, Noise, Leaks, Codes, Misfires, Vibrations, Intermittents, and Root Cause Discipline](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/n-automotive-failure-modes-and-diagnostic-logic.md) (`27 KB`)
- [O. Automotive Execution Artifacts and Practitioner Workflows — Inspection Systems, Service Plans, Buying Checklists, Restoration Maps, Build Sheets, and Decision Tools](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/o-automotive-execution-artifacts-and-practitioner-workflows.md) (`40 KB`)

---

## Compiled Packs (`knowledge-packs/compiled-packs/`, 4 files, 397 KB)

- [Volume 1 (A–D) — Automotive Systems Foundations: How the Field Becomes Legible](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-1-a-d-automotive-systems-foundations-how-the-field-becomes-legible.md) (`125 KB`)  
  Covers the foundational model: automotive reality, physics, architecture, and evolution.

- [Volume 2 (E–J) — Automotive Systems Operating Domains: Where the Real Work Happens](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-2-e-j-automotive-systems-operating-domains-where-the-real-work-happens.md) (`150 KB`)  
  Covers major operating domains: propulsion, chassis, body/cabin/interface, electrical/software, manufacturing, supply chain, and ownership economics.

- [Volume 3 (K–M) — Automotive Systems Constraints and Specialized Modes: Where Conditions Change the Rules](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-3-k-m-automotive-systems-constraints-and-specialized-modes.md) (`61 KB`)  
  Covers safety, regulation, compliance, energy transition, environmental systems, performance, motorsport, and modification systems.

- [Volume 4 (N–O) — Automotive Systems Failure, Diagnosis, and Execution: How Knowledge Becomes Judgment](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-4-n-o-automotive-systems-failure-diagnosis-and-execution-how-knowledge-becomes-judgment.md) (`61 KB`)  
  Covers field judgment: diagnostic logic, failure modes, repair verification, unified multi-lens routing, inspection artifacts, service plans, build sheets, restoration maps, and decision tools.

---

## Omnibus (`knowledge-packs/omnibus/`, 1 file, 401 KB)

- [Stunspot's Guide to Automotive Systems — Complete Omnibus (A–O)](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/omnibus/knowledge-automotive-systems-omnibus.md) (`401 KB`)

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`13` `Reference` reports, `2` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`397 KB`) and the omnibus (`401 KB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
