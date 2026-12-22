# Knowledge Packs — Stunspot's Guide to Gastronomic Engineering

The repository contains three operational corpus formats representing the exact same **v1.1** canon, optimized for different upload, retrieval, and reading workflows.

The canonical individual reports live in `knowledge-packs/by-report/`. The compiled packs and omnibus are deterministically compiled from those source reports with exact verbatim inclusion parity.

---

## Recommended Default

Use the **compiled packs** unless you have a specific reason not to.

They are the best default for AI Projects, RAG workspaces, NotebookLM-style tools, and long-context systems with file-count limits. Three grouped volumes preserve the major canon arcs while avoiding both extremes: ten separate uploads or one large single file.

---

## Format Selection Matrix

| Pack Type | Files | Path | Best Use | Trade-Off |
|---|---:|---|---|---|
| Source reports | 10 | `knowledge-packs/by-report/` | Precise retrieval, selective upload, exact citation, editing, and inspection. | More files to manage; requires better routing. |
| Compiled packs | 3 | `knowledge-packs/compiled-packs/` | Recommended default: grouped coverage with manageable file count. | Less granular than source reports. |
| Omnibus | 1 | `knowledge-packs/omnibus/` | One-file import, local archive, whole-corpus search, strong long-context systems. | Large single file; weaker pinpoint lookup in some tools. |

---

## Source Reports (`knowledge-packs/by-report/`)

Choose individual source reports when building metadata-tagged vector stores, auditing one domain at a time, or loading a narrow specialty constraint:

- [A. Strategic Formulation Modules in Food Physics](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/a-strategic-formulation-modules-in-food-physics.md) (`A-FPL`, `A-SAF`)
- [B. A Closed-Loop Architecture for Culinary Formulation](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/b-a-closed-loop-architecture-for-culinary-formulation.md) (`B-CLM`)
- [C. Experimental Protocols and the Closed-Loop Architecture](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/c-experimental-protocols-and-the-closed-loop-architecture.md) (`C-EPR`)
- [D. Low-Carb and Glycemic Control](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/d-low-carb-and-glycemic-control.md) (`D-GLC`)
- [E. High-Protein Systems Constraint Layer](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/e-high-protein-systems-constraint-layer.md) (`E-HPS`)
- [F. Caloric Density Control and Energy-Diluted Matrix Engineering](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/f-caloric-density-control-and-energy-diluted-matrix-engineering.md) (`F-CDE`)
- [G. Whole-Food and Processing-Constrained Formulation - A Physics-First Constraint Layer](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/g-whole-food-and-processing-constrained-formulation.md) (`G-WFP`)
- [H. Plant-Based Systems and Animal-Function Displacement](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/h-plant-based-systems-and-animal-function-displacement.md) (`H-PBD`)
- [I. Allergen-Free Substitution Systems and Physics-First Constraint Architecture](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md) (`I-AFS`)
- [J. Digestive and Microbiome Modulation Systems](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/by-report/j-digestive-and-microbiome-modulation-systems.md) (`J-DMB` + Canon-Wide Execution Layer)

---

## Compiled Packs (`knowledge-packs/compiled-packs/`)

Recommended default for most model-facing workflows:

1. [Volume 1. A-C — Fundamentals and Worldview](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-1-a-c-fundamentals-and-worldview.md)
2. [Volume 2. D-F — Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-2-d-f-constraint-layers-for-specialty-dietary-needs-1-carbs-proteins-and-caloric-density.md)
3. [Volume 3. G-J — Constraint Layers for Specialty Dietary Needs II: Whole-Foods, Plant-Based, Allergen-Free, and Microbiomes](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-3-g-j-constraint-layers-for-specialty-dietary-needs-2-whole-foods-plant-based-allergen-free.md)

Recommended model instruction:

```text
Use these compiled packs as the active Gastronomic Engineering (v1.1) knowledge substrate. Preserve report letters (A-J) and Canon IDs (A-FPL through J-DMB) where helpful. Enforce Report J's 5-Level Safety Precedence Hierarchy (Allergen/Celiac > Pathogen/Botulism > Clinical Boundaries > Processing/Ethical Identity > Sensory Optimization) and check the Cross-Report Collision Matrix whenever dietary constraints stack.
```

---

## Omnibus (`knowledge-packs/omnibus/`)

Choose the omnibus for local archiving, whole-corpus grep, or strong long-context synthesis:

- [Stunspot's Guide to Gastronomic Engineering — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/blob/main/knowledge-packs/omnibus/knowledge-gastronomic-engineering-omnibus.md)

---

## RAG Ingestion Recommendations

Minimum metadata to preserve per chunk: `canon`, `version` (`1.1`), `report_code`, `canon_ids`, `report_title`, `source_path`, `heading_path`, and `pack_type`.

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
