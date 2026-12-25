# Manifest — Stunspot's Guide to Gastronomic Engineering

Generated: 2026-12-24T23:15:00Z
Public canon release: 2026-12-24 (v1.2, OKF v0.3; v1.1 reconciliation pass: 2026-12-22)

## Citation and Archive

**DOI:** https://doi.org/10.5281/zenodo.21039241  
**Zenodo Record:** https://zenodo.org/records/21039241

## Canon Identity

- Title: Stunspot's Guide to Gastronomic Engineering
- Subtitle: A practical canon for gastronomic engineering knowledge, reasoning, and AI/RAG use.
- Slug: gastronomic-engineering
- Version: 1.2
- Release date: 2026-12-24 (v1.1 reconciliation: 2026-12-22; v1.0 initial public release: 2026-06-28)
- Author attribution: Sam “stunspot” Walker / Collaborative Dynamics
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- Repository: `Stunspot/stunspots-guide-to-gastronomic-engineering`
- Pages URL: https://stunspot.github.io/stunspots-guide-to-gastronomic-engineering/
- Citation metadata: `CITATION.cff`

## Directory Policy

- `docs/` contains GitHub Pages navigation, usage guidance, layout, and site assets only.
- `knowledge-packs/by-report/` contains the 10 canonical individual source reports (A–J).
- `knowledge-packs/compiled-packs/` contains the 3 grouped upload packs deterministically compiled from the canonical source reports.
- `knowledge-packs/omnibus/` contains the whole-corpus bundle deterministically compiled from all 10 canonical source reports.
- Do not create or reference `docs/reports/`.

## Counts

- Source reports: 10
- Compiled packs: 3
- Omnibus files: 1
- Unclassified corpus files: 0

## Top-Level Repository Files

- `.editorconfig`
- `.gitattributes`
- `.gitignore`
- `README.md`
- `LICENSE.md`
- `CITATION.cff`
- `CHANGELOG.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `SUPPORT.md`
- `STATUS.md`
- `MANIFEST.md`
- `manifest.json`
- `AGENTS.md`
- `context7.json`
- `.zenodo.json`

## Documentation and Site Files

- `docs/index.md`
- `docs/canon-map.md`
- `docs/how-to-use-this-canon.md`
- `docs/knowledge-packs.md`
- `docs/_config.yml`
- `docs/_layouts/default.html`
- `docs/llms.txt`
- `docs/robots.txt`
- `docs/assets/css/style.css`
- `docs/assets/brand/` (`coldwire-bg.jpg`, `pages-hero.png`, `readme-hero.jpg`, `readme-hero.png`, `social-preview.jpg`, `social-preview.png`)
- `knowledge-packs/README.md`

## Repository Automation & Issue Templates (`.github/`)

- `.github/workflows/line-ending-policy.yml`
- `.github/workflows/verify-canon.yml`
- `.github/pull_request_template.md`
- `.github/ISSUE_TEMPLATE/config.yml`
- `.github/ISSUE_TEMPLATE/broken-link-or-file-issue.yml`
- `.github/ISSUE_TEMPLATE/source-quality-or-citation-note.yml`
- `.github/ISSUE_TEMPLATE/typo-or-clarity-fix.yml`

## Source Reports (`knowledge-packs/by-report/`)

- `A` (`A-FPL`, `A-SAF`) — *A. Strategic Formulation Modules in Food Physics* → `knowledge-packs/by-report/a-strategic-formulation-modules-in-food-physics.md`
- `B` (`B-CLM`) — *B. A Closed-Loop Architecture for Culinary Formulation* → `knowledge-packs/by-report/b-a-closed-loop-architecture-for-culinary-formulation.md`
- `C` (`C-EPR`) — *C. Experimental Protocols and the Closed-Loop Architecture* → `knowledge-packs/by-report/c-experimental-protocols-and-the-closed-loop-architecture.md`
- `D` (`D-GLC`) — *D. Low-Carb and Glycemic Control* → `knowledge-packs/by-report/d-low-carb-and-glycemic-control.md`
- `E` (`E-HPS`) — *E. High-Protein Systems Constraint Layer* → `knowledge-packs/by-report/e-high-protein-systems-constraint-layer.md`
- `F` (`F-CDE`) — *F. Caloric Density Control and Energy-Diluted Matrix Engineering* → `knowledge-packs/by-report/f-caloric-density-control-and-energy-diluted-matrix-engineering.md`
- `G` (`G-WFP`) — *G. Whole-Food and Processing-Constrained Formulation - A Physics-First Constraint Layer* → `knowledge-packs/by-report/g-whole-food-and-processing-constrained-formulation.md`
- `H` (`H-PBD`) — *H. Plant-Based Systems and Animal-Function Displacement* → `knowledge-packs/by-report/h-plant-based-systems-and-animal-function-displacement.md`
- `I` (`I-AFS`) — *I. Allergen-Free Substitution Systems and Physics-First Constraint Architecture* → `knowledge-packs/by-report/i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md`
- `J` (`J-DMB` + Canon-Wide Execution Layer) — *J. Digestive and Microbiome Modulation Systems* → `knowledge-packs/by-report/j-digestive-and-microbiome-modulation-systems.md`

## Compiled Packs (`knowledge-packs/compiled-packs/`)

- **Volume 1 (A–C)** — *Fundamentals and Worldview* (`A, B, C`) → `knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-1-a-c-fundamentals-and-worldview.md`
- **Volume 2 (D–F)** — *Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density* (`D, E, F`) → `knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-2-d-f-constraint-layers-for-specialty-dietary-needs-1-carbs-proteins-and-caloric-density.md`
- **Volume 3 (G–J)** — *Constraint Layers for Specialty Dietary Needs II: Whole-Foods, Plant-Based, Allergen-Free, and Microbiomes* (`G, H, I, J`) → `knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-3-g-j-constraint-layers-for-specialty-dietary-needs-2-whole-foods-plant-based-allergen-free.md`

## Omnibus (`knowledge-packs/omnibus/`)

- **Complete Omnibus (A–J)** → `knowledge-packs/omnibus/knowledge-gastronomic-engineering-omnibus.md`

## Source Authority Notes

- Source reports (`knowledge-packs/by-report/`) are the canonical individual units.
- Compiled packs and the omnibus are deterministically generated directly from the canonical source reports without drift.
- `manifest.json` preserves machine-readable release metadata.

## OKF v0.3 Bundle Metadata & Build Tooling (`v1.2`)

- `knowledge-packs/by-report/index.md` — OKF v0.3 bundle root metadata (`okf_version: "0.3"`, `license: CC-BY-4.0`) and catalog (`3 KB`)
- `knowledge-packs/by-report/log.md` — OKF chronological update log (`1 KB`, no frontmatter)
- `scripts/build_and_verify.py` — deterministic pack compiler and parity/OKF verifier (`--build` / `--check`)
