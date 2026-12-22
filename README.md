<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Gastronomic Engineering — A practical canon for gastronomic engineering knowledge, reasoning, and AI/RAG use.">
</p>

# Stunspot's Guide to Gastronomic Engineering

**A practical canon for gastronomic engineering knowledge, reasoning, and AI/RAG use.**  
*A model-facing field substrate for deterministic food physics, culinary formulation, and dietary constraint engineering.*

![Status](https://img.shields.io/badge/status-v1.1_release-darkgreen)
![Source reports](https://img.shields.io/badge/source_reports-10-blue)
![Compiled packs](https://img.shields.io/badge/compiled_packs-3-blueviolet)
![Omnibus](https://img.shields.io/badge/omnibus-1-purple)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-darkgrey)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21039241.svg)](https://doi.org/10.5281/zenodo.21039241)

A Markdown-native knowledge canon by Sam “stunspot” Walker / Collaborative Dynamics.

Its main audience is the model.

When loaded into an AI workspace, RAG pipeline, long-context session, agent memory layer, project knowledge base, or retrieval corpus, this canon gives the assisting model a dense control language for reasoning about food as engineered matter: phase states, thermodynamic variables, biochemical pathways, constraint compilers, substitution graphs, formulation failure modes, safety gates, and dietary operating modes.

Human readers can use it as a field manual, but the repository is optimized for model ingestion rather than consumer cookbook friendliness. It is intended to make AI systems better at analyzing, adapting, and generating culinary formulations under real physical, safety, and dietary constraints.

The core premise is simple:

> Cooking is the controlled transformation of edible matrices. Gastronomic engineering treats texture, flavor, stability, substitution, nutrition constraints, allergen safety, and digestive tolerance as coupled physical systems rather than as folklore, vibes, or ingredient swaps wearing a tiny chef hat.

Use it as reference material.  
Use it as RAG substrate.  
Use it as project knowledge.  
Use it as doctrine for AI agents tasked with formulation, recipe adaptation, food-system analysis, or constraint-aware culinary reasoning.

Part of the Stunspot’s Guide to… Advanced Knowledge Base Library  
Browse the full library: [Gateway Repo](https://github.com/Stunspot/stunspots-guides) · [stunspot.com](https://stunspot.com/#guides)

---

## Start Here

- [Docs Landing Page](./docs/index.md)
- [Canon Map](./docs/canon-map.md)
- [How to Use This Canon](./docs/how-to-use-this-canon.md)
- [Knowledge Packs](./docs/knowledge-packs.md)

`docs/` is the navigation and guidance layer. The source-report corpus lives in `knowledge-packs/by-report/`. Compiled upload packs live in `knowledge-packs/compiled-packs/`. The whole-corpus bundle lives in `knowledge-packs/omnibus/`.

There is no `docs/reports/` directory in this repository.

---

## Knowledge Packs

For AI Projects, RAG systems, NotebookLM-style tools, local retrieval stores, and long-context workspaces, use the packaged corpus formats under `knowledge-packs/`.

| Pack | Location | Files | Best Use |
|---|---|---:|---|
| **Source reports** | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | 10 | Precise retrieval, selective upload, citation, editing, and per-report inspection. |
| **Compiled packs** | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | 3 | Recommended default for most AI/RAG workflows: grouped coverage with manageable file count. |
| **Omnibus** | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | 1 | One-file import, local archive, or strong long-context systems that handle large single sources well. |

Most users should start with the **compiled packs**. They preserve the canon sequence while avoiding both extremes: ten separate report uploads or one large omnibus file.

---

## What This Canon Covers

The canon is organized as **10 source reports**, from **A** through **J**, arranged in three functional arcs and unified into one runtime artifact registry (`A-FPL` through `J-DMB`).

### Volume 1 (A–C) — Fundamentals and Worldview

These reports establish the operating language: deterministic food physics, phase-state thinking, control variables, pathogen safety envelopes, biochemical reaction pathways, scaling laws, diagnostic loops, and experimental protocols.

- **A. Strategic Formulation Modules in Food Physics** (`A-FPL`, `A-SAF`) — establishes the universal formulation loop, phase states, 6D control variables, species-accurate protein denaturation, Maillard chemistry, lipid polymorphism, hydrocolloids, emulsions, enzymes, and pasteurization vs. *C. botulinum* spore safety.
- **B. A Closed-Loop Architecture for Culinary Formulation** (`B-CLM`) — converts food physics into predictive control across pressure, energy-transfer coupling, evaporative cooling vs. conduction, muscle/starch/pectin pathways, Michaelis–Menten enzyme regimes, volatile partitioning, and multi-vector Root Cause Trees.
- **C. Experimental Protocols and the Closed-Loop Architecture** (`C-EPR`) — extends the architecture into material-class overlays, cross-coupling failure prediction, thermodynamic state curves, Slow/Fast/Emergency response-time modes, and reproducible laboratory practicum protocols.

### Volume 2 (D–F) — Constraint Layers for Specialty Dietary Needs I

These reports compile macronutrient and energetic targets as explicit operating modes inside the same physical control architecture.

- **D. Low-Carb and Glycemic Control** (`D-GLC`) — maps ketogenic, diabetic-friendly, low-glycemic, sugar-free, and grain-reduced modes into glycemic-load math, Damköhler mass-transfer kinetics, psyllium/HPMC-xanthan starch replacement, sweetener amorphous glass engineering, and clinical/veterinary safety bounds.
- **E. High-Protein Systems Constraint Layer** (`E-HPS`) — defines protein fortification as macro-density and structural-burden engineering, covering protein storage fractions, denaturation and isoelectric margins, leucine-trigger geometry, oral tribology (chalkiness/astringency), and protein-bar hardening physics.
- **F. Caloric Density Control and Energy-Diluted Matrix Engineering** (`F-CDE`) — formalizes low-calorie, volumetric, satiety-oriented, bariatric-aware, and lightened-food modes through energy-density math, water/air/fiber/MWP scaffolding, bitter-receptor mitigation, browning recovery, and sensory-specific satiety contrast.

### Volume 3 (G–J) — Constraint Layers for Specialty Dietary Needs II & Unification

These reports handle whole-food processing intensity, animal-function displacement, life-safety allergen exclusion, digestive/microbiome kinetics, and canon-wide multi-constraint execution.

- **G. Whole-Food and Processing-Constrained Formulation — A Physics-First Constraint Layer** (`G-WFP`) — treats Whole30, paleo, primal, clean-eating, and additive-averse cooking as processing-intensity constraints anchored to native biopolymers, pectin softening physics, nut/coconut hydration math, and FDA TPHC warm-emulsion windows.
- **H. Plant-Based Systems and Animal-Function Displacement** (`H-PBD`) — maps vegan, vegetarian, dairy-free, egg-free, WFPB, and flexitarian modes onto functional displacement of muscle tissue, egg, dairy, gelatin, and animal fats, including plant-protein LGC/pI curves, lipid SFC blending, HME/shear cells, LOX off-note inactivation, and vegan umami/Maillard recovery.
- **I. Allergen-Free Substitution Systems and Physics-First Constraint Architecture** (`I-AFS`) — frames allergen exclusion as life-safety-gated combinatorial displacement aligned with US Top-9 (FALCPA + FASTER Act 2023 + FDA 2025 Ed. 5 guidance), EU Top-14, Codex <20 ppm gluten, hidden-alias detection, stacked exclusion routing, and detergent-wash cross-contact control.
- **J. Digestive and Microbiome Modulation Systems** (`J-DMB` + **Canon-Wide Execution Layer**) — maps low-FODMAP, gentle-digestion, microbiome-supportive, fermentation-aware, low-residue, stool-normalizing, and reflux-aware modes into pyloric sieving, osmotic pressure, RS3 delivery, botulism-safe allium infusion, and closes the canon with the Unified Artifact Registry (`A-FPL`–`J-DMB`), Multi-Constraint Routing Matrix, 5-Level Safety Precedence Hierarchy, Cross-Report Collision Matrix, and Formulation Verification Test.

---

## Who This Is For

This canon is useful for people and systems working with food as a technical design space:

- AI/RAG builders creating culinary, nutrition-aware, or formulation-support assistants
- prompt engineers and agent designers building food-domain reasoning tools
- chefs, formulators, and food technologists who want a physics-first reference substrate
- recipe developers adapting foods across dietary, allergen, macro, or digestive constraints
- product teams building cooking, meal-planning, health-support, or food-personalization systems
- serious learners who want the underlying mechanics instead of recipe folklore and substitution superstition

This repository is not medical, nutrition, or allergen-safety advice. Use it as formulation knowledge, not as a substitute for qualified clinical guidance, verified physical ingredient labels, professional food-safety review, or user-specific medical judgment.

---

## How To Read It

The canon can be read straight through, but most readers and models should enter through the problem.

### If you are building a RAG assistant

Start with the compiled packs and configure retrieval to preserve report codes, Canon IDs (`A-FPL`–`J-DMB`), headings, and source paths. The reports are dense and terminology-rich; retrieval works best when chunks retain table context, section headings, and adjacent control-variable definitions.

### If you are adapting a recipe

Identify the target failure mode first: texture, moisture, emulsion stability, foam collapse, sweetness curve, browning deficit, digestive trigger, allergen removal, macro shift, or phase-state mismatch. Then route via Report J's Multi-Constraint Routing Matrix to the owning report(s).

### If you are working under stacked dietary constraints

Treat every named diet as an operating mode with explicit physical primitives, enforce the **5-Level Safety Precedence Hierarchy** (Allergen/Celiac > Pathogen/Botulism > Clinical Limits > Ethical/Processing > Sensory Optimization), and check Report J's **Cross-Report Collision Matrix** before picking thickeners, sweeteners, or binders.

### If you are using the omnibus

Use it when your system can handle large single-file sources without losing local heading structure. Otherwise, prefer the compiled packs.

---

## Repository Structure

```text
README.md                         public repository landing page
MANIFEST.md                       human-readable file inventory and source-to-output manifest
manifest.json                     machine-readable source-to-output manifest
STATUS.md                         release maturity and corpus status
CHANGELOG.md                      release history
CITATION.cff                      citation metadata
LICENSE.md                        Creative Commons Attribution 4.0 International license notice
CONTRIBUTING.md                   contribution guidelines
SECURITY.md                       security and corpus-hygiene reporting policy
SUPPORT.md                        issue and support routing

.github/                          workflows and issue/PR templates
docs/                             navigation, GitHub Pages metadata, and usage guidance only
  index.md                        docs landing page
  canon-map.md                    report sequence and corpus map
  how-to-use-this-canon.md        human and AI/RAG usage guide
  knowledge-packs.md              upload-format selection guide
  assets/brand/                   brand artwork assets

knowledge-packs/by-report/        10 canonical individual source reports (A–J)
knowledge-packs/compiled-packs/   3 grouped upload packs (Vol. 1–3)
knowledge-packs/omnibus/          1 whole-corpus bundle (A–J)
```

---

## Release and Citation

Version: **1.1**  
Released: **2026-12-22** *(v1.0 initial public release: 2026-06-28)*  
License: **Creative Commons Attribution 4.0 International (CC BY 4.0)**

Citation metadata lives in [`CITATION.cff`](./CITATION.cff), including DOI `10.5281/zenodo.21039241`.

GitHub: https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering  
Pages URL: https://stunspot.github.io/stunspots-guide-to-gastronomic-engineering/
