---
type: Reference
title: "D. Low-Carb and Glycemic Control"
description: "Report D opens Volume 2 (Constraint Layers for Specialty Dietary Needs I) by formalizing carbohydrate restriction and glycemic control as a rigorous soft-matter perturbation inside the Gastronomic Engineering canon."
tags:
  - gastronomic-engineering
  - food-physics
  - low-carb
  - glycemic
  - control
  - d-glc
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-a-fpl
    resource: "/a-strategic-formulation-modules-in-food-physics.md"
    title: "A. Strategic Formulation Modules in Food Physics"
  - id: canon-b-clm
    resource: "/b-a-closed-loop-architecture-for-culinary-formulation.md"
    title: "B. A Closed-Loop Architecture for Culinary Formulation"
  - id: canon-c-epr
    resource: "/c-experimental-protocols-and-the-closed-loop-architecture.md"
    title: "C. Experimental Protocols and the Closed-Loop Architecture"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039241"
    title: "Stunspot's Guide to Gastronomic Engineering (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report D (12 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Gastronomic Engineering"
x-cd-canon-version: "1.2"
x-cd-report-code: "D"
x-cd-artifact-id: "D-GLC"
x-cd-volume: "Volume 2. D-F — Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density"
---
# D. Low-Carb and Glycemic Control

## 1. Abstract

Report D opens **Volume 2 (Constraint Layers for Specialty Dietary Needs I)** by formalizing carbohydrate restriction and glycemic control as a rigorous soft-matter perturbation inside the Gastronomic Engineering canon. Removing refined starches and crystalline sucrose strips an edible matrix of bulk, continuous-phase viscosity, gas-cell elasticity, humectancy, freezing-point depression, amorphous glass stability, and Maillard browning substrate. Report D provides a Constraint Compiler mapping ketogenic, diabetic-friendly, low-glycemic, sugar-free, and grain-reduced modes onto explicit physical primitives: glycemic-load mechanics, Damköhler mass-transfer control, starch-replacement hydrogels (psyllium, HPMC/xanthan), sweetener-glass engineering (allulose, tagatose, polyols, high-potency blends), resistant starch (RS2/RS3) cycling, electrolyte physiology, and diagnostic salvage trees (`D-GLC`).

---

## 2. Inherited Foundations

Report D compiles dietary carbohydrate constraints directly onto **Volume 1**—inheriting the 6D control variables and pathogen envelope from **[Report A](./a-strategic-formulation-modules-in-food-physics.md)** (`A-FPL`, `A-SAF`), starch gelatinization/retrogradation and volatile partitioning from **[Report B](./b-a-closed-loop-architecture-for-culinary-formulation.md)** (`B-CLM`), and glass-transition state diagrams (`T_g`) plus response-time modes from **[Report C](./c-experimental-protocols-and-the-closed-loop-architecture.md)** (`C-EPR`). Low-carb cooking is not ingredient folklore; it is rebuilding lost polysaccharide and disaccharide physics without breaching glycemic budgets.

---

## 3. The Constraint Compiler Layer: Mapping Low-Carb Operating Modes

| Operating Mode | Constraint Vector | Allowed Structural Primitives | High-Risk Failure Zones | Retrieval Synonyms |
|---|---|---|---|---|
| **Ketogenic / Very-Low-Carb** | Net digestible carbs bounded tightly (typically <20–50 g/day); lipid-dominant (**~70%–80% of total energy [kcal]**, *not* total food mass); adequate protein; electrolyte/hydration management. | Allulose/erythritol blends, psyllium + HPMC/xanthan hydrogels, egg/dairy/meat structural matrices, stabilized high-fat O/W emulsions, nut/seed flours. | Gritty erythritol recrystallization, allulose scorching, collapsed flourless breads, lipid-sequestered flat flavor, hypovolemic/electrolyte imbalance. | keto, ketogenic, very-low-carb, VLCKD, zero-sugar, flourless keto. |
| **Diabetic-Friendly / Glycemic-Blunted** | Minimize postprandial Glycemic Load (GL) and peak glucose velocity; avoid hidden glycemic polyols (maltitol); pair residual carbs with viscous fiber, protein, and fat. | High-viscosity soluble fibers (psyllium, β-glucan), RS2/RS3 retrograded starches, allulose/stevia/monk-fruit blends, intact whole-food protein-fat buffers. | Hidden glycemic overshoot from maltitol or maltodextrin, rapid amylolysis of refined GF starches (tapioca/white rice), gummy over-thickened sauces. | diabetic-friendly, blood-sugar-friendly, glucose-steady, insulin-conscious, low-GL. |
| **Low-Glycemic / Carb-Conscious** | Moderate digestible carbohydrate permitted when buffered to low GL; emphasize slow-digesting matrices and intact cellular structures. | Retrograded RS3 starches (cooked-then-chilled at 4°C), legumes, intact whole grains, acid/protein/fat meal-matrix pairing, polydextrose/inulin bulkers. | Reheating destroying some RS3 crystallinity (if above amylose-crystal melt), bland high-fiber textures, GI distress from abrupt fiber/polyol jumps. | low-GI, low-glycemic, slow-carb, carb-conscious, South-Beach-style, grain-reduced. |

---

## 4. Glycemic Control Variables and Digestion Mass-Transfer Physics

Postprandial blood-glucose response depends on both **substrate chemistry** and **physical matrix transport**:

- **Canonical Glycemic Load (`GL`):** Defined globally (Atkinson et al., 2021) as:
  `GL = (GI × available_carbohydrate_grams) / 100`
  where `GI` is the Glycemic Index (glucose = 100) and `available_carbohydrate_grams` is the digestible carbohydrate mass per serving (total carbohydrate minus non-digestible dietary fiber and non-glycemic/unabsorbed fractions such as allulose or erythritol—*never* blindly subtracting glycemic polyols like maltitol).
- **Meal-Matrix Buffering:** Co-ingesting dietary **fat**, **protein**, **organic acids** (vinegar, citrus, sourdough lactic acid), and **viscous soluble fibers** delays gastric emptying, stimulates incretin release (GLP-1, GIP), and suppresses the postprandial glucose peak relative to the same carbohydrate eaten alone. *(Note: Empirical mixed-meal regression equations fitted to carbohydrate-rich ready-to-eat meals carry positive intercepts and apply strictly within their calibration domain—never apply a carb-meal regression to zero-carb foods.)*
- **Damköhler Number (`Da`) Mass-Transfer Control:** Digestion of embedded starch competes between enzymatic cleavage rate and molecular diffusion rate:
  `Da = (reaction rate) / (mass-transfer rate) = (transport timescale) / (reaction timescale)`
  - When `Da << 1`, diffusion is fast relative to catalysis (**reaction-limited**), allowing rapid amylolysis of accessible refined starches.
  - Raising chyme viscosity with soluble fibers (psyllium, β-glucan, guar) or locking starch inside intact cell walls slows enzyme and glucose diffusion (increasing transport timescale), driving **`Da >> 1` (diffusion / mass-transfer limited)** and flattening the blood-glucose curve.

---

## 5. Carbohydrate Material Classes and Sweetener Chemistry

Replacing sucrose and refined starch requires tracking **relative sweetness (`R_s`)**, **energy density**, **GI**, **browning**, **crystallization**, and **gastrointestinal/safety limits** separately:

| Material Class | Compound | Relative Sweetness (Sucrose = 1.0) | Energy Value (kcal/g) | GI | Physicochemical & Safety Signature |
|---|---|---|---|---|---|
| **Disaccharide** | Sucrose | 1.00 | 4.0 | ~65 | Reference bulk, humectant, and freezing-point curve; non-reducing (caramelizes ~160–186°C). |
| **Rare Monosaccharide** | D-Allulose (D-Psicose) | ~0.70 | ≤0.4 (FDA label value) | ~0 | C-3 epimer of D-fructose; high solubility; strong reducing ketose (rapid Maillard at ~110–130°C); strong freezing-point depression (~1.9× sucrose per weight); blocks erythritol crystallization. |
| **Rare Monosaccharide** | D-Tagatose | ~0.92 | ~1.5 | ~3 | Ketohexose isomer of D-galactose (C-4 epimer of D-fructose); strong Maillard browning; hygroscopic; moderate GI tolerance cap (~15–30 g/serving). |
| **Polyol (4-C)** | Erythritol | ~0.65–0.70 | ~0.2 (0 label) | 0 | Strongly endothermic dissolution (~180 J/g or ~43 cal/g absorbed from saliva, causing sharp cooling); low solubility and rapid gritty recrystallization on cooling; ~90% small-intestinal absorption (highest polyol GI tolerance, ~0.6–0.8 g/kg/day). |
| **Polyol (5-C)** | Xylitol | ~1.00 | ~2.4 | ~7–13 | Matches sucrose sweetness; moderate cooling; **moderate-to-low GI tolerance** (~20–30 g/day unadapted before osmotic bloating/diarrhea); **acutely toxic / potentially fatal to dogs**. |
| **Polyol (Disaccharide)** | Maltitol | ~0.80–0.90 | ~2.1–2.4 | **~35–52** | **Major keto/diabetic trap:** partially hydrolyzed to glucose (meaningful glycemic spike) plus strong osmotic/fermentative GI distress (~25–40 g). |
| **Polyol (6-C)** | Sorbitol | ~0.50–0.70 | ~2.6 | ~9 | High humectancy; **low GI tolerance** (gas/cramping from 5–10 g in sensitive individuals; osmotic diarrhea at 20–30+ g; FDA mandates laxative notice above 50 g/day). |
| **High-Potency** | Sucralose / Stevia (Reb M/A) / Monk Fruit | 150–600× | 0.0 | 0 | Zero bulk, zero humectancy, zero browning, zero freezing-point depression; single-source overdosing triggers bitter/metallic aftertastes. |

### Resistant Starch Engineering (RS2 and RS3)
- **Type 2 Resistant Starch (RS2):** Compact, ungelatinized raw granules (green banana flour, raw potato starch, high-amylose maize) that resist α-amylase *until* heated past gelatinization in water (hot baking destroys native RS2!).
- **Type 3 Resistant Starch (RS3):** Formed intentionally via **gelatinization followed by chilled retrogradation (~4°C for 12–24+ hours)**, locking linear amylose into enzyme-resistant B-type double helices (effective in cooked-then-chilled rice, potatoes, legumes, and high-amylose starches). Amylose RS3 crystallites melt above ~120–150°C, so gentle reheating retains a substantial fraction of the retrograded RS3.

---

## 6. Starch Replacement Physics: Low-Carb Solid Hydrogels

**Phase-State Framing:** A grain-free, low-carb bread or muffin is a **gas-expanded composite polymeric hydrogel** lacking gluten's strain-hardening viscoelasticity and starch's gelatinized crumb scaffold.

- **Psyllium Husk (*Plantago ovata*) Scaffolding:** Finely milled psyllium arabinoxylan forms a resilient, stretchable mucilage hydrogel mimicking gluten's gas-cell walls. Because psyllium binds 10–15× its own mass in water, total dough hydration must scale aggressively:
  - Baseline low-carb dough ratio: `M_liquid ≈ (1.0 to 1.3) × M_dry` (exact ratio tuned to nut-flour vs. coconut-flour fraction and egg water mass).
  - *Diagnostic Trim:* Dough tearing dryly under kneading → raise hydration +5–10%; gummy, dense post-bake center → trim hydration −5–10%, extend bake time, and allow 100% cool-down before slicing.
- **HPMC + Xanthan Synergy:** Combining **Hydroxypropyl Methylcellulose (HPMC)** (thermal-gelling cellulose ether that firms gas-cell walls *during* baking) with **xanthan gum** at a **1:1 ratio (~1.5%–2.5% total flour basis)** maximizes elastic modulus (`G'`) and oven-spring retention while minimizing post-bake brittleness.
- **Polydextrose & Inulin Bulking:** Soluble prebiotic fibers restore mass, humectancy, and Casson flow viscosity in sugar-free confections and baked goods (e.g., polydextrose/inulin blends replacing sucrose bulk in sugar-free chocolate)—*subject to [Report J](./j-digestive-and-microbiome-modulation-systems.md)'s FODMAP boundary when dining tolerances restrict fructans*.

---

## 7. Sweetener System Design: Amorphous Glass Engineering

**Phase-State Framing:** Sugar-free caramel, syrups, hard candies, and scooped frozen desserts are exercises in **metastable amorphous glass and freezing-curve engineering**.

### Default Sucrose-Function Substitution Graph

| Sucrose Function Lost | Structural Consequence | Replacement Mapping | Control Notes |
|---|---|---|---|
| **Crystalline Bulk & Solids** | Collapsed cookie spread, high `a_w`, rock-hard frozen scoop | Erythritol, polydextrose, allulose, soluble fiber (by GI mode) | Never replace 100 g sucrose with 0.2 g high-potency sweetener alone. |
| **Humectancy & Soft Crumb** | Dry, crumbly crumb; rapid staling | D-Allulose, polydextrose, inulin (if FODMAP-safe), glycerin | Depresses `a_w` and plasticizes starch/protein networks. |
| **Maillard & Caramel Browning** | Pale, flavorless bakes and sauces | D-Allulose, D-tagatose | Allulose browns aggressively ~110–130°C: **drop oven temp 10–20°C (20–35°F)** and tent foil early. |
| **Amorphous Glass / Anti-Graining** | Rapid gritty erythritol crystal precipitation on cooling | Blend **50–70% erythritol + 30–50% D-allulose** (or polydextrose/inulin) | Steric molecular diversity blocks erythritol nucleation and crystal growth. |
| **Sweetness Curve & Temporal Onset** | Hollow front or bitter/cooling linger | Blend bulk base (allulose/erythritol) + micro-dosed Reb M stevia or monk fruit | Approximate linear sweetness: `R_s(mix) ≈ Σ(C_i × R_s(i))`, then validate blind for synergy/masking. |

---

## 8. Rheology, Sensory Compensation, and Ketogenic Electrolyte Physics

### Non-Newtonian Thickening (Ostwald–de Waele Power Law)
Low-carb sauces without flour or cornstarch obey `η = K × γ̇^(n−1)`, where `K` is consistency index and `n` is flow behavior index:
- **Xanthan Gum (`n << 1`, strongly pseudoplastic):** Thickens clingingly at rest (`0.15%–0.35%`) and thins immediately under oral shear, preserving aroma release.
- **Over-dosed Guar Gum (higher `K`, less crisp shear collapse):** Produces slimy, mucilaginous trapping that mutes savory flavors.

### Lipid Sequestration of Aromatics
High-fat ketogenic emulsions sequester lipophilic VOCs strongly (low `K_aw`), muting initial aromatic impact while lengthening finish. Compensate by **substantially scaling** (e.g., 1.3–2.0×) lipophilic aromatics (herbs, spices, garlic/shallot extracts, citrus zests) and sharpening salt–acid contrast.

### Ketogenic Natriuresis and Electrolyte Formulation
Falling circulating insulin during strict nutritional ketosis accelerates renal sodium and water excretion (natriuresis/diuresis), pulling potassium and magnesium balance downward and causing fatigue, cramping, or orthostatic lightheadedness ("keto flu"). Culinary broths, salted emulsions, leafy greens, avocado, seeds, and mineral-balanced savory bases help restore osmotic balance in healthy ketogenic users—*strictly subject to the clinical boundary in Section 11*.

---

## 9. Symptom-First Failure Diagnostics and Cross-Coupling Matrix

| Symptom | Governing Mechanism | High-Probability Causes | Control Fix |
|---|---|---|---|
| **Gritty polyol recrystallization** | Low erythritol solubility + rapid first-order nucleation on cooling. | 100% erythritol syrup, glaze, ganache, or ice cream. | Blend 30%–50% D-allulose or polydextrose to sterically block crystallization; mill erythritol ultra-fine in dry fats. |
| **Overpowering cooling aftertaste** | Strongly endothermic dissolution (~180 J/g / ~43 cal/g absorbed from saliva). | Excess crystalline erythritol in high-water or unbuffered frostings. | Cut erythritol share with allulose/polydextrose/monk fruit; disperse inside continuous lipid/dairy phase. |
| **Burnt exterior / raw interior in keto bake** | D-Allulose ketose drives rapid Maillard/caramelization starting ~110–130°C. | Baking at standard sucrose temperatures (175–190°C). | Drop oven temperature **10–20°C (20–35°F)**, extend bake time, and foil-tent mid-bake. |
| **Collapsed or gummy low-carb bread** | Weak gas-cell lamellae or over-bound free water in psyllium gel. | Missing HPMC/xanthan thermal set; wrong liquid-to-psyllium ratio; sliced hot. | Pair 1:1 HPMC + xanthan (~2% dry weight) with psyllium; dial hydration ±5–10%; cool 100% before slicing. |
| **Glycemic spike from "keto" label food** | Hydrolysis of maltitol (GI 35–52), maltodextrin, or refined tapioca starch. | Trusting marketing "net carb" math that subtracts maltitol or soluble tapioca dextrin. | Verify true ingredient chemistry; replace maltitol with allulose/erythritol/stevia and buffer carbs with viscous fiber + protein/fat. |
| **Acute GI distress after sugar-free dessert** | Unabsorbed polyols (sorbitol, maltitol, xylitol) pull osmotic water and ferment rapidly. | Single-serving sorbitol (>5–10 g) or maltitol/xylitol (>20–30 g) overload. | Cap polyol load tightly; switch bulk sweetener toward allulose or modest erythritol (checking [Report J](./j-digestive-and-microbiome-modulation-systems.md) FODMAP tolerances). |
| **Split high-fat keto cream sauce** | Insufficient continuous-phase steric stability against lipid coalescence. | Starch omitted without hydrocolloid or HLB compensation. | Shear in 0.2%–0.3% xanthan gum or egg yolk/lecithin stabilizer; avoid violent boiling. |

### Cross-Coupling Matrix

| Variable Shift | Collateral System Hit | Physical Mechanism |
|---|---|---|
| **Sucrose Removed** | `a_w`, freezing point (`T_f`), browning, shelf life | Loss of colligative solids raises `T_f` (icy frozen desserts) and `a_w` (fast staling) while removing browning substrate. |
| **Allulose Added** | Oven thermal ceiling & crispness | Lower Maillard activation (~110–130°C) risks scorching; high humectancy softens crisp cookies unless paired with erythritol/fiber. |
| **High Lipid Load** | Aroma release (`K_aw`) | Lipophilic VOCs partition into fat droplets, flattening upfront punch unless aromatics and acidity are scaled up. |
| **Psyllium Added** | Dough rheology & moisture budget | High water-binding strips free water from proteins/nuts; under-hydration causes tearing, over-hydration causes gummy cores. |

---

## 10. Assistant Imitation Patterns (Before / After)

### Pattern 1: Sugar-Free Caramel Sauce That Turns Into Crunchy Sand
- **User:** *"I tried making keto caramel by melting erythritol with butter and cream. It looked gorgeous hot, then turned into a solid brick of gritty crystals ten minutes later."*
- **Naive (Bad):** *"Add a little more heavy cream and reheat it gently, or try blending the erythritol into a finer powder before melting."*
- **Canon-Governed (`D-GLC`):** *"Grinding erythritol finer won't fix a melted syrup—once dissolved and cooled past its steep solubility limit, pure erythritol undergoes rapid first-order recrystallization back into gritty crystals. To hold a **metastable amorphous liquid/glass caramel**, replace erythritol with **100% D-allulose** (which stays amorphous, browns naturally at ~115–130°C, and resists crystallization) or at minimum a **60–70% allulose + 30–40% erythritol** blend with 0.1% xanthan or dairy fat buffer. Keep heat gentle because allulose scorches ~30°C cooler than sucrose."*

### Pattern 2: Exposing a "Net Carb" Diabetic Trap
- **User:** *"This sugar-free chocolate bar has 24 g of maltitol and claims '2 g net carbs'—is it safe for tight diabetic glycemic control?"*
- **Naive (Bad):** *"Yes! Sugar alcohols like maltitol are subtracted to calculate net carbs, so it should have minimal blood-sugar impact."*
- **Canon-Governed (`D-GLC`):** *"Treat that label cautiously—maltitol is a classic glycemic-control trap. Unlike erythritol (GI 0) or allulose (GI ~0), **maltitol has a Glycemic Index of ~35–52** because small-intestinal maltase partially cleaves it into absorbable glucose, while the unabsorbed fraction drives significant osmotic bloating/diarrhea at 24 g in one sitting. For tight glycemic control, choose formulations anchored in **allulose, erythritol, stevia, or monk fruit**—and always verify personal glucose response with actual CGM/meter monitoring and your clinician."*

---

## 11. Compact RAG-Ready Artifact (`D-GLC`)

```yaml
canon_id: D-GLC
artifact: Glycemic_And_Sweetener_Matrix_Compiler_Record
tier: 2_constraint_compiler
fields:
  operating_mode: "<ketogenic | diabetic_friendly | low_glycemic | sugar_free>"
  carb_budget_rule: "GL = (GI * available_carb_g) / 100; do NOT subtract maltitol as zero-GI"
  digestion_kinetics: "Raise viscosity / intact cell walls -> Da >> 1 (mass-transfer limited)"
  starch_hydrogel_fix: "Psyllium (10-15x water bind) + 1:1 HPMC/xanthan (~2% flour wt); cool 100% before slicing"
  sweetener_glass_blend: "<allulose_alone | 50-70%_erythritol + 30-50%_allulose | polydextrose_bulker>"
  maillard_temp_offset: "-10C to -20C (-20F to -35F) when baking with D-allulose or D-tagatose"
  safety_and_tolerance_caps: "Cap sorbitol/maltitol/xylitol GI load; flag xylitol dog toxicity; flag clinical keto electrolyte limits"
```

---

## 12. Boundary Discipline

- **Clinical Diabetes & Ketogenic Medicine Gate:** This report models food chemistry and glycemic-load mechanics, **never** insulin dosing, diabetes medication titration, or medical ketogenic therapy. Patients using **insulin, sulfonylureas, or SGLT2 inhibitors** risk severe hypoglycemia or euglycemic ketoacidosis if slashing carbohydrates abruptly without physician oversight.
- **Electrolyte Contraindications:** Aggressive ketogenic sodium targets (e.g., 3–5 g/day discussed in some clinical ketogenic protocols) and potassium supplementation can be hazardous for individuals with **hypertension, heart failure, chronic kidney disease, or potassium-sparing/ACE/ARB medications**. Route mineral supplementation decisions to a clinician.
- **Household Pet Safety:** Flag **xylitol** clearly whenever formulated in home kitchens—even small accidental ingestion causes rapid, potentially fatal hypoglycemia and hepatic injury in dogs.

---

## 13. Source Conflict and Engineering Tradeoff Map

- **Crispness (Erythritol) vs. Soft Chew / Non-Graining (Allulose):** Pure erythritol recrystallizes into crisp cookies (with cooling aftertaste and sandy sauces), while pure allulose stays soft, humectant, and glassy (preventing cookie snap). *Resolution:* Tune the erythritol-to-allulose mass ratio to the target phase—high allulose for caramels/ice cream/chewy bakes, blended ratios for crisp cookies.
- **Soluble Prebiotic Bulkers (Inulin / Polydextrose) vs. GI Tolerance:** Inulin and chicory fiber dramatically improve low-carb baking texture and chocolate rheology, yet act as potent FODMAP fructans in IBS-prone diners. *Resolution:* Cross-check **[Report J](./j-digestive-and-microbiome-modulation-systems.md) (`J-DMB`)** before deploying inulin/polydextrose in stacked low-carb + gut-sensitive regimes.

---

## 14. Doctrine Capsule

1. Sweetness is one variable; **bulk, humectancy, browning, and freezing-point depression** are four others.
2. Compute glycemic burden from `GL = (GI × available_carb_g) / 100`—never treat maltitol as zero-glycemic.
3. Push digestion toward **`Da >> 1` (mass-transfer limited)** via viscous soluble fibers, intact cellular structure, fat, protein, and RS3 retrogradation.
4. Blend **D-allulose with erythritol** to trap metastable amorphous glasses and prevent gritty recrystallization.
5. Lower baking temperatures **10–20°C** whenever D-allulose or D-tagatose supplies Maillard reactivity.
6. Build flourless breads as **psyllium + HPMC/xanthan hydrogels**, recalibrate hydration, and cool 100% before slicing.
7. Compensate for high-fat aroma sequestration (`K_aw ↓`) by scaling lipophilic aromatics and using shear-thinning xanthan.
8. Gate aggressive diabetic carb shifts and ketogenic electrolyte protocols strictly behind clinical supervision—and flag xylitol's severe dog toxicity.

---

## 15. What Report D Gives the Canon

Report D supplies the low-carb and glycemic-control compiler (`D-GLC`), mapping carbohydrate removal onto amorphous glass chemistry, sweetener blends, resistant starch cycling, and hydrogel baking physics. [Report E](./e-high-protein-systems-constraint-layer.md) extends Volume 2 to the complementary macronutrient axis: high-protein macro-density and structural-burden engineering.

---

## Primary Anchor Bibliography

- Atkinson, F. S., Brand-Miller, J. C., Foster-Powell, K., Buyken, A. E., & Goletzke, J. (2021). "International tables of glycemic index and glycemic load values 2021: A systematic review." *The American Journal of Clinical Nutrition*, 114(5), 1625–1632. Oxford University Press.
- Belitz, H.-D., Grosch, W., & Schieberle, P. (2009). *Food Chemistry* (4th revised and extended ed.). Springer.
- Birt, D. F., Boylston, T., Hendrich, S., Jane, J.-L., Hollis, J., Li, L., McClelland, J., Moore, S., Phillips, G. J., Rowling, M., Schalinske, K., Scott, M. P., & Whitley, E. M. (2013). "Resistant starch: Promise for improving human health." *Advances in Nutrition*, 4(6), 587–601. American Society for Nutrition.
- Damodaran, S., & Parkin, K. L. (Eds.). (2017). *Fennema's Food Chemistry* (5th ed.). CRC Press.
- Goff, H. D., & Hartel, R. W. (2013). *Ice Cream* (7th ed.). Springer.
- Hartel, R. W., von Elbe, J. H., & Hofberger, R. (2018). *Confectionery Science and Technology*. Springer.
- Livesey, G. (2003). "Health potential of polyols as sugar replacers, with emphasis on low glycaemic properties." *Nutrition Research Reviews*, 16(2), 163–191. Cambridge University Press.
- Phillips, G. O., & Williams, P. A. (Eds.). (2021). *Handbook of Hydrocolloids* (3rd ed.). Woodhead Publishing.
- Rao, M. A. (2014). *Rheology of Fluid, Semisolid, and Solid Foods: Principles and Applications* (3rd ed.). Springer.
- Roos, Y. H., & Drusch, S. (2016). *Phase Transitions in Foods* (2nd ed.). Academic Press.
- U.S. Food and Drug Administration (FDA). (2020). *Guidance for Industry: The Declaration of Allulose and Calories from Allulose on Nutrition and Supplement Facts Labels*. U.S. Department of Health and Human Services.
- Wang, S., Li, C., Copeland, L., Niu, Q., & Wang, S. (2015). "Starch retrogradation: A comprehensive review." *Comprehensive Reviews in Food Science and Food Safety*, 14(5), 568–585. Wiley.
