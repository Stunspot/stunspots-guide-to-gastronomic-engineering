# Volume 2. D-F — Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density

- [D. Low-Carb and Glycemic Control](#d-low-carb-and-glycemic-control)
- [E. High-Protein Systems Constraint Layer](#e-high-protein-systems-constraint-layer)
- [F. Caloric Density Control and Energy-Diluted Matrix Engineering](#f-caloric-density-control-and-energy-diluted-matrix-engineering)

---

# D. Low-Carb and Glycemic Control

## 1. Abstract

Report D opens **Volume 2 (Constraint Layers for Specialty Dietary Needs I)** by formalizing carbohydrate restriction and glycemic control as a rigorous soft-matter perturbation inside the Gastronomic Engineering canon. Removing refined starches and crystalline sucrose strips an edible matrix of bulk, continuous-phase viscosity, gas-cell elasticity, humectancy, freezing-point depression, amorphous glass stability, and Maillard browning substrate. Report D provides a Constraint Compiler mapping ketogenic, diabetic-friendly, low-glycemic, sugar-free, and grain-reduced modes onto explicit physical primitives: glycemic-load mechanics, Damköhler mass-transfer control, starch-replacement hydrogels (psyllium, HPMC/xanthan), sweetener-glass engineering (allulose, tagatose, polyols, high-potency blends), resistant starch (RS2/RS3) cycling, electrolyte physiology, and diagnostic salvage trees (`D-GLC`).

---

## 2. Inherited Foundations

Report D compiles dietary carbohydrate constraints directly onto **Volume 1**—inheriting the 6D control variables and pathogen envelope from **[Report A](../by-report/a-strategic-formulation-modules-in-food-physics.md)** (`A-FPL`, `A-SAF`), starch gelatinization/retrogradation and volatile partitioning from **[Report B](../by-report/b-a-closed-loop-architecture-for-culinary-formulation.md)** (`B-CLM`), and glass-transition state diagrams (`T_g`) plus response-time modes from **[Report C](../by-report/c-experimental-protocols-and-the-closed-loop-architecture.md)** (`C-EPR`). Low-carb cooking is not ingredient folklore; it is rebuilding lost polysaccharide and disaccharide physics without breaching glycemic budgets.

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
- **Polydextrose & Inulin Bulking:** Soluble prebiotic fibers restore mass, humectancy, and Casson flow viscosity in sugar-free confections and baked goods (e.g., polydextrose/inulin blends replacing sucrose bulk in sugar-free chocolate)—*subject to [Report J](../by-report/j-digestive-and-microbiome-modulation-systems.md)'s FODMAP boundary when dining tolerances restrict fructans*.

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
| **Acute GI distress after sugar-free dessert** | Unabsorbed polyols (sorbitol, maltitol, xylitol) pull osmotic water and ferment rapidly. | Single-serving sorbitol (>5–10 g) or maltitol/xylitol (>20–30 g) overload. | Cap polyol load tightly; switch bulk sweetener toward allulose or modest erythritol (checking [Report J](../by-report/j-digestive-and-microbiome-modulation-systems.md) FODMAP tolerances). |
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
- **Soluble Prebiotic Bulkers (Inulin / Polydextrose) vs. GI Tolerance:** Inulin and chicory fiber dramatically improve low-carb baking texture and chocolate rheology, yet act as potent FODMAP fructans in IBS-prone diners. *Resolution:* Cross-check **[Report J](../by-report/j-digestive-and-microbiome-modulation-systems.md) (`J-DMB`)** before deploying inulin/polydextrose in stacked low-carb + gut-sensitive regimes.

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

Report D supplies the low-carb and glycemic-control compiler (`D-GLC`), mapping carbohydrate removal onto amorphous glass chemistry, sweetener blends, resistant starch cycling, and hydrogel baking physics. [Report E](#e-high-protein-systems-constraint-layer) extends Volume 2 to the complementary macronutrient axis: high-protein macro-density and structural-burden engineering.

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

---

# E. High-Protein Systems Constraint Layer

## 1. Abstract

Report E formalizes protein fortification as a **macro-density and structural-burden engineering problem** inside Volume 2. Raising protein concentration (`C_p`) displaces lipids and carbohydrates, escalating hydration demand, viscosity, premature thermal gelation, syneresis, oral tribological friction (chalkiness and astringency), and storage hardening in bars and chilled gels. Report E compiles muscle-gain, cutting/recomposition, satiety, bariatric small-volume, general protein-fortified, and performance-recovery modes onto explicit biopolymer physics: accurate protein storage fractions and denaturation thresholds (`T_d`), isoelectric solubility margins (`pI`), leucine-trigger serving geometry, whole-food matrix synergy, oral tribology fixes, bar-hardening inhibition, and symptom-first diagnostics (`E-HPS`).

---

## 2. Inherited Foundations

Report E builds directly on **Volume 1** (`A-FPL`, `A-SAF`, `B-CLM`, `C-EPR`) and interfaces closely with **[Report D](#d-low-carb-and-glycemic-control)** (`D-GLC`, where protein isolates frequently replace flour and polyols plasticize protein bars). Every high-protein failure—rubbery pancakes, chalky shakes, concrete protein bars, weeping yogurts—maps to measurable water-holding capacity (WHC), denaturation temperature (`T_d`), isoelectric point (`pI`), particle size, and water-migration physics.

---

## 3. The Constraint Compiler Layer: Mapping High-Protein Operating Modes

| Operating Mode | Constraint Vector | Allowed Structural Primitives | High-Risk Failure Zones | Retrieval Synonyms |
|---|---|---|---|---|
| **Muscle Gain / Hypertrophy** | High absolute protein per meal (typically ~30–45 g); leucine threshold ~2.5–3.0 g/serving; energy density unconstrained; strong whole-food matrix synergy. | Intact animal proteins, whole eggs, dairy matrices, rapid whey isolates, complementary plant blends, emulsified fats. | Excessive fiber/volume triggering premature fullness before calorie targets; digestive heaviness. | bodybuilding, muscle gain, lean mass, bulking, anabolic, macro-friendly. |
| **Cutting / Recomposition** | Maximize protein per kcal; high satiety via viscosity and volume; retain moisture while fat and starch drop sharply. | Lean muscle cuts (precision thermal control), micellar casein, egg white, high-WHC plant isolates, pseudoplastic hydrocolloids, aerated foams. | Severe dryness, rubbery chew fatigue, astringent palate friction, chalky shakes. | cutting, recomposition, fat loss, lean high-protein, macro-controlled. |
| **Satiety / Appetite Control** | High protein + high volume + high chyme viscosity; delayed gastric emptying. | Casein/acid-coagulating proteins, protein–soluble-fiber networks, intact solid food matrices, weak hydrogels. | GI bloat from excess fiber, rubbery over-set gels, foam collapse. | satiety, filling, weight-management, hunger-control, high-protein-high-fiber. |
| **Bariatric / Small-Volume** | High protein delivery within strict small gastric pouch volumes (~60–120 mL / 2–4 oz progressive portions); soft/moist textures; low simple-sugar osmolarity (dumping prevention). | Soluble whey/milk isolates (shakes >75%–85% protein kcal), moist tenderized/minced lean proteins, smooth high-protein yogurts/custards. | Dry fibrous meat impaction, premature thermal gelling, osmotic dumping syndrome from simple sugars/polyols, astringency. | bariatric-compatible, sleeve-friendly, small-volume, soft high-protein. |
| **General Protein-Fortified** | Moderate `C_p` boost with minimal sensory disruption to familiar bakes, sauces, or desserts. | Native/microparticulated whey, blended casein–whey, neutralized plant isolates, soluble collagen (paired with complete proteins). | Grittiness, rapid Maillard scorching, rubbery crumb, beany/sulfurous off-notes. | protein-fortified, stealth-protein, high-protein baking, boosted. |
| **Performance Recovery** | Rapid amino acid bioavailability, fluid/electrolyte co-delivery, low gastric drag around training. | Low-viscosity whey isolate/hydrolysate dispersions, leucine-fortified dairy/plant recovery drinks, co-formulated simple carbs. | Over-thickened casein shakes delaying gastric clearance; bitter peptide aftertaste in hydrolysates. | post-workout, recovery shake, refueling, endurance-recovery. |

---

## 4. Phase-State Framing of High-Protein Food Classes

- **Protein Shake:** Colloidal dispersion of hydration-limited particulates; vulnerable to gravitational settling, chalkiness (>20–30 µm undissolved particles), and delayed hydrocolloid thickening.
- **Protein Pudding / Custard:** Weak protein–starch or protein–hydrocolloid gel stabilized by non-covalent cross-links; vulnerable to refrigerated retrogradation firming and syneresis.
- **Strained / High-Protein Yogurt:** Acid-set particulate casein gel near `pI ≈ 4.6`; vulnerable to over-acidification whey purge.
- **Protein Bread / Pancake:** Gas-expanded composite solid under heavy thermosetting load; demands synchronized leavening expansion before protein denaturation locks the crumb.
- **Protein Bar:** Low-moisture amorphous/semi-amorphous composite (`a_w ≈ 0.55–0.65`); chronically vulnerable to storage hardening via moisture migration, disulfide/hydrophobic aggregation, and Maillard cross-linking.
- **Lean Muscle Entrée:** Anisotropic myofibrillar composite facing rapid WHC collapse if core temperature crosses actin denaturation (74–82°C terrestrial / 70–75°C fish).
- **High-Protein Frozen Dessert:** Low-fat, high-solids frozen emulsion with shifted freezing curve; prone to icy coarseness, air-cell shrinkage, and gummy melt.

---

## 5. Protein Material Classes and Processing States

Formulation routing depends on **Water-Holding Capacity (WHC)**, **Oil-Holding Capacity (OHC)**, **isoelectric point (`pI`)**, **denaturation temperature (`T_d`)**, **gelation concentration (`C₀`)**, and **essential amino acid (EAA) / leucine geometry**:

- **Whey Protein (WPC, WPI, WPH):** Highly soluble globular dairy proteins—primarily **β-lactoglobulin** (`T_d ≈ 70–78°C`) and **α-lactalbumin** (`T_d ≈ 62–65°C`), forming strong irreversible heat-set disulfide gels across **75–85°C** at `C₀ ≈ 7%–10%`. Exceptional leucine density (~10%–12%) and rapid gastric emptying; major risk of dry, rubbery toughening in hot bakes if unbuffered.
- **Micellar Casein & Milk Protein Isolate (MPI):** Heat-stable phosphoprotein micelles that resist simple thermal gelling but precipitate/coagulate cleanly near `pI ≈ 4.6` (and inside gastric acid at pH ~2.0, forming a slow-digesting clot). Huge WHC and thick creamy body—ideal for puddings, baking softness (blended with whey), and sustained satiety; risky in thin recovery shakes.
- **Egg White (Albumen):** Gold-standard foam and rigid heat-set scaffold (`C₀ ≈ 3%–5%`). **Ovotransferrin** sets around **~61–65°C** while **ovalbumin** sets around **~80–84°C**, giving staged structural lift in bakes; high thermal exposure releases hydrogen sulfide off-notes.
- **Collagen Peptides & Gelatin:** Highly soluble structural proteins rich in glycine, proline, and hydroxyproline, but **lacking tryptophan** (DIAAS = 0 as a sole protein) and very low in leucine. Gelatin creates thermoreversible cold-set gels (melting ~30–35°C) with unmatched gloss and lubricity; hydrolyzed collagen peptides add non-gelling body. Always pair with a complete, leucine-rich protein when anabolic support is the goal.
- **Meat Proteins (Myofibrillar Networks):** Anisotropic myosin/actin matrices following [Report A](../by-report/a-strategic-formulation-modules-in-food-physics.md)/B's exact thermal staircase (terrestrial myosin ~50–58°C, collagen shrinkage ~60–65°C, actin collapse ~74–82°C). Unmatched solid-meal satiety; highest dryness risk in lean cutting cuts.
- **Soy Protein (Concentrate & Isolate):** Globular storage proteins predominantly **glycinin (11S)** and **β-conglycinin (7S)** (`pI ≈ 4.5–4.8`, `T_d ≈ 75–90°C`, `C₀ ≈ 8%–12%`). High WHC/OHC, strong emulsification and heat-set gelation, solid EAA/leucine profile (~8%); watch for beany lipoxygenase off-notes and astringency.
- **Pea & Pulse Proteins (Pea, Fava, Chickpea):** Globular legume proteins predominantly **legumin (11S)** and **vicilin/convicilin (7S)** (`pI ≈ 4.5–5.0`, pea `C₀ ≈ 12%–20%`). Commercial isolates often carry lower solubility due to extraction-induced partial denaturation, increasing chalkiness risk; require generous hydration, shear, and pH/ionic tuning.
- **Wheat Gluten:** Insoluble viscoelastic prolamin/glutelin network (`pI ≈ 5.5–7.5`) prized for chew and gas retention in high-protein breads and seitan, but low in **lysine**—functions as a mechanical scaffold paired with lysine-rich dairy, egg, or legume proteins.
- **Rice, Potato, and Precision-Fermented Proteins:** Rice protein is highly hydrophobic/insoluble with strong disulfide stability (poor alone in shakes, yet valuable for *slowing* thermodynamic hardening in protein bars); precision-fermented dairy/egg proteins replicate animal functional curves without livestock inputs where permitted and labeled accurately.

---

## 6. Macronutrient Displacement Physics & Substitution Graphs

Elevating `C_p` necessarily crowds out fat, sugar, starch, and free water. Engineer by the **lost physical function**:

| Displaced Component | Structural Consequence | Replacement Mechanism | Control Notes |
|---|---|---|---|
| **Fat displaced** | Loss of oral lubricity, aroma buffering, and crumb tenderness; brittle emulsions. | Microparticulated whey protein (MWP), shear-thinning hydrocolloids, yogurt/purees, gelatin, controlled dispersed fat droplets. | Restore boundary lubrication along the Stribeck curve so protein does not feel chalky/astringent. |
| **Sugar displaced** | Loss of sweetness, humectancy, browning, and glass plasticity; rapid bar hardening. | D-Allulose, non-reducing polyols (erythritol), soluble prebiotic fibers (where FODMAP-safe). | Polyols compete with proteins for hydration; pre-hydrate powders before binding syrups. |
| **Starch / Flour displaced** | Loss of crumb bulk, gas retention, and soft gelatinized matrix. | Blend casein + whey (or plant isolate + starch/fiber/psyllium), egg albumen foam, 1.5–2.0× chemical leavening lift. | Match protein thermal-set temperature to leavening gas peak so batter rises before locking. |
| **Free Water displaced** | Unhydrated powder grit (>20–30 µm), dry/tough crumb, paste drift. | Exponential hydration recalibration, staged pre-soaking, high shear, warm dispersion (below `T_d`). | **Shakes are hydration problems before they are flavor problems.** |

### Default Structural Substitution Paths
- **Pure Whey Isolate in Baking →** Swap 30%–50% of whey for **micellar casein or milk protein blend** (casein softens crumb and retains water without turning rubbery like 100% whey).
- **Dry Lean Poultry / Pork in Cutting Mode →** Apply equilibrium brining (1%–2% NaCl increases myofibrillar charge repulsion and WHC) + precision thermal control (sous-vide poultry breast 63–65°C pasteurized per `A-SAF`, pork tenderloin 58–60°C) + viscous emulsified glaze.
- **Hardening Whey Protein Bar →** Replace 25%–50% of soluble WPI with **partially hydrolyzed or lower-solubility/cross-linked proteins (calcium caseinate, rice protein, soy crisps)**, swap reducing sugars (glucose/fructose syrups) for **non-reducing humectants** (glycerin/maltitol-free polyol or allulose checked for Maillard), and coat/buffer with a thin lipid barrier.

---

## 7. Protein Quality, Digestibility, and Satiety Kinetics

- **The Leucine Trigger & Serving Geometry:** Acute stimulation of muscle protein synthesis (MPS) via mTORC1 typically plateaus around **~2.5–3.0 g leucine per meal** (~25–30 g high-leucine whey/dairy/meat/egg protein, or ~35–45 g of lower-leucine single-source plant proteins or complementary plant blends). Emerging acute human trials also suggest peptide-bound leucine (e.g., dileucine / hydrolysates) may elicit faster postprandial kinetics than free crystalline leucine, though total daily protein adequacy and resistance training remain the dominant long-term drivers (Morton et al., 2018).
- **Whole-Food Matrix Synergy vs. Isolate Speed:** Controlled human trials (e.g., whole eggs vs. isonitrogenous egg whites; van Vliet et al., 2017) demonstrate that intact whole-food matrices can stimulate greater post-exercise MPS than isolated fractions at matched protein dose—making intact whole foods primary for *Muscle Gain* and *Satiety*, while fast-clearing soluble isolates excel in *Performance Recovery* and *Bariatric liquid* stages where gastric speed or tiny volume is decisive.
- **Gastric Emptying & Acid Coagulation:** The stomach empties energy at roughly **1–4 kcal/min**. Liquid whey shakes clear rapidly (transient fullness), whereas solid meat/egg matrices and acid-coagulating **casein** (clotting at gastric pH ~2.0) or protein–viscous-fiber networks delay duodenal transit and sustain CCK/GLP-1/PYY satiety for 3–6 hours.

---

## 8. Sensory Compensation and Temporal Stability

### Oral Tribology: Fixing Chalkiness, Astringency, and Off-Notes
- **Chalkiness:** Caused by insoluble, under-hydrated particulates exceeding oral tactile thresholds (**~20–30 µm** for hard particles). *Fix:* Pre-hydrate in warm liquid (below `T_d`), apply high-shear blending, keep pH safely away from `pI` (pH 6.5–7.5 or acidic <3.5 for clear whey), or smooth particle drag with soluble fiber/pectin/fat droplets.
- **Astringency:** Positively charged or hydrophobic free proteins precipitate negatively charged salivary mucins, stripping the oral lubricating film and raising boundary friction. *Fix:* Add dispersed fat droplets, MWP, shear-thinning hydrocolloids, or buffer pH away from maximal mucin binding.
- **Aroma Suppression & Bitter Peptides:** High `C_p` binds volatile carbonyls and masks aromatics; extensive enzymatic hydrolysates expose bitter hydrophobic peptides. *Fix:* Scale vanilla/cocoa/spice aromatics 1.5–2.0×, use trace sodium (`Na⁺`) to suppress bitterness perceptually, blend sweeteners to truncate linger, and avoid over-hydrolyzed isolates unless needed clinically.

### Storage Degradation Physics
- **Protein Bar Hardening:** Driven by three coupled mechanisms (Zhou, Liu, & Labuza, 2008): (1) moisture migration from higher-`a_w` protein domains into hygroscopic syrups (shifting protein across `T_g` into glass), (2) slow intermolecular disulfide/hydrophobic aggregation, and (3) Maillard cross-linking between reducing sugars and lysine residues.
- **Chilled Gel & Shake Drift:** Protein puddings tighten significantly over 24–48 h refrigeration via starch retrogradation and hydrogen bonding; hydrocolloid-thickened shakes hydrate progressively and turn pasty if mixed hours before service. Adjust initial target viscosity downward for chilled-hold products.

---

## 9. Symptom-First Failure Diagnostics and Cross-Coupling Matrix

| Symptom | Governing Mechanism | High-Probability Causes | Control Fix |
|---|---|---|---|
| **Rubbery, dry protein pancakes / muffins** | Rapid whey β-lactoglobulin disulfide gelation without lipid/starch disruption. | 100% WPI replacing flour; over-baking past 80°C; zero fat or casein buffer. | Blend 50:50 casein + whey (or add Greek yogurt/puree/oil); raise chemical leavening 1.5×; pull at lower internal temp. |
| **Chalky, gritty protein shake** | Undissolved particles >20–30 µm or protein precipitation near `pI` (4.5–5.0). | Acidic fruit/coffee mixed directly into plant/casein isolate; low shear; insufficient water. | Pre-hydrate powder in neutral warm water under high shear; buffer pH away from 4.5–5.0; add 0.1%–0.2% xanthan/pectin. |
| **Rock-hard protein bar after 2 weeks** | Moisture migration + disulfide aggregation + Maillard cross-linking. | High soluble WPI + reducing sugar syrup (honey/glucose/fructose). | Swap part of WPI for calcium caseinate/rice protein/soy crisps; use non-reducing humectants; match `a_w` across phases. |
| **Split high-protein custard** | Rapid protein aggregation past `T_d` without starch chaperone. | Boiling past 80–85°C; direct high heat without tempering. | Add 1%–2% starch chaperone; cook gently via bain-marie or sous-vide ≤80°C; shear smoothly on chill. |
| **Weeping high-protein yogurt** | Over-acidification below `pI` (~4.6) contracts casein curd. | Over-long warm incubation; low total solids. | Rapid-chill immediately at target pH 4.5–4.6; pre-heat milk base (85–90°C) before culturing to co-denature whey onto casein; add pectin/starch. |
| **Foaming failure in protein whip** | Interfacial film rupture by trace lipids or over-denatured rigid protein. | Residual oil on bowl/whisk; harsh spray-dried isolate lacking interfacial flexibility. | Degrease gear completely; use native albumen or native WPI; lock drainage with 0.1%–0.2% xanthan + mild acid. |

### Cross-Coupling Matrix
- **Protein Loading (`C_p ↑`)** → Structure & satiety ↑ + hydration demand ↑↑ + chalkiness/rubbery risk ↑ + aroma suppression ↑.
- **Fat Reduction** → Protein-per-kcal ↑ + oral friction/astringency ↑ + tenderness ↓ + aroma persistence ↓.
- **Cold Storage** → Hydrogen-bond gel tightening ↑ + starch retrogradation ↑ + protein-bar hardening ↑.
- **Acid Addition (`pH → 4.5–5.0`)** → Tang ↑ + casein/legume `pI` precipitation/curdling ↑↑.

---

## 10. Assistant Imitation Patterns (Before / After)

### Pattern 1: Rescuing Rubbery Protein Muffins
- **User:** *"I swapped half the flour in my blueberry muffins for unflavored whey protein isolate, and they came out like dry bath sponges."*
- **Naive (Bad):** *"Whey protein can dry out baked goods—try adding an extra egg and baking them a couple minutes less."*
- **Canon-Governed (`E-HPS`):** *"Adding another egg white actually makes this worse—both **whey isolate** (β-lactoglobulin sets irreversibly ~75–85°C) and egg albumen are rigid thermosetting proteins that weld together into a rubbery network once starch and fat are displaced. Fix the displacement physics: **(1)** swap half or all of the whey isolate for a **casein-whey blend** (micellar casein stays soft and water-binding under oven heat instead of rubberizing), **(2)** raise hydration (+15%–25%) and add a moisture/lubricity buffer (Greek yogurt, fruit puree, or oil), **(3)** boost baking powder ~1.5× to lift the heavier protein mass, and **(4)** pull right at ~90–93°C internal temp rather than over-baking."*

### Pattern 2: Distinguishing Pea vs. Soy Protein Physics in a Shake
- **User:** *"I switched my smoothie from soy isolate to pea isolate and added lemon and berries—now it tastes chalky and separates."*
- **Naive (Bad):** *"Pea protein just has a stronger taste than soy—try adding more berries or sweetener to cover it up."*
- **Canon-Governed (`E-HPS`):** *"Two physical mechanisms just collided: **(1)** pea's **legumin/vicilin** globulins sit at minimal solubility right at their **isoelectric point (`pI ≈ 4.5–5.0`)**—adding lemon and berries drove the pH straight into precipitation; **(2)** commercial pea isolates carry higher insoluble particulate fractions (>20–30 µm oral chalk threshold) than soy. Fix: pre-hydrate the pea isolate in neutral cold/warm water under high shear first, keep the shake base neutral or buffer acidity lightly (or shift to a clear acid-soluble whey/hydrolysate if dairy is allowed), and add 0.15%–0.2% xanthan or soluble pectin to coat particulates and hold suspension."*

---

## 11. Compact RAG-Ready Artifact (`E-HPS`)

```yaml
canon_id: E-HPS
artifact: High_Protein_Structural_Burden_Record
tier: 2_constraint_compiler
fields:
  operating_mode: "<muscle_gain | cutting | satiety | bariatric | general_fortified | performance_recovery>"
  protein_class_profile: "<whey_Td_65-78C | casein_pI_4.6 | albumen | soy_11S_7S | pea_legumin_vicilin | collagen_incomplete>"
  leucine_serving_target: "~2.5-3.0g leucine/meal (~25-30g whey/animal or ~35-45g plant/blended); pair collagen with complete protein"
  hydration_and_pI_margin: "Recalibrate WHC before flavoring; hold pH away from pI (4.5-5.0) unless acid-gelling"
  tribology_fix: "Eliminate >20-30um grit via pre-hydration/shear; counter mucin astringency with dispersed fat/MWP/xanthan"
  storage_control: "Block bar hardening via non-reducing humectants + partial insoluble/caseinate blend; account for chill thickening"
```

---

## 12. Boundary Discipline

- **Renal & Hepatic Clinical Limits:** Elevated protein intakes suitable for healthy active adults can be contraindicated in individuals with **chronic kidney disease (CKD)** or specific metabolic/urea-cycle disorders. Never prescribe medical protein targets for renal patients.
- **Post-Bariatric Surgical Protocols:** Bariatric progression (clear liquids → full liquids → pureed → soft → regular solids) and dumping-syndrome risk require direct oversight by the surgical bariatric dietitian; use this report strictly to optimize texture softness, hydration, and low-osmolarity formulation *within* clinician-cleared stages.

---

## 13. Source Conflict and Engineering Tradeoff Map

- **Fast Isolate Kinetics (Whey / Hydrolysates) vs. Whole-Food Matrix Synergy:** Rapid isolates optimize small-volume bariatric tolerance and acute peri-workout absorption, while intact whole-food matrices optimize sustained satiety, micronutrients, and prolonged MPS accretion. *Resolution:* Route explicitly by Operating Mode (`Performance Recovery` / `Bariatric` → soluble isolates; `Muscle Gain` / `Satiety` → intact whole-food bases).
- **Whey Anabolic Density vs. Baking Softness:** Pure whey maximizes leucine density per gram yet creates the harshest, driest baked crumb. *Resolution:* Use **casein-dominant blends** for heat-processed bakes/puddings and reserve pure whey for unheated or gently warmed dispersions.

---

## 14. Doctrine Capsule

1. **Protein density displaces other functions**—always rebuild the fat, starch, sugar, and water work it pushed out.
2. **Shakes are hydration and `pI` problems before they are flavor problems**—keep liquid proteins away from pH 4.5–5.0 unless acid-gelling.
3. Know your fractions: **soy = glycinin/β-conglycinin**, **pea = legumin/vicilin**, **whey = β-lactoglobulin/α-lactalbumin** (`T_d ≈ 62–78°C`).
4. **Whey sets hard and rubbery in ovens**; blend with micellar casein, moisture buffers, and extra leavening for tender bakes.
5. **Collagen adds gloss and body, then asks a complete protein to finish the anabolic job** (zero tryptophan, minimal leucine).
6. **Chalkiness is >20–30 µm particulate tribology; astringency is salivary-mucin stripping**—fix both mechanically and with boundary lubricants.
7. **Bars harden because proteins keep cross-linking and losing water**—avoid reducing sugars and dilute pure WPI with caseinate/rice protein.
8. **Satiety is matrix mechanics** (solid chew, gastric acid clotting, chyme viscosity), not just a protein gram count on a label.

---

## 15. What Report E Gives the Canon

Report E delivers the high-protein constraint compiler (`E-HPS`), translating macro-density targets into hydration math, protein-fraction thermal behavior, oral tribology, and storage stability. [Report F](#f-caloric-density-control-and-energy-diluted-matrix-engineering) completes Volume 2 by formalizing caloric density control and energy-diluted matrix engineering across low-calorie, volumetric, and lightened-food modes.

---

## Primary Anchor Bibliography

- Belitz, H.-D., Grosch, W., & Schieberle, P. (2009). *Food Chemistry* (4th revised and extended ed.). Springer.
- Damodaran, S., & Parkin, K. L. (Eds.). (2017). *Fennema's Food Chemistry* (5th ed.). CRC Press.
- Day, L., Cakebread, J. A., & Loveday, S. M. (2022). "Food proteins from animals and plants: Differences in the nutritional and functional properties." *Trends in Food Science & Technology*, 119, 428–442. Elsevier.
- Food and Agriculture Organization of the United Nations (FAO). (2013). *Dietary Protein Quality Evaluation in Human Nutrition* (FAO Food and Nutrition Paper 92). FAO.
- Mechanick, J. I., Apovian, C., Brethauer, S., et al. (2020). "Clinical Practice Guidelines for the Perioperative Nutrition, Metabolic, and Nonsurgical Support of Patients Undergoing Bariatric Procedures — 2019 Update." *Surgery for Obesity and Related Diseases*, 16(2), 175–247. Elsevier.
- Morton, R. W., Murphy, K. T., McKellar, S. R., Schoenfeld, B. J., Henselmans, M., Helms, E., Aragon, A. A., Devries, M. C., Banfield, L., Krieger, J. W., & Phillips, S. M. (2018). "A systematic review, meta-analysis and meta-regression of the effect of protein supplementation on resistance training-induced gains in muscle mass and strength in healthy adults." *British Journal of Sports Medicine*, 52(6), 376–384. BMJ Publishing Group.
- Phillips, S. M., & Van Loon, L. J. C. (2011). "Dietary protein for athletes: From requirements to optimum adaptation." *Journal of Sports Sciences*, 29(Suppl. 1), S29–S38. Taylor & Francis.
- van Vliet, S., Shy, E. L., Abou Sawan, S., Beals, J. W., West, D. W. D., Skinner, S. K., Ulanov, A. V., Li, Z., Paluska, S. A., Parsons, C. M., Moore, D. R., & Burd, N. A. (2017). "Consumption of whole eggs promotes greater stimulation of postexercise muscle protein synthesis than consumption of isonitrogenous amounts of egg whites in young men." *The American Journal of Clinical Nutrition*, 106(6), 1401–1412. American Society for Nutrition.
- Zhou, P., Liu, X., & Labuza, T. P. (2008). "Effects of moisture-induced whey protein aggregation on protein conformation, the state of water molecules, and the microstructure and texture of high-protein-containing matrix." *Journal of Agricultural and Food Chemistry*, 56(12), 4534–4540. American Chemical Society.

---

# F. Caloric Density Control and Energy-Diluted Matrix Engineering

## 1. Abstract

Report F closes **Volume 2 (Constraint Layers for Specialty Dietary Needs I)** by formalizing low-calorie, volumetric, satiety-oriented, maintenance-lightened, and bariatric-aware cooking as **energy-diluted matrix engineering**. Reducing energy density (`ρ_E`, kcal/g) removes high-calorie substrates (lipids at ~9 kcal/g, sugars and refined starches at ~4 kcal/g) that silently performed lubricity, aroma buffering, freezing-point depression, humectancy, and browning work. Report F provides a Constraint Compiler, energy-density math (`ρ_E = Σ(m_i × c_i) / Σ(m_i)`), Caloric Burden Maps, low-energy structuring primitives (cellular water, interfacial foams, fiber scaffolding, microparticulated proteins), sensory-compensation physics (including bitter-receptor `TAS2R31`/`TAS2R43` mitigation and accurate Maillard recovery), sensory-specific satiety management, and symptom-first salvage trees (`F-CDE`).

---

## 2. Inherited Foundations

Report F builds directly on **Volume 1** (`A-FPL`, `A-SAF`, `B-CLM`, `C-EPR`) and couples tightly with **[Report D](#d-low-carb-and-glycemic-control)** (`D-GLC`, sweetener colligative physics) and **[Report E](#e-high-protein-systems-constraint-layer)** (`E-HPS`, protein tribology and satiety). Energy dilution is not passive subtraction; it is active structural and sensory reconstruction under a hard `kcal/g` budget.

---

## 3. The Constraint Compiler Layer: Mapping Caloric-Density Modes

| Operating Mode | Constraint Vector | Allowed Structural Primitives | High-Risk Failure Zones | Retrieval Synonyms |
|---|---|---|---|---|
| **Low-Calorie / Cut-Friendly** | Aggressive `ρ_E` suppression (<1.0 kcal/g); high satiety per kcal. | Bound aqueous continuous phases, lean protein scaffolds, hydrocolloid/MWP emulsions, high-umami reductions. | Hollow savory profiles, watery mouthfeel, rapid aroma dissipation, astringent dryness. | low-calorie, cut-friendly, reduced-fat, extreme energy dilution, low-oil. |
| **Volumetric / Portion-Amplified** | Maximize plate volume (`V_plate`), serving mass (`m_serve`), and oral residence time (`τ_oral`) at very low `ρ_E` (0.3–1.2 kcal/g). | Intact cellular vegetables/fruits, aerated metastable foams, broth-based particulate soups, hydrated fibers. | Rapid syneresis, watery broth dilution during hot hold, jaw fatigue, quick hunger rebound if protein/viscosity absent. | volumetrics, portion-amplified, low-density soup, big-bowl, volume eating. |
| **Satiety-Oriented / Appetite Control** | Maximize postprandial fullness duration and flatten hunger rebound. | Protein + viscous soluble fiber composites, solid high-chew matrices, slow-emptying hydrogels. | Rubbery protein networks, gummy fiber overload, muted flavor, GI bloating. | filling, appetite control, high-satiety, hunger-control, protein-and-fiber. |
| **Bariatric-Aware / Small-Volume** | Strict small pouch volume (60–120 mL / 2–4 oz); prioritize dense bioavailable protein first (~7–8 g protein per 28 g [1 oz] in lean meat/fish anchors, or concentrated soft dairy/isolate dispersions); low simple-sugar osmolarity. | Moist tender lean proteins, smooth protein custards/yogurts, concentrated savory broths. | Empty bulky salads/foams crowding out protein intake, dry fibrous impaction, dumping syndrome from hyperosmolar sugars. | bariatric-aware, sleeve-friendly, post-op small-volume, gastric-bypass-aware. |
| **Maintenance / Lightened Familiar Foods** | Moderate `ρ_E` reduction (1.5–2.5 kcal/g); preserve high pleasure and long-term adherence. | Microparticulated whey protein (MWP), partial fat retention (5%–15% dispersed oil), starch–hydrocolloid emulsions, fruit/vegetable purees. | Pale browning, rapid 24 h staling, emulsion separation on reheating, flavor fatigue. | lightened comfort food, calorie-controlled, sustainable maintenance, everyday light. |
| **Lightened Desserts & Frozen Treats** | Preserve sweetness curve, scoopability, and aerated richness at 40%–70% lower kcal. | Allulose/erythritol freezing-curve blends, high-overrun foams, pectin/gelatin/agar fluid gels, MWP/low-fat dairy bases. | Rock-hard icy crystallization, collapsed foams, bitter sweetener linger (`TAS2R31`/`TAS2R43`), rapid watery melt. | low-cal ice cream, protein fluff, whipped mousse, reduced-sugar bake, light dessert. |

---

## 4. Energy Density Mathematics and Control Space

Energy density (`ρ_E`, kcal/g) is the mass-weighted sum of component caloric yields (FAO Atwater general factors):

`ρ_E = Σ(m_i × c_i) / Σ(m_i)`

where typical caloric densities are: **water and air = 0 kcal/g**, **allulose ≤0.4 kcal/g**, **erythritol ~0.2 kcal/g**, **fermentable/soluble dietary fibers ~1.5–2.0 kcal/g** (insoluble ~0 kcal/g), **digestible carbohydrate and protein ≈ 4 kcal/g**, **ethanol ≈ 7 kcal/g**, and **lipids ≈ 9 kcal/g**.

### Tunable Engineering Bands
- **Energy Density Tiers (Rolls, 2009):** Very Low (<0.6 kcal/g), Low (0.6–1.5 kcal/g), Medium (1.6–3.9 kcal/g), High (4.0–9.0 kcal/g).
- **Water Fraction (`φ_w`, 0 kcal/g):** Strongest mass-based diluter. Lightened bakes typically need +15%–25% bound hydration (via purees/fibers/hydrocolloids, not unbound puddle water) to replace lipid plasticization.
- **Air Fraction / Overrun (`φ_a`, 0 kcal/g, 0 mass):** Expands `V_plate` without adding mass or calories. Foam longevity depends on **two distinct physical layers**: (1) **interfacial film viscoelasticity** (Gibbs–Marangoni elasticity from egg white/whey/aquafaba proteins, which whip cleanly even from ~3–5 mPa·s liquids) and (2) **continuous-phase drainage viscosity** (gums/gelatin/agar fluid gels slowing liquid drainage and Ostwald ripening).
- **Dispersed-Fat Fraction (`φ_df`, 9 kcal/g):** Retaining a strategic **5%–15% well-emulsified fat fraction** (or pairing tiny lipid doses with 0.1–3 µm microparticulated whey protein spheres mimicking fat-droplet ball-bearing lubrication) preserves far more sensory satisfaction per calorie than dogmatic 0%-fat stripping.
- **Fiber Load (`ρ_fib`):** ~3–5 g dietary fiber per 100 g serving supports gastric viscosity and satiety without crossing into gummy texture or acute GI distress.
- **Oral Residence Time (`τ_oral`):** Longer mastication slows intake rate, extends retronasal aroma exposure, and amplifies CCK/satiety signaling.

---

## 5. Caloric Burden Maps & Default Substitution Graphs

| Displaced High-Energy Function | Structural Consequence | Low-Energy Replacement Primitives | Control Notes |
|---|---|---|---|
| **Fat Burden** (lubricity, aroma solvent, thermal buffer, crumb tenderizer) | High oral friction/astringency, sharp volatile aroma spike then hollow decay, tough crumb, thin sauces. | Microparticulated whey protein (MWP), 0.15%–0.3% shear-thinning xanthan/guar, cultured low-fat dairy, smooth vegetable purees, gelatin body. | Keep 3%–10% dispersed oil where mode permits to carry lipophilic aromatics; match Kokini oral slip. |
| **Sugar Burden** (sweetness, bulk, humectancy, freezing-point depression, browning) | Harsh bitter sweetness, fast staling, icy rock-hard frozen scoops, pale bakes. | D-Allulose + erythritol/monk fruit/Reb M blends, soluble fibers (inulin/polydextrose where GI-safe), whipped overrun, fruit acids. | Allulose restores bulk, browning (~110–130°C), and strong freezing-point depression; never rely on single-sweetener stevia/saccharin alone. |
| **Refined Starch Burden** (thickening, bulk, gas-cell scaffold) | Thin watery sauces, collapsed bakes, low chew. | Roasted vegetable purees (native pectin + cell walls), reduced umami broths, modified starch/hydrocolloid micro-doses, lean protein + fiber scaffolding. | Purees lift yield stress (`τ₀`) cleanly; avoid high-shear blending of hot potatoes (ruptures starch cells → gummy glue). |
| **Cheese / Cream / Butter Burden** (richness, cling, savory persistence) | Loss of salt–fat–umami synergy, acid splitting, rapid chill thickening or thinning. | Cultured low-fat dairy + yeast/mushroom/glutamate-nucleotide umami + MWP/starch-hydrocolloid emulsion + concentrated allium/roasted veg base. | Rebuild savory depth chemically (free glutamate + 5'-ribonucleotides) and tang via lactic/citric acids. |
| **Alcohol Burden** (solvent volatility, freezing-point depression) | Muted aroma lift; firmer frozen texture. | Aromatic distillates/hydrosols, vinegars/verjus, citrus zest oils, allulose freezing-point compensation. | Account for non-evaporating water volume when swapping wine/spirits for stock. |

---

## 6. Sensory Compensation Under Energy Dilution

- **Aroma Partitioning (`K_aw`) Recovery:** Removing lipid droplets spikes immediate volatility of hydrophobic esters/terpenes and then leaves a hollow finish. Countermeasures: (1) bloom fat-soluble spices in the minimal retained oil fraction before dispersing, (2) raise continuous-phase viscosity modestly with shear-thinning hydrocolloids to slow rapid flash-off, and (3) layer non-volatile umami (glutamate + IMP/GMP) and bright volatile acids to extend palate finish.
- **Bitterness Unmasking (`TAS2R31` & `TAS2R43`):** High-potency sweeteners such as saccharin and acesulfame K activate human bitter taste receptors **`TAS2R31` (formerly `TAS2R44`)** and **`TAS2R43`**, while steviol glycosides (especially Reb A) carry licorice-bitter linger. Blend complementary sweeteners (e.g., **allulose for upfront onset/body + erythritol/Reb M or monk fruit for peak intensity**) and balance with trace salt and fruit acidity to suppress bitter linger.
- **Maillard Browning Recovery (Chemistry Guardrail):** Removing reducing sugars and frying oil leaves lightened bakes and casseroles pale. Recover browning using **D-allulose** (reactive reducing ketose), **slight surface alkalinity** (e.g., 0.1%–0.3% sodium bicarbonate brush/wash), or **milk/whey lysine + trace lactose** where allowed. *(Critical chemical distinction: do **not** add L-cysteine expecting darker crust browning—L-cysteine traps reactive Maillard dicarbonyls into **colorless** thiazolidine intermediates such as TTCA, actively **inhibiting** melanoidin browning and acrylamide while steering flavor toward savory sulfur notes!)*
- **Palate Lubricity Restoration:** Replicate triglyceride droplet slip via MWP microgels (0.1–3 µm), gelatin/pectin/xanthan hydrogels, or cultured dairy proteins so low-fat sauces coat the tongue cleanly without chalky drag.

---

## 7. Satiety Kinetics, Temporal Stability, and Repetition Resistance

### Satiety Mechanics & Bariatric Edge Case
- **Volumetric vs. Bariatric Divergence:** Large-volume soups, salads, and aerated foams maximize mechanical gastric distension (`V_plate`, `m_serve`) for general weight management—yet are **counterproductive in bariatric small-volume modes**, where filling a 60–120 mL pouch with low-protein broth or foam crowds out essential protein! Bariatric matrices prioritize dense, soft, low-osmolarity protein first (avoiding rapid gastric dumping triggered by hyperosmolar simple sugars).
- **Compliance & Sensory-Specific Satiety (Rolls et al., 1981):** Low-fat, monotonous meal-prep triggers rapid **sensory-specific satiety** (palate boredom), collapsing adherence long before hunger does. Engineer structured sensory contrast across and within meals: alternate chew-resistant particulates with silky emulsions, reset the palate mid-meal with crisp volatile acidity (citrus/vinegar/pickles), vary serving temperatures (hot main + crisp cold garnish), and rotate aromatic/chemesthetic spice profiles (warmth, fresh herbs, toasted notes).

### Narrow Service Windows in Energy-Diluted Systems
- **Low-Calorie Foams:** Without crystallized milkfat walls, whipped protein/hydrocolloid foams drain quickly—serve immediately or stabilize with gelatin, agar fluid gel, or 0.15%–0.25% xanthan.
- **Lightened Emulsion Sauces:** Weak hydrocolloid-thickened low-fat sauces split above ~70–75°C prolonged holding; hold gently or finish right before service.
- **Volumetric Soups:** Prolonged hot holding drives osmotic water release from vegetables into broth, turning chunks mushy and diluting flavor—stage-salt aromatics early to draw and season evenly, and blanch delicate vegetables separately for late assembly.
- **Low-Sugar / Low-Fat Frozen Desserts:** Weak freezing-point depression accelerates Ostwald ice-crystal coarsening during freezer cycling—balance colligative depression with allulose/erythritol, add 0.15%–0.25% LBG + guar (or xanthan), maximize rapid freezing, and spin/temper immediately prior to service (e.g., Pacojet / Ninja Creami shear-shaving).
- **Lightened Bakes:** Without fat's amylose-complexing anti-staling shield, crumb firms within 24 hours—seal moisture with HPMC, fruit puree, allulose, or freeze portions immediately after cooling.

---

## 8. Symptom-First Failure Diagnostics and Cross-Coupling Matrix

| Symptom | Governing Mechanism | High-Probability Causes | Control Fix |
|---|---|---|---|
| **Watery low-calorie sauce** | Continuous phase lacks polymer entanglement or dispersed-droplet packing. | Fat removed without MWP/hydrocolloid support; over-boiling degraded starch. | Shear-hydrate 0.15%–0.3% xanthan or LBG/guar; incorporate MWP or smooth roasted vegetable puree; keep hold <75°C. |
| **Bland volumetric soup** | High unbound `φ_w` dilutes sapid ions and boils off volatile esters (>95°C). | Late salting after cooking; vigorous rolling boil; zero umami synergists. | Sweat aromatics with staged early salt to season cells deeply; simmer gently (<90°C); add glutamate + nucleotide donors (mushroom/yeast/kombu) and finish with acid/fresh herbs. |
| **Gummy vegetable/potato puree** | Mechanical rupture of cooked plant cells releasing free gelatinized amylose glue. | High-shear food-processor/blender abuse of hot starchy potatoes; wrong cultivar. | Use waxy/medium cultivars or pass through a ricer/tamis (low shear); fold warm stock/cultured dairy gently rather than high-speed blending. |
| **Icy, rock-hard light ice cream** | Elevated freezing point (`ΔT_f` loss) + large ice crystal growth without fat barriers. | Sucrose removed without colligative replacement; slow home freezing. | Balance freezing point with allulose + erythritol; add 0.2% LBG/guar stabilizer; incorporate overrun or shave-respin right before service. |
| **Collapsed low-calorie mousse** | Rapid gravity drainage and Ostwald ripening without solid fat crystal scaffold. | Trace fat contaminating protein foam; low continuous-phase viscosity. | Degrease whipping equipment; anchor foam with egg white/whey/aquafaba + gelatin or agar fluid gel + 0.15% xanthan. |
| **Bitter/metallic reduced-sugar dessert** | Activation of `TAS2R31` (formerly `TAS2R44`) and `TAS2R43` bitter receptors. | Single high-intensity sweetener overdose (saccharin, acesulfame K, crude Reb A). | Blend allulose + erythritol + Reb M/monk fruit; add pinch of salt and citrus/berry acid contrast. |
| **Pale reduced-sugar bake** | Deficit of reducing sugars and lipid heat transfer stalls Maillard kinetics. | Non-reducing erythritol/stevia alone; fat-stripped crust. | Swap part of sweetener to **D-allulose**; lightly brush crust with mild alkaline wash or dairy/egg wash (by mode)—do *not* rely on L-cysteine for color. |
| **Short-lived fullness despite giant bowl** | Rapid liquid gastric clearance with minimal chyme viscosity or protein signaling. | Watery salad/broth lacking protein and soluble fiber. | Pair high-volume produce with ≥25–30 g lean protein and 3–5 g viscous soluble fiber (oats, legumes, psyllium, chia) + modest fat. |

### Cross-Coupling Matrix
- **Fat Reduction** → `ρ_E ↓` + aroma volatility spikes then decays + oral friction (`CoF`) ↑ + faster crumb staling.
- **Sugar Reduction** → `ρ_E ↓` + `T_f ↑` (icy frozen desserts) + humectancy ↓ + browning ↓ + bitterness unmasked.
- **Water Loading** → `ρ_E ↓` + flavor dilution ↑ + syneresis & mushy hold risk ↑.
- **Aeration (Overrun)** → `V_plate ↑` at 0 kcal + foam collapse risk ↑ + altered oral thermal feel.

---

## 9. Assistant Imitation Patterns (Before / After)

### Pattern 1: Rescuing Rock-Hard Low-Calorie Ice Cream
- **User:** *"I blended skim milk, vanilla whey protein, and liquid stevia and froze it in my ice cream maker—it came out like a frozen bowling ball."*
- **Naive (Bad):** *"Low-fat ice cream freezes harder—try letting it sit on the counter for 20 minutes or adding a little extra stevia and vanilla."*
- **Canon-Governed (`F-CDE`):** *"Stevia gives sweetness with **zero colligative freezing-point depression**, so skim milk's ~90% free water froze almost solid into huge ice crystals. Rebuild the freezing curve without blowing the calorie budget: **(1)** add **D-allulose (6%–10% w/w)** plus optional **erythritol (2%–4%)**—allulose has nearly twice sucrose's freezing-point depression per gram at ≤0.4 kcal/g, **(2)** add **0.2% guar/xanthan (or LBG)** to bind free water and retard Ostwald ice coarsening, and **(3)** retain ~2%–4% dispersed fat (or MWP/Greek yogurt) for smooth oral slip."*

### Pattern 2: Preventing a Maillard Chemistry Mistake
- **User:** *"My low-calorie sugar-free muffins bake up ghostly pale—can I add L-cysteine powder to boost Maillard browning?"*
- **Naive (Bad):** *"Yes, L-cysteine is a great Maillard precursor that forms TTCA intermediates and boosts golden browning in sugar-free baked goods."*
- **Canon-Governed (`F-CDE`):** *"Actually the opposite—**L-cysteine inhibits Maillard crust browning** by trapping reactive dicarbonyls into colorless thiazolidine compounds (like TTCA) while pushing flavor toward savory, sulfurous/meaty notes (totally wrong for sweet muffins!). To recover golden crust color at low calories, swap part of your sweetener to **D-allulose** (a reducing ketose that browns rapidly at ~115–130°C), brush tops lightly with a milk/egg wash or trace baking-soda glaze (slight alkaline pH boost), and watch closely so you don't overshoot into scorching."*

---

## 10. Compact RAG-Ready Artifact (`F-CDE`)

```yaml
canon_id: F-CDE
artifact: Energy_Dilution_And_Satiety_Matrix_Record
tier: 2_constraint_compiler
fields:
  operating_mode: "<low_calorie | volumetric | satiety | bariatric_small_volume | maintenance_light | light_dessert>"
  energy_density_formula: "rho_E = sum(m_i * c_i) / sum(m_i); target band <0.6 very low | 0.6-1.5 low | 1.6-3.9 med"
  low_energy_scaffolds: ["<cellular_water>", "<interfacial_foam_plus_viscosity>", "<soluble_fiber>", "<MWP_lubricity>"]
  displaced_function_fixes:
    fat_loss: "Retain 3-10% emulsified oil or MWP + pseudoplastic xanthan + umami/acid"
    sugar_loss: "Allulose/erythritol/Reb_M blend (mitigate TAS2R31/TAS2R43 bitterness; allulose for browning & ΔT_f)"
  satiety_and_adherence: "Match solid chew + protein + viscous fiber (avoid empty bulk in bariatric mode); rotate contrast vs. sensory-specific satiety"
  service_window: "<immediate_foam | short_hold_sauce_<75C | fresh_shave_frozen | sealed_humectant_bake>"
```

---

## 11. Boundary Discipline

- **Eating-Disorder & Severe Deficit Guardrail:** Energy-diluted formulation optimizes culinary quality within chosen calorie targets—it is **not** medical weight-loss therapy and must never encourage unsafe extreme caloric deprivation, malnutrition, or disordered eating behaviors.
- **Bariatric Clinical Compliance:** Post-surgical patients must follow their surgical team's texture-progression stages, fluid-separation rules, and vitamin/protein targets rather than generic high-volume "volumetric" salad or foam hacks.

---

## 12. Source Conflict and Engineering Tradeoff Map

- **Maximum Volume Dilution (`ρ_E < 0.6`) vs. Long-Term Palatability:** Stripping 100% of fat and sugar achieves minimal kcal/g on paper but frequently causes sensory-specific satiety, hollow aroma, and abandonment. *Resolution:* Reserve extreme <1.0 kcal/g dilution for targeted high-volume bases (soups, salads, whipped toppings) and allow strategic 5%–15% lipid/allulose anchors in maintenance comfort dishes.
- **High Overrun / Bulky Raw Fiber vs. Bariatric Capacity:** High air/water bulk increases satiety in intact stomachs but blocks protein adequacy in small surgical pouches. *Resolution:* Enforce strict Mode Routing (`Volumetric` ≠ `Bariatric`).

---

## 13. Doctrine Capsule

1. Compute energy density explicitly (`ρ_E = Σ(m_i × c_i) / Σ(m_i)`) and identify every **displaced caloric function** before substituting.
2. Bind water inside **cellular matrices, fibers, and hydrogels**—free water just dilutes flavor and causes syneresis.
3. Stabilize low-cal foams at **both layers**: interfacial protein film elasticity plus continuous-phase drainage viscosity.
4. Keep **3%–10% emulsified fat or MWP** where allowed to carry lipophilic aromatics and restore oral lubricity.
5. Suppress sweetener bitterness (`TAS2R31`/`TAS2R43`) by **blending** complementary sweeteners rather than overdosing one isolate.
6. Recover low-sugar browning with **D-allulose or slight surface alkalinity**—never use L-cysteine as a browning booster (it *inhibits* browning).
7. Fix gummy lightened potato purees with **low-shear ricing**, not extra pectin.
8. Defeat meal-prep boredom by engineering **sensory contrast** (texture, temperature, acid, aromatics) against sensory-specific satiety.

---

## 14. What Report F Gives the Canon

Report F completes **Volume 2 (Reports D–F — Constraint Layers for Specialty Dietary Needs I)** by delivering the energy-dilution and satiety compiler (`F-CDE`), closing the macronutrient triad alongside low-carb (`D-GLC`) and high-protein (`E-HPS`). Volume 3 (Reports G–J) now tackles processing-intensity, animal-displacement, allergen-exclusion, and digestive/microbiome constraints.

---

## Primary Anchor Bibliography

- Belitz, H.-D., Grosch, W., & Schieberle, P. (2009). *Food Chemistry* (4th revised and extended ed.). Springer.
- Damodaran, S., & Parkin, K. L. (Eds.). (2017). *Fennema's Food Chemistry* (5th ed.). CRC Press.
- Food and Agriculture Organization of the United Nations (FAO). (2003). *Food Energy — Methods of Analysis and Conversion Factors* (FAO Food and Nutrition Paper 77). FAO.
- Goff, H. D., & Hartel, R. W. (2013). *Ice Cream* (7th ed.). Springer.
- Kokini, J. L. (1987). "The physical basis of liquid food texture and texture-taste interactions." *Journal of Food Engineering*, 6(1), 51–81. Elsevier.
- Kuhn, C., Bufe, B., Winnig, M., Hofmann, T., Frank, O., Behrens, M., Lewtschenko, T., Slack, J. P., Ward, C. D., & Meyerhof, W. (2004). "Bitter taste receptors for saccharin and acesulfame K." *Journal of Neuroscience*, 24(45), 10260–10265. Society for Neuroscience.
- McClements, D. J. (2015). *Food Emulsions: Principles, Practices, and Techniques* (3rd ed.). CRC Press.
- Mechanick, J. I., Apovian, C., Brethauer, S., et al. (2020). "Clinical Practice Guidelines for the Perioperative Nutrition, Metabolic, and Nonsurgical Support of Patients Undergoing Bariatric Procedures — 2019 Update." *Surgery for Obesity and Related Diseases*, 16(2), 175–247. Elsevier.
- Phillips, G. O., & Williams, P. A. (Eds.). (2021). *Handbook of Hydrocolloids* (3rd ed.). Woodhead Publishing.
- Rolls, B. J. (2009). "The relationship between dietary energy density and energy intake." *Physiology & Behavior*, 97(5), 609–615. Elsevier.
- Rolls, B. J., Rolls, E. T., Rowe, E. A., & Sweeney, K. (1981). "Sensory specific satiety in man." *Physiology & Behavior*, 27(1), 137–142. Elsevier.
- Slavin, J. (2013). "Fiber and prebiotics: Mechanisms and health benefits." *Nutrients*, 5(4), 1417–1435. MDPI.
- Taylor, A. J., & Linforth, R. S. T. (Eds.). (2010). *Food Flavour Technology* (2nd ed.). Wiley-Blackwell.
