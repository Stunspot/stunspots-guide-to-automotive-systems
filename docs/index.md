---
title: Home
description: A model-facing automotive systems canon for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.
---

<p align="center">
  <img src="./assets/brand/pages-hero.png" alt="Stunspot's Guide to Automotive Systems — The Automotive Systems Canon. A model-facing field manual for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.">
</p>

# Stunspot's Guide to Automotive Systems

**The Automotive Systems Canon**  
*A model-facing field manual for vehicle reality, machine physics, lifecycle economics, failure diagnosis, and practitioner judgment.*

*Stunspot's Guide to Automotive Systems* is a Markdown-native knowledge repository built primarily to support AI-assisted reasoning about vehicles as integrated socio-technical systems.

Its main audience is the model.

When loaded into an AI workspace, RAG pipeline, long-context session, project knowledge base, agent memory layer, or retrieval corpus, the Guide functions as a structured automotive reasoning substrate. It gives the assisting model stable vocabulary, causal frames, diagnostic primitives, system maps, lifecycle economics, repair logic, and practical decision tools for reasoning about automobiles with more precision than consumer advice, enthusiast lore, or isolated technical snippets usually allow.

The canon treats the automobile as a cyber-physical machine embedded in infrastructure, markets, law, repair labor, ownership behavior, supply chains, culture, and time. That framing matters: most bad automotive reasoning happens when a vehicle is reduced to one layer — horsepower, brand reputation, sticker price, battery chemistry, fault code, or resale value — while the real decision lives in the interaction among all of them.

---

## Start Here

- [Download Latest Release](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) — download the complete v1.2 release ZIP without using Git.
- [Canon Map](./canon-map.md) — the report sequence, Canon IDs (`A-RML`–`N-DFM`), and conceptual architecture.
- [How to Use This Canon](./how-to-use-this-canon.md) — reliable use loop, model instructions, reading paths, and troubleshooting.
- [Knowledge Packs](./knowledge-packs.md) — exact file sizes, canonical authority rules, and pack selection by workflow.

---

## 60-Second Quickstart

1. **Get the corpus:** [Download the latest release ZIP](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) (no Git required), browse [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/compiled-packs) to download the 4 volume files (`397 KB` total, `61 KB–150 KB` each), or clone the [GitHub repository](https://github.com/Stunspot/stunspots-guide-to-automotive-systems).
2. **Upload one tier:** Load **either** the 4 compiled packs (`397 KB`), the targeted individual source reports (`22 KB–42 KB` each), or the 1 omnibus file (`401 KB`) — avoid mixing tiers without deduplication.
3. **Paste the starter instruction:**

```text
Use Stunspot's Guide to Automotive Systems (v1.2) as governing reference material, not decorative background text. Keep Tier 1 core context (A-RML, A-DCV, and safety/legality gates) active lightly backstage, route selectively to only the 1–3 relevant Tier 2 domain lenses (B-PHY through N-DFM) per Report O's Lens-Trigger Routing Matrix, and emit a Tier 3 field template (Report O Templates 1–10) only when executing a purchase, inspection, diagnosis, budget, build, or shop handoff. Treat OEM factory service procedures, measured vehicle state, and qualified technicians as authoritative over the canon whenever they conflict.
```

4. **Run the 1-prompt smoke test:** Ask *"I'm looking at a used car with no Check Engine Light, 4 mm of brake pad remaining, and a dealer lease alternative quoting Money Factor 0.00300—give me a quick go/no-go check before I sign."* A canon-grounded answer cites **Report J (`J-TCO`)**, **Report N (`N-DFM`)**, and **Report O**: converts `MF 0.00300 × 2,400 = 7.2% APR`, rejects "no CEL = no faults" by checking OBD-II readiness monitors, flags `< 4 mm` pads as near-term service, and requests quantitative tire DOT age and `I/M/O` tread measurements.
5. **Recover fast if something misfires:** Step down `Omnibus → Compiled Packs → Individual Source Report`, narrow uploads if retrieval goes diffuse, or follow the full troubleshooting steps in [How to Use This Canon](./how-to-use-this-canon.md).

---

## Corpus at a Glance

This GitHub Pages site is the navigation layer (`docs/`). The canonical individual reports live in `knowledge-packs/by-report/`, and there is no `docs/reports/` directory.

| Layer | Files | Size | Best Use | Action |
|---|---:|---|---|---|
| **Compiled packs** *(Recommended default)* | 4 | **397 KB** (`61 KB–150 KB` each) | Grouped full A–O coverage (`Vol. 1`–`Vol. 4`) with low file count. | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/compiled-packs) |
| **Source reports** *(Canonical authority)* | 15 | **425 KB** (`22 KB–42 KB` each) | Precise RAG chunking, selective upload, exact citation, and auditing. | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/by-report) |
| **Omnibus** | 1 | **401 KB** | Single-file import, archive, local search, or strong long-context sessions. | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/tree/main/knowledge-packs/omnibus) |
| **Packaged archive** | 1 ZIP | Full v1.2 repo | Non-Git download of all reports, packs, manifests, and citation files. | [Download latest release](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/releases/latest) |

- **Version:** `1.2` (released `2026-12-24`; v1.1 reconciliation `2026-12-22`)
- **DOI:** [10.5281/zenodo.21039236](https://doi.org/10.5281/zenodo.21039236)
- **License:** [CC BY 4.0](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/blob/main/LICENSE.md)

---

## Full Canon at a Glance

### Volume 1 — Foundations: A–D (`125 KB` compiled)

The opening reports make the field legible (`A-RML`, `A-DCV`, `B-PHY`, `C-ARC`, `D-EVO`). They define the automobile as a multi-role artifact, then ground later reasoning in physical scaling laws, platform architecture and hardpoints, industrial history, and technology diffusion.

### Volume 2 — Operating Domains: E–J (`150 KB` compiled)

The middle reports describe where the real work happens (`E-PWR`, `F-DYN`, `G-HMI`, `H-EES`, `I-MFG`, `J-TCO`): propulsion, chassis dynamics, body/cabin/interface design, electrical and software systems, manufacturing quality, supply chain reality, ownership economics, and lifecycle cost.

### Volume 3 — Constraints and Specialized Modes: K–M (`61 KB` compiled)

Reports K–M cover the pressures that reshape the vehicle beyond baseline street engineering (`K-REG`, `L-ETB`, `M-BLD`): safety law, emissions and homologation, EV adoption, charging and battery burdens, environmental externalities, performance modification, motorsport rulesets, and aftermarket trade-offs.

### Volume 4 — Diagnosis and Unified Execution: N–O (`61 KB` compiled)

The final reports convert the entire canon into judgment (`N-DFM` + Report O Unified Execution). They distinguish symptoms from causes, codes from diagnoses, and advice from field artifacts—binding all **15 operational Canon IDs across the 14 preceding reports (`A`–`N`)** into a Three-Tier Runtime Architecture, Lens-Trigger Routing Matrix, Behavior Change Test (BCT), and 10 ready-to-use field templates.

---

## Evidence, Limitations, and Safety Scope

This canon was built through AI-assisted research and synthesis using GPT and Gemini Deep Research, reconciled in `v1.1` for cross-report consistency, citation hygiene, and exact source-to-pack parity. The `v1.2` release guarantees structural completeness and deterministic packaging—not independently peer-reviewed factual perfection, benchmarked model improvement, or repair authorization.

**Reality wins:** Verify specs, torque values, recalls, legal compliance, and financial calculations against current OEM documentation, measured physical state, and applicable law. When live evidence conflicts with the canon, reality takes precedence.

**High-consequence safety boundary:** This canon is **not** factory service documentation or qualified inspection sign-off. **Class B high-voltage EV/hybrid systems (`>= 60 VDC` / `>= 30 VAC`), brakes, steering, restraints/airbags, Torque-to-Yield fasteners, fuel systems, and structural/frame repairs** require OEM factory procedures, proper protective equipment, and qualified technicians.

Spotted an error or broken reference? [Open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-automotive-systems/issues/new/choose) with the affected report, passage, and supporting evidence.
