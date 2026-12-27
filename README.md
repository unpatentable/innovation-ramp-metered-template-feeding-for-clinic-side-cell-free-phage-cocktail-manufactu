# Ramp-Metered Template Feeding for Clinic-Side Cell-Free Phage Cocktail Manufacture

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Cell-Free Systems](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=cell-free-systems)

---

### Why We Invented This Technology
Phage therapy's core bottleneck is treated as a law of nature: everyone assumes a bacteriophage can only be made by infecting live cultures of the very pathogen it kills, so every personalized phage must be amplified on a patient's own multidrug-resistant isolate in a BSL-2 lab, then laboriously stripped of host endotoxin and debris — which is why compassionate-use cases take 4-12 weeks and fewer than a few thousand patients worldwide have ever been treated, while ~1.14 million people die annually from directly attributable antimicrobial resistance and hundreds of thousands more lose limbs, joints or lungs to infections their antibiotics no longer touch. Cell-free lysate and reconstituted (PURE) systems have now assembled infectious T7, T4, phiX174 and clinically relevant Salmonella/E. coli/Shigella phages straight from synthetic DNA in hours with no host cell, meaning the host-propagation step is an engineering legacy, not a requirement — yet nobody has built the DNA-to-dose manufacturing route, so hospital pharmacies still have nothing between 'culture the pathogen for a month' and 'nothing'. The assumption persists because phage biology training, regulatory precedent and existing phage-bank business models all presuppose amplification on a host, and no commercial actor profits from a route that lets any hospital print its own phage cocktail from a sequence file.

### The Innovation
## Abstract
Cell-free (TXTL) synthesis of infectious bacteriophage from DNA alone is proven, but is practiced as a single-shot batch reaction whose yield collapses when template is over-dosed and whose shared ribosome pool cannot serve a multi-phage cocktail. This innovation transplants three control laws from intelligent transportation systems into a continuous-exchange cell-free reactor: (i) ALINEA-style ramp metering of template DNA infusion against a measured "translational occupancy" signal held at the flux-maximizing critical load; (ii) Webster-style phase sequencing that time-division-multiplexes two to four phage genomes through one reaction with all-red clearance intervals preventing heterologous packaging; and (iii) California-algorithm differential incident detection comparing upstream RNA and downstream protein reporters to classify and auto-rescue stalls. Result: a same-day, benchtop, host-free personalized cocktail.

## Background & Prior Work
Phage therapy today is built on amplification of candidate phages on live cultures of the patient's own multidrug-resistant isolate, followed by endotoxin removal — a 4–12 week path. Cell-free synthesis falsified the necessity of a live host: Shin & Noireaux (2012) assembled T7 in TXTL; Rustad et al. (2018) added T4; Emslander, Vogele et al. (2022, *Cell Chem Biol*) produced therapeutic phages against multidrug-resistant targets from DNA in ~4 h, reporting titers on the order of 10⁸ PFU/mL for several phages; PHEIGES (2024) reached 10¹⁰–10¹¹ PFU/mL for T7; Brooks et al. (2023) raised yields by engineering the extract strain. All of these are **constant-composition batch reactions** with manually chosen, fixed template concentration, one genome per tube. Cell-free resource competition is itself well documented (Siegal-Gaskins 2014; Borkowski 2018), but is treated as a *characterization* problem, not a *real-time actuation* problem. No prior work closes a feedback loop from a translational-capacity sensor onto template infusion rate, nor schedules multiple phage genomes through one shared ribosome pool.

**Incumbent and margin (plain sentence):** against today's real practice — propagate on the patient's own isolate for 4–12 weeks — and against batch TXTL at ~10⁸ PFU/mL, this design targets ≥10× volumetric titer and a complete three-phage cocktail from a single 2–5 mL cartridge in one working day, i.e. a 10–100× reduction in extract consumed per treatment course (engineering estimate, derived below).

## Competitive Landscape & Strategic Edge
Invitris (TUM spin-out) commercializes in-vitro phage production; Adaptive Phage Therapeutics, Locus, Armata, BiomX and Phaxiam rely on conventional host propagation plus banked libraries; Germany's SPRIND "Phage 2030" program explicitly flags per-phage yield optimization for non-*E. coli* ESKAPE targets as the bottleneck. Every player optimizes *chemistry* (extract strain, energy mix, genome engineering). The industry blind spot is **operations research**: the reaction is a shared-capacity transport network with a fundamental diagram, a capacity drop, and conflicting flows, and 50 years of mature traffic-control mathematics address exactly that topology. Control software plus a $3k off-the-shelf dialysis-cartridge rig is cheaper to deploy and extract-lot-agnostic, giving it a strategic edge over strain-engineering moats.

## Core Concept

**1. The fundamental diagram of a cell-free reaction.** Plot virion production flux *q* (PFU·mL⁻¹·min⁻¹) against template load *k* (nM genome equivalents). Flux rises roughly linearly, peaks at a critical load *k*꜀, then *falls* — RNA polymerase, ribosomes, amino acids and energy regenerate at finite rate, so excess template yields incomplete capsid stoichiometry, orphan subunits, aggregates and inorganic-phosphate accumulation. This is structurally identical to the traffic flow–density curve with its post-capacity drop. Conventional practice picks one *k* by titration and holds it, which is guaranteed suboptimal because *k*꜀ drifts as the reaction depletes.

**2. The loop detector.** A fixed 0.3–1.0 nM "capacity probe" cassette, orthogonal to the phage's promoters (E. coli σ70 promoter; phage genomes that carry their own T7/T4-type RNAP are therefore probed on the shared translational, not transcriptional, resource), encodes a Broccoli aptamer in its 5′ UTR and a fast-maturing fluorophore (mNeonGreen or mScarlet-I) in its ORF. Two slopes are read every 30 s by a two-channel inline fluorometer (470/515 nm with 10 µM DFHBI-1T; 570/610 nm): *u(k)* = dF_RNA/dt (upstream detector) and *d(k)* = dF_protein/dt (downstream detector). Normalized translational occupancy is

  o(k) = 1 − d(k)/d₀,

where d₀ is the probe-only slope from a template-free reference well on the same cartridge at the same time point. Occupancy is dimensionless, 0 = idle, 1 = saturated.

**3. ALINEA metering of template.** Template DNA (plasmid, PCR amplicon protected with GamS, or phi29 rolling-circle product) is infused by syringe pump at rate *r* (pM·min⁻¹) under the integral law

  r(k+1) = r(k) + K_R·[ô − o(k)], clipped to [0, r_max],

with sample period T = 2–5 min, gain K_R ≈ 20–70 pM·min⁻¹ per unit occupancy, and target critical occupancy ô determined once per extract lot (typically 0.55–0.75) from a one-time flux-vs-load calibration run on 8 parallel 10 µL wells. r_max is set so cumulative infusion volume stays below 2%/h of chamber volume. Because ALINEA is integral-only it is robust to the unmodeled, lot-varying gain between template and occupancy — the same reason it outperformed demand-capacity ramp control on freeways. **Capacity-drop hysteresis** is handled explicitly: if o > 0.85 for three consecutive samples, the controller executes a *queue flush* — r → 0 for 12–18 min with dialysis exchange flow doubled — rather than merely trimming r, because aggregated intermediates and phosphate do not clear by load reduction alone.

**4. Continuous-exchange chamber.** The reaction occupies the 2–5 mL inner chamber of a standard 10 kDa MWCO dialysis cartridge against 20–50 mL of feeding buffer (amino acids, NTPs, 3-PGA or creatine phosphate, Mg²⁺/K⁺ at lot-optimized 3–6 mM/60–120 mM), 29 °C, gentle rocking. The size separation is the key enabling physics: assembled virions (50–100 nm, ≥10⁸ Da) are quantitatively retained while substrates enter and inhibitory phosphate/lactate leave. CECF is known to extend productive lifetime from ~2 h to 10–20 h and raise protein yields several-fold over batch; that protein-mass budget is exactly what sets the virion ceiling (a 2×10⁸ Da virion at 10¹² particles/mL consumes ~0.33 mg/mL of correctly assembled protein, so 1–5 mg/mL CECF protein capacity permits 10¹¹–10¹² PFU/mL at particle:PFU ratios of 10–100).

**5. Phase-sequenced cocktail assembly.** Co-expressing two genomes in one pot invites cross-packaging and resource deadlock. Instead, genomes are granted **exclusive green phases**. Per-genome saturation flow s_i (PFU·min⁻¹ at ô) is measured in calibration; for a desired cocktail ratio q_i, green times follow a Webster-type allocation

  g_i = (C − L)·(q_i/s_i)/Σ_j(q_j/s_j),

with cycle length C = 60–120 min and lost time L = Σ of **clearance intervals** of 8–15 min (r = 0, exchange flow ×2) inserted between phases so in-flight capsids finish packaging their own genome before the next template enters. Residual template from the prior phase is suppressed by phase-specific inducible transcription (e.g., genome i's early genes driven from an orthogonal T7/T3/SP6 promoter whose polymerase is supplied as purified protein only during phase i) plus clearance-interval dialysis.

**6. Differential incident detection.** Borrowing the California algorithm's upstream/downstream occupancy-difference plus persistence test: compute Δ = [u(k) − d(k)]/u(k). Sustained Δ > 0.25 across three samples = downstream jam (ribosome/energy limitation) → bolus of energy mix + amino acids, exchange ×2. Sustained *fall in u* with stable Δ = template degradation → add GamS/EcoRI-methylated template, step r up. Both slopes falling with Mg²⁺-responsive recovery = phosphate accumulation → exchange ×3. Each rule is a two-line firmware action with no new hardware.

**7. Same-day patient-specific front end.** Pre-synthesized, lyophilized backbone genomes for ESKAPE-targeting lytic phages are held on-site; the only patient-specific step is swapping the receptor-binding/tail-fiber module by Golden Gate assembly (3 h) against the sequenced isolate, followed by phi29 rolling-circle amplification to template-grade DNA (2 h) — no cloning, no live host. An in-silico **admissibility gate** (integrase, AMR, toxin, and lysogeny-marker screen) must pass before the pump is unlocked; the controller refuses templates failing the screen.

## Physics & Logical Feasibility
Every element is established: TXTL phage assembly (Shin/Noireaux; Rustad; Emslander; PHEIGES), CECF dialysis cell-free (Spirin 1988 and commercial CECF kits), Broccoli/DFHBI-1T real-time transcription readout, and integral feedback control. Mass balance closes: the flux ceiling is set by extract protein productivity, not by the controller, so claimed titers (10¹⁰–10¹² PFU/mL) sit inside the 1–5 mg/mL protein budget at realistic particle:PFU ratios. Energy balance is enforced by continuous 3-PGA/creatine-phosphate resupply and phosphate removal across the membrane. Critical assumptions: (a) the flux–load curve is genuinely non-monotonic for the chosen phage (testable in one calibration plate); (b) probe occupancy correlates with virion flux limitation, not merely with bulk protein; (c) clearance intervals of 8–15 min exceed capsid packaging time (T7 packaging is minutes-scale).

## Implementation Readiness & Key Constraints
Phase 1 (0–9 months): measure flux-vs-load fundamental diagrams and extract occupancy–flux correlation for T7 plus one *Klebsiella*/*Pseudomonas* phage; validate the probe against plaque assay. Phase 2 (9–20 months): close the ALINEA loop on a dialysis cartridge with two syringe pumps, Peltier block and microcontroller — all catalog parts. Phase 3 (20–36 months): phase-sequenced three-phage cocktails; GMP-adjacent documentation. Chief dependencies: residual LPS from *E. coli*-derived extract still requires removal (ClearColi-type or engineered extract strains, plus single-step anion-exchange/Triton X-114 polishing); phage-specific assembly chaperone requirements; regulatory treatment of software-controlled, lot-variable manufacture under hospital-exemption/magistral pathways.

## Utility & Purpose
It converts personalized phage therapy from a 4–12 week artisanal pipeline into a one-day, host-free, cartridge-scale procedure. Beneficiaries: patients with prosthetic joint infections, diabetic foot osteomyelitis, cystic fibrosis *Pseudomonas*, carbapenem-resistant bloodstream infections, and burn-unit patients — and, critically, hospitals in settings with no BSL-2/3 capacity to culture the patient's own pathogen at scale. Immediate research use: any cell-free application where shared-resource congestion limits output (virus-like particles, multi-enzyme pathways, synthetic minimal cells).

## Potential Applications & Impact
The controller generalizes: AAV/VLP cell-free assembly, cascade biocatalysis, and multiplexed cell-free biosensors all face the same shared-translation congestion. Phase sequencing offers synthetic biology a general primitive — temporal multiplexing of one translational resource across mutually incompatible programs — that replaces orthogonalization engineering with scheduling. Ripple effects: it reframes cell-free systems as controllable process plants rather than one-shot assays, invites the transfer of further ITS tools (variable speed limits as inducer ramping, dynamic traffic assignment for pathway flux), and shortens the resistance arms race by making phage re-targeting a same-day software-and-cartridge operation.

## Market/Adoption Feasibility
Bill of materials is dominated by extract and energy mix; a 10–100× reduction in reaction volume per course is the economic unlock, since extract — not hardware — is the recurring cost. The rig itself (two pumps, cartridge, two-channel fluorometer, Peltier, microcontroller) is assemblable for low thousands of dollars from existing catalog parts. Adoption path runs through compassionate-use/magistral hospital pharmacy programs already operating in Belgium, Germany, Australia and US INDs, which are the natural first sites because they already hold the clinical relationships and the sequencing capacity.

## Risk & Counterarguments
Principal risks: the flux–load curve may be weakly non-monotonic for some phages, reducing the controller to modest gains; probe fluorescence may track bulk translation while assembly, not translation, is limiting; clearance intervals may be insufficient to prevent genome cross-packaging in phages with permissive headful packaging. Residual extract LPS means purification is reduced, not eliminated. Regulators may resist lot-variable, feedback-defined manufacture; releasing the control firmware and calibration protocol openly, with per-run logs as batch records, is the mitigation. Ethically, the admissibility gate and strict lytic-only scope are mandatory, non-optional components.

## Open Questions & Future Research Directions
Does critical occupancy ô transfer across extract lots, or must it be recalibrated each lot? Can occupancy be read label-free (inline light scattering, or mRNA/ribosome-profiling proxies) to free the fluorescence channels? What is the true packaging-completion time distribution that sets minimum clearance intervals? Can model-predictive control (a cell-transmission-model analog of transcription→translation→assembly stages) outperform integral ALINEA? Extension to capsid-stage actuation — metering purified scaffolding/terminase protein as a second "on-ramp" — is the obvious next layer.

## Novelty Threshold Justification
**High novelty.** Closest prior art — [Emslander et al. 2022](https://www.cell.com/cell-chemical-biology/fulltext/S2451-9456(22)00235-5), [PHEIGES](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10933291/), and [Brooks et al. 2023](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10443043/) — all establish host-free phage synthesis but in fixed-composition batch with one genome per reaction and no feedback; resource-competition literature characterizes congestion without actuating on it. New here: (1) an occupancy sensor defined as normalized reference-probe synthesis-rate depression, (2) ALINEA integral metering of template DNA to a critical-occupancy setpoint with explicit capacity-drop/hysteresis flush, (3) Webster-allocated exclusive green phases with all-red clearance intervals for single-reactor cocktails, and (4) upstream/downstream differential incident classification with persistence testing.

## References & Prior Art Checks
Shin & Noireaux 2012 (T7 in TXTL); Rustad et al. 2018 (T4 in TXTL); Emslander/Vogele et al. 2022, *Cell Chem Biol* 29:1434; PHEIGES 2024 (PMC10933291); Brooks et al. 2023 (PMC10443043); Ando et al. 2015 (modular host-range swapping); Spirin et al. 1988 (continuous-exchange cell-free); Siegal-Gaskins et al. 2014 and Borkowski et al. 2018 (cell-free resource competition); Papageorgiou et al. 1991 (ALINEA); Payne & Tignor 1978 (California incident-detection algorithm); Webster 1958 (signal settings); Daganzo 1994 (cell transmission model); [SPRIND Phage 2030](https://www.sprind.org/cms/uploads/Summary_Phage2030_0ebf7be2bf.pdf).

**Prior art searched:**
1. "cell-free synthesis of personalized therapeutic phages ESKAPE Emslander Invitris yield PFU/mL" → Emslander 2022 (~10⁸ PFU/mL, 4 h), PHEIGES (10¹⁰–10¹¹ PFU/mL T7), Brooks 2023, SPRIND Phage 2030.
2. "feedback control template DNA feeding cell-free protein synthesis ribosome resource competition reporter occupancy" → resource-competition characterization and modeling only (Del Vecchio/Murray; arXiv 1307.0178, 1508.02408); no closed-loop template metering found.
3. "continuous exchange fed-batch cell-free TXTL bacteriophage production yield improvement dialysis reactor" → the search tool returned a platform error and no results; CECF claims above rest on recall (Spirin 1988 and commercial CECF practice) and are labelled accordingly.

Sources: [Cell Chem Biol](https://www.cell.com/cell-chemical-biology/fulltext/S2451-9456(22)00235-5) · [PHEIGES](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10933291/) · [Brooks et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10443043/) · [SPRIND](https://www.sprind.org/cms/uploads/Summary_Phage2030_0ebf7be2bf.pdf) · [Phage therapy Germany 2023](https://www.mdpi.com/1999-4915/15/2/588) · [Biomolecular Feedback Systems](http://www.cds.caltech.edu/~murray/books/AM08/pdf/bfs-competition_24Jun2025.pdf) · [Ribosome competition model](https://arxiv.org/pdf/1508.02408) · [Cell-free circuit resource use](https://arxiv.org/pdf/1307.0178)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ramp-metered-template-feeding-for-clinic-side-cell-free-phage-cocktail-manufacture)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ramp-metered-template-feeding-for-clinic-side-cell-free-phage-cocktail-manufacture)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ramp-metered-template-feeding-for-clinic-side-cell-free-phage-cocktail-manufacture)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ramp-Metered-Template-Feeding-for-Clinic-Side-Cell-Free-Phage-Cocktail-Manufacture.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ramp-Metered-Template-Feeding-for-Clinic-Side-Cell-Free-Phage-Cocktail.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ramp-Metered-Template-Feeding-for-Clinic-Side-Cell-Free-Phage-Cockta.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/WQ8ZOvEyQxplP3c3fglP47Ld1vM-W-4iK2XhBB-g0vc)
- [View Implementation Guide on Arweave](https://arweave.net/LakZ-BKWGqm2Bsu2x5KNwWnA2sQX0b9jlCZk3pEgxGY)

**Suggested Citation:**
> Unpatentable.org (2026). *Ramp-Metered Template Feeding for Clinic-Side Cell-Free Phage Cocktail Manufacture.* Defensive Publication Series.
> https://unpatentable.org/innovation/ramp-metered-template-feeding-for-clinic-side-cell-free-phage-cocktail-manufacture

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Cell-Free Systems",
  "published": "2026-12-27",
  "arweave_main_tx": "WQ8ZOvEyQxplP3c3fglP47Ld1vM-W-4iK2XhBB-g0vc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "LakZ-BKWGqm2Bsu2x5KNwWnA2sQX0b9jlCZk3pEgxGY",
  "value_unlocked": "$188B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
