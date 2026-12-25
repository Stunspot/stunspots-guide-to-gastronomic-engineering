# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 8 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `C, J`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 43 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 10 source reports.
  - Converted 49 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 3 compiled packs (`261 KB`), and the omnibus (`261 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive food-science accuracy, food-safety, citation-hygiene, packaging, and canon-wide architectural unification pass across all 10 source reports, 3 compiled packs, the omnibus, and repository metadata.

- **Repository & Packaging Hygiene:**
  - Removed duplicate `README copy.md` carrying obsolete `CC BY-NC-SA 4.0` license terms and removed internal non-public `COPY_CONTEXT.md`.
  - Fixed broken scheme-less `stunspot.com/#guides` link in `README.md`.
  - Reconciled license metadata strictly to **Creative Commons Attribution 4.0 International (`CC BY 4.0`)** across all manifests and metadata files while preserving Zenodo DOI `10.5281/zenodo.21039241`.
  - Fixed copy-paste out-of-scope domain wording in `SECURITY.md` to match culinary, food-safety, allergen, and clinical-nutrition boundaries.
  - Restored complete file inventory (including `.github/` workflows/templates) and source-to-output mappings in `MANIFEST.md` and `manifest.json`; synchronized `CITATION.cff`, `STATUS.md`, `docs/`, and `knowledge-packs/README.md` (removing raw `[KNOWLEDGE]` bracket labels).
  - Scrubbed internal draft codenames and inadvertent location-specific personalization references from the corpus.
  - Deterministically recompiled all 3 compiled packs and the omnibus from the 10 canonical source reports with clean Volume/Omnibus headings, valid GFM TOC anchors, resolved 2-report compiled-pack parity drift (Reports D and G), and uniform LF line endings across all text files.
- **Substantive Food-Science, Chemistry, Safety & Structural Repairs (Reports A–J):**
  - **Report A (`A-FPL`, `A-SAF`):** Separated terrestrial muscle (myosin ~50–58°C, actin ~74–82°C) from cold-water fish denaturation curves (~35–45°C myosin); fixed TRPM8 vs. TRPA1 chemesthesis pairing; separated vegetative pasteurization (USDA FSIS 6.5-/7.0-log₁₀) from *Clostridium botulinum* spore control (non-proteolytic growth down to 3.3°C, FDA two-stage cooling and cook-chill ROP rules); repaired typos and floating periods.
  - **Report B (`B-CLM`) & Report C (`C-EPR`):** Replaced hallucinated nanoparticle "corralled supercooled" physics with semi-crystalline fat Solid Fat Content (SFC) networks and amorphous `T_g` transitions; repaired broken Michaelis–Menten formulas (`[S]` restored); corrected `"magnetically neutralizes"` to electrostatic Debye shielding; fixed collagen hydrolysis vs. starch gelatinization terminology and pectin β-elimination/PME ranges; fixed broken ASCII retention curve, volume-numbering collision, and headspace viscosity protocol.
  - **Report D (`D-GLC`):** Removed accidentally appended full duplicates of Reports E and F (~560 duplicated lines); corrected inverted Damköhler number (`Da >> 1` = diffusion/mass-transfer limited); fixed ketogenic fat proportion (70%–80% of energy, not total food mass); anchored canonical `GL = (GI × available_carb_g) / 100` (eliminating uncalibrated `19.27` intercept); fixed xylitol GI tolerance and added veterinary dog-toxicity warning; flagged maltitol's GI 35–52 trap and realistic sorbitol tolerance caps; added clinical diabetes/electrolyte boundary guardrails.
  - **Report E (`E-HPS`):** Fixed copy-pasted soy globulin names (`glycinin`/`β-conglycinin`) on pea protein to pea's actual **legumin (11S) and vicilin (7S)**; corrected whey thermal unfolding temperatures (α-lactalbumin ~62–65°C, β-lactoglobulin ~70–78°C); calibrated bariatric protein-density targets and oral chalkiness threshold (~20–30 µm); fixed typos (`ranslated`, stray parentheses) and removed geographic personalization leak.
  - **Report F (`F-CDE`):** Fixed critical Maillard chemistry inversion (L-cysteine *inhibits* melanoidin browning via colorless thiazolidines like TTCA rather than boosting browning—routed browning recovery to D-allulose/alkaline glaze); updated `TAS2R44` to current HGNC **`TAS2R31`** alongside `TAS2R43`; corrected gummy potato puree physics (mechanical amylose cell rupture); removed off-domain AI-foam hype and arbitrary blog heuristics; distinguished interfacial film stability from bulk drainage viscosity.
  - **Report G (`G-WFP`):** Fixed inverted pectin methylesterase (PME) kinetics (PME activates ~55–65°C for firming and *denatures* ≥85–90°C, where pectin solubilization/β-elimination softens purees); repaired broken coconut-flour hydration ratio (6 eggs + 1 cup liquid belongs to 1 full cup coconut flour, not 1/4 cup); corrected fermentation preservation mechanism (low pH <4.6, *not* low `a_w`); reframed warm hollandaise holding (49–55°C) strictly under FDA 4-hour Time as a Public Health Control (TPHC) discard rules.
  - **Report H (`H-PBD`):** Corrected dextrose classification (**hexose**, not pentose; true pentoses are xylose/ribose); replaced animal-derived IMP with strictly vegan fungal **GMP (shiitake)** + yeast nucleotides; corrected muscle myoglobin vs. blood hemoglobin; separated tempered cocoa butter's sharp melt (~32–35°C) from milkfat's broad melt curve; corrected pea/fava aqueous denaturation curves and whole-legume LOX blanching duration (2–5 min ≥85°C); avoided colliding `TG` acronym for tamarind seed gum.
  - **Report I (`I-AFS`):** Updated statutory frameworks to **US Top-9 (FALCPA + FASTER Act 2023 adding Sesame)**, **FDA Edition 5 Allergen Guidance (2025 removing coconut from US statutory tree nuts while preserving clinical exclusion)**, **EU Top-14**, and **Codex <20 ppm gluten**; fixed dangerous **Dairy-Free ≠ Lactose-Free** and **Celiac GF ≠ IgE Wheat Allergy** conflations; moved `arachis oil` out of Tree Nuts to Peanut; replaced dangerous sanitizer-only allergen claims with mandatory **wet detergent washing + mechanical scrubbing + potable rinse (+ ELISA/protein swab verification)**; flagged `zein = corn` cross-constraint collisions.
  - **Report J (`J-DMB` + Canon-Wide Unification):** Repaired four broken Google-Docs image references (`![][image17]`–`![][image20]`); added mandatory ***Clostridium botulinum* cold-storage/straining safety controls** for homemade garlic/allium-infused oils and corrected thermally formed lipophilic organosulfur volatiles; corrected asafoetida (hing) dosage (pinch–1/8 tsp) and flagged **hidden wheat-flour filler** in commercial compounded hing; fixed probiotic thermal survival (<45°C folding; thermophilic yogurt incubates at 42–45°C) and refrigerated multi-week viability (≤4°C at pH 4.5–4.6); built the **Canon-Wide Execution Layer** unifying all 11 Canon IDs (`A-FPL` through `J-DMB`), the Multi-Constraint Routing Matrix, the 5-Level Safety Precedence Hierarchy, the Cross-Report Collision Resolution Matrix, and the Formulation Verification Test.
- **Citation & Formatting Hygiene:**
  - Purged 900+ unvetted Deep Research link dumps (including Reddit, Scribd, Medium, Blogspot, forum, AI-hype, plastic-recycling, fuel-additive, and cattle-feed mismatches), bare fused Google-Docs superscript numerals, and raw inline LaTeX across all 10 reports.
  - Replaced noisy link dumps with curated, verifiable **Primary Anchor Bibliographies** (one work = one explicit publisher/journal/standard body per entry) and standardized operational structure (Abstract, Inherited Foundations, Before/After Imitation Patterns, RAG-Ready Artifacts, Boundary Discipline, Source Conflict Maps, Doctrine Capsules, and Canon Handoffs) across all 10 reports.

## v1.0 — 2026-06-28

Initial public canon release.

- Added 10 canonical source reports under `knowledge-packs/by-report/`.
- Added 3 compiled upload packs under `knowledge-packs/compiled-packs/`.
- Added 1 omnibus file under `knowledge-packs/omnibus/`.
- Added navigation and usage guidance under `docs/`.
- Added release metadata: `MANIFEST.md`, `manifest.json`, `STATUS.md`, `CITATION.cff`, and `LICENSE.md`.
- Added Zenodo archive citation (`10.5281/zenodo.21039241`).
