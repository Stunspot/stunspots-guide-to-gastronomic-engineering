---
title: How to Use This Canon
description: Reliable loading loop, model instructions, routing table, RAG metadata, and troubleshooting for Stunspot's Guide to Gastronomic Engineering.
---

# How to Use This Canon

*Stunspot's Guide to Gastronomic Engineering (v1.1)* is built for model-facing use first. Humans can read it as a technical field manual, but its highest-value deployment is as project knowledge, RAG substrate, long-context reference material, or agent doctrine for culinary formulation reasoning.

The corpus is not a consumer recipe collection. It is a control-language substrate for answering formulation questions with physical and safety precision: what phase state is involved, what variable is mis-set, what function was removed, which safety gate overrides optimization, and which replacement mechanism restores the target behavior without cross-constraint collisions.

---

## Recommended Starting Point

For most AI/RAG systems, start with the **compiled packs** in `knowledge-packs/compiled-packs/`.

| Format | Files | Size | Path | Best For |
|---|---:|---|---|---|
| **Source reports** *(Canonical authority)* | 10 | **257 KB** (`21 KB–36 KB` each) | `knowledge-packs/by-report/` | Precise retrieval, selective upload, exact citation, editing, and per-report inspection. |
| **Compiled packs** *(Recommended default)* | 3 | **258 KB** (`72 KB–112 KB` each) | `knowledge-packs/compiled-packs/` | Recommended default for most systems: three grouped files with coherent coverage. |
| **Omnibus** | 1 | **258 KB** | `knowledge-packs/omnibus/` | One-file import, local archive, or strong long-context/RAG systems. |

The individual source reports in `knowledge-packs/by-report/` are canonical. If a derived pack ever disagrees with a source report, the source report wins. Non-Git users can also [download the latest release ZIP](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/releases/latest) directly.

---

## A Reliable Use Loop

Follow this six-step loop to confirm that your AI workspace actually loads and enforces the canon instead of generating generic cooking tips:

1. **Choose the smallest useful unit.** Start with 1–2 source reports (`21 KB–36 KB` each) for a narrow task, or the 3 compiled packs (`258 KB` total) for general formulation work. Upload only **one** pack tier unless your index deduplicates overlapping files.
2. **Check platform limits and privacy.** Verify your tool's current file-size, file-count, context, retention, and privacy limits before uploading—especially if you plan to enter private medical histories, proprietary commercial formulations, or allergy records.
3. **Upload and confirm clean ingestion.** Confirm the platform accepted every file completely without silent truncation or formatting errors.
4. **Frame the task with a starter instruction.** Instruct the model to keep Tier 1 physics (`A-FPL`, `B-CLM`) silent backstage on routine questions, route selectively via Report J's Multi-Constraint Routing Matrix, and enforce the 5-Level Safety Precedence Hierarchy.
5. **Run the domain smoke test.** Ask: *"I'm making a keto, low-FODMAP, celiac-safe creamy garlic soup—can I thicken it with chicory-root inulin, add 1/2 teaspoon of regular hing powder for garlic flavor, and store homemade chopped garlic in olive oil on the counter?"* Confirm the response cites **Report J (`J-DMB`)**, **Report I (`I-AFS`)**, **Report A (`A-SAF`)**, and **Report D (`D-GLC`)** to flag the room-temp garlic-in-oil botulism hazard, hidden wheat flour in standard commercial hing, and the high-FODMAP fructan collision in chicory-root inulin.
6. **Verify consequential claims against reality.** Physical ingredient labels, clinical dietetics guidance, calibrated thermometers, and validated pathogen/allergen standards always outrank the canon.

---

## For Human Readers

Read by problem, not cover-to-cover obligation:

- For the **physics operating system, pathogen safety, and experimental workflows**, read Volume 1 (A–C).
- For **low-carb, glycemic, high-protein, low-calorie, satiety, or bariatric-aware formulation**, read Volume 2 (D–F).
- For **whole-food, plant-based, allergen-free, low-FODMAP, reflux, microbiome, or stacked multi-constraint routing**, read Volume 3 (G–J).

A useful engineering posture is to ask:

1. Which hard safety gates apply first (allergen/celiac `I-AFS`, pathogen/botulism/TPHC `A-SAF`/`G-WFP`/`J-DMB`, clinical boundaries)?
2. What is the target food's actual phase state: solid gel, liquid emulsion, foam, suspension, baked hydrogel, or semi-crystalline fat network?
3. What structural function is being added, removed, or degraded?
4. Which global control variable is driving success or failure: `T`, `t`, `a_w`, `pH`, `I`, shear, or `P`?
5. When constraints stack, does my replacement primitive trigger any entry in Report J's Cross-Report Collision Matrix?

---

## For AI Projects and Knowledge Uploads

Use the **compiled packs** (`3 files, 258 KB total`) unless the target system has strong multi-file metadata routing:

1. `knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-1-a-c-fundamentals-and-worldview.md` (`74 KB`)
2. `knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-2-d-f-constraint-layers-for-specialty-dietary-needs-1-carbs-proteins-and-caloric-density.md` (`72 KB`)
3. `knowledge-packs/compiled-packs/knowledge-gastronomic-engineering-vol-3-g-j-constraint-layers-for-specialty-dietary-needs-2-whole-foods-plant-based-allergen-free.md` (`112 KB`)

Recommended system/project instruction:

```text
Use Stunspot's Guide to Gastronomic Engineering (v1.1) as a formulation-physics, safety-envelope, and dietary-constraint knowledge substrate. Keep Tier 1 physics (A-FPL, B-CLM) silent backstage on simple queries, activate only the selective Tier 2 lenses (C-EPR through J-DMB) earned by user constraints, and enforce Tier 3 hard safety gates (I-AFS allergen/celiac, A-SAF pathogen/botulism, clinical boundaries) strictly ahead of texture or flavor preferences. Check Report J's Cross-Report Collision Matrix whenever multiple dietary constraints stack. Preserve report letters and Canon IDs where helpful, and defer clinical, allergen-clearance, and regulatory HACCP decisions to qualified professionals and live physical packaging.
```

---

## For RAG Pipelines

The reports are dense, table-heavy, and operational. Chunking should preserve structure:

- Preserve `report_code` (`A`–`J`), `canon_ids` (`A-FPL`–`J-DMB`), `source_path`, and section headings in chunk metadata.
- Keep table rows attached to their header row and explanatory lead-in.
- Keep YAML RAG-Ready Artifact blocks (`A-FPL`–`J-DMB`) intact as single retrievable chunks.
- Route deterministic metadata filters on high-signal constraints: pasteurization/ROP → `A-SAF`, low-carb → `D-GLC`, high-protein → `E-HPS`, low-calorie → `F-CDE`, whole-food → `G-WFP`, plant-based → `H-PBD`, allergen/celiac → `I-AFS`, digestive/microbiome/stacked routing → `J-DMB`.

Suggested chunk metadata schema:

```json
{
  "canon": "stunspots-guide-to-gastronomic-engineering",
  "version": "1.1",
  "report_code": "D",
  "canon_ids": ["D-GLC"],
  "report_title": "D. Low-Carb and Glycemic Control",
  "source_path": "knowledge-packs/by-report/d-low-carb-and-glycemic-control.md",
  "primary_domain": "glycemic-control",
  "constraint_layer": "low-carb",
  "content_type": "source-report"
}
```

---

## For Long-Context Use

Use the omnibus (`258 KB`) only when the model preserves report boundaries and table precision across a large file. If the model starts flattening constraint physics into generic cooking tips, switch back to compiled packs or individual source reports.

---

## Troubleshooting and Recovery

| Symptom | Likely Cause | Recovery Action |
|---|---|---|
| **Upload rejected, timed out, or silently truncated** | Platform upload or chunking limit exceeded. | Step down from **Omnibus (`258 KB`)** → **Compiled Packs (`72 KB–112 KB`)** → **Individual Source Reports (`21 KB–36 KB`)**, loading Report J plus only the 1–2 matching dietary reports. |
| **Model ignores the canon and gives generic recipe advice** | Retrieval missed key constraint tables or broad files diluted focus. | Narrow loaded files to 1–2 relevant reports and name the owning Canon ID (such as `I-AFS`, `D-GLC`, `A-SAF`, or `J-DMB`) directly in your prompt. |
| **Model repeats identical passages or double-cites rules** | Multiple pack tiers (`by-report/`, `compiled-packs/`, `omnibus/`) were indexed together without deduplication. | Remove overlapping tiers and keep **one** format only. |
| **Responses turn overly bureaucratic on ordinary cooking questions** | Model dumps every safety table and Canon ID onto simple queries. | Instruct the model to keep Tier 1 physics (`A-FPL`, `B-CLM`) silent backstage and fire Tier 2/3 lenses only when real dietary, allergen, or pathogen constraints are present. |
| **Canon note differs from a live product label or food-safety rule** | Product reformulation or updated local food code supersedes general reference notes. | Follow the live physical ingredient label, clinical guidance, and current official food code, then [open a correction issue](https://github.com/Stunspot/stunspots-guide-to-gastronomic-engineering/issues/new/choose). |

---

## Example Routing Table

| User asks for... | Route first to... | Why |
|---|---|---|
| Sous-vide salmon temp or ROP fridge shelf life | A (`A-FPL`, `A-SAF`) | Cold-water fish myosin (~35–45°C) vs. terrestrial meat; vegetative pasteurization vs. *C. botulinum* spore rules. |
| Mid-service broken hollandaise rescue | C (`C-EPR`) + G (`G-WFP`) | Emergency 1-step Cold-Water Rebuild + 4-hour FDA TPHC holding limit. |
| Keto caramel or sugar-free hard candy | D (`D-GLC`) | Allulose/erythritol amorphous glass blends and Maillard temperature offsets. |
| Rubbery protein muffins or chalky pea shake | E (`E-HPS`) | Whey vs. casein thermal setting, `pI` precipitation margins, >20–30 µm oral tribology. |
| Rock-hard low-calorie ice cream | F (`F-CDE`) | Freezing-point depression (`ΔT_f`), allulose/erythritol colligative curve, stabilizer overrun. |
| Paleo coconut-flour baking conversion | G (`G-WFP`) | Corrected almond-to-coconut ratio, egg moisture (75%), fruit-sugar oven temp offset. |
| Vegan pizza cheese melt or aquafaba meringue | H (`H-PBD`) | Lipid SFC blending (coconut + liquid oil), waxy starch melt (`tan δ ≥ 1`), concentrated aquafaba. |
| Celiac + dairy-allergic + nut-free muffin | I (`I-AFS`) | Hard Dairy≠Lactose & Celiac≠Wheat splits, stacked HPMC/psyllium binder, detergent-wash cross-contact. |
| Keto + Low-FODMAP + Celiac garlic cream soup | J (`J-DMB` + Unification) | Cross-Report Collision Matrix: blocks inulin fructans, flags wheat-cut hing, enforces botulism-safe strained garlic oil. |
