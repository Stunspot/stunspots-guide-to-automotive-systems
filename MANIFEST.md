# Manifest

## Canon Identity

- **Title:** Stunspot's Guide to Automotive Systems
- **Subtitle:** The Automotive Systems Canon
- **Slug:** `automotive-systems`
- **Version:** `1.2`
- **Release date:** `2026-12-24` (initial v1.0 release: `2026-06-28`)
- **Author:** Sam “stunspot” Walker / Collaborative Dynamics
- **License:** Creative Commons Attribution 4.0 International (`CC BY 4.0`)
- **DOI:** `10.5281/zenodo.21039236`
- **Repository:** `Stunspot/stunspots-guide-to-automotive-systems`
- **Pages URL:** `https://stunspot.github.io/stunspots-guide-to-automotive-systems/`

---

## Counts

- **Source reports:** 15 (`A`–`O`)
- **Compiled packs:** 4 (`Vol. 1 A-D`, `Vol. 2 E-J`, `Vol. 3 K-M`, `Vol. 4 N-O`)
- **Omnibus files:** 1
- **Missing or excluded packs:** 0

---

## Directory Policy

- `docs/` contains navigation, GitHub Pages layout/CSS, and brand assets. Individual source reports do not live here.
- `knowledge-packs/by-report/` contains the 15 canonical individual source reports.
- `knowledge-packs/compiled-packs/` contains the 4 grouped upload packs deterministically compiled from the source reports.
- `knowledge-packs/omnibus/` contains the single-file whole-corpus bundle deterministically compiled from all 15 source reports.

---

## Top-Level Files

- `.editorconfig`
- `.gitattributes`
- `.gitignore`
- `CHANGELOG.md`
- `CITATION.cff`
- `CONTRIBUTING.md`
- `LICENSE.md`
- `MANIFEST.md`
- `README.md`
- `SECURITY.md`
- `STATUS.md`
- `SUPPORT.md`
- `manifest.json`
- `AGENTS.md`
- `context7.json`
- `.zenodo.json`
- `.github/ISSUE_TEMPLATE/broken-link-or-file-issue.yml`
- `.github/ISSUE_TEMPLATE/config.yml`
- `.github/ISSUE_TEMPLATE/source-quality-or-citation-note.yml`
- `.github/ISSUE_TEMPLATE/typo-or-clarity-fix.yml`
- `.github/pull_request_template.md`
- `.github/workflows/line-ending-policy.yml`
- `.github/workflows/verify-canon.yml`

---

## Documentation & Site Files (`docs/` & `knowledge-packs/`)

- `docs/_config.yml`
- `docs/_layouts/default.html`
- `docs/llms.txt`
- `docs/robots.txt`
- `docs/assets/brand/coldwire-bg.jpg`
- `docs/assets/brand/pages-hero.png`
- `docs/assets/brand/readme-hero.jpg`
- `docs/assets/brand/readme-hero.png`
- `docs/assets/brand/social-preview.jpg`
- `docs/assets/brand/social-preview.png`
- `docs/assets/css/style.css`
- `docs/canon-map.md`
- `docs/how-to-use-this-canon.md`
- `docs/index.md`
- `docs/knowledge-packs.md`
- `knowledge-packs/README.md`

---

## Canonical Source Reports (`knowledge-packs/by-report/`)

| Letter | Canon ID(s) | Volume | Repository Path |
|---|---|---|---|
| **A** | `A-RML`, `A-DCV` | Vol. 1 | `knowledge-packs/by-report/a-automotive-systems-reality-model.md` |
| **B** | `B-PHY` | Vol. 1 | `knowledge-packs/by-report/b-automotive-systems-physics.md` |
| **C** | `C-ARC` | Vol. 1 | `knowledge-packs/by-report/c-automotive-systems-architecture.md` |
| **D** | `D-EVO` | Vol. 1 | `knowledge-packs/by-report/d-automotive-systems-evolution.md` |
| **E** | `E-PWR` | Vol. 2 | `knowledge-packs/by-report/e-automotive-propulsion-systems.md` |
| **F** | `F-DYN` | Vol. 2 | `knowledge-packs/by-report/f-automotive-chassis-and-vehicle-dynamics-systems.md` |
| **G** | `G-HMI` | Vol. 2 | `knowledge-packs/by-report/g-automotive-body-cabin-and-human-interface-systems.md` |
| **H** | `H-EES` | Vol. 2 | `knowledge-packs/by-report/h-automotive-electrical-electronic-and-software-systems.md` |
| **I** | `I-MFG` | Vol. 2 | `knowledge-packs/by-report/i-automotive-manufacturing-supply-chain-and-quality-systems.md` |
| **J** | `J-TCO` | Vol. 2 | `knowledge-packs/by-report/j-automotive-market-ownership-and-lifecycle-economics.md` |
| **K** | `K-REG` | Vol. 3 | `knowledge-packs/by-report/k-automotive-safety-regulation-and-compliance-systems.md` |
| **L** | `L-ETB` | Vol. 3 | `knowledge-packs/by-report/l-automotive-energy-transition-and-environmental-systems.md` |
| **M** | `M-BLD` | Vol. 3 | `knowledge-packs/by-report/m-automotive-performance-motorsport-and-modification-systems.md` |
| **N** | `N-DFM` | Vol. 4 | `knowledge-packs/by-report/n-automotive-failure-modes-and-diagnostic-logic.md` |
| **O** | Unified Execution (`A-RML`–`N-DFM` + Templates 1–10) | Vol. 4 | `knowledge-packs/by-report/o-automotive-execution-artifacts-and-practitioner-workflows.md` |

---

## Source-to-Output Compilation Map

### Compiled Packs (`knowledge-packs/compiled-packs/`)

| Volume | Included Source Reports | Compiled Pack Path |
|---|---|---|
| **Vol. 1 (A–D)** | A, B, C, D | `knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-1-a-d-automotive-systems-foundations-how-the-field-becomes-legible.md` |
| **Vol. 2 (E–J)** | E, F, G, H, I, J | `knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-2-e-j-automotive-systems-operating-domains-where-the-real-work-happens.md` |
| **Vol. 3 (K–M)** | K, L, M | `knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-3-k-m-automotive-systems-constraints-and-specialized-modes.md` |
| **Vol. 4 (N–O)** | N, O | `knowledge-packs/compiled-packs/knowledge-automotive-systems-vol-4-n-o-automotive-systems-failure-diagnosis-and-execution-how-knowledge-becomes-judgment.md` |

### Omnibus (`knowledge-packs/omnibus/`)

| Bundle | Included Source Reports | Omnibus Path |
|---|---|---|
| **Complete Omnibus** | All 15 reports (A–O) | `knowledge-packs/omnibus/knowledge-automotive-systems-omnibus.md` |

---

## Source Authority Notes

- Source reports in `knowledge-packs/by-report/` are the canonical individual units.
- Compiled packs and the omnibus file are convenience upload formats deterministically regenerated from the canonical source reports.
- `manifest.json` preserves machine-readable release metadata aligned with this document.

## OKF v0.3 Bundle Metadata & Build Tooling (`v1.2`)

- `knowledge-packs/by-report/index.md` — OKF v0.3 bundle root metadata (`okf_version: "0.3"`, `license: CC-BY-4.0`) and catalog (`6 KB`)
- `knowledge-packs/by-report/log.md` — OKF chronological update log (`1 KB`, no frontmatter)
- `scripts/build_and_verify.py` — deterministic pack compiler and parity/OKF verifier (`--build` / `--check`)
