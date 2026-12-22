# How to Use This Canon

*Stunspot's Guide to Automotive Systems* is built for model-facing use first and human reading second. Treat it as a structured knowledge substrate for automotive reasoning: definitions, causal models, system boundaries, field diagnostics, lifecycle economics, and execution artifacts.

Use the canon to help an AI system reason more like a careful automotive systems analyst: mechanism-first, evidence-aware, repair-aware, cost-aware, safety-aware, and explicit about uncertainty.

---

## Directory Policy

This repository separates navigation from corpus material.

| Layer | Path | Role |
|---|---|---|
| GitHub Pages navigation | `docs/` | Landing page, canon map, usage guide, knowledge-pack guide, layout, CSS, and brand assets. |
| Source reports | `knowledge-packs/by-report/` | 15 canonical individual report files (`A`–`O`). Best for precise retrieval, selective upload, citation, and auditing. |
| Compiled packs | `knowledge-packs/compiled-packs/` | 4 grouped upload files (`Vol. 1`–`Vol. 4`) for AI projects and RAG workflows that prefer fewer files. |
| Omnibus | `knowledge-packs/omnibus/` | Whole-corpus bundle for one-file import, archive, or robust long-context systems. |

There is no `docs/reports/` directory. The source corpus lives in `knowledge-packs/by-report/`.

---

## Recommended Upload Strategy

| Situation | Use | Why |
|---|---|---|
| You want the safest default for an AI project with limited file slots | **Compiled packs (4 files)** | Fewer files, coherent volume groupings covering the entire A–O canon, strong report boundaries. |
| You need precise citations or selective retrieval | **Source reports (15 files)** | Each report remains an independent unit with a clear title, Canon ID(s), and topic boundary. |
| You need one-file import or offline search | **Omnibus (1 file)** | Entire A–O corpus in one deterministically compiled Markdown file. |
| You are building a production RAG pipeline | **Source reports + `manifest.json`** | Preserves metadata, Canon IDs, source-to-output mappings, and report-level retrieval granularity. |
| You are running a long-context exploratory session | **Omnibus or targeted source reports** | Omnibus gives breadth; targeted reports reduce distraction and middle-context decay. |

This v1.1 release includes all 4 compiled volume packs covering **Vol. 1 (A–D)**, **Vol. 2 (E–J)**, **Vol. 3 (K–M)**, and **Vol. 4 (N–O)**, plus the full A–O omnibus.

---

## How to Instruct an AI Model

Use a directive that activates Report O's three-tier runtime routing rather than treating the canon as decorative prose:

> Analyze the automotive question using *Stunspot's Guide to Automotive Systems* as governing reference material. Activate Tier 1 (`A-RML`, `A-DCV`) lightly, select only the 1–3 relevant Tier 2 domain lenses (`B-PHY` through `N-DFM`) per Report O's routing matrix, and emit a Tier 3 field artifact when the user is executing a purchase, inspection, diagnosis, budget, build, or shop handoff. Distinguish symptoms from causes, claims from evidence, components from systems, and ownership lore from measurable duty-cycle reality. When recommending action, make the reasoning testable, repair-aware, cost-aware, safety-aware, and explicit about uncertainty.

For diagnostic tasks, add:

> Do not treat a diagnostic trouble code as a parts-replacement instruction. Apply `N-DFM`: separate complaint, symptom, sign, measured abnormality, failure mode, failed component, causal mechanism, root cause, repair action, and enabling-condition verification. Prefer discriminating tests over pattern guessing.

For buying or ownership tasks, add:

> Apply `A-DCV` and `J-TCO`: evaluate the vehicle as a lifecycle object—acquisition cost, financing buy rate, depreciation, duty cycle, severe-service maintenance, insurance/ADAS repair severity, battery SOH (if electrified), known failure modes, regulatory status, and walk-away thresholds.

For modification or restoration tasks, add:

> Apply `M-BLD` and `K-REG`: evaluate the build as an integrated system. Verify supporting systems (tires, brakes, cooling, oiling, suspension geometry, matched safety gear, legal compliance, and contingency budget) before adding output.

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

- Treat the canon as a reasoning aid, not a substitute for current service manuals, OEM procedures, safety standards, recall databases, or local law.
- Verify safety-critical, legal, financial, and repair decisions against primary sources and qualified professionals.
- Preserve report titles, Canon IDs, and file paths when citing or chunking the corpus.
- For RAG, keep provenance metadata tied to each source report so generated answers can trace claims back to the correct file.
- For diagnostics, require measured evidence before recommending parts replacement.
