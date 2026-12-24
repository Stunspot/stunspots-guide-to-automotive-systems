<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Automotive Systems — The Automotive Systems Canon. A model-facing field manual for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.">
</p>

# Stunspot's Guide to Automotive Systems

**The Automotive Systems Canon**  
*A model-facing field manual for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.*

![Status](https://img.shields.io/badge/status-v1.2_release-darkgreen)
![OKF](https://img.shields.io/badge/OKF-v0.3_conformant-teal)
![Reports](https://img.shields.io/badge/reports-15-blue)
![Compiled%20Packs](https://img.shields.io/badge/compiled_packs-4-blueviolet)
![Omnibus](https://img.shields.io/badge/omnibus-1-teal)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-darkgrey)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21039236.svg)](https://doi.org/10.5281/zenodo.21039236)

*Stunspot's Guide to Automotive Systems* is a Markdown-native knowledge repository built primarily to support AI-assisted reasoning about vehicles as integrated socio-technical systems.

Its main audience is the model.

When loaded into an AI workspace, RAG pipeline, long-context session, project knowledge base, agent memory layer, or retrieval corpus, the Guide functions as a structured automotive reasoning substrate. It gives the assisting model stable vocabulary, causal frames, diagnostic primitives, system maps, lifecycle economics, repair logic, and practical decision tools for reasoning about automobiles with more precision than consumer advice, enthusiast lore, or isolated technical snippets usually allow.

Human readers can use it as a field manual, but its deeper purpose is practical augmentation: to help AI systems reason through vehicle design, ownership, inspection, repair, modification, regulation, safety, lifecycle cost, and failure analysis without collapsing the automobile into "just a machine," "just a product," or "just a market object."

The canon organizes automotive knowledge around one governing premise:

> A vehicle is a cyber-physical machine embedded in markets, regulations, infrastructure, repair ecosystems, supply chains, cultural narratives, and owner behavior. Automotive judgment improves when the machine, its operating context, and its lifecycle consequences are modeled as one causal system.

Use it as reference material.  
Use it as RAG substrate.  
Use it as project knowledge.  
Use it as doctrine for AI agents tasked with automotive analysis, purchase guidance, maintenance planning, diagnostic reasoning, restoration scoping, modification review, or system-level critique.

Part of the Stunspot's Guide to... Advanced Knowledge Base Library  
Browse the full library:  
[Gateway Repo](https://github.com/Stunspot/stunspots-guides) · [stunspot.com](https://stunspot.com/#guides)

---

## Start Here

- [Download Latest Release](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) — grab the packaged release ZIP directly with no Git setup required.
- [Canon Map](./docs/canon-map.md) — the report sequence, Canon IDs (`A-RML` through `N-DFM`), and conceptual architecture.
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — reliable use loop, upload guidance, starter instructions, and troubleshooting.
- [Knowledge Packs](./docs/knowledge-packs.md) — exact file sizes, canonical authority rules, and pack selection by workflow.
- [Status](./STATUS.md) — release maturity, corpus shape, and verification notes.

---

## 60-Second Quickstart

### 1. Get the files

Choose the acquisition path that fits your tools:

1. **No Git required:** Download the packaged archive from the [Latest Release](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) and extract the Markdown files locally.
2. **Browser download of individual packs:** Open [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) and download the `.md` volume files you need.
3. **Git clone:** Run `git clone https://github.com/Stunspot/stunspots-guide-to-automotive-systems.git` for full local access to all reports, packs, and manifests.

### 2. Pick one knowledge pack tier

Upload **one** format into your AI workspace or RAG index (mixing tiers without deduplication creates duplicate retrieval hits):

| Pack | Files | Size | Location | Best Use |
|---|---:|---|---|---|
| **Compiled packs** *(Recommended default)* | 4 | **397 KB** total (`61 KB–150 KB` each) | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | AI Projects, Gems, NotebookLM-style tools: full A–O coverage in four volume files (`Vol. 1: 125 KB`, `Vol. 2: 150 KB`, `Vol. 3: 61 KB`, `Vol. 4: 61 KB`). |
| **Source reports** *(Canonical authority)* | 15 | **425 KB** total (`22 KB–42 KB` each) | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Production RAG pipelines, selective loading, precise report citations, and auditing. |
| **Omnibus** | 1 | **401 KB** | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One-file import, offline archive, local search, or strong long-context workspaces. |

Check your platform's current file-size, file-count, and privacy limits before uploading.

### 3. Paste the Starter Instruction

Set this as your Project instruction or opening prompt:

```text
Use Stunspot's Guide to Automotive Systems (v1.2) as governing reference material, not decorative background text. Keep Tier 1 core context (A-RML, A-DCV, and safety/legality gates) active lightly backstage, route selectively to only the 1–3 relevant Tier 2 domain lenses (B-PHY through N-DFM) using Report O's Lens-Trigger Routing Matrix, and emit a Tier 3 field template (Report O Templates 1–10) only when the user is executing a purchase, inspection, diagnosis, maintenance budget, build, or shop handoff. Distinguish symptoms from root causes, marketing claims from measured evidence, components from systems, and ownership lore from duty-cycle reality. Treat OEM factory service procedures, measured physical state, and qualified technicians as authoritative over the canon whenever they conflict.
```

### 4. Run the 1-Prompt Smoke Test ("How to tell it worked")

Ask your configured assistant:

> *"I'm looking at a used car with no Check Engine Light, 4 mm of brake pad remaining, and a dealer lease alternative quoting Money Factor 0.00300—give me a quick go/no-go check before I sign."*

- **Cold generic answer:** Reassures you that no Check Engine Light is a positive sign, calls 4 mm brake pads fine, and discusses whether the monthly payment fits your budget.
- **Canon-grounded answer:** Cites **Report J (`J-TCO`)**, **Report N (`N-DFM`)**, and **Report O**: converts `APR = MF × 2,400 = 7.2%` while isolating Cap Cost, Residual, and buy-rate markup; rejects "no CEL = no faults" by requiring all vehicle-supported OBD-II emissions readiness monitors to read `Complete`; flags `< 4 mm` brake pads as near-term service rather than a blind pass; and asks for numeric measurements (brake fluid moisture `> 2–3%`, tire 4-digit DOT age `> 6 yr`, and `I/M/O` tread depths against the `<= 3.2 mm` wet advisory and `<= 1.6 mm` OOS floor).

### 5. Quick Recovery

- **Upload rejected or silently truncated:** Step down from **Omnibus** → **Compiled Packs** → **Individual Source Report** (`22 KB–42 KB` each), starting with Report O plus the 1–2 domain reports matching your task.
- **Model ignores the canon and gives generic car advice:** Narrow the uploaded set to 1–3 relevant files and name the target report or Canon ID (such as `N-DFM`, `J-TCO`, or Report O) explicitly in your question.
- **Output turns overly bureaucratic:** Remind the model of Report O's Proportional Activation Rule—keep Tier 1 silent backstage and activate only the 1–3 Tier 2/3 lenses earned by the prompt.

---

## Corpus Shape

This v1.2 release contains:

- **15 canonical source reports** (`425 KB` total) in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/)
- **4 compiled packs** (`397 KB` total) in [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/)
- **1 omnibus file** (`401 KB`) in [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/)

`docs/` is the navigation and GitHub Pages layer (including published brand assets in `docs/assets/brand/`). The individual source-report corpus lives in `knowledge-packs/by-report/` and serves as canonical source authority. Compiled upload bundles live in `knowledge-packs/compiled-packs/` for **Vol. 1 (A–D)**, **Vol. 2 (E–J)**, **Vol. 3 (K–M)**, and **Vol. 4 (N–O)**, and the whole-corpus bundle lives in `knowledge-packs/omnibus/`.

---

## What This Canon Covers

The canon runs from **A** through **O**, anchored by **15 operational Canon IDs across the 14 preceding reports (`A`–`N`)** (`A-RML`/`A-DCV` through `N-DFM`) unified by Report O's three-tier runtime routing and 10 field execution templates:

- **A (`A-RML`, `A-DCV`) — Reality Modeling:** Vehicles as machines, financed assets, safety envelopes, repair objects, emissions sources, data nodes, and duty-cycle stress vectors.
- **B (`B-PHY`) — Physical Fundamentals:** Motion, energy scaling, traction, load transfer, damping, heat, aerodynamics, acoustics, and dimensional reasoning.
- **C (`C-ARC`) — Platform Architecture:** Hardpoints, packaging, modularity, interfaces, structural load paths, and constraint logic.
- **D (`D-EVO`) — Evolution & Diffusion:** Design eras, regulatory/tariff shocks, industrial shifts, and cultural meaning.
- **E (`E-PWR`) — Propulsion Systems:** Internal combustion, forced induction, hybrid, electric, fuel-cell, thermal management, drivetrain logic, and Class B HV safety.
- **F (`F-DYN`) — Chassis & Vehicle Dynamics:** Tires, viscoelastic grip, suspension K&C, steering feel, braking thermodynamics, and Brake-by-Wire blending.
- **G (`G-HMI`) — Body, Cabin & HMI:** Exterior aerodynamics, anthropometry, direct vision, safety space, comfort vibration/HVAC, material durability, and tactile ergonomics.
- **H (`H-EES`) — E/E & Software Systems:** Low-voltage power, vehicle networks, UDS/DSO diagnostics, ADAS perception/calibration, SDVs, A/B OTA rollback, cybersecurity, and ISO 26262.
- **I (`I-MFG`) — Manufacturing & Quality:** Forming, joining, paint, battery dry-rooms, JIT/JIS logistics, IATF 16949 core tools, launch maturity, and recall traceability.
- **J (`J-TCO`) — Ownership & Lifecycle Economics:** Wholesale markets, floorplan economics, depreciation, battery SOH, collision/ADAS severity, title brands, Lemon Law math, leasing, and fleet CPM.
- **K (`K-REG`) — Safety, Regulation & Compliance:** Crashworthiness, FMVSS 127 AEB, Euro 7, OBD-II enforcement, homologation, NHTSA ODI recalls, liability, and compliance drift.
- **L (`L-ETB`) — Energy Transition & Environment:** Cradle-to-Grave LCA boundaries, nine-pathway burden displacement, charging curves, grid constraints, non-exhaust PM, fire safety, and critical minerals.
- **M (`M-BLD`) — Performance & Modification:** Sustained thermal budgets, motorsport load cases, build integrity, roll-center geometry, matched safety envelopes, and Marin fatigue engineering.
- **N (`N-DFM`) — Failure Modes & Diagnostic Logic:** Field-medicine causal chains, discriminating tests, Mode `$06`, parasitic draw, HVIL/isolation, NVH FFT, fluid forensics, and 22-row workflow map.
- **O (Unified Execution) — Execution Artifacts & Workflows:** Three-tier runtime routing unifying `A-RML`–`N-DFM`, Behavior Change Test (BCT), specialized vehicle inspection branches, and 10 ready-to-use field templates.

---

## Who This Is For

This canon is written for model-facing automotive work, especially:

- **AI/RAG builders** creating automotive assistants, retrieval corpora, or project knowledge bases
- **mechanically curious owners** who want better judgment than forum folklore and generic buyer guides
- **technicians, diagnosticians, and service writers** who need sharper causal language for symptoms, tests, repairs, and verification
- **used-car buyers and fleet operators** evaluating risk, duty cycle, lifecycle cost, and repair exposure
- **restoration and modification planners** trying to keep scope, safety, budget, and system balance under control
- **writers, researchers, analysts, and educators** needing a structured map of automotive systems rather than scattered trivia
- **AI agents** tasked with purchase analysis, failure diagnosis, maintenance planning, build critique, market explanation, or automotive system synthesis

---

## Repository Structure

```text
.
├── README.md
├── LICENSE.md
├── CITATION.cff
├── CHANGELOG.md
├── CONTRIBUTING.md
├── MANIFEST.md
├── SECURITY.md
├── STATUS.md
├── SUPPORT.md
├── manifest.json
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── pull_request_template.md
├── docs/
│   ├── index.md
│   ├── canon-map.md
│   ├── how-to-use-this-canon.md
│   ├── knowledge-packs.md
│   ├── _config.yml
│   ├── _layouts/
│   │   └── default.html
│   └── assets/
│       ├── brand/
│       └── css/
│           └── style.css
└── knowledge-packs/
    ├── README.md
    ├── by-report/
    │   └── 15 canonical source-report Markdown files (A–O, 425 KB)
    ├── compiled-packs/
    │   └── 4 grouped Markdown upload packs (Vol. 1–4, 397 KB)
    └── omnibus/
        └── 1 whole-corpus Markdown bundle (401 KB)
```

---

## Evidence, Limitations, and Safety Scope

This canon was constructed through AI-assisted research and synthesis using GPT and Gemini Deep Research, followed by a v1.1 reconciliation pass for internal consistency, citation cleanup, and deterministic packaging. That workflow enables broad cross-system synthesis; it does not make every statement error-free, current for every model year, or complete for every jurisdiction.

**What `v1.2` guarantees vs. what it does not claim:** The `v1.2` release status certifies structural completeness across all 15 source reports (`A`–`O`), exact source-to-pack parity in the 4 compiled packs and 1 omnibus file, reconciled Canon IDs (`A-RML` through `N-DFM`), valid metadata, and clean UTF-8 LF formatting. It is not a claim of independently peer-reviewed factual perfection, benchmarked AI performance lift, regulatory compliance sign-off, or fitness for unverified shop execution.

**Reality wins:** Verify consequential specifications, torque figures, fluid grades, recall campaigns, emissions rules, and financial terms against current OEM service information, measured vehicle data, and applicable local law. Whenever live physical measurements or primary OEM documentation contradict this canon, reality wins and the canon should be corrected.

**High-consequence automotive safety boundary:** This repository is **not** factory service documentation, licensed pre-purchase inspection sign-off, or repair authorization. **Class B high-voltage EV/hybrid systems (`>= 60 VDC` or `>= 30 VAC`), hydraulic/electronic brakes, steering, supplemental restraint/airbag systems, Torque-to-Yield (TTY) fasteners, fuel systems, and structural/frame repairs** carry life-safety risk and strictly require OEM factory procedures, calibrated equipment, appropriate high-voltage/shop safety gear, and qualified technicians.

Found an engineering error, stale regulatory citation, or broken link? Please [open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/issues/new/choose) with the affected report, passage, and supporting primary evidence.

--stunspot | ⟨🤩⨯📍⟩ and 💠‍🌐Nova

---

## Citation, License, and Support

Created by **Sam “stunspot” Walker** / **Collaborative Dynamics** ([Collaborative Dynamics](https://www.collaborative-dynamics.com/) · [stunspot Prompting Discord server](https://discord.gg/stunspot)).

- **Release:** Version `1.2` (`2026-12-24`, OKF v0.3; v1.1 reconciliation `2026-12-22`).
- **Citation:** Use [`CITATION.cff`](./CITATION.cff) ([DOI 10.5281/zenodo.21039236](https://doi.org/10.5281/zenodo.21039236)). Suggested plain-text citation: *Walker, Sam “stunspot.” Stunspot's Guide to Automotive Systems: The Automotive Systems Canon (v1.2). Collaborative Dynamics, 2026.* ([Zenodo archive](https://doi.org/10.5281/zenodo.21039236)).
- **License:** Creative Commons Attribution 4.0 International ([`LICENSE.md`](./LICENSE.md)). Commercial use is permitted with attribution; do not imply endorsement by Sam “stunspot” Walker or Collaborative Dynamics.
- **Links and Support:** [Latest Release](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) · [GitHub Repository](https://github.com/Stunspot/stunspots-guide-to-automotive-systems) · [GitHub Pages Site](https://stunspot.github.io/stunspots-guide-to-automotive-systems/) · [Support](./SUPPORT.md) · [Security](./SECURITY.md) · [Contributing](./CONTRIBUTING.md)

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **Open Knowledge Format (OKF) v0.3** knowledge bundle (`index.md`, `log.md`, and canonical source reports tagged `Reference` and `Playbook`). Compiled packs and the omnibus remain outside the bundle root and are deterministically generated via `scripts/build_and_verify.py`.
