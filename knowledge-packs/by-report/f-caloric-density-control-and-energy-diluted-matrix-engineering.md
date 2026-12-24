---
type: Reference
title: "F. Caloric Density Control and Energy-Diluted Matrix Engineering"
description: "Report F closes Volume 2 (Constraint Layers for Specialty Dietary Needs I) by formalizing low-calorie, volumetric, satiety-oriented, maintenance-lightened, and bariatric-aware cooking as energy-diluted matrix engineering."
tags:
  - gastronomic-engineering
  - food-physics
  - caloric
  - density
  - control
  - energy-diluted
  - f-cde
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
  - id: canon-e-hps
    resource: "/e-high-protein-systems-constraint-layer.md"
    title: "E. High-Protein Systems Constraint Layer"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039241"
    title: "Stunspot's Guide to Gastronomic Engineering (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report F (13 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Gastronomic Engineering"
x-cd-canon-version: "1.2"
x-cd-report-code: "F"
x-cd-artifact-id: "F-CDE"
x-cd-volume: "Volume 2. D-F — Constraint Layers for Specialty Dietary Needs I: Carbs, Proteins, and Caloric Density"
---
# F. Caloric Density Control and Energy-Diluted Matrix Engineering

## 1. Abstract

Report F closes **Volume 2 (Constraint Layers for Specialty Dietary Needs I)** by formalizing low-calorie, volumetric, satiety-oriented, maintenance-lightened, and bariatric-aware cooking as **energy-diluted matrix engineering**. Reducing energy density (`ρ_E`, kcal/g) removes high-calorie substrates (lipids at ~9 kcal/g, sugars and refined starches at ~4 kcal/g) that silently performed lubricity, aroma buffering, freezing-point depression, humectancy, and browning work. Report F provides a Constraint Compiler, energy-density math (`ρ_E = Σ(m_i × c_i) / Σ(m_i)`), Caloric Burden Maps, low-energy structuring primitives (cellular water, interfacial foams, fiber scaffolding, microparticulated proteins), sensory-compensation physics (including bitter-receptor `TAS2R31`/`TAS2R43` mitigation and accurate Maillard recovery), sensory-specific satiety management, and symptom-first salvage trees (`F-CDE`).

---

## 2. Inherited Foundations

Report F builds directly on **Volume 1** (`A-FPL`, `A-SAF`, `B-CLM`, `C-EPR`) and couples tightly with **[Report D](./d-low-carb-and-glycemic-control.md)** (`D-GLC`, sweetener colligative physics) and **[Report E](./e-high-protein-systems-constraint-layer.md)** (`E-HPS`, protein tribology and satiety). Energy dilution is not passive subtraction; it is active structural and sensory reconstruction under a hard `kcal/g` budget.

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
