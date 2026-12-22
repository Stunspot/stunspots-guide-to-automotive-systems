---
title: How to Use This Canon
description: Reliable loading loop, model instructions, reading paths, and troubleshooting for Stunspot's Guide to Automotive Systems.
---

# How to Use This Canon

*Stunspot's Guide to Automotive Systems* is built for model-facing use first and human reading second. Treat it as a structured knowledge substrate for automotive reasoning: definitions, causal models, system boundaries, field diagnostics, lifecycle economics, and execution artifacts.

Use the canon to help an AI system reason more like a careful automotive systems analyst: mechanism-first, evidence-aware, repair-aware, cost-aware, safety-aware, and explicit about uncertainty.

---

## Directory Policy

This repository separates navigation from corpus material.

| Layer | Files | Size | Path | Role |
|---|---:|---|---|---|
| GitHub Pages navigation | — | — | `docs/` | Landing page, canon map, usage guide, knowledge-pack guide, layout, CSS, and brand assets. |
| Source reports *(Canonical authority)* | 15 | **384 KB** (`19 KB–41 KB` each) | `knowledge-packs/by-report/` | 15 canonical individual report files (`A`–`O`). Best for precise retrieval, selective upload, citation, and auditing. |
| Compiled packs *(Recommended default)* | 4 | **390 KB** (`60 KB–146 KB` each) | `knowledge-packs/compiled-packs/` | 4 grouped upload files (`Vol. 1`–`Vol. 4`) for AI projects and RAG workflows that prefer fewer files. |
| Omnibus | 1 | **389 KB** | `knowledge-packs/omnibus/` | Whole-corpus bundle for one-file import, archive, or robust long-context systems. |

There is no `docs/reports/` directory. The source corpus lives in `knowledge-packs/by-report/`. If a derived pack ever disagrees with a source report, the source report wins.

---

## A Reliable Use Loop

Follow this six-step loop to verify that your AI workspace actually loads and applies the canon instead of reciting generic automotive advice:

1. **Choose the smallest useful unit.** Start with 1–2 source reports (`19 KB–41 KB` each) for focused work, or the 4 compiled packs (`390 KB` total) for general automotive project knowledge. Avoid indexing multiple pack tiers together without deduplication.
2. **Check platform limits and privacy.** Verify your tool's current file-size, file-count, context, retention, and privacy policies before uploading—especially if you plan to paste personal VINs, financing contracts, or shop invoices into the same workspace.
3. **Upload and confirm clean ingestion.** Confirm the platform accepted every file without silent truncation, parsing errors, or dropped sections.
4. **Frame the task with a starter instruction.** Instruct the model to keep Tier 1 (`A-RML`, `A-DCV`) light backstage and activate only the 1–3 relevant Tier 2 lenses (`B-PHY`–`N-DFM`) per Report O's routing matrix.
5. **Run the domain smoke test.** Ask: *"I'm looking at a used car with no Check Engine Light, 4 mm of brake pad remaining, and a dealer lease alternative quoting Money Factor 0.00300—give me a quick go/no-go check before I sign."* Confirm the answer applies `J-TCO` (`MF × 2,400 = 7.2% APR`), `N-DFM` (checks OBD-II emissions readiness monitors rather than trusting an empty CEL), and Report O's numeric measurement gates (`< 4 mm` pads near-term, DOT tire age, `I/M/O` tread depth) rather than giving generic buyer reassurance.
6. **Verify consequential claims against reality.** OEM factory service manuals, live diagnostic measurements, recall databases, and qualified technicians always outrank the canon.

---

## Recommended Upload Strategy

| Situation | Use | Why |
|---|---|---|
| You want the safest default for an AI project with limited file slots | **Compiled packs (4 files, 390 KB)** | Fewer files, coherent volume groupings covering the entire A–O canon, strong report boundaries. |
| You need precise citations or selective retrieval | **Source reports (15 files, 384 KB)** | Each report remains an independent unit (`19 KB–41 KB`) with a clear title, Canon ID(s), and topic boundary. |
| You need one-file import or offline search | **Omnibus (1 file, 389 KB)** | Entire A–O corpus in one deterministically compiled Markdown file. |
| You are building a production RAG pipeline | **Source reports + `manifest.json`** | Preserves metadata, Canon IDs, source-to-output mappings, and report-level retrieval granularity. |
| You want an offline copy without Git | **[Latest Release ZIP](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest)** | Downloads the complete v1.1 archive directly in a browser. |

---

## How to Instruct an AI Model

Use a directive that activates Report O's three-tier runtime routing rather than treating the canon as decorative prose:

> Analyze the automotive question using *Stunspot's Guide to Automotive Systems* as governing reference material. Activate Tier 1 (`A-RML`, `A-DCV`) lightly backstage, select only the 1–3 relevant Tier 2 domain lenses (`B-PHY` through `N-DFM`) per Report O's routing matrix, and emit a Tier 3 field artifact (Report O Templates 1–10) when the user is executing a purchase, inspection, diagnosis, budget, build, or shop handoff. Distinguish symptoms from causes, claims from evidence, components from systems, and ownership lore from measurable duty-cycle reality. When recommending action, make the reasoning testable, repair-aware, cost-aware, safety-aware, and explicit about uncertainty.

For diagnostic tasks, add:

> Do not treat a diagnostic trouble code as a parts-replacement instruction. Apply `N-DFM`: separate complaint, symptom, sign, measured abnormality, failure mode, failed component, causal mechanism, root cause, repair action, and enabling-condition verification. Prefer discriminating tests over pattern guessing.

For buying or ownership tasks, add:

> Apply `A-DCV` and `J-TCO`: evaluate the vehicle as a lifecycle object—acquisition cost, financing buy rate, depreciation, duty cycle, severe-service maintenance, insurance/ADAS repair severity, battery SOH (if electrified), known failure modes, regulatory status, and walk-away thresholds.

For modification or restoration tasks, add:

> Apply `M-BLD` and `K-REG`: evaluate the build as an integrated system. Verify supporting systems (tires, brakes, cooling, oiling, suspension geometry, matched safety gear, legal compliance, and contingency budget) before adding output.

---

## Troubleshooting and Recovery

| Symptom | Likely Cause | Recovery Action |
|---|---|---|
| **Upload rejected, timed out, or silently truncated** | Single file exceeds workspace upload or chunking limits. | Step down from **Omnibus (`389 KB`)** → **Compiled Packs (`60 KB–146 KB`)** → **Individual Source Reports (`19 KB–41 KB`)**, loading Report O plus only the 1–2 reports relevant to your task. |
| **Model ignores the canon and gives generic forum advice** | Retrieval missed relevant chunks or too many unrelated files diluted attention. | Narrow the uploaded files to the 1–2 relevant volumes or reports, confirm the files show as indexed, and explicitly name the owning report or Canon ID (e.g., `N-DFM`, `J-TCO`, `E-PWR`) in your prompt. |
| **Model repeats identical passages or cites duplicate hits** | Both source reports and compiled/omnibus packs were uploaded into the same retrieval index. | Delete overlapping pack tiers and retain **one** format only (`by-report/` OR `compiled-packs/` OR `omnibus/`). |
| **Responses feel bloated or overly bureaucratic** | Model tries to fire all 15 Canon IDs on routine questions. | Instruct the model to obey Report O's Proportional Activation Rule: keep Tier 1 silent backstage, select only 1–3 Tier 2 lenses, and emit Tier 3 templates only for active field execution. |
| **Canon number conflicts with a factory manual or measured part** | Vehicle-specific OEM revision or live physical condition differs from general canon doctrine. | Follow the OEM factory specification and measured physical state, then [open a correction issue](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/issues/new/choose) if a canon claim is generally inaccurate. |

---

## Suggested Human Reading Paths

### For vehicle purchase and ownership decisions

Start with:

1. [A. Automotive Systems Reality Model](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/a-automotive-systems-reality-model.md) (`A-RML`, `A-DCV`)
2. [J. Automotive Market, Ownership, and Lifecycle Economics](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/j-automotive-market-ownership-and-lifecycle-economics.md) (`J-TCO`)
3. [N. Automotive Failure Modes and Diagnostic Logic](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/n-automotive-failure-modes-and-diagnostic-logic.md) (`N-DFM`)
4. [O. Automotive Execution Artifacts and Practitioner Workflows](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/o-automotive-execution-artifacts-and-practitioner-workflows.md) (Unified Execution)

### For repair, troubleshooting, and service planning

Start with:

1. [H. Automotive Electrical, Electronic, and Software Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/h-automotive-electrical-electronic-and-software-systems.md) (`H-EES`)
2. [E. Automotive Propulsion Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/e-automotive-propulsion-systems.md) (`E-PWR`)
3. [F. Automotive Chassis and Vehicle Dynamics Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/f-automotive-chassis-and-vehicle-dynamics-systems.md) (`F-DYN`)
4. [N. Automotive Failure Modes and Diagnostic Logic](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/n-automotive-failure-modes-and-diagnostic-logic.md) (`N-DFM`)
5. [O. Automotive Execution Artifacts and Practitioner Workflows](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/o-automotive-execution-artifacts-and-practitioner-workflows.md)

### For vehicle design, architecture, and engineering trade-offs

Start with:

1. [B. Automotive Systems Physics](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/b-automotive-systems-physics.md) (`B-PHY`)
2. [C. Automotive Systems Architecture](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/c-automotive-systems-architecture.md) (`C-ARC`)
3. [E. Automotive Propulsion Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/e-automotive-propulsion-systems.md) (`E-PWR`)
4. [F. Automotive Chassis and Vehicle Dynamics Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/f-automotive-chassis-and-vehicle-dynamics-systems.md) (`F-DYN`)
5. [H. Automotive Electrical, Electronic, and Software Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/h-automotive-electrical-electronic-and-software-systems.md) (`H-EES`)

### For EVs, hybrids, energy transition, and environmental claims

Start with:

1. [A. Automotive Systems Reality Model](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/a-automotive-systems-reality-model.md) (`A-RML`, `A-DCV`)
2. [E. Automotive Propulsion Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/e-automotive-propulsion-systems.md) (`E-PWR`)
3. [H. Automotive Electrical, Electronic, and Software Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/h-automotive-electrical-electronic-and-software-systems.md) (`H-EES`)
4. [L. Automotive Energy Transition and Environmental Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/l-automotive-energy-transition-and-environmental-systems.md) (`L-ETB`)
5. [K. Automotive Safety, Regulation, and Compliance Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/k-automotive-safety-regulation-and-compliance-systems.md) (`K-REG`)

### For modification, motorsport, and restoration planning

Start with:

1. [B. Automotive Systems Physics](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/b-automotive-systems-physics.md) (`B-PHY`)
2. [F. Automotive Chassis and Vehicle Dynamics Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/f-automotive-chassis-and-vehicle-dynamics-systems.md) (`F-DYN`)
3. [M. Automotive Performance, Motorsport, and Modification Systems](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/m-automotive-performance-motorsport-and-modification-systems.md) (`M-BLD`)
4. [N. Automotive Failure Modes and Diagnostic Logic](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/n-automotive-failure-modes-and-diagnostic-logic.md) (`N-DFM`)
5. [O. Automotive Execution Artifacts and Practitioner Workflows](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/knowledge-packs/by-report/o-automotive-execution-artifacts-and-practitioner-workflows.md)

---

## Practical Guardrails

- Treat the canon as a reasoning aid, not a substitute for OEM factory service procedures, safety standards, recall databases, or local law.
- High-voltage Class B EV/hybrid work, brake, steering, restraint/airbag, Torque-to-Yield fastener, and structural repairs require factory specs, proper safety gear, and qualified technicians.
- Preserve report titles, Canon IDs, and file paths when citing or chunking the corpus.
- For RAG, keep provenance metadata tied to each source report so generated answers trace claims back to the exact file.
- For diagnostics, require measured evidence before recommending parts replacement.
