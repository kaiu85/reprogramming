# Research note: Epigenetic / partial reprogramming for recovery after stroke and myocardial infarction

**Date:** 2026-12-30
**Prepared in:** Mistral Vibe research session (web research) for Kai — prospective research-focused startup
**Team context:** MD/PhD with focus on machine learning & computational biology; co-founder is a pediatric oncologist with strong wet-lab skills in CRISPR / prime editing, in vitro and in vivo (CAR-T etc.)
**Core question:** Are there companies actively working on epigenetic reprogramming treatments — e.g. phasic (targeted) overexpression of transcription factors in target tissues via targeted LNP delivery — to address recovery after **stroke** or **myocardial infarction (MI)**, similar to what NewLimit is developing (renal epithelial dysfunction, chronic hepatic injury, T-cell dysfunction)?

> **⚠️ Disclaimer.** All findings below were collected via web search on 2026-12-30. Several sources are AI-synthesized search summaries or market-report aggregators rather than primary sources. Funding figures, trial statuses, dates and company claims should be **verified against primary sources** (company press releases, ClinicalTrials.gov, peer-reviewed papers, patent databases) before being used in any scientific, investment or legal decision. Items marked **⚠️** are especially uncertain or unverified.

---

## 1. Executive summary

- **Yes, companies exist in the broader space — but the exact niche (targeted LNP delivery of transcription factors in a phasic/transient regime for post-stroke / post-MI recovery) appears unoccupied.** Incumbents each cover only half of the concept:
  - *Partial reprogramming / age-reset companies* (NewLimit, Life Biosciences, Altos, Retro, Turn Bio, YouthBio) mostly target **aging indications** (liver, eye, brain aging) — not acute ischemic injury.
  - *Direct lineage-reprogramming companies for heart/brain* (Tenaya, NeuExcell) target **post-MI / stroke** but use **AAV** (persistent expression), not transient LNP-mRNA.
- **NewLimit's modality is exactly the concept in question:** mRNA encoding transcription-factor cocktails delivered via LNP, **transiently expressed**, liver-first, redosable.
- **The phasic/pulsatile idea is well supported by literature:** cyclic OSK(M) expression (e.g. 2 days on / 5 days off) avoids the teratomas and mortality seen with continuous expression.
- **Genentech/Roche has no public reprogramming program**, but owns every adjacent platform (AAV via Spark, ML-designed capsids via Dyno, mRNA-LNP via BioNTech, BBB "brain shuttle") and has an explicit cardiovascular/renal/metabolic partnering mandate → potential **partner/acquirer, not direct competitor**.
- **Hard problems for a startup here:** extrahepatic delivery to heart/brain, cell-type specificity within tissue, in-vivo pulse control/redosing, safety in the inflamed post-ischemic milieu, capital intensity.

---

## 2. Partial / epigenetic reprogramming landscape (aging-focused incumbents)

| Company | Modality | Focus | Stage (as reported, Dec 2026) |
|---|---|---|---|
| **NewLimit** | **LNP-mRNA, transient TF cocktails** (<10 factors, AI-guided) — exactly the concept in question | Liver first; aging indications (user-cited: renal epithelial dysfunction, chronic hepatic injury, T-cell dysfunction) | Preclinical; age reversal shown in old human liver cells ex vivo; **$435M Series C (June 2026)** ⚠️; first human trial planned **2027** ⚠️ |
| **Life Biosciences** | AAV2-OSK partial epigenetic reprogramming (doxycycline-inducible) | **ER-100** for optic neuropathies (retinal ganglion cells); brain programs preclinical | **First human dosing reported 2026** ⚠️; FDA IND clearance; ~$80M raise ⚠️; only company with human partial-reprogramming data |
| **Altos Labs** | In vivo + ex vivo reprogramming | Broad aging; ex vivo organ rejuvenation, AI-driven discovery | Preclinical; best-funded (reports vary ~$3B–$6B ⚠️) |
| **Retro Biosciences** | Diversified pipeline; lead program RTR242 is **autophagy-targeted, not reprogramming** | Aging | Entered clinic late 2025 (RTR242) ⚠️; reprogramming programs preclinical; ~$1B Series A ⚠️ |
| **Turn Biotechnologies** | mRNA-based reprogramming | Aging | Early stage; less public clinical progress |
| **YouthBio Therapeutics** | AAV-OSKM, **transient expression in brain** (YB002) | Alzheimer's | Preclinical; encouraging FDA feedback reported ⚠️ |
| **Triple Helix Science** ⚠️ | Claimed first **intranasal** Yamanaka-factor (Oct4/Sox2/KLF7 ⚠️) administration in human brain | Stroke- / dementia-related decline | **Fringe / unverified** — treat with strong caution |

Key sources: [newlimit.com](https://www.newlimit.com/), [Contrary Research report](https://research.contrary.com/report/newlimit), [Kimmel interview](https://research.contrary.com/report/jacob-kimmel-reprogramming-age-without-reprogramming-type), [NewLimit 2024 year in review](https://blog.newlimit.com/p/2024-year-in-review), [BioPharma Wire on $435M Series C](https://biopharmawire.com/2026/06/19/newlimit-raises-435-million-on-evidence-of-age-reversal-in-human-liver-cells-plans-first-clinical-trial/), [Helena](https://www.helena.org/projects/newlimit), [Life Biosciences ER-100 IND press release](https://www.lifebiosciences.com/lifebiosciences-announces-fda-clearance-of-ind-application-for-er-100-in-optic-neuropathies/), [BioSpace](https://www.biospace.com/press-releases/life-biosciences-announces-fda-clearance-of-ind-application-for-er-100-in-optic-neuropathies), [BiopharmaTrend](https://www.biopharmatrend.com/news/life-biosciences-gets-80m-as-cellular-rejuvenation-enters-the-clinic-1551/), [Nature Biotechnology on FDA go-ahead](https://www.nature.com/articles/s41587-026-03037-z), [Fight Aging! on brain trial](https://www.fightaging.org/archives/2026/12/a-little-more-on-the-recent-partial-reprogramming-gene-therapy-trial-targeting-the-brain/), [Longevity.Technology](https://longevity.technology/news/is-this-the-first-partial-epigenetic-reprogramming-therapy-for-the-brain/), [ longevity market report (aggregator ⚠️)](https://www.globenewswire.com/news-release/2026/10/30/3392356/28124/en/epigenetic-reprogramming-longevity-therapeutics-global-market-report-2026-capture-16-14b-ai-and-cell-reprogramming-growth-as-retro-biosciences-altos-labs-and-newlimit-lead.html), [Cell Rejuvenation Milestone Tracker ⚠️](https://newmarketpitch.com/blogs/news/longevity-cell-rejuvenation-milestone-tracker).

---

## 3. Cardiac / post-MI: direct & partial reprogramming

### Companies
- **Tenaya Therapeutics** — the closest commercial program to post-MI reprogramming:
  - **AAV-delivered direct cardiac reprogramming**: cardiac fibroblast → cardiomyocyte.
  - Optimized cocktail: internally deleted myocardin (**MyΔ3**) + **ASCL1** + **miR-133** (earlier work used **GMT** = Gata4, Mef2c, Tbx5).
  - Fibroblast-selective targeting designed to **avoid expression in existing cardiomyocytes**.
  - Preclinical in mice, rats, **pigs**; data published in *Circulation*; candidate selection ongoing; **no human trials** for the reprogramming program as of Dec 2026 ⚠️. Other AAV cardiac programs (TN-201, TN-401) in Phase 1b/2a.
  - Sources: [Tenaya — Our Science](https://www.tenayatherapeutics.com/our-science/), [*Circulation* preclinical data press release](https://investors.tenayatherapeutics.com/news-releases/news-release-details/tenaya-therapeutics-publishes-preclinical-data-circulation), [ASGCT 2020 poster (PDF)](https://www.tenayatherapeutics.com/wp-content/uploads/ASGCT-2020_Cardiac-Direct-Reprogramming-Gene-Therapy-for-Ischemic-Injury.pdf), [Srivastava / PAS](https://www.pas.va/en/publications/scripta-varia/sv153pas/srivastava.html).
- **BIORECAR** (EU H2020 project) — biomaterial-based platform + direct reprogramming of human cardiac fibroblasts into cardiomyocytes for in vivo cardiac reprogramming. [CORDIS project 772168](https://cordis.europa.eu/project/id/772168).
- Cell-therapy comparators (not reprogramming): **BlueRock Therapeutics** (iPSC-derived cardiomyocytes), **CellProthera** (ProtheraCytes, autologous). [PatentVest cardiac cell therapy overview ⚠️](https://www.patentvest.com/news/cardiac-cell-therapy/).

### Academic evidence
- **2026, *J Mol Cell Cardiol*:** intramyocardial **AAV-OSK** partial reprogramming induces cardiomyocyte dedifferentiation, overcomes cytokinesis barriers, promotes endogenous cardiac regeneration after MI in mice; reduced scarring, improved function. [JMCC abstract](https://www.jmcc-online.com/article/S0022-2828(26)00056-8/abstract), [Lifespan.io coverage](https://lifespan.io/reprogrammed-cardiomyocytes-soften-the-blow-in-heart-attack/).
- **LNP-delivered circRNA / miRNA** reprogramming of cardiac fibroblasts post-MI reported in search syntheses ⚠️ (verify primary paper).
- **Direct reprogramming improves cardiac function and reverses fibrosis in chronic MI** (*Circulation*): [CIRCULATIONAHA.121.058655](https://www.ahajournals.org/doi/10.1161/CIRCULATIONAHA.121.058655).
- Reviews: [*Advanced Science* 2026 — In Vivo Direct Reprogramming](https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.77370) ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13591340/)); [*Aging Cell* — organ-specific dedifferentiation & epigenetic remodeling](https://onlinelibrary.wiley.com/doi/10.1111/acel.70268) ([PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12610414/)); [*npj Regenerative Medicine* 2025 review](https://www.nature.com/articles/s41536-025-00394-2); [PubMed 34193320](https://pubmed.ncbi.nlm.nih.gov/34193320/); [BCM cardiac regeneration](https://www.bcm.edu/departments/surgery/research/cardiac-engineering-regenerative-therapeutics/cardiac-regeneration); [Frontiers — AI-guided direct cardiac reprogramming 2026](https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2026.2059221/full).
- hiPSC-cardiomyocyte MI models / transplantation (disease modeling & cell therapy, incl. Genentech gRED-adjacent work): [PubMed 42790424](https://pubmed.ncbi.nlm.nih.gov/42790424/), [ScienceDirect S2666379126004969](https://www.sciencedirect.com/science/article/pii/S2666379126004969), [Stem Cell Res Ther 2020](https://stemcellres.biomedcentral.com/articles/10.1186/s13287-020-01811-7), [PubMed 34302665](https://pubmed.ncbi.nlm.nih.gov/34302665/), [*Circulation* — iPSC-CM + endothelial cells regenerate infarcted heart in mice & NHP](https://www.ahajournals.org/doi/10.1161/CIRCULATIONAHA.122.061736).

---

## 4. Brain / post-stroke

- **NeuExcell Therapeutics** — clinical-stage; **ATN (Astrocytes-to-Neurons™) platform**: AAV-**NeuroD1**-mediated in vivo conversion of reactive astrocytes into functional neurons. **Clinical trials in stroke, Alzheimer's disease and glioma** (China-based) ⚠️ (verify on ClinicalTrials.gov). [neuexcell.com](https://www.neuexcell.com/).
  - **⚠️ Caveat:** the underlying astrocyte-to-neuron conversion science is **contested** (lineage-tracing debates).
- Academic NeuroD1 evidence: [*Molecular Therapy* 2019 — AAV-NeuroD1 after ischemic injury](https://www.cell.com/molecular-therapy-family/molecular-therapy/fulltext/S1525-0016(19)30404-6); [*Cell Stem Cell* — in vivo glial→neuron reprogramming after brain injury & in AD model](https://www.cell.com/cell-stem-cell/fulltext/S193459091300550X); [*Frontiers Aging Neurosci* 2021 — ischemic stroke](https://www.frontiersin.org/journals/aging-neuroscience/articles/10.3389/fnagi.2021.612856/full); [PMC7793709 — spinal cord injury](https://pmc.ncbi.nlm.nih.gov/articles/PMC7793709/); [*Science* 2018 news](https://www.science.org/doi/10.1126/science.362.6416.736).
- **YouthBio (YB002)** and **Life Biosciences** brain programs: see Section 2.
- Acute ischemic stroke pipeline 2025 (DelveInsight via Barchart ⚠️) lists Genentech, NoNO, Biogen, Avilex, SanBio, ZZ Biotech, Revalesio, Stemedica — mostly acute intervention / cell therapy, **not reprogramming**: [barchart.com story](https://www.barchart.com/story/news/37068906/acute-ischemic-stroke-pipeline-2025-therapies-moa-insights-and-key-clinical-trial-updates-by-delveinsight-genentech-nono-biogen-avilex-pharma-sanbio-zz-biotech-revalesio-stemedica-cell).

---

## 5. Delivery technology: LNP, SORT, AAV, BBB

### LNP-mRNA reprogramming (proof of concept, liver)
- [PubMed 41443352 — *Hepatocyte-specific partial cellular reprogramming via selective OSK mRNA lipid nanoparticle attenuates liver fibrosis*](https://pubmed.ncbi.nlm.nih.gov/41443352/) ([ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0168365925011836)).
- [*Cell Reports Medicine* — Enhanced liver regeneration via targeted mRNA delivery for partial in vivo reprogramming](https://www.cell.com/cell-reports-medicine/fulltext/S2666-3791(26)00501-X) ([bioRxiv 2025.11.03.686120](https://www.biorxiv.org/content/10.1101/2025.11.03.686120v1.full)).
- [*Cell Biomaterials* — mRNA-based technology for engineered regenerative medicine](https://www.cell.com/cell-biomaterials/fulltext/S3050-5623(25)00176-X); [ScienceDirect — sustained therapeutic efficacy of mRNA](https://www.sciencedirect.com/science/article/abs/pii/S0168365925004572); [RegenMed Frontier — engineering LNPs for precision mRNA reprogramming](https://www.regenmedsci.com/posts/engineering-lipid-nanoparticles-for-precision-mrna-reprogramming-from-design-to-clinical-translation).

### Extrahepatic / targeted LNP
- **SORT (Selective Organ Targeting) LNPs** — Daniel Siegwart lab, UT Southwestern; a "fifth lipid" redirects LNPs to lung/spleen (and reportedly heart ⚠️). [Siegwart lab](https://siegwartlab.com/?page_id=70). Commercial translation reported via **ReCode Therapeutics** ⚠️ (ReCode is primarily known for lung/CF).
- Other extrahepatic vendors/platforms (mostly service providers ⚠️): [CD Bioparticles](https://www.cd-bioparticles.net/services/extrahepatic-rna-delivery-services-multi-organ-lnp-solutions.html) ([Nat Law Review](https://natlawreview.com/press-releases/cd-bioparticles-launches-extrahepatic-rna-delivery-services-to-advance-nucleic-acid-therapeutics/)), [Alfa Chemistry](https://www.alfachemic.com/oligonucleotide-therapeutics/extrahepatic-delivery-platform/).
- Landscape reads: [GEN — Going Non-Viral](https://www.genengnews.com/topics/drug-discovery/going-non-viral-gene-delivery-enters-its-translation-era/), [Synoligo — extrahepatic delivery strategies](https://synoligo.com/extrahepatic-delivery-strategies/), [PatSnap LNP landscape 2026 ⚠️](https://www.patsnap.com/resources/blog/articles/lipid-nanoparticle-drug-delivery-landscape-2026/), [Meticulous Research extrahepatic outlook 2026–2036 ⚠️ market-size figures unreliable](https://www.meticulousresearch.com/next-report/extrahepatic-delivery-outlook-2026-2036/).
- **Key point:** LNPs default to the **liver**; **heart and especially brain are the hardest targets**. BBB crossing needs additional strategies (receptor-mediated transcytosis, focused ultrasound, intranasal routes).

### AAV (incumbent modality for heart/brain reprogramming)
- Tenaya (heart) and NeuExcell (brain) both use AAV → persistent expression, hence reliance on cell-type-specific promoters. ML-designed AAV capsids: see Dyno/Roche in Section 8.

---

## 6. Phasic / pulsatile expression — the safety literature

- **Ocampo et al., *Cell* 2016** — cyclic OSKM induction (**2 days on / 5 days off**, doxycycline) ameliorated age-associated hallmarks, improved recovery from metabolic disease and muscle injury, extended lifespan in progeroid mice; **continuous expression ≥4 days → high mortality and teratomas**. [*Cell*](https://www.cell.com/fulltext/S0092-8674(16)31664-6) ([PMC5679279](https://pmc.ncbi.nlm.nih.gov/articles/PMC5679279/)).
- ***Aging* (Albany) 2024 toxicity study** — OSK **1 day on / 6 days off** proposed; teratoma risk linked to **transgene copy number** (two copies → teratomas in liver/kidney/pancreas after ~8 cycles), duration of expression and tissue type. [aging-us.com/article/206431](https://www.aging-us.com/article/206431/text).
- **AAV-OSK gene therapy extends lifespan in aged mice** (2024; 124-week-old mice; ~109% extension of median remaining lifespan ⚠️ as reported; epigenetic age-reversal markers in human keratinocytes): [PubMed 38381405](https://pubmed.ncbi.nlm.nih.gov/38381405/), [bioRxiv 2023.01.04.522507](https://www.biorxiv.org/content/10.1101/2023.01.04.522507v1.full).
- Reviews: [*Development* 2022 — age reprogramming by partial reprogramming](https://journals.biologists.com/dev/article/149/22/dev200755/281768/Age-reprogramming-cell-rejuvenation-by-partial); [RegenMed Frontier — partial reprogramming protocols](https://www.regenmedsci.com/posts/partial-reprogramming-for-tissue-regeneration-protocols-mechanisms-and-clinical-translation).
- **Implication:** transient mRNA-LNP pulses are conceptually the cleanest implementation of phasic expression — this is NewLimit's core thesis.

---

## 7. Adjacent space: epigenome editing (where CRISPR / prime-editing skills map directly)

| Company | Platform | Lead program | Stage (as reported) |
|---|---|---|---|
| **Tune Therapeutics** | TEMPO (dCas9 + methyltransferase + repressor), LNP-delivered | TUNE-401, chronic hepatitis B | Phase 1b/2a ongoing; positive data at EASL 2026 ⚠️; 95–100% cccDNA biomarker suppression after single infusion ⚠️; ~$225M raised incl. $175M Series B (Jan 2025) ⚠️ |
| **nChroma Bio** (formerly Chroma Medicine) | dCas9 epigenetic silencer (CRISPRoff-based), LNP | CRMA-1001, chronic HBV (cccDNA + integrated DNA) | Phase 1/2 (NCT07200193 ⚠️) initiated Jan 2026; **Nov 2026 restructuring, enrollment paused** ⚠️ |
| **Navega Therapeutics** | Zinc fingers + de-immunized dCas9; stealth AAV, circRNA; AI/ML-designed ZFs | Chronic pain (NaV1.7/SCN9A), chemotherapy-induced peripheral neuropathy | Preclinical |
| **CRISPRoff / CRISPRon** (technology) | dCas9-DNMT3A durable silencing via DNA methylation; dCas9-TET1 reversal | Research tool | Research/preclinical |
| **Prime Medicine** ⚠️ | Prime editing | — | Mentioned in session as clinical-stage prime-editing player; **not verified via search in this session** |

Sources: [The Silicon Review top-5 epigenome editing companies ⚠️](https://thesiliconreview.com/2026/12/usa/global-top-5-epigenome-editing-companies-world-2027), [GazeWire ⚠️](https://gazewire.com/science-space/biotech/epigenome-editing-reaches-the-clinic-with-durable-reversible-gene-control), [*Nature Biotechnology* 2022 — fine-tuning epigenome editors](https://www.nature.com/articles/s41587-022-01270-w), [GEN — epigenome editing companies preclinical progress](https://www.genengnews.com/topics/genome-editing/epigenome-editing-companies-mark-preclinical-progress/), [*Molecular Therapy* 2025 review](https://www.cell.com/molecular-therapy-family/molecular-therapy/fulltext/S1525-0016(25)00721-X), [PMC12925790](https://pmc.ncbi.nlm.nih.gov/articles/PMC12925790/), [*Nat Rev Genet* 2025 — redefining cellular reprogramming](https://www.nature.com/articles/s41576-025-00899-y).

---

## 8. Genentech / Roche deep dive

**Verdict: no public therapeutic program in partial/epigenetic reprogramming** (TF overexpression) for stroke, MI, or any other indication — Genentech/Roche does not appear in any reprogramming-company landscape. Stroke involvement is limited to **acute thrombolysis** (TNKase/tenecteplase, Health Canada approval Dec 2025 ⚠️); neuroscience focus is MS (Ocrevus) and Alzheimer's (gantenerumab follow-ons, trontinemab).

### Adjacent platforms they do own

| Capability | Vehicle | Notes |
|---|---|---|
| AAV gene therapy | **Spark Therapeutics** (acquired by Roche 2019, $4.3B; integration completed mid-2025 ⚠️; **$2.4B impairment charge** ⚠️) | Programs: dirloctocogene samoparvovec (SPK-8011) hemophilia A (+ next-gen SPK-8011QQ Phase 2b planned ⚠️); Luxturna (inherited retinal disease); CNS programs incl. CLN1 with intrathecal/ICV delivery and "Spark100" capsid ⚠️. Cardiovascular AAV not prominently disclosed. |
| **ML-designed targeted delivery** | **Dyno Therapeutics collaboration** (2020: CNS + liver-directed AAV capsids via CapsidMap/LEAP; **Oct 2024 expansion** for neurological diseases: $50M upfront, potential ~$1B ⚠️; Roche **exercised a license** early 2025 ⚠️) | Literally "ML + tissue-targeted delivery" — but **AAV capsids**, not LNP-mRNA |
| mRNA-LNP clinical experience | **BioNTech partnership** (since 2016): autogene cevumeran (BNT122 / RO7198457), iNeST individualized neoantigen vaccine, uridine mRNA in **RNA-LPX** lipoplex | Phase 2 in 1L melanoma, adjuvant CRC, adjuvant PDAC; Phase 1 PDAC: T-cell responses persisting up to 3 years, delayed recurrence in responders. **Oncology only** |
| BBB crossing | **"Brain shuttle"** (trontinemab: anti-amyloid + transferrin-receptor-mediated transcytosis) | Alzheimer's; platform relevant for future CNS nucleic-acid delivery |
| Research-level reprogramming | **Institute for Human Biology / gRED**: organoids, single-cell multiome, iPSC reprogramming for **disease modeling** (incl. cerebral-organoid epigenetics; hiPSC-CM MI models) | **In vitro modeling only** — not in vivo therapy |
| Partnering mandate | [gene.com CVRM "what we are looking for"](https://www.gene.com/partners/what-we-are-looking-for/cardiovascular-renal-and-metabolic-disease); [roche.com partnering CVRM](https://www.roche.com/innovation/partnering/areas-of-interest/cardiovascular-metabolic-disease); **Zealand Pharma** petrelintide co-development deal (March 2026, Phase 2 amylin analog) ⚠️ | Explicit cardiovascular/renal/metabolic partnering interest |

Sources: [Wikipedia — dirloctocogene samoparvovec](https://en.wikipedia.org/wiki/Dirloctocogene_samoparvovec), [NBDF — Spark integration](https://www.bleeding.org/news/integration-of-spark-into-roche-group-set-hemophilia-gene-therapy-program-continues), [PharmaSalmanac — AAV at a crossroads](https://www.pharmasalmanac.com/articles/gene-therapy-at-a-crossroads-rethinking-aav-amid-industry-resets), [Dyno 2020 announcement (BusinessWire)](https://www.businesswire.com/news/home/20201014005248/en/Dyno-Therapeutics-Enters-Collaboration-and-License-Agreement-With-Roche-to-Develop-Next-Generation-AAV-Gene-Therapy-Vectors-for-CNS-Diseases-and-Liver-Directed-Therapies), [Dyno partnerships page](https://www.dynotx.com/partnerships), [Dyno–Roche Oct 2024 expansion (BusinessWire)](https://www.businesswire.com/news/home/20241024948417/en/Dyno-Therapeutics-Forms-New-Strategic-Partnership-With-Roche-To-Advance-AAV-Gene-Therapy-Vectors-For-Neurological-Diseases), [GEN — Roche/Dyno $1B+ collaboration](https://www.genengnews.com/topics/genome-editing/roche-dyno-launch-1b-aav-gene-therapy-vector-collaboration/), [Longevity.Technology](https://longevity.technology/news/dyno-inks-potential-1b-neurological-gene-therapy-deal-with-roche/), [*Nature Medicine* 2024 — autogene cevumeran Phase 1](https://www.nature.com/articles/s41591-024-03334-7), [*Nature* 2023 — pancreatic cancer neoantigen vaccine](https://www.nature.com/articles/s41586-023-06063-y), [BioNTech 3-year follow-up press release](https://www.biontech.com/us/en/home/mediaroom/news/press-releases/2024/04/three-year-phase-1-follow-data-mrna-based-individualized.html), [gene.com — organoids story](https://www.gene.com/stories/organoids-from-dish-to-discovery), [roche.com — mapping the future of organoids](https://www.roche.com/stories/mapping-the-future-of-organoids), [CSHL 2026 abstract book (cerebral organoid epigenetics)](https://meetings.cshl.edu/posters/epich26/epich2026_AbstractBook.pdf), [Roche pipeline PDF H1 2026](https://assets.roche.com/f/176343/x/cb875526bd/pharmahy26.pdf), [gene.com pipeline](https://www.gene.com/medical-professionals/pipeline), [roche.com pipeline](https://www.roche.com/solutions/pipeline), [Genentech neurology pipeline](https://www.genentech-medinfo.com/pipeline-and-clinical-trials/neurology.html), third-party trackers ⚠️: [TheraRadar](https://theraradar.com/dashboards/portfolio/roche/), [DataLookout](https://datalookout.com/roche-genentech-clinical-trials).

### Implications
1. Genentech is a **potential partner/acquirer, not a direct competitor** in this niche: it has the delivery platforms (AAV via Spark+Dyno, mRNA-LNP via BioNTech, brain shuttle) and an explicit CVRM partnering mandate, but no reprogramming asset. Historically it places bets via **deals** (Dyno, BioNTech, Zealand), not internal programs — monitor its partnering announcements.
2. Its delivery bets are currently **AAV-centric**, leaving the non-viral, transient, redosable LNP-mRNA-TF niche open.
3. The **$2.4B Spark impairment** cuts both ways: validates skepticism about AAV economics (supports the LNP thesis) but signals big-pharma caution on delivery-heavy regenerative bets → plan financing around venture/strategic funding, not a quick pharma exit.

---

## 9. Patent leads (⚠️ assignees NOT verified)

Search surfaced these OSK / partial-reprogramming patents, but **the assignee could not be confirmed as Roche/Genentech or any specific company** from the search syntheses. Verify the "Assignee" field on Google Patents / Lens.org before drawing conclusions — and run a proper **freedom-to-operate (FTO)** analysis before building (OSK composition-of-matter IP is likely crowded across Life Bio, Altos and academic labs):

- [US20260108630A1](https://patents.google.com/patent/US20260108630A1/en) — partial epigenetic reprogramming for liver disease (OSK via plasmid/mRNA; MASLD/MASH; priority from 2024/2025 provisionals).
- [WO2026024954A2](https://patents.google.com/patent/WO2026024954A2) — regeneration factors in organ transplantation (ex vivo organ rejuvenation; OSK under CDKN2A promoter; c-Myc excluded).
- [WO2024073570A1](https://patents.google.com/patent/WO2024073570A1/en) — expression of regeneration factors in aged/senescent cells (AAV-OSK ± senescence/inflammation suppressors).
- [US12414982B2](https://patents.google.com/patent/US12414982B2/en) and [US12409207B2](https://patents.google.com/patent/US12409207B2/fr) — cellular reprogramming to reverse aging / promote organ & tissue regeneration (viral vectors encoding OSK, c-Myc excluded).
- Related reading: [PatSnap Eureka case ⚠️](https://eureka.patsnap.com/triz-case/partial-cellular-reprogramming-epigenetic-age-reversal), [Paul Kuo — "Where Should Reprogramming Stop" ⚠️](https://paulkuo.tw/en/articles/partial-reprogramming-osk/), [GEN — scientists turning back the clock](https://www.genengnews.com/topics/translational-medicine/scientists-are-turning-back-the-clock/), [bioRxiv 2026.03.15.711859 ⚠️](https://www.biorxiv.org/content/10.64898/2026.03.15.711859v2.full.pdf), [bioRxiv 2025.08.30.673239 — reprogramming factors & RPE rejuvenation](https://www.biorxiv.org/content/10.1101/2025.08.30.673239v1.full).
- Also reported ⚠️: first human OSK partial-reprogramming trial **NCT07290244** (AAV2, doxycycline-inducible) entered dosing 2026 — description matches **Life Biosciences ER-100**; verify on ClinicalTrials.gov.

---

## 10. Gap analysis & startup implications

### 10.1 White space
No public program combines **non-viral (LNP-mRNA), redosable, phasic TF / epigenetic-editor delivery to ischemic heart or brain for recovery**. Incumbents: Tenaya (AAV, heart), NeuExcell (AAV-NeuroD1, stroke), NewLimit/Altos/Life Biosciences (aging indications; liver/eye first).

### 10.2 Hard problems
1. **Extrahepatic delivery** to heart/brain (LNPs default to liver; SORT early; BBB crossing unsolved for LNP).
2. **Cell-type specificity within tissue** — heart: avoid arrhythmogenic dedifferentiation of existing cardiomyocytes; brain: avoid microglia/pericytes (and note the contested NeuExcell/NeuroD1 science).
3. **In-vivo pulse control and redosing** (duration, frequency, copy number — see Section 6).
4. **Safety in the inflamed, hypoxic post-ischemic milieu** (teratoma/oncogenesis, arrhythmia, seizures).
5. **Low reprogramming efficiency in large animals**; capital-intensive development (delivery + large-animal tox) before any human data.

### 10.3 Team fit
- **ML / computational biology + MD:** TF-cocktail discovery screens, delivery optimization, PD biomarkers (single-cell multiome, epigenetic clocks) — mirrors NewLimit's AI-guided engine, applied to a regeneration indication with cleaner endpoints (scar size, LVEF, mRS/NIHSS) than "healthspan".
- **CRISPR / prime-editing wet lab + in vivo/CAR-T experience:** maps directly onto the **epigenome-editing space** (Section 7: Tune, nChroma, Navega) or onto building **dCas9-TET1 / DNMT3A editors (CRISPRoff/on)** as a durable, tunable alternative to TF overexpression — arguably a stronger differentiated asset than TF cocktails alone.
- **Gap to fill:** deep LNP formulation chemistry and large-animal cardiology/neurology — recruit or partner (e.g. Siegwart-lab alumni, interventional cardiology / stroke KOLs).

### 10.4 Positioning
- Target **acute-injury regeneration** (post-MI, post-stroke) with defined endpoints and a clearer regulatory path, rather than competing head-on with NewLimit/Altos on aging.
- Differentiation vs. Tenaya/NeuExcell: **non-viral, transient, redosable** expression instead of persistent AAV.

### 10.5 Verification checklist (before relying on this note)
- [ ] Verify all ⚠️ items against primary sources (press releases, ClinicalTrials.gov: NCT07200193, NCT07290244, NeuExcell trials; peer-reviewed papers).
- [ ] Check patent **assignees** on Google Patents / Lens.org; commission FTO analysis.
- [ ] Treat Triple Helix Science intranasal-brain claim as unverified/fringe.
- [ ] Ignore market-size figures from aggregators.
- [ ] Confirm NewLimit's actual indication list (renal epithelial / hepatic / T-cell) from primary sources.

---

## 11. Consolidated source list

**Reprogramming companies & landscape:** newlimit.com · research.contrary.com/report/newlimit · research.contrary.com/report/jacob-kimmel-… · blog.newlimit.com/p/2024-year-in-review · biopharmawire.com (Series C) · helena.org/projects/newlimit · lifebiosciences.com (ER-100 IND) · biospace.com (ER-100) · biopharmatrend.com · nature.com/articles/s41587-026-03037-z · fightaging.org (brain trial) · longevity.technology · globenewswire.com market reports ⚠️ · newmarketpitch.com ⚠️ · nexi.fund ⚠️ · mentat.fyi ⚠️ · lifesciencesweek.co.uk · rossdawson.com ⚠️

**Cardiac:** tenayatherapeutics.com/our-science · investors.tenayatherapeutics.com (Circulation PR) · tenayatherapeutics.com ASGCT-2020 PDF · pas.va/srivastava · jmcc-online.com (OSK post-MI 2026) · lifespan.io · cordis.europa.eu/project/id/772168 (BIORECAR) · ahajournals.org CIRCULATIONAHA.121.058655 · advanced.onlinelibrary.wiley.com/doi/10.1002/advs.77370 · pmc.ncbi.nlm.nih.gov/articles/PMC13591340 · onlinelibrary.wiley.com/doi/10.1111/acel.70268 · pmc.ncbi.nlm.nih.gov/articles/PMC12610414 · nature.com/articles/s41536-025-00394-2 · pubmed.ncbi.nlm.nih.gov/34193320 · bcm.edu cardiac regeneration · frontiersin.org (AI-guided cardiac reprogramming) · patentvest.com ⚠️ · pubmed.ncbi.nlm.nih.gov/42790424 · sciencedirect.com/S2666379126004969 · stemcellres.biomedcentral.com/articles/10.1186/s13287-020-01811-7 · pubmed.ncbi.nlm.nih.gov/34302665 · ahajournals.org CIRCULATIONAHA.122.061736

**Brain / stroke:** neuexcell.com · cell.com/molecular-therapy S1525-0016(19)30404-6 · cell.com/cell-stem-cell S193459091300550X · frontiersin.org fnagi.2021.612856 · pmc.ncbi.nlm.nih.gov/articles/PMC7793709 · science.org/doi/10.1126/science.362.6416.736 · barchart.com (DelveInsight stroke pipeline) ⚠️

**Delivery / LNP:** pubmed.ncbi.nlm.nih.gov/41443352 · sciencedirect.com S0168365925011836 · cell.com/cell-reports-medicine S2666-3791(26)00501-X · biorxiv.org/10.1101/2025.11.03.686120 · cell.com/cell-biomaterials S3050-5623(25)00176-X · sciencedirect.com S0168365925004572 · regenmedsci.com (LNP engineering; partial reprogramming protocols) · siegwartlab.com/?page_id=70 · genengnews.com (Going Non-Viral) · synoligo.com · cd-bioparticles.net · natlawreview.com · alfachemic.com · patsnap.com ⚠️ · meticulousresearch.com ⚠️

**Phasic expression / safety:** cell.com S0092-8674(16)31664-6 · pmc.ncbi.nlm.nih.gov/articles/PMC5679279 · aging-us.com/article/206431 · pubmed.ncbi.nlm.nih.gov/38381405 · biorxiv.org/10.1101/2023.01.04.522507 · journals.biologists.com/dev/article/149/22/dev200755

**Epigenome editing:** thesiliconreview.com ⚠️ · gazewire.com ⚠️ · nature.com/articles/s41587-022-01270-w · genengnews.com (epigenome editing preclinical) · cell.com/molecular-therapy S1525-0016(25)00721-X · pmc.ncbi.nlm.nih.gov/articles/PMC12925790 · nature.com/articles/s41576-025-00899-y

**Genentech / Roche:** gene.com/partners (CVRM) · roche.com/innovation/partnering · en.wikipedia.org/wiki/Dirloctocogene_samoparvovec · bleeding.org (Spark integration) · pharmasalmanac.com · dynotx.com/partnerships · businesswire.com (Dyno 2020; Dyno–Roche 2024) · genengnews.com (Roche/Dyno $1B+) · longevity.technology · nature.com/articles/s41591-024-03334-7 · nature.com/articles/s41586-023-06063-y · biontech.com (3-year follow-up) · gene.com/stories/organoids-from-dish-to-discovery · roche.com/stories/mapping-the-future-of-organoids · meetings.cshl.edu epich26 abstract book · assets.roche.com pharmahy26.pdf · gene.com/medical-professionals/pipeline · roche.com/solutions/pipeline · genentech-medinfo.com neurology · theraradar.com ⚠️ · datalookout.com ⚠️ · gene.com/stories/harnessing-the-power-of-ai

**Patents:** patents.google.com/patent/US20260108630A1 · /WO2026024954A2 · /WO2024073570A1 · /US12414982B2 · /US12409207B2 · eureka.patsnap.com ⚠️ · paulkuo.tw ⚠️ · genengnews.com (turning back the clock) · biorxiv.org 2026.03.15.711859 ⚠️ · biorxiv.org 2025.08.30.673239 · technologynetworks.com · casrai.org ⚠️ · vitalibrary.com ⚠️

---

*Generated in a Mistral Vibe session on 2026-12-30. This note collects web-research findings for discussion purposes; it is not medical, legal or investment advice.*
