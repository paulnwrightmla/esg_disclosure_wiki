# ESG Disclosure Wiki — Update Log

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
