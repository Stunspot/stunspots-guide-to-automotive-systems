<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Automotive Systems — The Automotive Systems Canon. A model-facing field manual for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.">
</p>

# Stunspot's Guide to Automotive Systems

**The Automotive Systems Canon**  
*A model-facing field manual for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.*

![Status](https://img.shields.io/badge/status-v1.1_release-darkgreen)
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

- [Canon Map](./docs/canon-map.md) — the report sequence, Canon IDs (`A-RML` through `N-DFM`), and conceptual architecture.
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — practical guidance for humans, AI projects, and RAG workflows.
- [Knowledge Packs](./docs/knowledge-packs.md) — which upload format to use and why.
- [Status](./STATUS.md) — release maturity, corpus shape, and verification notes.

---

## Corpus Shape

This v1.1 release contains:

- **15 source reports** in [`knowledge-packs/by-report/`](./knowledge-packs/by-report/)
- **4 compiled packs** in [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/)
- **1 omnibus file** in [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/)

`docs/` is the navigation and GitHub Pages layer (including published brand assets in `docs/assets/brand/`). The individual source-report corpus lives in `knowledge-packs/by-report/`. Compiled upload bundles live in `knowledge-packs/compiled-packs/`. The whole-corpus bundle lives in `knowledge-packs/omnibus/`.

This release includes compiled packs for **Vol. 1 (A–D)**, **Vol. 2 (E–J)**, **Vol. 3 (K–M)**, and **Vol. 4 (N–O)**, deterministically compiled from the canonical source reports across the full A–O sequence.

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

## How To Use It

Most AI systems should start with the **compiled packs** when file count matters and the **source reports** when citation precision matters.

| Format | Location | Best Use |
|---|---|---|
| **Source reports** | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Precise retrieval, selective upload, citation, auditing, and report-level editing. |
| **Compiled packs** | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | Recommended default for many AI projects: fewer files, coherent groupings, strong structure. |
| **Omnibus** | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One-file import, archival use, local search, or robust long-context/RAG systems. |

Example model instruction:

> Analyze the automotive question using *Stunspot's Guide to Automotive Systems* as governing reference material. Activate Tier 1 (`A-RML`, `A-DCV`) lightly, route selectively to the relevant Tier 2 lenses (`B-PHY`–`N-DFM`) per Report O's routing matrix, and distinguish symptoms from root causes, marketing claims from measured evidence, components from systems, and ownership lore from duty-cycle reality. When recommending action, make the reasoning testable, repair-aware, cost-aware, safety-aware, and explicit about uncertainty.

See [How to Use This Canon](./docs/how-to-use-this-canon.md) for fuller workflow guidance.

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
    │   └── 15 canonical source-report Markdown files (A–O)
    ├── compiled-packs/
    │   └── 4 grouped Markdown upload packs (Vol. 1–4)
    └── omnibus/
        └── 1 whole-corpus Markdown bundle
```

---

## Attribution

Created by **Sam “stunspot” Walker** / **Collaborative Dynamics**.

- [stunspot Prompting Discord server](https://discord.gg/stunspot)
- [Collaborative Dynamics](https://www.collaborative-dynamics.com)

---

## Citation

If you use or reference this canon, please cite it.

See [CITATION.cff](./CITATION.cff) for citation metadata.

Suggested plain-text citation:

> Walker, Sam “stunspot.” *Stunspot's Guide to Automotive Systems: The Automotive Systems Canon* (v1.1). Collaborative Dynamics, 2026. https://doi.org/10.5281/zenodo.21039236

---

## License

Unless otherwise stated, this repository is licensed under **Creative Commons Attribution 4.0 International** (**CC BY 4.0**). Commercial use is allowed with attribution; do not imply endorsement by Sam “stunspot” Walker / Collaborative Dynamics.

---

## Reliability Note

This corpus was built as an AI-assisted knowledge canon. It is designed for structured reasoning, orientation, model grounding, and decision support, not as a substitute for manufacturer service information, professional inspection, legal advice, regulatory compliance review, or safety-critical repair validation. Verify high-impact claims against primary sources, factory procedures, qualified professionals, and current local law before acting.

--stunspot | ⟨🤩⨯📍⟩ and 💠‍🌐Nova
