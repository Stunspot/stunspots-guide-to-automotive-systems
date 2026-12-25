# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 13 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `N, O`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 84 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 15 source reports.
  - Converted 90 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 4 compiled packs (`397 KB`), and the omnibus (`401 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Major content, citation, engineering accuracy, unification, and packaging overhaul across the entire A–O canon.

### Engineering, Physics, and Domain Reconciliation (Reports A–O)
- **Volume 1 (A–D):** Fixed typos (`Primate Entity`), quadratic drag force vs. cubic drag power (`v²` vs. `v³`), police 12V high-current vs. high-voltage distinction, blank dimensional formulas, double-division-by-`g` load-transfer formulas, damping ratio `ζ = c / (2√(km))`, Doppler tire-cavity resonance, rollover `a_y/g >= t/(2h)`, raw LaTeX/broken image link in Report C, wrong-domain citation leaks, FMVSS 215 MY1973 vs. MY1974 bumper dates, Jeep XJ historical unibody context (noting 1977 Lada Niva & 1979 AMC Eagle), and Audi Quattro vs. Sport Quattro S1 WRC accuracy.
- **Volume 2 (E–J):** Fixed inverted LSPI oil chemistry in Report E (low-calcium, magnesium-balanced API SP / ILSAC GF-6), P1 hybrid voltage and P4 sprung-mass accuracy, Gen 1 Voltec clarification, Pacejka core notation, summer tire `T_g` vs. `+7 °C` threshold, EV regenerative axle-bias wear physics, ride frequency (`1.0–1.5 Hz`), lateral load-transfer vs. TLLTD self-contradiction in Report F, panoramic glass vs. steel density physics (`2.5` vs. `7.85 g/cm³`) and kinetic energy mass scaling in Report G, backwards ETC fail-safe spring direction and CAN open-circuit (`OL`) vs. short (`0 Ω`) resistance in Report H, gigacasting process tradeoffs and wrong volume cross-references in Report I, and Lemon Law double-deduction formula bug, Geotab SOH math, and Maintenance-Only CPM labeling in Report J.
- **Volume 3 (K–M):** Updated Euro 7 (effective Nov 29, 2026), Euro NCAP physical-control rules (Jan 2026), and 2026 F1 MGU-K rules to current active tense; corrected Euro 7 battery durability statutory distances (`100,000 km` / `160,000 km`), FMVSS 208 `HIC_15 <= 700` vs. UNECE R127 `1,000`, cold-start catalyst light-off chemistry, EV thermal runaway onset vs. flame temperatures, Sodium-Ion cold retention, PM chart labeling, brake kinetic-energy ratio (`200->80` vs. `80->0` = `5.25×`), SAE vertical roll-couple axis (`z`), Marin size factor `k_b`, and unified American `tire` spelling.
- **Volume 4 (N–O):** Fixed HVIL disconnect sequence bug, harmonized ISO 6469-3 / FMVSS 305 isolation thresholds and OEM-matched insulation test voltages (`500 V` on 400V vs. `1,000 V` on 800V/isolated), corrected SAE J1979 Mode `$06` MIDs (`$39–$3D` EVAP with `$3C` = `0.020"` leak and `$3D` = Purge Flow; `$A2` = Cyl 1 misfire), replaced unsafe rubber brake-hose clamping with steel flare block-off plugs, fixed `Obsidian Failure Mode` leak, split CVSA commercial air-drum (`< 1/4"` at shoe center) vs. air-disc/hydraulic (`<= 1/16"`) OOS lining minimums, universalized Porsche-specific template defaults, aligned ASE xEV Levels 1–2 certification boundaries, added TTY/dry-bolt fastener warnings, and repaired broken template code fences.

### Structural Unification, Citations & Packaging Hygiene
- Standardized consistent model-facing operational architecture across all 15 source reports with explicit Canon IDs (`A-RML`, `A-DCV`, `B-PHY` through `N-DFM`), Before/After Assistant Imitation Patterns, Failure Modes, Doctrine Capsules, and clean **Primary Anchor Bibliographies** (purging low-trust Reddit, Scribd, Medium, YouTube, and blog-spam link dumps and eliminating stray footnote scars).
- Rebuilt **Report O** as the unified execution layer explicitly registering and routing all **15 operational Canon IDs across the 14 preceding reports (`A`–`N`)** (`A-RML`–`N-DFM`) via a Three-Tier Runtime Architecture, Lens-Trigger Routing Matrix, Behavior Change Test (BCT), and 10 cleaned Field Execution Templates.
- Deterministically recompiled all 4 compiled packs (`Vol. 1 A-D` through `Vol. 4 N-O`) and the A–O omnibus with clean Volume/Omnibus H1 titles, valid GFM TOC anchors, 100% source-to-pack parity, and pure UTF-8 LF (`\n`) line endings across every text file.
- Removed non-public/duplicate root files (`COPY_CONTEXT.md`, `README copy.md`), fixed broken `https://stunspot.com/#guides` link, reconciled license strictly to **CC BY 4.0** across all docs/metadata (replaced obsolete `CC BY-NC-SA 4.0` drift in `docs/index.md`), fixed `SECURITY.md` out-of-scope domain wording, restored full inventory and source-to-output mappings in `MANIFEST.md`, and aligned all docs/manifests to 4 compiled packs.

---

## v1.0 — 2026-06-28

Initial public canon release.

- Added 15 canonical source reports in `knowledge-packs/by-report/`.
- Added grouped compiled upload packs in `knowledge-packs/compiled-packs/` and 1 omnibus bundle in `knowledge-packs/omnibus/`.
- Added GitHub Pages navigation in `docs/`, citation metadata (`CITATION.cff`, Zenodo DOI `10.5281/zenodo.21039236`), release status, manifest files, and repository-level orientation copy.
