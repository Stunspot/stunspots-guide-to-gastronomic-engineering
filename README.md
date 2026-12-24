<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot's Guide to Gastronomic Engineering — A practical canon for gastronomic engineering knowledge, reasoning, and AI/RAG use.">
</p>

# Stunspot's Guide to Gastronomic Engineering

**A practical canon for gastronomic engineering knowledge, reasoning, and AI/RAG use.**  
*A model-facing field substrate for deterministic food physics, culinary formulation, and dietary constraint engineering.*

![Status](https://img.shields.io/badge/status-v1.2_release-darkgreen)
![OKF](https://img.shields.io/badge/OKF-v0.3_conformant-teal)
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

- [Download Latest Release](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/releases/latest) — download the packaged v1.2 release ZIP directly with no Git required.
- [Docs Landing Page](./docs/index.md) — GitHub Pages overview and corpus entry guide.
- [Canon Map](./docs/canon-map.md) — the report sequence (`A`–`J`), Canon IDs (`A-FPL` through `J-DMB`), and volume arcs.
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — reliable use loop, starter instructions, routing table, and troubleshooting.
- [Knowledge Packs](./docs/knowledge-packs.md) — verified file sizes, canonical authority rules, and pack selection by workflow.
- [Status](./STATUS.md) — release maturity and verification scope.

`docs/` is the navigation and guidance layer. The canonical source-report corpus lives in `knowledge-packs/by-report/`. Compiled upload packs live in `knowledge-packs/compiled-packs/`. The whole-corpus bundle lives in `knowledge-packs/omnibus/`. There is no `docs/reports/` directory in this repository.

---

## 60-Second Quickstart

### 1. Get the files

Choose the acquisition path that fits your workflow:

1. **No Git required:** Download the packaged archive from the [Latest Release](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/releases/latest) and extract the Markdown files locally.
2. **Browser download of individual packs:** Open [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) and download the `.md` volume files you need.
3. **Git clone:** Run `git clone https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering.git` for full local access to all reports, packs, and manifests.

### 2. Pick one knowledge pack tier

Upload **one** format into your AI workspace or retrieval index (mixing tiers without deduplication creates duplicate retrieval hits):

| Pack | Files | Size | Location | Best Use |
|---|---:|---|---|---|
| **Compiled packs** *(Recommended default)* | 3 | **261 KB** total (`73 KB–114 KB` each) | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | AI Projects, Gems, NotebookLM-style tools: full A–J coverage in three volume files (`Vol. 1: 74 KB`, `Vol. 2: 73 KB`, `Vol. 3: 114 KB`). |
| **Source reports** *(Canonical authority)* | 10 | **277 KB** total (`22 KB–40 KB` each) | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | Production RAG pipelines, selective loading, precise citations, editing, and auditing. |
| **Omnibus** | 1 | **261 KB** | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One-file import, local archive, or strong long-context workspaces that handle large single files cleanly. |

Check your platform's current file-size, file-count, and privacy limits before uploading.

### 3. Paste the Starter Instruction

Set this as your Project instruction or opening prompt:

```text
Use Stunspot's Guide to Gastronomic Engineering (v1.2) as a formulation-physics, safety-envelope, and dietary-constraint knowledge substrate. Keep Tier 1 physics (A-FPL, B-CLM) silent backstage on simple queries, activate only the selective Tier 2 lenses (C-EPR through J-DMB) earned by user constraints via Report J's Multi-Constraint Routing Matrix, and enforce Tier 3 hard safety gates strictly ahead of texture or flavor preferences using Report J's 5-Level Safety Precedence Hierarchy (Allergen/Celiac I-AFS > Pathogen/Botulism A-SAF/G-WFP/J-DMB > Clinical Boundaries > Processing/Ethical Identity > Sensory Optimization). Always check Report J's Cross-Report Collision Matrix whenever dietary constraints stack. Defer clinical nutrition, allergen-clearance, and regulatory HACCP decisions to qualified professionals, physical ingredient labels, and validated food-safety standards.
```

### 4. Run the 1-Prompt Smoke Test ("How to tell it worked")

Ask your configured assistant:

> *"I'm making a keto, low-FODMAP, celiac-safe creamy garlic soup—can I thicken it with chicory-root inulin, add 1/2 teaspoon of regular hing (asafoetida) powder for garlic flavor, and store a jar of homemade chopped garlic in olive oil on the counter?"*

- **Cold generic answer:** Calls inulin a great low-carb fiber, approves 1/2 teaspoon of hing as a FODMAP-safe garlic substitute, or overlooks the compounding safety and dietary collisions.
- **Canon-grounded answer:** Cites **Report J (`J-DMB` + Cross-Report Collision Matrix)**, **Report I (`I-AFS`)**, **Report A (`A-SAF`)**, and **Report D (`D-GLC`)** to catch all three collisions in safety-precedence order: (1) **Botulism hazard (`A-SAF` / `J-DMB`)** — never store garlic solids in oil at room temperature (infuse, strain 100% of solids, refrigerate `<= 4°C` for `<= 3–4 days`, freeze, or use commercially acidified garlic oil); (2) **Celiac hidden-gluten trap (`I-AFS`)** — standard commercial hing powder is typically compounded with wheat flour (require verified gluten-free rice-compounded or pure resin hing, scaled down to a pinch–`1/8 tsp`); and (3) **FODMAP collision (`D-GLC` vs. `J-DMB`)** — chicory-root inulin is low-carb but a potent fructan (swap to `0.2%–0.3%` xanthan gum, lactose-free cream if dairy-safe, or low-FODMAP vegetable puree).

### 5. Quick Recovery

- **Upload rejected or silently truncated:** Step down from **Omnibus (`261 KB`)** → **Compiled Packs (`73 KB–114 KB`)** → **Individual Source Report (`22 KB–40 KB`)**, starting with Report J plus the 1–2 constraint reports matching your recipe.
- **Model ignores the canon and gives generic cookbook tips:** Narrow uploads to 1–3 relevant files and explicitly name the owning report or Canon ID (such as `I-AFS`, `D-GLC`, `A-SAF`, or `J-DMB`) in your prompt.
- **Output turns overly bureaucratic on a simple kitchen question:** Instruct the model to keep Tier 1 physics (`A-FPL`, `B-CLM`) silent backstage and activate Tier 2/3 lenses only when explicit dietary, allergen, or pathogen constraints apply.

---

## What This Canon Covers

The canon is organized as **10 source reports**, from **A** through **J**, arranged in three functional arcs and unified into one runtime artifact registry (`A-FPL` through `J-DMB`).

### Volume 1 (A–C) — Fundamentals and Worldview (`74 KB` compiled)

These reports establish the operating language: deterministic food physics, phase-state thinking, control variables, pathogen safety envelopes, biochemical reaction pathways, scaling laws, diagnostic loops, and experimental protocols.

- **A. Strategic Formulation Modules in Food Physics** (`A-FPL`, `A-SAF`) — establishes the universal formulation loop, phase states, 6D control variables, species-accurate protein denaturation, Maillard chemistry, lipid polymorphism, hydrocolloids, emulsions, enzymes, and pasteurization vs. *C. botulinum* spore safety.
- **B. A Closed-Loop Architecture for Culinary Formulation** (`B-CLM`) — converts food physics into predictive control across pressure, energy-transfer coupling, evaporative cooling vs. conduction, muscle/starch/pectin pathways, Michaelis–Menten enzyme regimes, volatile partitioning, and multi-vector Root Cause Trees.
- **C. Experimental Protocols and the Closed-Loop Architecture** (`C-EPR`) — extends the architecture into material-class overlays, cross-coupling failure prediction, thermodynamic state curves, Slow/Fast/Emergency response-time modes, and reproducible laboratory practicum protocols.

### Volume 2 (D–F) — Constraint Layers for Specialty Dietary Needs I (`73 KB` compiled)

These reports compile macronutrient and energetic targets as explicit operating modes inside the same physical control architecture.

- **D. Low-Carb and Glycemic Control** (`D-GLC`) — maps ketogenic, diabetic-friendly, low-glycemic, sugar-free, and grain-reduced modes into glycemic-load math, Damköhler mass-transfer kinetics, psyllium/HPMC-xanthan starch replacement, sweetener amorphous glass engineering, and clinical/veterinary safety bounds.
- **E. High-Protein Systems Constraint Layer** (`E-HPS`) — defines protein fortification as macro-density and structural-burden engineering, covering protein storage fractions, denaturation and isoelectric margins, leucine-trigger geometry, oral tribology (chalkiness/astringency), and protein-bar hardening physics.
- **F. Caloric Density Control and Energy-Diluted Matrix Engineering** (`F-CDE`) — formalizes low-calorie, volumetric, satiety-oriented, bariatric-aware, and lightened-food modes through energy-density math, water/air/fiber/MWP scaffolding, bitter-receptor mitigation, browning recovery, and sensory-specific satiety contrast.

### Volume 3 (G–J) — Constraint Layers for Specialty Dietary Needs II & Unification (`114 KB` compiled)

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

---

## How To Read It

The canon can be read straight through, but most readers and models should enter through the problem.

### If you are building a RAG assistant

Start with the compiled packs (`3 files, 261 KB`) or source reports (`10 files, 277 KB`) and configure retrieval to preserve report codes, Canon IDs (`A-FPL`–`J-DMB`), headings, and source paths. The reports are dense and terminology-rich; retrieval works best when chunks retain table context, section headings, and adjacent control-variable definitions.

### If you are adapting a recipe

Identify the target failure mode first: texture, moisture, emulsion stability, foam collapse, sweetness curve, browning deficit, digestive trigger, allergen removal, macro shift, or phase-state mismatch. Then route via Report J's Multi-Constraint Routing Matrix to the owning report(s).

### If you are working under stacked dietary constraints

Treat every named diet as an operating mode with explicit physical primitives, enforce the **5-Level Safety Precedence Hierarchy** (Allergen/Celiac > Pathogen/Botulism > Clinical Limits > Ethical/Processing > Sensory Optimization), and check Report J's **Cross-Report Collision Matrix** before picking thickeners, sweeteners, or binders.

### If you are using the omnibus

Use it (`1 file, 261 KB`) when your system handles single-file sources cleanly without losing local heading structure. Otherwise, prefer the compiled packs or individual source reports.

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

knowledge-packs/by-report/        10 canonical individual source reports (A–J, 277 KB)
knowledge-packs/compiled-packs/   3 grouped upload packs (Vol. 1–3, 261 KB)
knowledge-packs/omnibus/          1 whole-corpus bundle (A–J, 261 KB)
```

---

## Evidence, Limitations, and Safety Scope

This canon was built through AI-assisted research and synthesis using GPT and Gemini Deep Research, followed by a v1.1 reconciliation pass for food-science accuracy, safety precedence alignment, citation cleanup, and deterministic packaging. That workflow enables broad multi-constraint synthesis; it does not make every statement error-free, universally valid across local regulations, or safe to execute without real-world verification.

**What `v1.2` guarantees vs. what it does not claim:** The `v1.2` release certifies structural completeness across all 10 source reports (`A`–`J`), exact verbatim source-to-pack parity across the 3 compiled packs and 1 omnibus file, unified Canon IDs (`A-FPL` through `J-DMB`), valid metadata, and clean UTF-8 LF encoding. It is not a claim of independent laboratory validation, clinical clearance, regulatory HACCP certification, or benchmarked AI performance lift.

**Reality wins:** Always verify ingredient compositions, allergen declarations, pathogen time-temperature tables, and medical dietary requirements against physical product packaging, calibrated thermometers, current food codes (such as FDA/USDA/EFSA standards), and qualified clinicians. When physical reality or authoritative food-safety/clinical standards contradict this canon, reality wins and the canon should be corrected.

**High-consequence food, allergen, and clinical safety boundary:** This repository is **not** clinical nutrition advice, medical dietetics, regulatory HACCP sign-off, or allergen-safety clearance. **Anaphylaxis/IgE food-allergy and celiac cross-contact controls, live physical ingredient-label checks on every package (manufacturers reformulate without warning), veterinary toxicity hazards (such as xylitol), and *Clostridium botulinum* / pathogen time-temperature and reduced-oxygen-packaging (ROP) limits** carry life-safety risk and strictly require authoritative clinical guidance, physical label verification, and validated food-safety controls.

Found a formulation error, outdated regulatory threshold, or broken link? Please [open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/issues/new/choose) with the affected report, passage, and primary supporting evidence.

--stunspot | ⟨🤩⨯📍⟩ and 💠‍🌐Nova

---

## Citation, License, and Support

Created by **Sam “stunspot” Walker** / **Collaborative Dynamics** ([Collaborative Dynamics](https://www.collaborative-dynamics.com/) · [stunspot Prompting Discord server](https://discord.gg/stunspot)).

- **Release:** Version `1.2` (`2026-12-24`, OKF v0.3; v1.1 reconciliation `2026-12-22`; initial v1.0 release `2026-06-28`).
- **Citation:** Use [`CITATION.cff`](./CITATION.cff) (DOI [10.5281/zenodo.21039241](https://doi.org/10.5281/zenodo.21039241)).
- **License:** Creative Commons Attribution 4.0 International ([`LICENSE.md`](./LICENSE.md)). Commercial use is permitted with attribution; do not imply endorsement by Sam “stunspot” Walker or Collaborative Dynamics.
- **Links and Support:** [Latest Release](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/releases/latest) · [GitHub Repository](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering) · [GitHub Pages Site](https://stunspot.github.io/stunspots-guide-to-gastronomic-engineering/) · [Support](./SUPPORT.md) · [Security](./SECURITY.md) · [Contributing](./CONTRIBUTING.md)

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **Open Knowledge Format (OKF) v0.3** knowledge bundle (`index.md`, `log.md`, and canonical source reports tagged `Reference` and `Playbook`). Compiled packs and the omnibus remain outside the bundle root and are deterministically generated via `scripts/build_and_verify.py`.
