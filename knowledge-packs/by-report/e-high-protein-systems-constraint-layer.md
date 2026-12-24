---
type: Reference
title: "E. High-Protein Systems Constraint Layer"
description: "Report E formalizes protein fortification as a macro-density and structural-burden engineering problem inside Volume 2."
tags:
  - gastronomic-engineering
  - food-physics
  - high-protein
  - constraint
  - e-hps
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
  - id: canon-d-glc
    resource: "/d-low-carb-and-glycemic-control.md"
    title: "D. Low-Carb and Glycemic Control"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039241"
    title: "Stunspot's Guide to Gastronomic Engineering (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report E (9 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Gastronomic Engineering"
x-cd-canon-version: "1.2"
x-cd-report-code: "E"
x-cd-artifact-id: "E-HPS"
x-cd-volume: "Volume 2. D-F — Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density"
---
# E. High-Protein Systems Constraint Layer

## 1. Abstract

Report E formalizes protein fortification as a **macro-density and structural-burden engineering problem** inside Volume 2. Raising protein concentration (`C_p`) displaces lipids and carbohydrates, escalating hydration demand, viscosity, premature thermal gelation, syneresis, oral tribological friction (chalkiness and astringency), and storage hardening in bars and chilled gels. Report E compiles muscle-gain, cutting/recomposition, satiety, bariatric small-volume, general protein-fortified, and performance-recovery modes onto explicit biopolymer physics: accurate protein storage fractions and denaturation thresholds (`T_d`), isoelectric solubility margins (`pI`), leucine-trigger serving geometry, whole-food matrix synergy, oral tribology fixes, bar-hardening inhibition, and symptom-first diagnostics (`E-HPS`).

---

## 2. Inherited Foundations

Report E builds directly on **Volume 1** (`A-FPL`, `A-SAF`, `B-CLM`, `C-EPR`) and interfaces closely with **[Report D](./d-low-carb-and-glycemic-control.md)** (`D-GLC`, where protein isolates frequently replace flour and polyols plasticize protein bars). Every high-protein failure—rubbery pancakes, chalky shakes, concrete protein bars, weeping yogurts—maps to measurable water-holding capacity (WHC), denaturation temperature (`T_d`), isoelectric point (`pI`), particle size, and water-migration physics.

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
- **Meat Proteins (Myofibrillar Networks):** Anisotropic myosin/actin matrices following [Report A](./a-strategic-formulation-modules-in-food-physics.md)/B's exact thermal staircase (terrestrial myosin ~50–58°C, collagen shrinkage ~60–65°C, actin collapse ~74–82°C). Unmatched solid-meal satiety; highest dryness risk in lean cutting cuts.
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

Report E delivers the high-protein constraint compiler (`E-HPS`), translating macro-density targets into hydration math, protein-fraction thermal behavior, oral tribology, and storage stability. [Report F](./f-caloric-density-control-and-energy-diluted-matrix-engineering.md) completes Volume 2 by formalizing caloric density control and energy-diluted matrix engineering across low-calorie, volumetric, and lightened-food modes.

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
