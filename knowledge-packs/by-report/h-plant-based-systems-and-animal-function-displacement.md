---
type: Reference
title: "H. Plant-Based Systems and Animal-Function Displacement"
description: "Report H formalizes vegan, vegetarian, dairy-free, egg-free, whole-food plant-based (WFPB), and flexitarian formulation as animal-function displacement inside Volume 3."
tags:
  - gastronomic-engineering
  - food-physics
  - plant-based
  - animal-function
  - displacement
  - h-pbd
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
  - id: canon-e-hps
    resource: "/e-high-protein-systems-constraint-layer.md"
    title: "E. High-Protein Systems Constraint Layer"
  - id: canon-g-wfp
    resource: "/g-whole-food-and-processing-constrained-formulation.md"
    title: "G. Whole-Food and Processing-Constrained Formulation - A Physics-First Constraint Layer"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039241"
    title: "Stunspot's Guide to Gastronomic Engineering (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report H (11 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Gastronomic Engineering"
x-cd-canon-version: "1.2"
x-cd-report-code: "H"
x-cd-artifact-id: "H-PBD"
x-cd-volume: "Volume 3. G-J — Constraint Layers for Specialty Dietary Needs II: Whole-Foods, Plant-Based, Allergen-Free, and Microbiomes"
---
# H. Plant-Based Systems and Animal-Function Displacement

## 1. Abstract

Report H formalizes vegan, vegetarian, dairy-free, egg-free, whole-food plant-based (WFPB), and flexitarian formulation as **animal-function displacement** inside Volume 3. Removing animal tissues strips away specialized physical behaviors: anisotropic myofibrillar chew and marbling, egg's simultaneous emulsion–foam–thermal-set triad, casein micelle acid buffering and stretch-melt, milkfat's broad melting curve, gelatin's thermoreversible oral melt, and meat-derived savory persistence. Report H provides a Constraint Compiler, animal-function displacement maps, accurate plant-protein solubility/denaturation/LGC tables, lipid Solid Fat Content (SFC) blending, High-Moisture Extrusion (HME) and shear-cell physics, aquafaba foam kinetics, lipoxygenase (LOX) off-note suppression, strictly vegan umami/Maillard recovery (GMP + glutamate; pentose vs. hexose reducing sugars), and diagnostic salvage trees (`H-PBD`).

---

## 2. Inherited Foundations

Report H builds on **Volume 1** (`A-FPL`, `A-SAF`, `B-CLM`, `C-EPR`) and coordinates directly with **[Report E](./e-high-protein-systems-constraint-layer.md)** (`E-HPS`, plant protein hydration/tribology), **[Report G](./g-whole-food-and-processing-constrained-formulation.md)** (`G-WFP`, whole-food processing boundaries), and **[Report I](./i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md)** (`I-AFS`, soy/gluten/nut/legume allergen collisions). Plant-based formulation fails whenever treated as naive 1:1 ingredient swapping; it succeeds when engineered around the exact displaced physical function.

---

## 3. The Constraint Compiler Layer: Mapping Plant-Based Operating Modes

| Operating Mode | Constraint Vector | Allowed Structural Primitives | High-Risk Failure Zones | Retrieval Synonyms |
|---|---|---|---|---|
| **Vegan** | Zero animal-derived inputs (no meat, fish, dairy, eggs, gelatin, honey, animal-derived finings/stocks). | Legume/cereal/tuber proteins, plant lipids & oleogels, hydrocolloids, aquafaba, ferments, mycelium, mushroom/seaweed umami. | Emulsion splitting in heat/acid, rubbery gels, LOX beany off-notes, foam collapse, flat Maillard crust. | vegan, 100% plant-based, animal-free, plant-only. |
| **Vegetarian (Lacto-Ovo)** | Zero animal flesh/fish/animal gelatin; dairy and/or egg permitted per lacto/ovo sub-mode. | Plant matrices + dairy proteins/fats and/or egg proteins/lecithin + hydrocolloids. | Weak meat-analogue fibrous chew, browning deficits without myoglobin/heme. | vegetarian, meatless, lacto-ovo, meat-free. |
| **Dairy-Free** | Zero milkfat, casein, whey, lactose, butter, cream, yogurt, cheese. | Oat/soy/cashew Pickering emulsions, blended saturated + liquid plant fats, starch–protein–fat cheese gels, cultured plant pastes. | Acid-splitting in hot coffee/tomato sauces, abrupt coconut-oil melt/grease pooling, weak cheese stretch, muted dairy tang. | dairy-free, non-dairy, vegan cheese, plant milk, butter-free. |
| **Egg-Free** | Zero egg albumen or yolk (no ovalbumin, ovotransferrin, yolk LDL/lecithin). | Concentrated aquafaba (foam), sunflower/soy lecithin + mustard (emulsion), flax/chia mucilage + starch–protein gels (bind/set). | Simultaneous emulsion, foam, and thermal-set collapse; dense bakes; weeping meringues. | egg-free, vegan baking, egg replacer, aquafaba, eggless. |
| **Whole-Food Plant-Based (WFPB)** | Zero animal inputs AND minimal refined isolates or extracted oils (intersects [Report G](./g-whole-food-and-processing-constrained-formulation.md) `G-WFP`). | Intact legumes, whole grains, nuts/seeds, tubers, mushrooms, fruit/veg purees, tofu/tempeh/miso ferments. | Coarse particulate instability, poor cohesion in oil-free bakes, short emulsion hold life, variable rheology. | WFPB, oil-free vegan, unrefined plant-based. |
| **Plant-Forward / Flexitarian** | Plant matrix dominant; selective animal functional doping permitted (e.g., blended mushroom–beef patties or butter finishing). | Hybrid plant–animal matrices, partial meat replacement with TVP/mushrooms/mycelium. | Differential cook shrinkage, phase mismatch between plant moisture binders and rendering animal fat. | flexitarian, plant-forward, blended meat, reducetarian. |

---

## 4. Phase-State Framing of Plant-Based Systems

- **Plant Milk:** Oil-in-water (O/W) emulsion + suspended botanical particulates—*an emulsion before it is a beverage*.
- **Vegan Mayonnaise:** High-internal-phase O/W emulsion stabilized via plant-protein interfacial films or particulate Pickering stabilization (aquafaba, soy/pea protein, mustard mucilage, modified starch).
- **Tofu:** Soy globulin coagulum functioning as a weak particulate hydrogel precipitated via divalent salts (`CaSO₄`, `MgCl₂` nigari) or slow acidulant (Glucono delta-lactone, GdL).
- **Tempeh:** Solid particulate legume matrix physically knitted together by *Rhizopus oligosporus* fungal mycelium.
- **Seitan:** Hydrated viscoelastic wheat-gluten network anchored by dense intermolecular disulfide cross-linking.
- **Plant-Based Burger / Patty:** Particulate TVP/protein-fiber matrix paired with compartmentalized fat analogues (emulsion gel / oleogel marbling) and thermo-gelling binders (methylcellulose or cold/hot fiber–starch dual networks).
- **Aquafaba Meringue:** Metastable gas-in-liquid foam stabilized by saponins, soluble low-MW proteins, and leached starch/pectin viscosity—lacking albumen's irreversible thermal coagulation.
- **Vegan Cheese:** Emulsion-gel or starch–protein–fat crystal hybrid whose melt/stretch relies on tuned Solid Fat Content (SFC) and amylopectin/protein thermoplasticity (`tan δ = G''/G' ≥ 1` at serving melt temperature ~75–85°C).

---

## 5. Material Classes: Plant Proteins, Mycelium, Starches, and Plant Lipids

### Plant Protein Functional Properties
Unlike animal muscle and dairy proteins, plant seed storage proteins evolved as compact, hydrophobic reserves; unlocking solubility and interfacial activity requires controlling `pH` relative to `pI`, hydration, shear, and thermal history:

- **Soy Protein (Glycinin 11S / β-Conglycinin 7S):** Benchmark legume protein—high WHC (~4–6+ g/g), complete EAA profile, strong emulsification, `pI ≈ 4.5–4.8`, aqueous `T_d ≈ 75–90°C`, Least Gelation Concentration (**LGC ~8%–12%**); excels in tofu, emulsions, and HME meat analogues.
- **Pea Protein (Legumin 11S / Vicilin 7S):** Hypoallergenic legume option (`pI ≈ 4.5–5.0`, **LGC ~12%–20%**). Native 7S vicilin unfolds around ~70–78°C and 11S legumin around ~82–90°C; harsh commercial acid-precipitation/spray-drying often partially denatures commercial isolates beforehand, reducing solubility and raising chalkiness risk—requiring generous hydration and high shear.
- **Chickpea Protein:** Strong interfacial surfactant with low **LGC (~5%–8%)** and superior foaming/emulsifying stability; core protein contributor in aquafaba.
- **Fava Bean Protein:** Clean light color prized for dairy analogues; aqueous globulins denature around **~85–95°C** (higher >110–120°C thermal transitions occur only in low-moisture dry powders or extrusion melts, not dilute aqueous milks).
- **Wheat Gluten:** Unmatched viscoelasticity for seitan and fibrous meat analogues; low neutral-pH solubility across **pH ~5.5–7.5** driven by both its near-neutral `pI` and dense hydrophobic/glutamine cross-linking. *(Celiac/wheat allergen—check [Report I](./i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md).)*
- **Oat, Rice & Potato Proteins:** Oat pairs naturally with viscous **β-glucan** for smooth particle-stabilized oat milks; rice protein has poor native solubility unless hydrolyzed/micro-sheared; potato protein forms exceptionally strong rapid heat-set gels and foams (handle gently to avoid grainy over-coagulation).
- **Fungal Mycelium:** Provides inherent anisotropic fibrous filaments without twin-screw extrusion; blending ~20%–35% mycelium with plant proteins boosts porosity, chew, and broth/fat retention.
- **Waxy Starches (Waxy Maize / Tapioca / Potato):** High amylopectin resists rapid retrogradation, creating viscous stretchable melt flow in dairy-free cheeses and glossy vegan custards.

### Plant Lipid SFC Curves (Correcting Melting-Profile Myths)
Milkfat (butterfat) melts broadly across **~−30°C to +38–40°C** (plastic and spreadable from ~10–35°C) because of its wide diversity of short-to-long fatty acids. Plant fats behave very differently:
- **Coconut Oil:** Extremely steep melting cliff—rock-hard below ~18°C, turning rapidly into thin liquid oil between **20°C and 25°C**, causing greasy oil-off in vegan cheeses and pastries unless blended.
- **Tempered Cocoa Butter (Form V / β₂):** Exhibits a **sharp melting transition right below body temperature (~32–35°C)**—ideal for crisp snap and clean palate melt, *not* a broad butter-like plastic spread curve on its own.
- **Engineered Lipid Blends & Oleogels:** Blending solid plant fats (coconut oil, palm/shea stearin, or cocoa butter) with **20%–35% liquid unsaturated oil** (high-oleic sunflower, canola, olive) broadens the SFC curve into a smoother butter-like melt; **structured oleogels** (plant waxes, ethylcellulose, or alginate/protein emulsion-gel fat pockets) delay rendering during grilling so plant burgers release juiciness progressively on the palate rather than leaking oil into the pan.

---

## 6. Animal-Function Displacement Maps

| Displaced Animal System | Lost Physical Functions | Plant-Based Replacement Architecture | Control Notes |
|---|---|---|---|
| **Muscle Tissue** | Anisotropic fibrous chew, juice retention under bite compression, marbling melt, heme-catalyzed Maillard aroma. | High-Moisture Extrusion (HME) or Couette shear-cell fibers, seitan, fungal mycelium, compartmentalized emulsion-gel fat marbling, methylcellulose or psyllium–starch binders. | **Burger juiciness is a dispersed-phase problem:** encapsulate fat in emulsion gels/oleogels; chill methylcellulose batters <10°C to hydrate before cooking so inverse thermal gelation (>60°C) locks bite hot. |
| **Whole Egg** | Simultaneous **(1)** yolk emulsification, **(2)** albumen foam, and **(3)** thermo-irreversible heat-set + gloss. | Split by role: reduced aquafaba (foam), sunflower/soy lecithin + mustard (emulsion), flax/chia mucilage + potato/chickpea protein + starch (bind/set). | **Egg removal breaks three systems at once**—never expect one ingredient to replace all three. |
| **Dairy Cream & Milk** | Casein micelle acid/heat buffering, broad milkfat mouthfeel, slow VOC release, cultured lactic tang. | High-pressure homogenized (HPH) oat/soy/cashew emulsions, dipotassium phosphate / sodium citrate pH buffers, blended coconut + high-oleic oil, 0.15%–0.25% xanthan/gellan. | Pre-warm plant milk and buffer pH (>6.2) before pouring into hot acidic coffee or tomato sauces to avoid `pI` curdling. |
| **Dairy Cheese** | Casein–fat thermoplastic stretch, melt flow (`tan δ ≥ 1` at ~80°C), aged umami/lactic complexity. | Waxy starch + pea/zein/chickpea protein + blended coconut/sunflower fat + lactic fermentation or lactic acid + citrate/acetate salts. | Balance amylopectin stretch against starch gumminess; note zein is corn-derived (check [Report I](./i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md) `Corn-Free`). |
| **Gelatin & Bone Stock** | Thermoreversible body-temp melt (~32–35°C), extensional lip-coating cling, savory amino depth. | κ-Carrageenan + LBG (elastic gel), agar fluid gels, konjac glucomannan, mushroom β-glucans, roasted allium/kombu/shiitake reductions. | Agar melts >80°C (doesn't melt in the mouth like gelatin); shear agar into a **fluid gel** or pair konjac/carrageenan + mushroom β-glucan to mimic rich cling. |

---

## 7. Texturization, Aquafaba Foams, and Off-Note Suppression

### Fibrous Meat Analogue Mechanics
- **High-Moisture Extrusion (HME, >40%–60% moisture, 140–180°C barrel):** Melts hydrated plant proteins in a twin-screw barrel, then forces the melt through a long cooled die where wall-to-center viscosity gradients generate elongational shear, aligning chains and locking fibrous anisotropic fascicles via disulfide and non-covalent bonds.
- **Couette Shear-Cell Texturization (~120–160°C):** Applies uniform gentle rotational shear in concentric cylinders, producing thick whole-cut muscle slabs with less fiber fracturing than extrusion.
- **Methylcellulose vs. Clean-Label Binders:** Methylcellulose gels *when heated* (>55–65°C) and softens on cooling (giving hot bite); clean-label substitutes pair cold-hydrating psyllium (~2% w/w) with heat-gelling starches/proteins (quinoa/potato/pea).

### Aquafaba Foam Kinetics
Chickpea cooking water stabilizes foams via a three-part synergy: **saponins** (surface tension drop), **low-MW soluble proteins** (fast air–water adsorption), and **leached polysaccharides** (bulk viscosity arresting drainage). Concentrating raw aquafaba by simmering down to **~50%–70% of original weight** boosts solids and stability; because aquafaba lacks ovalbumin's permanent thermal set, stabilize foams with mild acid (cream of tartar) plus **0.1%–0.3% xanthan gum** or **OSA-modified starch** (or starch/protein crumb reinforcement in bakes).

### Lipoxygenase (LOX) Off-Notes, Umami Synergy, and Maillard Recovery
- **Lipoxygenase (LOX) Suppression:** Endogenous LOX oxidizes polyunsaturated linoleic/linolenic acids into volatile "beany/grassy" hexanal and pentanal (which further undergo aldol condensation during harsh drying into persistent soapy off-notes).
  - *Thermal Inactivation:* Blanch whole hydrated legumes at **85–100°C for sufficient core heat-up (typically 2–5 minutes)**—or hot-grind milled legume slurries directly at **≥80–85°C**—to denature LOX before enzymatic oxidation cascades.
  - *Fermentation Scrubbing:* Controlled lactic fermentation (e.g., *Lactiplantibacillus plantarum* followed by thermophilic yogurt cultures) metabolizes off-note aldehydes into mild alcohols and pleasant organic acids.
- **Strictly Vegan Umami Synergy:** Pair high free **L-glutamate** (kombu/kelp, miso, fermented soy/tamari, yeast extract, roasted tomato) directly with fungal/plant **5'-ribonucleotides—primarily GMP (guanosine 5'-monophosphate, abundant in dried shiitake mushrooms) and AMP / yeast-derived 5'-ribonucleotides** (never animal-derived fish/meat IMP in vegan mode!) to trigger synergistic T1R1/T1R3 receptor amplification.
- **Maillard & Heme Recovery:** Skeletal animal muscle owes its iron-catalyzed meaty Maillard profile to **muscle myoglobin** (not blood hemoglobin). Plant analogues recover deep savory crust by adding small doses of fast-reacting **pentose reducing sugars (D-xylose, D-ribose)** or **hexose reducing sugars (dextrose/D-glucose)** plus yeast-extract amino acids, slight surface alkalinity, or yeast-expressed **soy leghemoglobin** where used commercially.

---

## 8. Temporal Stability, Diagnostics, and Cross-Coupling

### Service Windows
- **Aquafaba Foams:** Drain roughly 2–3× faster than egg-white foams; serve immediately unless locked with xanthan/agar/OSA-starch (≤2 h hold).
- **Plant Milks in Hot Acid (Coffee / Tomato):** Prone to `pI` (4.5–5.0) coagulation; pre-warm plant milk and use phosphate/citrate-buffered barista formulations.
- **Freeze-Thaw Stability in Plant Meats:** Ice crystals shred hydrated plant-protein fibers; reinforce with covalent cross-linking or protective hydrocolloids (e.g., **tamarind seed gum**, xanthan, or ι-carrageenan).

### Symptom-First Failure Diagnostics

| Symptom | Governing Mechanism | High-Probability Causes | Control Fix |
|---|---|---|---|
| **Curdled plant milk in hot coffee / sauce** | Legume/nut proteins hit `pI` (~4.5–5.0) under sudden thermal + acid shock. | Unbuffered cold plant milk poured into hot acidic liquid (pH <5.2). | Pre-warm plant milk; buffer pH >6.2 with dipotassium phosphate or sodium citrate; pour coffee gently into milk. |
| **Oily, non-stretching vegan cheese** | Steep coconut-oil melt cliff (20–25°C) + under-hydrated starch. | 100% coconut oil without liquid-oil SFC blending; uneven heating before starch pasting. | Blend 70–75% coconut oil + 25–30% liquid unsaturated oil; hydrate waxy starch cleanly at ~80°C with emulsifying salts before cooling. |
| **Crumbly, dry plant burger** | Unbound liquid oil renders out immediately; methylcellulose not cold-hydrated. | Mixed warm (>15°C) so methylcellulose clumped; free oil instead of emulsion-gel fat pockets. | Hydrate methylcellulose cold (<10°C); pre-emulsify solid+liquid fat into alginate/starch fat pockets before folding into TVP. |
| **Collapsed aquafaba meringue / bake** | Rapid gravity drainage and Ostwald ripening; no irreversible albumen thermal set. | Unconcentrated watery aquafaba; trace bowl grease; omitted acid/stabilizer. | Degrease gear thoroughly; simmer aquafaba down 30–50%; whip with cream of tartar + 0.15%–0.25% xanthan; reinforce bakes with starch/protein. |
| **Strong beany / grassy off-notes** | LOX oxidation of linoleic acid into hexanal/pentanal aldehydes. | Cold-milling unblanched raw legumes in air; poor flavor partitioning. | Blanch whole legumes 2–5 min at 85–100°C (or hot-grind ≥80°C); ferment with *L. plantarum*; buffer remaining volatiles in emulsified fat + aromatics. |
| **Weeping plant yogurt** | Acid-precipitated plant globulins lack casein micelle network and contract. | Low solids (<10%–12%); un-denatured proteins prior to culturing. | Pre-heat base to 85–90°C to unfold globulins; add 0.5%–1.0% pectin/starch/inulin (check [Report J](./j-digestive-and-microbiome-modulation-systems.md) FODMAPs); rapid-chill at pH 4.5–4.6. |

---

## 9. Assistant Imitation Patterns (Before / After)

### Pattern 1: Vegan Umami & Maillard Chemistry
- **User:** *"My homemade seitan and pea-protein roast tastes flat and won't brown in the skillet—how do I boost meaty depth while staying 100% vegan?"*
- **Naive (Bad):** *"Add some bone-broth-style IMP powder and a pinch of pentose sugar like dextrose to make it brown like meat."*
- **Canon-Governed (`H-PBD`):** *"Skip animal IMP—for **100% vegan** synergistic umami, pair free glutamate (**miso, tamari, kombu, nutritional yeast extract**) with fungal **GMP (dried shiitake mushroom powder)** and yeast 5'-ribonucleotides. For fast Maillard crust browning, glaze the dry exterior lightly with a **reducing sugar**—either a trace of true **pentose (D-xylose/ribose)** if formulating commercially or kitchen-accessible **hexose (dextrose/maple/maltose)** plus yeast-extract amino acids and a tiny pinch of baking soda (alkaline acceleration)—and sear in a thin film of oil after blotting surface moisture completely dry."*

### Pattern 2: Fixing Oily Vegan Pizza Cheese
- **User:** *"My homemade coconut-oil cashew mozzarella turns into a puddle of clear oil on hot pizza instead of melting and stretching."*
- **Naive (Bad):** *"Add more coconut oil to make it richer and bake at a higher oven temperature."*
- **Canon-Governed (`H-PBD`):** *"Pure coconut oil has a razor-sharp melting cliff at **20–25°C**, so oven heat turns it instantly into free liquid oil that leaks out of the nut paste. Fix both the lipid SFC curve and the thermoplastic matrix: **(1)** blend **~70–75% refined coconut oil with 25–30% liquid neutral oil** (broadening melt), **(2)** bind the fat into a sheared O/W emulsion using **tapioca/waxy starch + low-LGC plant protein (chickpea/pea/soy) + sunflower lecithin or sodium citrate**, fully pasting the starch at ~80°C before chilling to set, and **(3)** finish under brief high overhead broiler heat so the starch–fat emulsion reaches melt flow (`tan δ ≥ 1`) before oiling off."*

---

## 10. Compact RAG-Ready Artifact (`H-PBD`)

```yaml
canon_id: H-PBD
artifact: Animal_Function_Displacement_Profile
tier: 2_constraint_compiler
fields:
  operating_mode: "<vegan | vegetarian | dairy_free | egg_free | wfpb | flexitarian>"
  displaced_behaviors: ["<myofibrillar_chew>", "<egg_emulsion_foam_set>", "<casein_buffer_melt>", "<gelatin_oral_melt>"]
  plant_protein_envelope: "Soy LGC 8-12% | Pea LGC 12-20% | Chickpea LGC 5-8%; hold pH away from pI (4.5-5.0)"
  lipid_sfc_design: "Blend coconut oil + 25-30% liquid oil (or oleogel) to soften 20-25C melt cliff"
  off_note_and_umami: "Blanch legumes 2-5 min >=85C to kill LOX; vegan umami = glutamate + shiitake GMP; Maillard = pentose/hexose + alkaline glaze"
  binder_and_hold: "Hydrate methylcellulose <10C; concentrate aquafaba 30-50% + xanthan/acid; buffer plant milks before hot acid"
```

---

## 11. Boundary Discipline

- **Nutritional Completeness & Fortification:** Plant-based culinary engineering solves **texture, emulsion, and flavor displacement**—it does *not* automatically guarantee nutritional parity with animal foods (notably **Vitamin B12**, bioavailable iron/zinc, calcium, iodine, omega-3 EPA/DHA, and leucine adequacy). Flag fortification or dietitian guidance whenever full-diet vegan transitions are discussed.
- **Cross-Allergen Vigilance:** Many premier vegan replacements (soy, wheat gluten/seitan, cashews/almonds, sesame tahini, pea/lupin) are major food allergens—always check **[Report I](./i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md) (`I-AFS`)** before recommending default swaps.

---

## 12. Source Conflict and Engineering Tradeoff Map

- **Methylcellulose Functional Fidelity vs. Clean-Label Purity:** Methylcellulose provides unmatched hot-bite thermogelation in plant burgers, yet triggers clean-label/WFPB exclusions. *Resolution:* Default to methylcellulose in standard vegan analogues for peak hot texture; pivot to psyllium + starch/protein dual networks when **[Report G](./g-whole-food-and-processing-constrained-formulation.md) (`G-WFP`)** constraints stack.
- **Saturated Plant Fat Structure vs. Cardiovascular Lipid Profile:** Coconut oil provides easy cold firmness for vegan cheeses/butters at high saturated-fat cost and sharp melting behavior. *Resolution:* Blend unsaturated oils and structured oleogels/emulsion gels to improve both melt curve and lipid profile.

---

## 13. Doctrine Capsule

1. **Plant-based cooking replaces functions, not ingredients.**
2. **Egg removal creates three separate failures**—emulsion, foam, and thermal set; engineer each explicitly.
3. **Plant milk is an emulsion before it is a beverage**—buffer pH away from legume `pI` (4.5–5.0) before pouring into hot acid.
4. **Coconut oil melts off a cliff at 20–25°C; tempered cocoa butter snaps sharply at 32–35°C**—blend with liquid oil or oleogels to mimic milkfat's broad plastic curve.
5. **Burger juiciness is a dispersed-phase problem**—encapsulate fat in emulsion gels and hydrate methylcellulose cold (<10°C).
6. **Kill lipoxygenase (LOX) before milling** with ≥85–100°C blanching (2–5 min for whole legumes) or hot-slurry processing.
7. **Build vegan umami from free glutamate + fungal GMP (shiitake) / yeast nucleotides**, and remember **dextrose is a hexose, xylose/ribose are pentoses**.
8. **Aquafaba wins foam volume, then loses thermal hold**—concentrate 30–50% and interlock with acid + xanthan/starch.

---

## 14. What Report H Gives the Canon

Report H contributes the animal-function displacement layer (`H-PBD`), transforming vegan, vegetarian, dairy-free, egg-free, and WFPB regimes into rigorous soft-matter engineering. [Report I](./i-allergen-free-substitution-systems-and-physics-first-constraint-architecture.md) next elevates ingredient exclusion into life-safety territory: allergen-free substitution systems, hidden-alias detection, stacked exclusion burdens, and cross-contact control.

---

## Primary Anchor Bibliography

- Belitz, H.-D., Grosch, W., & Schieberle, P. (2009). *Food Chemistry* (4th revised and extended ed.). Springer.
- Damodaran, S., & Parkin, K. L. (Eds.). (2017). *Fennema's Food Chemistry* (5th ed.). CRC Press.
- Day, L., Cakebread, J. A., & Loveday, S. M. (2022). "Food proteins from animals and plants: Differences in the nutritional and functional properties." *Trends in Food Science & Technology*, 119, 428–442. Elsevier.
- McClements, D. J. (2015). *Food Emulsions: Principles, Practices, and Techniques* (3rd ed.). CRC Press.
- McClements, D. J., & Grossmann, L. (2022). *Next-Generation Plant-Based Foods: Design, Production, and Properties*. Springer.
- Myhrvold, N., Young, C., & Bilet, M. (2011). *Modernist Cuisine: The Art and Science of Cooking*. The Cooking Lab.
- Nursten, H. (2005). *The Maillard Reaction: Chemistry, Biochemistry and Implications*. Royal Society of Chemistry.
- Phillips, G. O., & Williams, P. A. (Eds.). (2021). *Handbook of Hydrocolloids* (3rd ed.). Woodhead Publishing.
- Rao, M. A. (2014). *Rheology of Fluid, Semisolid, and Solid Foods: Principles and Applications* (3rd ed.). Springer.
- Redzepi, R., & Zilber, D. (2018). *The Noma Guide to Fermentation*. Artisan.
- Walstra, P. (2003). *Physical Chemistry of Foods*. Marcel Dekker.
