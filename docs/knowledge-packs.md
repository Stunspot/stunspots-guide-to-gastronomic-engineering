---
title: Knowledge Packs
description: Verified pack sizes, canonical source authority, and upload format selection for Stunspot's Guide to Gastronomic Engineering.
---

# Knowledge Packs — Stunspot's Guide to Gastronomic Engineering

The repository contains three operational corpus formats representing the exact same **v1.2** canon, optimized for different upload, retrieval, and reading workflows.

**Canonical source authority:** The 10 individual reports in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/tree/main/knowledge-packs/by-report) are canonical. The compiled packs and omnibus are derived packaging copies deterministically compiled from those source reports with exact verbatim inclusion parity. If a compiled pack or omnibus ever disagrees with a source report, the file in `knowledge-packs/by-report/` wins. Avoid indexing multiple pack tiers together unless deduplication is enabled.

Non-Git users can also [download the latest release ZIP](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/releases/latest) directly.

---

## Recommended Default

Use the **compiled packs** (`3 files, 261 KB total`) unless you have a specific reason not to.

They are the best default for AI Projects, RAG workspaces, NotebookLM-style tools, and long-context systems with file-count limits. Three grouped volumes preserve the major canon arcs while avoiding both extremes: ten separate uploads or one single file.

---

## Format Selection Matrix

| Pack Type | Files | Verified Size | Path | Best Use | Trade-Off |
|---|---:|---|---|---|---|
| **Source reports** *(Canonical authority)* | 10 | **277 KB** total (`22 KB–40 KB` each) | [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/tree/main/knowledge-packs/by-report) | Precise retrieval, selective upload, exact citation, editing, and inspection. | More files to manage; requires better routing. |
| **Compiled packs** *(Recommended default)* | 3 | **261 KB** total (`73 KB–114 KB` each) | [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/tree/main/knowledge-packs/compiled-packs) | Recommended default: grouped coverage with manageable file count. | Less granular than individual source reports. |
| **Omnibus** | 1 | **261 KB** | [`knowledge-packs/omnibus/`](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/tree/main/knowledge-packs/omnibus) | One-file import, local archive, whole-corpus search, strong long-context systems. | Large single file; weaker pinpoint lookup in some tools. |

---

## Use and Recovery

1. **Choose the smallest unit that covers your task.** Check your platform's file-size, file-count, and privacy limits before uploading.
2. **Confirm clean ingestion.** Verify that the workspace accepted the entire file without silent truncation.
3. **Run a quick retrieval probe.** Test stacked-constraint routing (for example, keto + low-FODMAP + celiac garlic soup with inulin, hing, and counter-stored garlic oil) and verify the response applies `J-DMB`, `I-AFS`, `A-SAF`, and `D-GLC`.
4. **Recover cleanly if upload or retrieval degrades:**
   - Upload rejected or truncated → step down **Omnibus (`261 KB`) → Compiled Packs (`73 KB–114 KB`) → Individual Source Reports (`22 KB–40 KB`)**.
   - Model falls back to generic cooking advice → narrow loaded files to 1–2 relevant reports and name the target Canon ID in your prompt.
   - Duplicate citations appear → remove overlapping pack tiers so only **one** format is indexed.

For the full loading procedure, starter instructions, and troubleshooting table, see [How to Use This Canon](./how-to-use-this-canon.md).

---

## Source Reports (`knowledge-packs/by-report/`, 10 files, 277 KB)

Choose individual source reports when building metadata-tagged vector stores, auditing one domain at a time, or loading a narrow specialty constraint:

- [A. Strategic Formulation Modules in Food Physics](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/a-strategic-formulation-modules-in-food-physics.md) (`A-FPL`, `A-SAF`, `32 KB`)
- [B. A Closed-Loop Architecture for Culinary Formulation](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/b-a-closed-loop-architecture-for-culinary-formulation.md) (`B-CLM`, `23 KB`)
- [C. Experimental Protocols and the Closed-Loop Architecture](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/c-experimental-protocols-and-the-closed-loop-architecture.md) (`C-EPR`, `22 KB`)
- [D. Low-Carb and Glycemic Control](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/d-low-carb-and-glycemic-control.md) (`D-GLC`, `26 KB`)
- [E. High-Protein Systems Constraint Layer](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/e-high-protein-systems-constraint-layer.md) (`E-HPS`, `27 KB`)
- [F. Caloric Density Control and Energy-Diluted Matrix Engineering](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/f-caloric-density-control-and-energy-diluted-matrix-engineering.md) (`F-CDE`, `25 KB`)
- [G. Whole-Food and Processing-Constrained Formulation - A Physics-First Constraint Layer](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/g-whole-food-and-processing-constrained-formulation.md) (`G-WFP`, `26 KB`)
- [H. Plant-Based Systems and Animal-Function Displacement](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/h-plant-based-systems-and-animal-function-displacement.md) (`H-PBD`, `27 KB`)
- [I. Allergen-Free Substitution Systems and Physics-First Constraint Architecture](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md) (`I-AFS`, `30 KB`)
- [J. Digestive and Microbiome Modulation Systems](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/j-digestive-and-microbiome-modulation-systems.md) (`J-DMB` + Canon-Wide Execution Layer, `40 KB`)

---

## Compiled Packs (`knowledge-packs/compiled-packs/`, 3 files, 261 KB)

Recommended default for most model-facing workflows:

1. [Volume 1. A-C — Fundamentals and Worldview](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-1-a-c-fundamentals-and-worldview.md) (`74 KB`)
2. [Volume 2. D-F — Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-2-d-f-constraint-layers-for-specialty-dietary-needs-1-carbs-proteins-and-caloric-density.md) (`73 KB`)
3. [Volume 3. G-J — Constraint Layers for Specialty Dietary Needs II: Whole-Foods, Plant-Based, Allergen-Free, and Microbiomes](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-3-g-j-constraint-layers-for-specialty-dietary-needs-2-whole-foods-plant-based-allergen-free.md) (`114 KB`)

Recommended model instruction:

```text
Use these compiled packs as the active Gastronomic Engineering (v1.2) knowledge substrate. Preserve report letters (A-J) and Canon IDs (A-FPL through J-DMB) where helpful. Enforce Report J's 5-Level Safety Precedence Hierarchy (Allergen/Celiac > Pathogen/Botulism > Clinical Boundaries > Processing/Ethical Identity > Sensory Optimization) and check the Cross-Report Collision Matrix whenever dietary constraints stack.
```

---

## Omnibus (`knowledge-packs/omnibus/`, 1 file, 261 KB)

Choose the omnibus for local archiving, whole-corpus grep, or strong long-context synthesis:

- [Stunspot's Guide to Gastronomic Engineering — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/omnibus/knowledge-gastronomic-engineering-omnibus.md) (`261 KB`)

---

## RAG Ingestion Recommendations

Minimum metadata to preserve per chunk: `canon`, `version` (`1.2`), `report_code`, `canon_ids`, `report_title`, `source_path`, `heading_path`, and `pack_type`.

| Domain Signal | First Report / Canon ID Route |
|---|---|
| Food physics, phase states, 6D control variables, muscle denaturation | A (`A-FPL`) |
| Sous-vide pasteurization, ROP cooling, *C. botulinum* spore safety | A (`A-SAF`) |
| Closed-loop pathways, starch/pectin/enzyme kinetics, cross-coupling | B (`B-CLM`) |
| Experimental protocols, lab validation, Slow/Fast/Emergency salvage | C (`C-EPR`) |
| Low-carb, keto, glycemic load, allulose/erythritol/polyols, RS3 | D (`D-GLC`) |
| High-protein, leucine geometry, oral tribology, bar hardening | E (`E-HPS`) |
| Low-calorie, volumetric, energy density, freezing curves, satiety | F (`F-CDE`) |
| Whole-food, Whole30, paleo, primal, additive-free, TPHC emulsions | G (`G-WFP`) |
| Vegan, vegetarian, dairy-free/egg-free analogues, aquafaba, LOX | H (`H-PBD`) |
| Allergen-free, Top-9/Top-14, celiac, hidden aliases, detergent cleaning | I (`I-AFS`) |
| Low-FODMAP, GERD, probiotics, garlic-oil botulism, stacked collisions | J (`J-DMB` + Unification) |

---

## Directory Boundary

`docs/` is only for navigation and usage guidance. Do not create `docs/reports/` or mirror the corpus into the docs tree. The corpus belongs under `knowledge-packs/`.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`8` `Reference` reports, `2` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`261 KB`) and the omnibus (`261 KB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
