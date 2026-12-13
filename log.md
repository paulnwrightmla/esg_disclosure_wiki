# ESG Disclosure Wiki — Update Log

## 2026-12-13
* **Housekeeping**: Added a root `README.md`. Copied `OKF_SCHEMA.md`
  into the repository root (it previously lived only one level up, at
  the local project root, so the links to it from `index.md` were
  broken on GitHub) and turned the references to it in `index.md` into
  links. Added `activities/index.md` and linked it, plus the knowledge
  graph, from the root `index.md`. Removed the duplicate copy of the
  knowledge graph from `topics/graphify-out/`; the single copy now
  lives in `outputs/graphify-out/`.

## 2026-07-17 (fifth batch)
* **Continuing the drop**: Same 55-file drop as the previous four
  batches, and the last of it — this batch closes out `raw_sources/`
  with no files left unprocessed. Identified the remaining unprocessed
  files by content (title/author check against all 99 existing
  `academic_sources/` files and both practitioner guides), not by
  filename or file-modification time — every file in `raw_sources/`
  currently carries the same modification timestamp regardless of which
  batch actually ingested it, so mtime-based identification (used
  successfully in the fifth batch, 2026-07-09) is no longer reliable for
  this drop and was not used here.
* **Duplicate check**: Of the 10 files not yet represented in the wiki,
  one pair — `sustainability-17-01619-v2.pdf` and `sustainability-17-01619-v2
  (1).pdf` — are an internal duplicate within the drop itself (identical
  page count, identical extracted text, identical file size, though not
  MD5-identical — likely a re-save with a different embedded timestamp).
  This is the drop's second instance of an internal same-paper,
  different-filename duplicate (after the eighth batch's Agyemang, Osei
  & Kongkuah pair), but the first where the two filenames are otherwise
  identical apart from the "(1)" suffix. The remaining 9 files were
  confirmed genuinely new by title/author/DOI check against the full
  existing corpus — none matched any of the 99 ingested academic papers
  or either practitioner guide under a different filename.
* **Ingest**: Processed 9 genuinely new `Academic Paper` concept files:
  [Escobar-Saldívar, Villarreal-Samaniego & Santillán-Salgado
  (2026)](academic_sources/escobar-saldivar-et-al-2026-esg-components-stock-returns-firm-size.md)
  (ESG/pillars negatively predict stock returns across ~2,260 EU/US
  firms/year, region- and firm-size-contingent), [Goodman, Wise, Hyseni,
  Gilbert & Blanck
  (2024)](academic_sources/goodman-et-al-2024-disability-inclusion-supplier-diversity.md)
  (disability the most-omitted category in Fortune 500 supplier
  diversity programs; regulatory mandate, not voluntary commitment,
  drives inclusion), [Baker, Larcker, McClure, Saraph & Watts
  (2023)](academic_sources/baker-et-al-2023-diversity-washing.md)
  ("diversity washing": DEI-disclosure-outpaces-practice firms get
  better ESG ratings and more ESG investment despite more discrimination
  violations), [Appelbaum, Duan, Hu & Sun
  (2023)](academic_sources/appelbaum-et-al-2023-double-materiality-audit-assurance.md)
  (practitioner roadmap for a "double materiality audit" combining
  financial and ESG assurance), [Yin, Xiao, Cao & Zhang
  (2023)](academic_sources/yin-et-al-2023-esg-disclosure-carbon-performance-heavy-pollution.md)
  (ESG disclosure raises carbon performance in Chinese heavy-pollution
  firms; media attention and institutional environment as opposing
  moderators), [Khan
  (2024)](academic_sources/khan-2024-circular-esg-model-regenerative-transition.md)
  (conceptual "circular-ESG" normalized-sustainability-coordinates
  model, not yet empirically validated), [Bogdan, Rus & Matica
  (2025)](academic_sources/bogdan-rus-matica-2025-double-materiality-circularity-fast-fashion.md)
  (NVivo content analysis: double materiality not yet a real priority in
  fast fashion reporting, but circularity innovation correlates with
  materiality assessment), [Alhazemi
  (2025)](academic_sources/alhazemi-2025-esg-social-sustainability-metrics-sem-pls.md)
  (survey-based SEM-PLS evidence that ethical leadership/governance
  improve employee wellbeing, diversity, and community engagement), and
  [Telukdarie & Nyathi
  (2026)](academic_sources/telukdarie-nyathi-2026-esg-circular-business-models-sector-specific.md)
  (longitudinal five-sector study reading ESG indicators as signals of
  sector-specific circular business model pathways). No new `type` value
  was needed — all nine fit the established `Academic Paper` type
  cleanly.
* **Synthesis**: Cross-referenced all nine into the existing `topics/`
  layer rather than as isolated additions — no new `Topic` page was
  needed. [Circular Economy](topics/circular-economy.md) gained a fourth
  same-day subsection (Khan; Telukdarie & Nyathi; a Bogdan et al.
  cross-reference) adding a competing integrated-metric proposal and a
  cross-sector empirical pathway study to the topic's now
  eight-source-deep measurement/verification thread. [Materiality
  Assessment](topics/materiality-assessment.md) gained the double-materiality
  cluster's assurance/audit leg (Appelbaum et al., primary) and its most
  operational sector-specific case yet (Bogdan, Rus & Matica, primary),
  taking the cluster to thirteen sources. [ESG & Financial Performance:
  the Business Case](topics/esg-financial-performance-business-case.md)
  gained a large-sample negative-result complication to Friede, Busch &
  Bassen's positive meta-study aggregate (Escobar-Saldívar et al.).
  [Carbon Disclosure & Performance](topics/carbon-disclosure-and-performance.md)
  gained its first media-attention moderator and a directionally opposite
  (positive, not negative) scope-level finding to Saha & Maji's S&P 500
  evidence (Yin et al.), closing what had been flagged as a sector-
  targeted-evidence gap. [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md) gained
  a third "washing" variant beyond greenwashing and ESG-washing —
  diversity washing (Baker et al.) — extending the concept explicitly
  into the Social pillar for the first time. [Corporate Governance &
  Board Diversity](topics/corporate-governance-and-board-diversity.md),
  [Stakeholder Engagement & Supply Chain
  Accountability](topics/stakeholder-engagement-and-supply-chain-accountability.md),
  [ESG Accounting and the Accounting
  Profession](topics/esg-accounting-and-the-accounting-profession.md), and
  [Corporate Sustainability Strategy
  Implementation](topics/corporate-sustainability-strategy-implementation.md)
  each gained one primary or cross-referenced addition (Goodman et al.;
  Appelbaum et al.; and Alhazemi, which gives the Strategy Implementation
  topic its first academic-paper companion to the previously
  guide-chapter-only Ditlev-Simonsen source).
* **Status**: `raw_sources/` is now fully processed — 0 files remain
  unprocessed as of this batch, closing out the 55-file drop that began
  on 2026-07-17 morning. 108 academic papers now ingested in total.

## 2026-07-17 (fourth batch)
* **Continuing the drop**: Same 55-file drop as the previous three
  batches. Processed the next 15 files (files 31-45) in the same
  lexicographic sort used for the previous batches (`ls raw_sources | sort`).
* **Duplicate check**: Two filenames, `jrfm-18-00480-v2.pdf` and
  `jrfm-18-00480-v2 (1).pdf`, are MD5-identical to each other *and* both
  duplicate an already-ingested source — Nyakuwanika & Panicker (2025),
  ingested since the fifth batch (2026-07-09) as
  `academic_sources/nyakuwanika-panicker-2025-environmental-accounting-climate-change-slr.md`
  — confirmed by matching DOI (`10.3390/jrfm18090480`); the sixth
  instance of the standing filename-unreliability reminder, and the
  first case combining an internal MD5 duplicate with an
  already-ingested-source duplicate in the same pair. Separately, a
  misleadingly-named file, `hartono c 2025 - accounting for societal
  concerns - 692dbdf2ac3b8.pdf`, turned out on inspection to be a 2026
  PhD dissertation by Cynthiana Hartono (Vrije Universiteit Amsterdam,
  DOI 10.5463/thesis.1514) — genuinely new, not a duplicate, but a
  further filename-unreliability instance (the filename's apparent
  author, "Hartono, C., 2025," is a truncated/misordered version of the
  actual name and year). The remaining 12 files were confirmed
  genuinely new by title/author/DOI check against the existing corpus.
* **Ingest**: Processed 13 genuinely new standalone files as `Academic
  Paper` concept files: [Correa-Mejía, Correa-García & García-Benau
  (2026)](academic_sources/correa-mejia-correa-garcia-garcia-benau-2026-double-materiality-early-adoption-eu.md)
  (voluntary early adoption of double materiality, 185 EU companies),
  [Monteiro, Cepêda & Ferreira da Silva
  (2024)](academic_sources/monteiro-cepeda-ferreira-da-silva-2024-gender-diversity-workforce-reports-esg.md)
  (gender diversity, workforce reports, ESG reporting, European
  healthcare firms), [Hassan
  (2025)](academic_sources/hassan-2025-circular-economy-esg-manufacturing-business-models.md)
  (CE-ESG alignment in manufacturing, E-vs-S/G asymmetry), [Wan
  (2025)](academic_sources/wan-2025-stakeholder-oriented-reporting-double-materiality-gri-critique.md)
  (GRI-based stakeholder-disclosure imbalance critique), [Dunfjäll
  (2025)](academic_sources/dunfjall-2025-materiality-in-transition-csrd.md)
  (CSRD double-materiality implementation challenges), [Cudečka-Puriņa
  et al.
  (2022)](academic_sources/cudecka-purina-et-al-2022-sdgs-circular-economy-industrial-symbiosis.md)
  (industrial symbiosis, regional cooperation, SDGs), [Munonye & Munonye
  (2026)](academic_sources/munonye-munonye-2026-beyond-greenwashing-circular-economy-metrics-esg-investing.md)
  (CE metrics as an anti-greenwashing ESG-investing argument), [Gupta &
  Jaiswal
  (2026)](academic_sources/gupta-jaiswal-2026-human-capital-disclosure-diversity-inclusion-india.md)
  (selective human-capital/DEI/human-rights disclosure, NIFTY 100
  India), [Baumüller & Sopp
  (2022)](academic_sources/baumuller-sopp-2022-double-materiality-non-financial-to-sustainability-reporting.md)
  (EU materiality-regulation history, 2003-2021), [Paolone, Pozzoli,
  Chhabra & Di Vaio
  (2024)](academic_sources/paolone-pozzoli-chhabra-di-vaio-2024-cultural-gender-diversity-esg-knowledge-sharing-banks.md)
  (cultural/gender diversity, knowledge sharing, European banks), [Qian,
  Gao & Chen
  (2023)](academic_sources/qian-gao-chen-2023-green-supply-chain-circular-economy-iiot-blockchain.md)
  (IIoT-blockchain green supply chain CE evaluation model), and
  [Mukhiyayeva et al.
  (2025)](academic_sources/mukhiyayeva-et-al-2025-economic-efficiency-natural-resource-use-esg-circular-economy.md)
  (cross-country resource-efficiency modelling, water-energy-land
  nexus). Also split a 2026 PhD dissertation (Cynthiana Hartono, Vrije
  Universiteit Amsterdam) into three chapter-level `Academic Paper`
  files, following the precedent set by chaptering the two full-book
  `Practitioner Guide` textbooks, since each chapter is a standalone
  empirical study relevant to a different `Topic`: [climate-related
  impairment disclosure, Carbon
  Majors](academic_sources/hartono-camfferman-max-wielhouwer-2025-climate-impairment-disclosure-carbon-majors.md)
  (Ch. 2), [conflict minerals due diligence
  evolution](academic_sources/hartono-camfferman-max-wielhouwer-2025-conflict-minerals-due-diligence-evolution.md)
  (Ch. 3), and [investors' reactions to Modern
  Slavery](academic_sources/hartono-2025-investors-reactions-modern-slavery-human-rights.md)
  (Ch. 4).
* **Synthesis**: No new `Topic` page needed — all 15 new files extended
  existing topics. [Materiality
  Assessment](topics/materiality-assessment.md)'s double-materiality
  section grew from seven to eleven sources (Baumüller & Sopp's earlier
  regulatory history, Dunfjäll's implementation-challenge review, Wan's
  GRI critique, and Correa-Mejía et al.'s early-adoption study), still
  the wiki's most thoroughly triangulated single concept. [Circular
  Economy](topics/circular-economy.md) grew from 13 to 18 sources
  (Hassan, Cudečka-Puriņa et al., Munonye & Munonye, Qian, Gao & Chen,
  Mukhiyayeva et al.), remaining the wiki's most extensively populated
  single topic; Munonye & Munonye also received a light cross-reference
  in [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md).
  [Corporate Governance & Board
  Diversity](topics/corporate-governance-and-board-diversity.md) gained
  Monteiro et al. and Paolone et al., both finding non-additive/
  non-mediating diversity effects that extend the topic's recurring
  "diversity dimensions don't simply add up" pattern; Gupta & Jaiswal
  was also lightly cross-referenced here for its DEI angle. [Human
  Rights Due Diligence](topics/human-rights-due-diligence.md) gained
  Gupta & Jaiswal (primary writeup, selective human-capital disclosure)
  and both the conflict-minerals and Modern Slavery dissertation
  chapters — the wiki's first longitudinal/enforcement-weakening test
  and its first investor-reaction/market-discipline evidence
  respectively. [Carbon Disclosure &
  Performance](topics/carbon-disclosure-and-performance.md) gained the
  climate-impairment dissertation chapter, its first evidence connecting
  disclosure directly to financial-statement recognition rather than
  narrative reporting, now seven sources deep. [Stakeholder Engagement &
  Supply Chain
  Accountability](topics/stakeholder-engagement-and-supply-chain-accountability.md)
  received a light cross-reference for the Modern Slavery investor-
  reaction chapter. No new `type` values were needed — all 15 new files
  fit the existing `Academic Paper` type. Updated
  `academic_sources/index.md` (new entries across "Business case,
  financial performance & materiality", "Carbon disclosure &
  performance", "Environmental / circular economy", "Social &
  governance", and "Greenwashing & controversy" — no new category
  needed), `topics/index.md` (unchanged at 20 topics), root `index.md`,
  and `OKF_SCHEMA.md` (99 academic sources, 113 total ingested sources).
* **Remaining**: 10 files still unprocessed in `raw_sources/` — next
  batch should continue from file #46 alphabetically unless told
  otherwise.

## 2026-07-17 (third batch)
* **Continuing the drop**: Same 55-file drop as the previous two
  batches. Processed files 21-30 in the same lexicographic sort used
  for the previous two batches (`ls raw_sources | sort`).
* **Duplicate check**: One file, `ESG and financial performance
  aggregated evidence from more than 2000 empirical studies.pdf`, was
  confirmed by exact title match to be Friede, Busch & Bassen (2015),
  already ingested since the first batch (2026-07-06) as
  `academic_sources/friede-busch-bassen-2015-esg-financial-performance-metastudy.md`
  — the fifth instance of the standing filename-unreliability reminder,
  this time the duplicate was saved under its plain title rather than a
  DOI/journal-export filename. The other 9 were confirmed genuinely new.
* **Ingest**: Processed the 9 genuinely new files as `Academic Paper`
  concept files: [Lindgren, Klungseth & Andersen
  (2026)](academic_sources/lindgren-klungseth-andersen-2026-double-materiality-performance-esrs.md) (ESRS double materiality → performance
  management flowchart), [Yan, Luo & Nuhu
  (2026)](academic_sources/yan-luo-nuhu-2026-stock-exchange-esg-disclosure-carbon-mitigation.md) (stock exchange ESG guidance endorsement and carbon
  mitigation), [Ali, Wilson & Frynas
  (2024)](academic_sources/ali-wilson-frynas-2024-corporate-governance-carbon-disclosure-review.md) (multilevel/multitheory review of governance
  mechanisms and carbon disclosure), [Todaro & Torelli
  (2024)](academic_sources/todaro-torelli-2024-greenwashing-esg-washing-circular-economy.md) (ESG-washing generalised beyond environmental
  claims; circular economy adoption predicts fewer controversies),
  [Fortea et al.
  (2026)](academic_sources/fortea-et-al-2026-circular-economy-innovation-environmental-sustainability-eu.md) (Panel VAR, circular economy/innovation/
  environmental sustainability, all 27 EU states), [Mezzanotte
  (2023)](academic_sources/mezzanotte-2023-corporate-sustainability-reporting-double-materiality-legal-risk.md) (legal risk of CSRD/ESRS impact materiality),
  [Dragomir et al.
  (2025)](academic_sources/dragomir-et-al-2025-double-materiality-disclosure-emerging-practice.md) (double materiality disclosure practice,
  Romanian enterprises), [Roška
  (2025)](academic_sources/roska-2025-double-materiality-sustainability-reports.md) (cost-benefit-analysis test of double materiality,
  Croatian companies), and [Jaiswal et al.
  (2026)](academic_sources/jaiswal-et-al-2026-esg-circular-economy-supply-chain-services.md) (bibliometric map, ESG-CE integration in supply
  chains).
* **Synthesis**: No new `Topic` page needed — all 9 sources extended
  existing topics. [Materiality
  Assessment](topics/materiality-assessment.md)'s double-materiality
  section grew from a trio to seven sources (Delgado-Ceballos et al.;
  Hossain & Özkal; Lungu et al.; plus this batch's Mezzanotte, Dragomir
  et al., Roška, and Lindgren, Klungseth & Andersen), now spanning
  concept, regulatory mechanism, legal risk, disclosure practice, and
  three independent empirical/design methods. [Circular
  Economy](topics/circular-economy.md) absorbed Todaro & Torelli (primary
  writeup in [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md),
  cross-referenced here), Fortea et al., and Jaiswal et al., becoming
  the wiki's most extensively populated single topic at 13 sources.
  [Carbon Disclosure &
  Performance](topics/carbon-disclosure-and-performance.md) gained Ali,
  Wilson & Frynas (a second field-level review, cross-referenced into
  [Corporate Governance & Board
  Diversity](topics/corporate-governance-and-board-diversity.md) for its
  micro-level findings) and Yan, Luo & Nuhu (a stock-exchange-endorsement
  mechanism, cross-referenced into [Mandatory ESG Disclosure
  Regulation](topics/mandatory-esg-disclosure-regulation.md)) — with six
  sources now spanning two reviews, three mechanisms, and one
  greenwashing-risk test, the topic's `emerging` status flag was
  removed as no longer accurate, though a dedicated carbon assurance/
  verification source remains a genuine gap. Light cross-reference also
  added to [Sustainability Reporting
  Process](topics/sustainability-reporting-process.md) for Lindgren,
  Klungseth & Andersen's ESRS-process comparison case. No new `type`
  values were needed — all 9 sources fit the existing `Academic Paper`
  type. Updated `academic_sources/index.md` (new entries across
  "Business case, financial performance & materiality", "Carbon
  disclosure & performance", "Environmental / circular economy",
  "Social & governance", and "Greenwashing & controversy" — no new
  category needed), `topics/index.md` (unchanged at 20 topics), root
  `index.md`, and `OKF_SCHEMA.md` (84 academic sources, 98 total
  ingested sources).
* **Remaining**: 25 files still unprocessed in `raw_sources/` — next
  batch should continue from file #31 alphabetically (`Sustainable
  Development - 2025 - Correa‐Mejía...pdf` onward) unless told
  otherwise.

## 2026-07-17 (afternoon batch)
* **Continuing the drop**: Same 55-file drop as the morning batch.
  Processed the next 10 files in alphabetical filename order (files
  11-20 of the full `raw_sources/` listing, sorted lexicographically —
  the same sort that produced the morning batch's first 10; a strict
  re-sort of the directory did not match the morning batch's suggested
  next-file name, so this batch used the reproducible lexicographic
  order directly rather than guessing at an alternative).
* **Duplicate check**: Of the 10, two filenames turned out to be the
  exact same paper saved twice *within the drop itself* — a first for
  this wiki, distinct from the six standing instances of a new-looking
  filename matching an already-ingested source. `Agyemang_Exploring
  the ESG_Circular Economy Nexus in Emerging Markets.pdf` and `Bus
  Strat Env - 2025 - Agyemang - Exploring the ESG‐Circular Economy
  Nexus in Emerging Markets...pdf` are byte-for-byte identical once
  extracted to text (zero-line diff) — confirmed as Agyemang, Osei &
  Kongkuah (2025). This left 9 genuinely new sources.
* **Ingest**: Processed the 9 genuinely new files as `Academic Paper`
  concept files: [Fatimah et al.
  (2023)](academic_sources/fatimah-et-al-2023-circular-economy-ebusiness-esg.md) (circular economy e-business model for ESG uplift),
  [Bui, Houqe & Zaman
  (2020)](academic_sources/bui-houqe-zaman-2020-climate-governance-carbon-disclosure-performance.md) (climate governance effects on carbon disclosure/
  performance), [Pebriyanti et al.
  (2025)](academic_sources/pebriyanti-et-al-2025-workforce-diversity-csr-esg-indonesia.md) (workforce diversity, employee welfare, and CSR vs.
  ESG performance, Indonesia), [Macher & Szigeti
  (2025)](academic_sources/macher-szigeti-2025-circular-economy-esg-metrics-eu.md) (EU country-level circular economy/ESG metrics),
  [Barbosa, de Sousa & Bronzo
  (2026)](academic_sources/barbosa-et-al-2026-government-support-collaboration-circular-economy-esg.md) (government support/collaboration driving circular
  economy adoption and ESG performance, Brazilian agri-food),
  [Agyemang, Osei & Kongkuah
  (2025)](academic_sources/agyemang-osei-kongkuah-2025-esg-circular-economy-nexus-emerging-markets.md) (ESG disclosure driving circular economy adoption,
  Sub-Saharan Africa), [Lungu et al.
  (2025)](academic_sources/lungu-et-al-2025-double-materiality-esg-sdgs.md) (empirical double materiality/SDG test), [Leggerini et al.
  (2026)](academic_sources/leggerini-et-al-2026-circular-economy-disclosure-esg-performance.md) (circular economy disclosure, ESG performance, and
  external audit), and [Zhu, Brozkova, Ahmadov, Durst & Prokop
  (2026)](academic_sources/zhu-et-al-2026-board-diversity-esg-configuration-pathways.md) (board diversity/governance-structure configuration
  pathways).
* **Synthesis**: No new `Topic` page was needed — all 9 sources
  extended existing topics. [Circular
  Economy](topics/circular-economy.md) absorbed 5 of the 9 (Fatimah et
  al.; Macher & Szigeti; Barbosa et al.; Agyemang, Osei & Kongkuah;
  Leggerini et al.) in a new "Firm-level and macro-level drivers of CE
  adoption" section, giving that topic a digitalisation angle, a
  country-level macro test, firm-level adoption drivers (collaboration
  vs. government support), a first Sub-Saharan-Africa test, and a
  disclosure-verification test — Leggerini et al. also received a
  light cross-reference in [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md) as
  a counterpoint to LeBaron, Lister & Dauvergne's captured-audit
  finding. [Carbon Disclosure &
  Performance](topics/carbon-disclosure-and-performance.md) gained Bui,
  Houqe & Zaman's climate-governance mechanism (still marked
  `emerging`: a dedicated carbon-assurance/verification source is
  still absent). [Materiality
  Assessment](topics/materiality-assessment.md)'s double-materiality
  pair (Delgado-Ceballos et al.; Hossain & Özkal) became a trio with
  Lungu et al.'s firm-level empirical test. [Corporate Governance &
  Board Diversity](topics/corporate-governance-and-board-diversity.md)
  gained both Pebriyanti et al. (workforce diversity/CSR, Indonesia —
  the second non-banking workforce-diversity setting alongside
  Tumewang et al.) and Zhu, Brozkova, Ahmadov, Durst & Prokop's
  configuration-pathways evidence (a further axis of governance
  heterogeneity, this time by one-tier vs. two-tier structure — not to
  be confused with the existing Zhu, Simón & Parada family-firms
  source). No new `type` values were needed — all 9 sources fit the
  existing `Academic Paper` type. Updated `academic_sources/index.md`
  (new entries across "Business case, financial performance &
  materiality", "Carbon disclosure & performance", "Environmental /
  circular economy", "Social & governance", and "Greenwashing &
  controversy" — no new category needed), `topics/index.md` (unchanged
  at 20 topics), root `index.md`, and `OKF_SCHEMA.md` (75 academic
  sources, 89 total ingested sources).
* **Remaining**: 35 files still unprocessed in `raw_sources/` — next
  batch should continue from file #21 alphabetically (`Bus Strat Env -
  2026 - Lindgren...pdf` onward) unless told otherwise.

## 2026-07-17 (morning batch)
* **New drop noted**: 55 files now present in `raw_sources/` beyond the
  71 already ingested (by directory listing, since the sixth batch's
  single file, `978-3-030-88203-7.pdf`, is no longer present — already
  fully ingested). Per standing practice, processed the first 10 files
  in alphabetical filename order rather than all 55 at once.
* **Duplicate check**: Of the first 10 files, one
  (`1-s2.0-S0890838922000853-main.pdf`) was confirmed by title/author/
  DOI check to be Tsang, Frost & Cao (2023) 'ESG disclosure: A
  literature review', already ingested as
  `academic_sources/tsang-frost-cao-2023-esg-disclosure-literature-review.md`
  — the fourth instance of the standing filename-unreliability
  reminder. The other 9 were confirmed genuinely new.
* **Ingest**: Processed the 9 genuinely new files as `Academic Paper`
  concept files: [Saha & Maji
  (2025)](academic_sources/saha-maji-2025-esg-disclosure-carbon-intensity.md) (ESG disclosure/carbon intensity, S&P 500), [Velte,
  Stawinoga & Lueg
  (2020)](academic_sources/velte-stawinoga-lueg-2020-carbon-performance-disclosure-review.md) (carbon performance/disclosure systematic review),
  [Siddique et al.
  (2026)](academic_sources/siddique-et-al-2026-carbon-risk-esg-disclosure-greenwashing.md) (carbon risk, ESG disclosure, greenwashing), [Tognato
  de Oliveira & Oliveira
  (2023)](academic_sources/tognato-oliveira-2023-circular-economy-indicators-sdgs.md) (circularity indicators vs. SDGs), [Babkin et al.
  (2023)](academic_sources/babkin-et-al-2023-esg-circular-economy-industrial-clusters.md) (circularity index for industrial cluster ecosystems),
  [Ragazou et al.
  (2025)](academic_sources/ragazou-et-al-2025-esg-human-capital-fuzzy-ahp-marcos.md) (capability-based ESG scoring via Fuzzy AHP-MARCOS),
  [Tumewang et al.
  (2024)](academic_sources/tumewang-et-al-2024-diversity-inclusion-esg-islamic-banks.md) (diversity/inclusion and ESG performance, Islamic vs.
  conventional banks), [Hossain & Özkal
  (2026)](academic_sources/hossain-ozkal-2026-double-materiality-textile-apparel.md) (double materiality, GRI/SASB/ESRS, textile and apparel
  sector), and [Delgado-Ceballos et al.
  (2023)](academic_sources/delgado-ceballos-et-al-2023-sdgs-double-materiality.md) (SDGs and double materiality, editorial).
* **Synthesis**: Created one new `Topic` page — [Carbon Disclosure &
  Performance](topics/carbon-disclosure-and-performance.md) (marked `emerging`) — gathering the three
  carbon-specific sources (Saha & Maji, Velte/Stawinoga/Lueg, Siddique
  et al.), a cluster distinct from the existing carbon-mandate coverage
  under [Mandatory ESG Disclosure
  Regulation](topics/mandatory-esg-disclosure-regulation.md) (Downar et al.). Extended five existing topics:
  [Circular Economy](topics/circular-economy.md) gained a new "Does the measurement hold up?"
  section (Tognato de Oliveira & Oliveira; Babkin et al.), critiquing
  circularity-indicator reliability; [ESG Data Quality & Ratings
  Divergence](topics/esg-data-quality-and-ratings-divergence.md) gained Ragazou et al.'s capability-based scoring
  methodology as a proposed fix to the disclosure-vs-substance gap;
  [Corporate Governance & Board
  Diversity](topics/corporate-governance-and-board-diversity.md) gained Tumewang et al.'s workforce-level (not
  board-level) diversity/inclusion evidence; [Materiality
  Assessment](topics/materiality-assessment.md) gained a new "Double materiality" section (Delgado-Ceballos
  et al.; Hossain & Özkal) giving the wiki its first formal treatment of
  the stakeholder-materiality/financial-materiality distinction and its
  CSRD/ESRS mandate; and [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md) gained a light cross-reference to Siddique et al. as a
  third empirical greenwashing test, carbon-risk-specific. Light
  cross-reference also added to [Mandatory ESG Disclosure
  Regulation](topics/mandatory-esg-disclosure-regulation.md) pointing to the new Carbon Disclosure & Performance
  topic. No new `type` values were needed — all 9 sources fit the
  existing `Academic Paper` type. Updated `academic_sources/index.md`
  (new "Carbon disclosure & performance" category; new entries under
  "Business case, financial performance & materiality", "Data quality &
  ratings divergence", "Environmental / circular economy", "Social &
  governance", and cross-listed under "Greenwashing & controversy"),
  `topics/index.md` (19 → 20 topics), and root `index.md` (57 → 66
  academic sources, 71 → 80 total ingested sources).
* **Remaining**: 45 files still unprocessed in `raw_sources/` — next
  batch should continue from file #11 alphabetically (`Agribusiness -
  2025 - Barbosa...pdf` onward) unless told otherwise.

## 2026-07-14
* **Duplicate check**: One new file, `978-3-030-88203-7.pdf`, appeared in
  `raw_sources/` (file modification time 2026-07-14, five days after the
  fifth batch's 2026-07-09 drop). Text-inspection confirmed it is a
  genuinely new source: Caroline D. Ditlev-Simonsen's *A Guide to
  Sustainable Corporate Responsibility: From Theory to Action*
  (Palgrave Macmillan/Springer, 2022, open access under CC BY 4.0),
  285 pages, 12 chapters — not present under any name in the wiki so far.
* **Ingest**: Processed all 12 chapters as a new `Practitioner Guide`
  (the wiki's second full-book ingest, after Gold Standard Sustainability
  Reporting). Unlike the Gold Standard guide, this is a broad university
  textbook rather than a narrow reporting-process handbook: it spans CSR
  history and philosophy (Ch. 2), classical economic theory read against
  sustainability (Ch. 3), the full UN/SDG framework landscape plus
  certifications, climate-disclosure and reporting frameworks, and EU/
  national transparency law (Ch. 4), a five-stage business-case maturity
  model applied to four landmark scandals — Nike, Arthur Andersen, VW,
  Rana Plaza (Ch. 5), circular economy business models (Ch. 6), a
  six-step corporate sustainability strategy process (Ch. 7), stakeholder
  management (Ch. 8), ESG investing and sustainable finance (Ch. 9),
  anti-corruption (Ch. 10), sustainable business development in
  Sub-Saharan Africa (Ch. 11), and a closing reflection on GDP,
  happiness, and whether sustainable development is realistic (Ch. 12).
  Each chapter was ingested as its own concept file (12 chapter pages
  plus one parent guide page, all `type: Practitioner Guide`), following
  the Gold Standard guide's established chapter-page convention.
* **Synthesis**: Created five new `Topic` pages for domains this wiki had
  no prior coverage of — [CSR Foundations: History, Ethics, and Economic
  Theory](topics/csr-foundations-history-ethics-and-economic-theory.md) (UN institutional history, virtue/duty/utilitarian
  ethics, the "founding" economists read against sustainability, and the
  GDP critique), [Anti-Corruption](topics/anti-corruption.md) (the UN Global Compact/UNCAC
  framework and why social norms, not just codes of conduct, determine
  outcomes), [ESG Investing and Sustainable Finance](topics/esg-investing-and-sustainable-finance.md) (how ESG
  scores are built and diverge on the investor side, the EU Taxonomy,
  SRI strategies, and Norway's sovereign wealth fund as a worked
  exclusion case), [Sustainability and Business Development in Emerging
  Economies](topics/sustainability-and-business-development-in-emerging-economies.md) (aid effectiveness and five levers for sustainable
  business development, Sub-Saharan Africa case), and [Corporate
  Sustainability Strategy Implementation](topics/corporate-sustainability-strategy-implementation.md) (the Anchor-Map-Test-Launch-
  Implement-Report cycle, distinct from the GRI reporting process
  itself). Extended seven existing topics with material from this
  source: [Circular Economy](topics/circular-economy.md) gained the butterfly diagram, the
  R-hierarchy, and product-as-service company examples; [ESG &
  Financial Performance: the Business Case](topics/esg-financial-performance-business-case.md) gained the five-stage
  Ignore-to-Proact maturity model and the four scandal cases;
  [Mandatory ESG Disclosure Regulation](topics/mandatory-esg-disclosure-regulation.md) and [Human Rights Due
  Diligence](topics/human-rights-due-diligence.md) both gained the UN/OECD/EU institutional and legal
  history underneath the mandates and due-diligence evidence they
  already covered; [Stakeholder Engagement & Supply Chain
  Accountability](topics/stakeholder-engagement-and-supply-chain-accountability.md) gained a fuller stakeholder taxonomy and the
  Telenor/Lego-Greenpeace cases; [Materiality Assessment](topics/materiality-assessment.md) gained two
  worked company examples (Unilever, Canon); and [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md) gained the Volkswagen case as a claims-fabrication
  (not just claims-exaggeration) example. Light cross-reference additions
  were made to [ESG Data Quality & Ratings Divergence](topics/esg-data-quality-and-ratings-divergence.md) and [ESG in
  SMEs](topics/esg-in-smes.md) pointing to the new topics. No new `type` values were needed
  — the whole source fit the existing `Practitioner Guide` type. Updated
  `guides/index.md`, `topics/index.md` (14 → 19 topics), root `index.md`,
  and `OKF_SCHEMA.md` to reflect the new counts and this batch's history.

## 2026-07-09
* **Duplicate check**: 14 files were present in `raw_sources/` beyond
  the 58 already ingested (identified by file modification time —
  everything dated 2026-07-08 22:17 or earlier was already processed).
  `sustainability-15-06633-v3 (1).pdf` was an exact MD5 duplicate of
  `sustainability-15-06633-v3.pdf` (same drop, two filenames) and was
  skipped outright without opening. Of the remaining 13, `180752809X.pdf`
  was confirmed by title/DOI check (`10.3846/jbem.2022.16202`) to be
  [Shaikh (2022)](academic_sources/shaikh-2022-esg-practice-firm-performance-international.md), already ingested in the first batch — the third
  batch running into the standing reminder that `raw_sources/` filenames
  are not reliable identifiers.
* **Ingest**: Processed the 12 genuinely new files, all academic papers
  (2023–2026, one still early-2026). Unlike prior batches, this group
  clustered tightly around a single new framing: ESG disclosure treated
  specifically as an *accounting* problem — sustainability/environmental/
  green accounting as an emerging discipline (Kumar & Kumar's conceptual
  paradigm-shift paper; three independent literature reviews from
  Handayani, Andika, and Nyakuwanika & Panicker, all converging on
  jurisdictional inconsistency and standards fragmentation as the core
  barrier), the accounting profession's own evolving role (Garefalakis
  et al.'s chartered-accountants survey + bibliometric study), an
  empirical accounting-systems mechanism (Al Amosh's finding that
  accounting reporting complexity itself suppresses ESG disclosure), a
  disruption-focused bibliometric view (Comoli, Tettamanzi & Murgolo),
  and two sector-specific applications of "green"/sustainability
  accounting outside the usual large-listed-firm setting (Camilleri on
  hospitality, Sklavos et al. on municipal/urban governance). The
  remaining three sources connected more naturally to existing topics:
  Tsang, Frost & Cao (2023), a landmark general ESG-disclosure literature
  review; Atkins et al. (2023), a qualitative study of ESG metric
  effectiveness under COVID-19; and Sun, Ran & Wang (2025), finding ESG
  performance drives digital transformation in large Chinese new-energy
  firms — the reverse causal direction from Naseem et al.'s SME evidence
  already in the wiki.
* **Synthesis**: Created one new `Topic` page — [ESG Accounting and the
  Accounting Profession](topics/esg-accounting-and-the-accounting-profession.md) — gathering the 9 accounting-cluster sources
  (Al Amosh, Andika, Camilleri, Comoli/Tettamanzi/Murgolo, Garefalakis et
  al., Handayani, Kumar & Kumar, Nyakuwanika & Panicker, Sklavos et al.),
  the first new topic since the two added in the 2026-07-08 afternoon
  batch. Extended three existing topics: [ESG Disclosure Research
  Landscape](topics/esg-disclosure-research-landscape.md) gained Tsang, Frost & Cao's accounting-research-specific
  literature review, cross-linked to the new accounting topic; [ESG Data
  Quality & Ratings Divergence](topics/esg-data-quality-and-ratings-divergence.md) gained Al Amosh's firm-level
  accounting-complexity mechanism (a companion to the topic's existing
  rating-agency-level explanations) and Atkins et al.'s crisis-conditions
  qualitative view of metric effectiveness; [ESG & Financial Performance:
  the Business Case](topics/esg-financial-performance-business-case.md) gained Sun, Ran & Wang's reversed-direction
  ESG-to-digital-transformation evidence, with a light cross-reference
  added from [ESG in SMEs](topics/esg-in-smes.md)'s Naseem et al. section pointing to it as a
  same-constructs/opposite-direction/opposite-context companion. Updated
  `academic_sources/index.md` with a new "ESG accounting & the accounting
  profession" category (plus additions to three existing categories),
  `topics/index.md`, root `index.md`, and `OKF_SCHEMA.md` to reflect the
  new counts (57 academic sources, 14 topics, 70 total ingested sources).
  No new `type` values were needed — all 12 sources fit the existing
  `Academic Paper` type.

## 2026-07-08 (afternoon batch)
* **Duplicate check**: 31 new files appeared in `raw_sources/` since the
  morning batch. Title/author/DOI-checked all 31 against the 16 sources
  ingested so far (the morning batch's 4 Gold Standard chapters plus the
  15+8 already in the wiki) — all 31 were confirmed genuinely new, none
  duplicates under unfamiliar filenames (unlike the 2026-07-07 and
  morning-2026-07-08 batches).
* **Ingest**: Processed all 31 new files: 30 peer-reviewed/working-paper
  academic sources (mostly 2022–2026, several still early-view/in-press)
  and one professional-body practitioner magazine article (Mahmood 2025,
  on IFRS S1/S2). Added a new `Practitioner Article` type value for the
  latter — a standalone piece with no chapter structure, distinct from
  the existing `Practitioner Guide` type. The 30 academic papers cluster
  around several themes: CEO characteristics and ESG disclosure (CEO
  power, narcissism, personality, family-firm CEO attributes — 5
  sources), corporate governance and board diversity (gender diversity,
  audit committees, CEO duality, foreign directors, family-firm
  ownership, capital-provider ownership structure — 7 sources), the
  ESG-financial-performance business case across new sectors and markets
  (agri-food, banking, Vietnam manufacturing, Palestine/Jordan, BRICS —
  9 sources), ESG data quality and ratings divergence (rating
  disagreement and stock liquidity, "missing M scores," a bibliometric
  view of credit ratings — 3 sources), greenwashing/controversy (energy-
  sector controversy detection, BRICS green-signalling — 2 sources, one
  shared with the business-case cluster), ESG in SMEs (signalling,
  digital transformation, agricultural scoring methodology — 3 sources,
  new topic), and the broader research landscape (an ISSB board member's
  conceptual paper, two further bibliometric/literature reviews, a
  textual-analysis methods paper — 4 sources).
* **Synthesis**: Created two new `Topic` pages — [CEO Characteristics
  and ESG
  Disclosure](topics/ceo-characteristics-and-esg-disclosure.md) (the
  first genuinely new topic cluster since the 2026-07-06 topic layer was
  established) and [ESG in SMEs](topics/esg-in-smes.md) — and extended
  six of the eleven existing topics with substantial new sections rather
  than treating any as isolated additions: [ESG & Financial Performance:
  the Business
  Case](topics/esg-financial-performance-business-case.md) gained a
  "the aggregate answer fragments once you disaggregate" section showing
  pillar/sector/market-level effects diverge even as the headline
  business case holds; [Corporate Governance & Board
  Diversity](topics/corporate-governance-and-board-diversity.md) gained
  a section showing governance-quality effects on ESG splinter into
  heterogeneous, sometimes conflicting mechanisms once disaggregated
  by attribute; [ESG Data Quality & Ratings
  Divergence](topics/esg-data-quality-and-ratings-divergence.md) gained
  evidence that rating disagreement can be informative (not just noisy)
  to markets, plus a credit-ratings-specific bibliometric view;
  [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md)
  gained firm-level (standardisation vs. volume) and market-level
  (institutional governance quality) empirical tests of what
  distinguishes credible disclosure from greenwashing, plus a CEO-level
  psychological companion to Delmas & Burbano's driver framework;
  [Mandatory ESG Disclosure
  Regulation](topics/mandatory-esg-disclosure-regulation.md) gained the
  standard-setter's own rationale (Barker) and a preparer-facing IFRS
  S1/S2 compliance summary (Mahmood) bookending the existing empirical
  mandate evidence; [ESG Disclosure Research
  Landscape](topics/esg-disclosure-research-landscape.md) gained a
  second bibliometric method, a measurement-methodology paper, and a
  reporting-quality critique. Updated `academic_sources/index.md` with
  new thematic categories (CEO characteristics; data quality; mandatory
  reporting; research landscape; greenwashing/controversy; SMEs) rather
  than only appending to the original four categories, since the new
  batch's themes didn't map cleanly onto the original grouping. Updated
  `guides/index.md`, `topics/index.md`, root `index.md`, and
  `OKF_SCHEMA.md` to reflect the new counts (45 academic sources, 13
  topics, 58 total ingested sources) and the new `Practitioner Article`
  type.

## 2026-07-08 (morning batch)
* **Duplicate check**: Of the 24 files present in `raw_sources/`, 9 were
  not new despite looking unfamiliar by filename: `1-s2.0-S1045235424000157-main.pdf`
  (= Rogerson, Scarpa & Snelson-Powell 2024), `1-s2.0-S2590051X24000686-main.pdf`
  (= Sundarasen et al. 2024), `1-s2.0-S2666791624000253-main.pdf` (=
  Khamisu & Paluri 2024), `2006.16099v3.pdf` (= Duchini et al. 2022,
  arXiv copy of the already-ingested paper), `rfac033.pdf` (= Berg,
  Kölbel & Rigobon 2022), `s11142-021-09609-5.pdf` (= Christensen, Hail
  & Leuz 2021), `s11142-021-09611-x.pdf` (= Downar et al. 2021),
  `ssrn-2575912.pdf` (= Khan, Serafeim & Yoon 2016), and the "Strategic
  Management Journal" Flammer PDF (= Flammer, Hong & Minor 2019). A
  tenth file, "Introduction to sustainability reporting.pdf" (pp. 29–32),
  was also confirmed by text comparison to be the exact source already
  filed as `guides/gold-standard-sustainability-reporting-1-sustainability-context.md`
  ("Chapter 1"), not new front matter. Extends the 2026-07-07 reminder
  that filenames in `raw_sources/` are not reliable identifiers.
* **Ingest**: Processed the 4 remaining genuinely new files, all further
  chapters of the "Gold Standard Sustainability Reporting" guide:
  Chapter 7 ("Software", pp. 82–83 — closing the guide's last known gap,
  flagged since 2026-07-06), Chapter 10 ("Q&A for Reporters and
  Non-Reporters", pp. 93–96), Chapter 11 ("Sustainability Report
  Evaluation", pp. 97–103), and Appendix 1 ("The Usual Suspects", pp.
  104–106). The guide is now fully ingested — all 9 numbered chapters
  plus Appendix 1 — with no known content gaps remaining. No new `type`
  values were needed.
* **Synthesis**: Extended three existing `topics/` pages with the new
  chapters rather than creating new ones — [Sustainability Reporting
  Process](topics/sustainability-reporting-process.md) gained a
  "Software" section and expanded its "Supplementary material" section
  to cover Chapters 10 and 11 and Appendix 1; [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md)
  gained a concrete scoring rubric from Chapter 11 plus a simpler
  front-line checklist from Chapter 10; [Materiality
  Assessment](topics/materiality-assessment.md) gained Chapter 11's
  materiality checklist and Appendix 1's sector-by-sector reference
  list; [Mandatory ESG Disclosure
  Regulation](topics/mandatory-esg-disclosure-regulation.md) gained
  Chapter 10's practitioner-side mandate statistics and cost figures as
  corroboration of the academic evidence already there.

## 2026-07-07
* **Correction**: The Gold Standard guide's process was described as
  "five-phase" pending Chapter 1. With Chapters 1, 6, 8, and 9 now
  ingested, corrected this to a **six-phase** core cycle (Context →
  Prepare → Connect → Define → Monitor → Report), with Assurance
  (numbered Chapter 8 in the source) understood as a step embedded
  within the Report phase's timeline rather than a separate phase, and
  Chapter 9 ("Additional Insights") understood as supplementary
  appendix material outside the core cycle. Updated
  `guides/gold-standard-sustainability-reporting.md`, `guides/index.md`,
  and `topics/sustainability-reporting-process.md` accordingly.
* **Synthesis**: Cross-referenced all 8 new sources into the existing
  `topics/` layer rather than treating them as isolated additions —
  e.g. [Eccles, Ioannou & Serafeim
  (2014)](academic_sources/eccles-ioannou-serafeim-2014-corporate-sustainability-organizational-processes.md)
  now supplies a mechanism-level explanation inside [ESG & Financial
  Performance: the Business
  Case](topics/esg-financial-performance-business-case.md); [LeBaron,
  Lister & Dauvergne
  (2017)](academic_sources/lebaron-lister-dauvergne-2017-ethical-audit-regime.md)
  on ethical supply-chain audits was added to [Human Rights Due
  Diligence](topics/human-rights-due-diligence.md) as the module's
  primary Module 7 reading and cross-linked into both [Stakeholder
  Engagement & Supply Chain
  Accountability](topics/stakeholder-engagement-and-supply-chain-accountability.md)
  and [Greenwashing & Claims
  Substantiation](topics/greenwashing-and-claims-substantiation.md) (the
  "verification mechanism can itself fail" angle, set against the new
  Assurance chapter); [Duchini et al.
  (2022)](academic_sources/duchini-et-al-2022-pay-transparency-gender-equality.md)
  on the UK gender pay gap disclosure mandate was paired with Downar et
  al.'s carbon-mandate study inside [Mandatory ESG Disclosure
  Regulation](topics/mandatory-esg-disclosure-regulation.md); [Flammer,
  Hong & Minor
  (2019)](academic_sources/flammer-hong-minor-2019-csr-executive-compensation.md)
  on CSR-linked executive pay was added to [Corporate Governance & Board
  Diversity](topics/corporate-governance-and-board-diversity.md). No new
  `Topic` pages were needed this batch — all 8 sources connected into
  the existing 11.
* **Ingest**: Processed 8 PDFs from `raw_sources/`: 4 academic papers
  (Eccles/Ioannou/Serafeim 2014, Flammer/Hong/Minor 2019,
  LeBaron/Lister/Dauvergne 2017, Duchini et al. 2022) and 4 chapters of
  the "Gold Standard Sustainability Reporting" guide (Chapter 1
  "Sustainability Context" — closing the gap flagged on 2026-07-06 —
  plus Chapters 6 "Report", 8 "Assurance", and 9 "Additional Insights
  for Reporters and Non-Reporters"). Note: `retrieve.pdf` and
  `ssrn-2699610.pdf` were initially both suspected as new sources but
  text-checking confirmed `ssrn-2699610.pdf` is the already-ingested
  Friede/Busch/Bassen (2015) paper and `retrieve.pdf` is actually the
  new Eccles/Ioannou/Serafeim (2014) paper — worth a reminder that
  filenames in `raw_sources/` aren't reliable identifiers.
* **Gap noted**: Chapter 7 of the Gold Standard guide (reporting
  software, referenced within Chapter 6) is still not in `raw_sources/`
  — now the guide's only remaining known content gap.

## 2026-07-06
* **Synthesis**: Built the `topics/` concept layer (11 pages) that
  cross-references and synthesizes the source-layer files below, rather
  than restating single-source summaries — e.g. [Circular
  Economy](topics/circular-economy.md) pairs the Geissdoerfer and Bocken
  papers, [Materiality Assessment](topics/materiality-assessment.md)
  pairs the Khan/Serafeim/Yoon evidence with the Gold Standard guide's
  Define phase. Added backlinks from every academic source and guide
  chapter to its relevant topic page(s). Added `Topic` to the type
  taxonomy. This was a correction: the first ingest pass only produced
  source-layer pages and skipped the synthesis step the OKF/wiki pattern
  calls for.
* **Ingest**: Processed 15 PDFs from `raw_sources/` (11 academic papers +
  4 chapters of the "Gold Standard Sustainability Reporting" practitioner
  guide). Created `academic_sources/` (11 concept files + index) and
  `guides/` (5 concept files + index). Established the type taxonomy:
  `Academic Paper`, `Practitioner Guide`. Updated root `index.md` and
  `OKF_SCHEMA.md` to reflect this first calibration batch.
* **Gap noted**: Chapter 1 ("Sustainability Context") of the Gold Standard
  guide was not among the ingested files — flagged in
  `guides/gold-standard-sustainability-reporting.md` for a future ingest
  pass.
* **Initialization**: Created the OKF scaffold (`raw_sources/`,
  `esg_disclosure_wiki/`, `OKF_SCHEMA.md`) for the ESG Disclosure course
  module wiki. No sources ingested yet.
