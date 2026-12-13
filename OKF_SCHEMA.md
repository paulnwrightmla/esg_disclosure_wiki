# ESG Disclosure — OKF Wiki Schema

## Purpose

This wiki is the instructor knowledge base for a new course module on
ESG Disclosure. It's built for course design and delivery: accumulating
and organizing standards, frameworks, readings, and case material into
a structured reference that supports building out lecture content,
readings lists, and the shape of the module over time. It is the source
of truth Claude reads from when helping design or update the course.

## Layers

- `raw_sources/` — immutable original material.
- `esg_disclosure_wiki/` — the OKF bundle, agent-maintained.
- This file — conventions, co-evolved over time.

## What counts as a "concept"

Established from the first ingest batch (15 PDFs, 2026-07-06). Two
`type` values have stabilized so far:

- **`Academic Paper`** — a peer-reviewed journal article or academic
  working paper. Body sections used: `# Summary`, `# Key Points`,
  `# Relevance` (how it connects to the course/other concepts),
  `# Citations`.
- **`Practitioner Guide`** — practical, process-level reporting guidance
  rather than research (e.g. a step-by-step reporting handbook, chapter
  by chapter). Same body section pattern as `Academic Paper`, plus a
  `# Status` section where a source is incomplete (e.g. a missing
  chapter).
- **`Practitioner Article`** — a single, standalone practitioner-facing
  piece (e.g. a professional-body magazine article) rather than a
  multi-chapter step-by-step handbook. Introduced in the fourth ingest
  batch (2026-07-08 afternoon) for
  `guides/mahmood-2025-esg-reporting-and-disclosure.md`, which explains
  IFRS S1/S2 disclosure requirements but has no chapter structure or
  `# Status` section to track, unlike a `Practitioner Guide`. Same body
  section pattern as `Academic Paper`.
- **`Topic`** — a synthesized concept page that cross-references multiple
  `Academic Paper`/`Practitioner Guide` concepts around a shared theme
  (e.g. Greenwashing, Circular Economy, Materiality Assessment). This is
  the layer that does the actual connecting/comparing work the wiki
  pattern is for — added after the first source-layer ingest pass turned
  out to be summaries only, with no synthesis across sources. Body
  sections used: `# The concept`, then source-specific subheadings (e.g.
  `# What the evidence says`), `# Relevance`, `# Citations` (listing every
  contributing source). Every `Academic Paper`/`Practitioner Guide`
  concept should link forward to the `Topic` page(s) it feeds under its
  own `# Topics` heading, so the graph is bidirectional.

Not yet introduced, but anticipated once the course's own module-map
document is ingested into `raw_sources/`: `Pillar` (one of the four
course pillars) and `Module` (one of the twelve 30-minute modules) — the
proposed structure discussed with the user before this batch. Also
anticipated: a `Resource` type for official standards/tools (IFRS S1,
GRI, SASB, GHG Protocol, TNFD, etc.), which weren't part of this batch
since none of the 15 ingested PDFs were of that kind.

## Frontmatter

```
---
type: <short descriptive string>       # REQUIRED
title: <display name>                  # recommended
description: <one-line summary>        # recommended
resource: <canonical URL/URI, if any>  # optional
tags: [<tag>, <tag>]                   # optional
timestamp: <ISO 8601 datetime>         # optional, last meaningful change
---
```

Unknown/extra keys are fine and should be preserved.

## Citations

Yes — every concept file ends with a `# Citations` section: a full
bibliography of every source that contributed to it, one entry per
source, in full Harvard referencing format (current convention — Cite
Them Right Harvard style), ordered alphabetically by the first author's
family name (or organisation name, for corporate/institutional sources).
This sits alongside — not instead of — the frontmatter `resource` field.

Applies going forward, from the first source ingested onward (there is
nothing retroactive yet, since the wiki is currently empty).

## Reserved filenames

- `index.md` — directory listing for progressive disclosure. One per
  folder as the wiki grows. No frontmatter except at the bundle root,
  where `okf_version: "0.1"` appears.
- `log.md` — chronological, append-only change history. Newest entries
  first within each date heading.

## Workflows

**Ingest** — drop a source into `raw_sources/`, ask Claude to process
it. It reads the source, drafts/updates the relevant concept file(s) in
`esg_disclosure_wiki/`, updates the nearest `index.md`, and appends an
entry to `log.md`.

First real batch (15 PDFs) was processed together and presented for
review afterward, rather than one at a time — treat this as the working
default unless told otherwise on the next ingest.

**Query** — ask a question against the wiki. Claude reads `index.md` to
find relevant concepts, drills into the linked files, answers with
citations back to concept files (and ultimately raw sources). Good
answers — a comparison, a synthesis, an outline — get filed back into
`esg_disclosure_wiki/` as new pages, not left in chat.

**Lint** — periodically, ask Claude to health-check the wiki:
contradictions between concepts, stale claims superseded by newer
sources, orphan pages with no inbound links, concepts mentioned but not
yet written up, missing cross-references.

## Interface

Tool + files only (Claude/Cowork, working directly on the files). No
separate visual app (e.g. Obsidian) in the loop.

## Status

122 sources ingested across eleven batches: 15 (2026-07-06) + 8
(2026-07-07) + 4 (2026-07-08 morning) + 31 (2026-07-08 afternoon) + 12
(2026-07-09) + 1 (2026-07-14) + 9 of the first 10 files of a new
55-file drop (2026-07-17 morning, one file a duplicate) + 9 of the next
10 files of the same drop (2026-07-17 afternoon, one file an internal
duplicate — the same paper saved under two filenames within the drop)
+ 9 of the following 10 files of the same drop (2026-07-17, third batch
of the day, one file a duplicate of an already-ingested paper saved
under its plain title) + 15 of the following 15 files of the same drop
(2026-07-17, fourth batch of the day, one pair of MD5-identical
filenames both duplicating an already-ingested paper, plus a 3-chapter
PhD dissertation split into three `Academic Paper` concept files — see
tenth-batch note) + 9 of the final 10 files of the same drop (2026-07-17,
fifth and closing batch of the day, one internal duplicate pair with
near-identical filenames — see eleventh-batch note below). `raw_sources/`
is now fully processed; 0 files remain unprocessed. 108 academic papers,
all 11 numbered chapters plus Appendix 1 of the Gold Standard
Sustainability Reporting guide, all 12 chapters of a second full-book
`Practitioner Guide` (A Guide to Sustainable Corporate Responsibility:
From Theory to Action, Ditlev-Simonsen, 2022 — fully ingested, no known
content gaps remain in either guide), and one standalone `Practitioner
Article`, synthesized into 20 `Topic` concept pages with bidirectional
links back to their sources. Type taxonomy has held steady in shape
across all eleven batches (`Academic Paper`, `Practitioner Guide`,
`Topic`), with one new value added in the fourth batch (`Practitioner
Article`, for a single standalone practitioner piece with no chapter
structure); the sixth through eleventh batches needed no new type,
since their sources fit the existing `Practitioner Guide`/`Academic
Paper` types cleanly — including the tenth batch's PhD dissertation
chapters, each treated as a standalone `Academic Paper` rather than a
new type, following the precedent of chaptering multi-part sources set
by the two `Practitioner Guide` textbooks. `Pillar`/`Module`/`Resource`
anticipated but not yet introduced — pending ingest of the course's own
module-map document and official standards documents. The Gold Standard
guide's process is six core phases (Context through Report, Assurance
embedded within Report) plus a software chapter and four supplementary/
appendix chapters — see `topics/sustainability-reporting-process.md`.
The Ditlev-Simonsen guide is broader and non-process-sequential: 12
chapters spanning CSR history/ethics, economic theory, UN/SDG
frameworks, the business case, circular economy, strategy
implementation, stakeholder management, ESG finance, anti-corruption,
and sustainable business development in emerging economies — see
`guides/sustainable-corporate-responsibility-guide.md` for the full
chapter map.

Third-batch note: of the 24 files in `raw_sources/` at the start of that
batch, only 4 were genuinely new (the Gold Standard guide's Chapters 7,
10, 11, and Appendix 1); the other 9 unprocessed-looking files, including
one titled "Introduction to sustainability reporting" that reads as if
it should precede the already-ingested Chapter 1, turned out on
text-inspection to be exact duplicates of already-ingested academic
papers and that same Chapter 1, saved under unrelated filenames (DOI
strings, arXiv IDs, SSRN IDs, journal-article export names). This
reinforces the standing reminder in `log.md` (2026-07-07) that filenames
in `raw_sources/` are not reliable identifiers — always text-check an
unfamiliar-looking file against the existing wiki before treating it as
new.

Fourth-batch note (2026-07-08 afternoon): 31 new files appeared in
`raw_sources/`, all confirmed genuinely new by title/author/DOI check
against the 16 sources ingested so far (not duplicates under unfamiliar
filenames, unlike the third batch). 30 were academic journal articles
(mostly 2022–2026, several still in early-view/in-press status) and one
was a professional-body magazine article. Two new `Topic` pages were
needed — [CEO Characteristics and ESG
Disclosure](esg_disclosure_wiki/topics/ceo-characteristics-and-esg-disclosure.md) and [ESG in
SMEs](esg_disclosure_wiki/topics/esg-in-smes.md) — the first genuinely new topic clusters since the
2026-07-06 topic layer was established; the other 28 academic sources
and the one practitioner article extended six of the eleven existing
topics rather than requiring further new ones.

Fifth-batch note (2026-07-09): 14 files were present in `raw_sources/`
beyond the 58 already ingested (by file modification time). One,
`sustainability-15-06633-v3 (1).pdf`, was an exact MD5 duplicate of
`sustainability-15-06633-v3.pdf` in the same drop and was skipped
outright. Of the remaining 13, one (`180752809X.pdf`) was confirmed by
title/DOI check to be Shaikh (2022), already ingested under a different
filename — the third instance of the standing filename-unreliability
reminder. The 12 genuinely new files were all academic papers, and
clustered strongly around treating ESG disclosure as an *accounting*
problem specifically (sustainability/environmental/green accounting,
the accounting profession's role, accounting-system properties like
complexity and standardisation) — strong and distinct enough to warrant
a new `Topic` page, [ESG Accounting and the Accounting
Profession](esg_disclosure_wiki/topics/esg-accounting-and-the-accounting-profession.md), gathering 9 of the 12. The
remaining 3 extended existing topics: [Tsang, Frost & Cao
(2023)](esg_disclosure_wiki/academic_sources/tsang-frost-cao-2023-esg-disclosure-literature-review.md), a landmark general ESG-disclosure
literature review, into [ESG Disclosure Research
Landscape](esg_disclosure_wiki/topics/esg-disclosure-research-landscape.md); [Atkins et al.
(2023)](esg_disclosure_wiki/academic_sources/atkins-et-al-2023-esg-metrics-covid-19-effectiveness.md), on ESG metric effectiveness under
COVID-19, into [ESG Data Quality & Ratings
Divergence](esg_disclosure_wiki/topics/esg-data-quality-and-ratings-divergence.md); and [Sun, Ran & Wang
(2025)](esg_disclosure_wiki/academic_sources/sun-ran-wang-2025-esg-performance-digital-transformation-china.md), on ESG performance driving digital
transformation (the reverse causal direction from Naseem et al.'s
SME evidence), into [ESG & Financial Performance: the Business
Case](esg_disclosure_wiki/topics/esg-financial-performance-business-case.md), with a cross-link back from [ESG in
SMEs](esg_disclosure_wiki/topics/esg-in-smes.md). No new `type` values were needed. Updated
`academic_sources/index.md` with a new "ESG accounting & the accounting
profession" category, `topics/index.md`, root `index.md`, and this file
to reflect the new counts (57 academic sources, 14 topics, 70 total
ingested sources).

Sixth-batch note (2026-07-14): a single new file appeared in
`raw_sources/` — `978-3-030-88203-7.pdf`, confirmed genuinely new by
file-modification-time check (dated five days after the fifth batch)
and by text/title inspection: Caroline D. Ditlev-Simonsen's open-access
textbook *A Guide to Sustainable Corporate Responsibility: From Theory
to Action* (Palgrave Macmillan/Springer, 2022), 285 pages, 12 chapters.
This is the wiki's second full-book ingest and, unlike the Gold
Standard guide (a narrow, process-sequential reporting handbook), is a
broad university textbook whose 12 chapters touch nearly every existing
`Topic` page and introduce three genuinely new domains with no prior
wiki coverage: anti-corruption, ESG investing/sustainable finance, and
sustainable business development in emerging economies. Five new
`Topic` pages were created — [CSR Foundations: History, Ethics, and
Economic
Theory](esg_disclosure_wiki/topics/csr-foundations-history-ethics-and-economic-theory.md), [Anti-Corruption](esg_disclosure_wiki/topics/anti-corruption.md), [ESG Investing and Sustainable
Finance](esg_disclosure_wiki/topics/esg-investing-and-sustainable-finance.md), [Sustainability and Business Development in Emerging
Economies](esg_disclosure_wiki/topics/sustainability-and-business-development-in-emerging-economies.md), and [Corporate Sustainability Strategy
Implementation](esg_disclosure_wiki/topics/corporate-sustainability-strategy-implementation.md) — and seven existing topics were extended:
[Circular Economy](esg_disclosure_wiki/topics/circular-economy.md), [ESG & Financial Performance: the Business
Case](esg_disclosure_wiki/topics/esg-financial-performance-business-case.md), [Mandatory ESG Disclosure Regulation](esg_disclosure_wiki/topics/mandatory-esg-disclosure-regulation.md), [Human Rights Due
Diligence](esg_disclosure_wiki/topics/human-rights-due-diligence.md), [Stakeholder Engagement & Supply Chain
Accountability](esg_disclosure_wiki/topics/stakeholder-engagement-and-supply-chain-accountability.md), [Materiality Assessment](esg_disclosure_wiki/topics/materiality-assessment.md), and [Greenwashing & Claims
Substantiation](esg_disclosure_wiki/topics/greenwashing-and-claims-substantiation.md), plus light cross-reference additions to [ESG Data
Quality & Ratings Divergence](esg_disclosure_wiki/topics/esg-data-quality-and-ratings-divergence.md) and [ESG in SMEs](esg_disclosure_wiki/topics/esg-in-smes.md). No new
`type` values were needed — all 12 chapters fit the existing
`Practitioner Guide` type. Updated `guides/index.md`, `topics/index.md`,
root `index.md`, and this file to reflect the new counts (71 total
ingested sources, 19 topics, two fully-ingested practitioner guides).

Seventh-batch note (2026-07-17): a much larger new drop appeared in
`raw_sources/` — 55 files, well beyond the single-file trickle of the
sixth batch. Per the wiki's working default for large batches, only the
first 10 files (alphabetical filename order) were processed this round;
45 remain for a future batch. Of the 10, one
(`1-s2.0-S0890838922000853-main.pdf`) was confirmed by title/author/DOI
check to be Tsang, Frost & Cao (2023), already ingested under a
different filename — the fourth instance of the standing
filename-unreliability reminder. The 9 genuinely new files were all
academic papers and clustered into three groups: three papers
specifically about carbon disclosure/performance/greenwashing (Saha &
Maji; Velte, Stawinoga & Lueg; Siddique et al.) — distinct enough from
the wiki's existing carbon-*mandate* coverage (Downar et al., under
Mandatory ESG Disclosure Regulation) to warrant a new `Topic` page,
[Carbon Disclosure &
Performance](esg_disclosure_wiki/topics/carbon-disclosure-and-performance.md), marked `emerging`; two further circular-economy
indicator-critique papers (Tognato de Oliveira & Oliveira; Babkin et
al.), extending [Circular
Economy](esg_disclosure_wiki/topics/circular-economy.md); and two double-materiality papers (Delgado-Ceballos
et al.; Hossain & Özkal), extending [Materiality
Assessment](esg_disclosure_wiki/topics/materiality-assessment.md) with the wiki's first formal treatment of that concept.
The remaining two sources extended [ESG Data Quality & Ratings
Divergence](esg_disclosure_wiki/topics/esg-data-quality-and-ratings-divergence.md) (Ragazou et al., a capability-based ESG scoring
methodology) and [Corporate Governance & Board
Diversity](esg_disclosure_wiki/topics/corporate-governance-and-board-diversity.md) (Tumewang et al., workforce-level rather than
board-level diversity/inclusion). No new `type` values were needed —
all 9 sources fit the existing `Academic Paper` type. Updated
`academic_sources/index.md` (new "Carbon disclosure & performance"
category), `topics/index.md` (19 → 20 topics), root `index.md`, and
this file to reflect the new counts (80 total ingested sources, 66
academic papers, 20 topics). The `emerging` status on Carbon Disclosure
& Performance reflects that it's built from only 3 sources so far and
has no carbon-assurance/verification source yet — worth revisiting once
the remaining 45 files in `raw_sources/` are processed, since several
look carbon- or circular-economy-related by filename (e.g. multiple
double-materiality and circular-economy-titled PDFs remain unprocessed).

Eighth-batch note (2026-07-17 afternoon): continued the same 55-file
drop, processing the next 10 files in alphabetical filename order
(files 11-20 of the full `raw_sources/` listing sorted lexicographically
— the same ordering convention that produced the seventh batch's first
10, used here since the log's suggested next-file name did not match a
strict re-sort of the directory). This batch surfaced a duplicate of a
different kind than the six standing filename-unreliability instances:
two of the 10 filenames (`Agyemang_Exploring the ESG_Circular Economy
Nexus in Emerging Markets.pdf` and `Bus Strat Env - 2025 - Agyemang -
Exploring the ESG‐Circular Economy Nexus in Emerging Markets...pdf`)
are the exact same paper (Agyemang, Osei & Kongkuah, 2025) saved twice
*within the drop itself*, confirmed by a zero-diff text comparison
rather than a check against already-ingested sources — leaving 9
genuinely new files. Circular economy dominated this batch: 5 of the 9
sources — [Fatimah et al.
(2023)](esg_disclosure_wiki/academic_sources/fatimah-et-al-2023-circular-economy-ebusiness-esg.md) (e-business/digitalisation model), [Macher &
Szigeti (2025)](esg_disclosure_wiki/academic_sources/macher-szigeti-2025-circular-economy-esg-metrics-eu.md) (EU country-level metrics), [Barbosa et al.
(2026)](esg_disclosure_wiki/academic_sources/barbosa-et-al-2026-government-support-collaboration-circular-economy-esg.md) (Brazilian agri-food adoption drivers), [Agyemang, Osei &
Kongkuah (2025)](esg_disclosure_wiki/academic_sources/agyemang-osei-kongkuah-2025-esg-circular-economy-nexus-emerging-markets.md) (Sub-Saharan Africa, ESG disclosure → CE
adoption), and [Leggerini et al.
(2026)](esg_disclosure_wiki/academic_sources/leggerini-et-al-2026-circular-economy-disclosure-esg-performance.md) (disclosure-verification test) — all extended [Circular
Economy](esg_disclosure_wiki/topics/circular-economy.md) rather than requiring a new `Topic` page, giving that
topic firm-level adoption drivers, macro/country-level evidence, and a
disclosure-verification test alongside its existing definitional,
design, and measurement-critique material. The remaining four sources
extended existing topics without a new page: [Bui, Houqe & Zaman
(2020)](esg_disclosure_wiki/academic_sources/bui-houqe-zaman-2020-climate-governance-carbon-disclosure-performance.md) added a climate-governance mechanism to [Carbon Disclosure &
Performance](esg_disclosure_wiki/topics/carbon-disclosure-and-performance.md) (still marked `emerging` — a dedicated carbon-assurance/
verification source is still absent); [Lungu et al.
(2025)](esg_disclosure_wiki/academic_sources/lungu-et-al-2025-double-materiality-esg-sdgs.md) added the first firm-level empirical test to [Materiality
Assessment](esg_disclosure_wiki/topics/materiality-assessment.md)'s double-materiality pair (now a trio); and [Zhu, Brozkova,
Ahmadov, Durst & Prokop
(2026)](esg_disclosure_wiki/academic_sources/zhu-et-al-2026-board-diversity-esg-configuration-pathways.md) (board-diversity/governance-structure configuration
pathways) and [Pebriyanti et al.
(2025)](esg_disclosure_wiki/academic_sources/pebriyanti-et-al-2025-workforce-diversity-csr-esg-indonesia.md) (workforce diversity/CSR, Indonesia) both extended
[Corporate Governance & Board
Diversity](esg_disclosure_wiki/topics/corporate-governance-and-board-diversity.md). Leggerini et al. also received a light cross-reference
in [Greenwashing & Claims
Substantiation](esg_disclosure_wiki/topics/greenwashing-and-claims-substantiation.md), matching the established pattern for sources that
span two topics. No new `type` values were needed — all 9 sources fit
the existing `Academic Paper` type. Updated `academic_sources/index.md`
(new entries across the "Business case", "Carbon disclosure &
performance", "Environmental / circular economy", "Social &
governance", and "Greenwashing & controversy" categories — no new
category needed), `topics/index.md` unchanged at 20 topics, root
`index.md`, and this file to reflect the new counts (89 total ingested
sources, 75 academic papers, 20 topics). 35 files remain unprocessed in
`raw_sources/` — next batch should continue from file #21 in the same
lexicographic sort (`Bus Strat Env - 2026 - Lindgren...pdf` onward)
unless told otherwise.

Ninth-batch note (2026-07-17, third batch of the day): continued the
same 55-file drop, processing files 21-30 in the same lexicographic
sort. One file (`ESG and financial performance  aggregated evidence
from more than 2000 empirical studies.pdf`) was confirmed by exact
title match to be Friede, Busch & Bassen (2015), already ingested since
the very first batch — the fifth instance of the standing
filename-unreliability reminder, this time the source saved under its
plain title rather than a DOI/journal-export name. The 9 genuinely new
files split into two dominant clusters. Double materiality was the
larger: [Mezzanotte
(2023)](esg_disclosure_wiki/academic_sources/mezzanotte-2023-corporate-sustainability-reporting-double-materiality-legal-risk.md) (legal risk), [Dragomir et al.
(2025)](esg_disclosure_wiki/academic_sources/dragomir-et-al-2025-double-materiality-disclosure-emerging-practice.md) (disclosure practice, Romania), [Roška
(2025)](esg_disclosure_wiki/academic_sources/roska-2025-double-materiality-sustainability-reports.md) (cost-benefit-analysis test, Croatia), and [Lindgren,
Klungseth & Andersen
(2026)](esg_disclosure_wiki/academic_sources/lindgren-klungseth-andersen-2026-double-materiality-performance-esrs.md) (ESRS process/performance-management design) all extended
[Materiality Assessment](esg_disclosure_wiki/topics/materiality-assessment.md)'s double-materiality section, taking it from a
trio to seven sources spanning concept, regulatory mechanism, legal
risk, disclosure practice, and three independent empirical/design
methods — deliberately the wiki's most thoroughly triangulated single
concept, and still no new `Topic` page needed. Circular economy was the
second cluster: [Todaro & Torelli
(2024)](esg_disclosure_wiki/academic_sources/todaro-torelli-2024-greenwashing-esg-washing-circular-economy.md) (ESG-washing generalised beyond the
environmental pillar, with CE adoption as a counter-example predicting
*fewer* controversies — primary writeup in [Greenwashing & Claims
Substantiation](esg_disclosure_wiki/topics/greenwashing-and-claims-substantiation.md), cross-referenced into [Circular
Economy](esg_disclosure_wiki/topics/circular-economy.md)), [Fortea et al.
(2026)](esg_disclosure_wiki/academic_sources/fortea-et-al-2026-circular-economy-innovation-environmental-sustainability-eu.md) (Panel VAR, all 27 EU states, innovation as mediating
mechanism), and [Jaiswal et al.
(2026)](esg_disclosure_wiki/academic_sources/jaiswal-et-al-2026-esg-circular-economy-supply-chain-services.md) (bibliometric map of ESG-CE integration in supply
chains) all extended [Circular Economy](esg_disclosure_wiki/topics/circular-economy.md), now the wiki's most
extensively populated single topic (13 sources) spanning definition,
design, measurement, drivers, verification, and credibility. The
remaining two sources extended [Carbon Disclosure &
Performance](esg_disclosure_wiki/topics/carbon-disclosure-and-performance.md): [Ali, Wilson & Frynas
(2024)](esg_disclosure_wiki/academic_sources/ali-wilson-frynas-2024-corporate-governance-carbon-disclosure-review.md) (a second field-level review, governance-specific, also
cross-referenced into [Corporate Governance & Board
Diversity](esg_disclosure_wiki/topics/corporate-governance-and-board-diversity.md)) and [Yan, Luo & Nuhu
(2026)](esg_disclosure_wiki/academic_sources/yan-luo-nuhu-2026-stock-exchange-esg-disclosure-carbon-mitigation.md) (stock-exchange ESG-guidance-endorsement mechanism,
also cross-referenced into [Mandatory ESG Disclosure
Regulation](esg_disclosure_wiki/topics/mandatory-esg-disclosure-regulation.md)) — with these two additions plus Bui, Houqe & Zaman
from the previous batch, Carbon Disclosure & Performance was judged
mature enough (six sources, two field-level reviews, three distinct
mechanisms, one greenwashing-risk test) to drop its `emerging` status
flag, though a dedicated carbon assurance/verification source remains
a genuine gap. No new `type` values were needed — all 9 sources fit
the existing `Academic Paper` type. Updated `academic_sources/index.md`
(new entries across "Business case, financial performance &
materiality", "Carbon disclosure & performance", "Environmental /
circular economy", "Social & governance", and "Greenwashing &
controversy" — no new category needed), `topics/index.md` unchanged at
20 topics, root `index.md`, and this file to reflect the new counts (98
total ingested sources, 84 academic papers, 20 topics). 25 files remain
unprocessed in `raw_sources/` — next batch should continue from file
#31 in the same lexicographic sort (`Sustainable Development - 2025 -
Correa‐Mejía...pdf` onward) unless told otherwise.

Tenth-batch note (2026-07-17, fourth batch of the day): continued the
same 55-file drop, processing the next 15 files (files 31-45) in the
same lexicographic sort. Two duplicate situations surfaced. First, two
filenames (`jrfm-18-00480-v2.pdf` and `jrfm-18-00480-v2 (1).pdf`) are
MD5-identical to each other *and* both duplicate an already-ingested
source — Nyakuwanika & Panicker (2025), ingested since the fifth batch —
confirmed by matching DOI (`10.3390/jrfm18090480`); this counts as a
sixth instance of the standing filename-unreliability reminder, and the
first case combining an internal MD5 duplicate with an
already-ingested-source duplicate in the same pair. Second, a
misleadingly-named file (`hartono c 2025 - accounting for societal
concerns - 692dbdf2ac3b8.pdf`) turned out on inspection to be a 2026 PhD
dissertation by Cynthiana Hartono (Vrije Universiteit Amsterdam, DOI
10.5463/thesis.1514) — not a duplicate, but its filename's apparent
author ("Hartono, C., 2025") is a truncation/misordering of the actual
name, another filename-unreliability instance though not a duplicate
one. Given its size (three independent empirical chapters plus framing/
conclusion) and following the precedent set by chaptering the two
full-book `Practitioner Guide` textbooks, the dissertation's three
empirical chapters were each ingested as a standalone `Academic Paper`
concept file rather than one combined file, since — unlike the
practitioner guides — each chapter here is a functionally independent
empirical study relevant to a different `Topic`: [climate-related
impairment
disclosure](esg_disclosure_wiki/academic_sources/hartono-camfferman-max-wielhouwer-2025-climate-impairment-disclosure-carbon-majors.md)
(Ch. 2) into [Carbon Disclosure &
Performance](esg_disclosure_wiki/topics/carbon-disclosure-and-performance.md);
[conflict minerals due diligence
evolution](esg_disclosure_wiki/academic_sources/hartono-camfferman-max-wielhouwer-2025-conflict-minerals-due-diligence-evolution.md)
(Ch. 3) and [investor reactions to Modern
Slavery](esg_disclosure_wiki/academic_sources/hartono-2025-investors-reactions-modern-slavery-human-rights.md)
(Ch. 4) both into [Human Rights Due
Diligence](esg_disclosure_wiki/topics/human-rights-due-diligence.md),
with the Ch. 4 investor-reaction study also cross-referenced into
[Stakeholder Engagement & Supply Chain
Accountability](esg_disclosure_wiki/topics/stakeholder-engagement-and-supply-chain-accountability.md).
Of the 15 files, this yields 13 genuinely new standalone papers plus the
3 dissertation-chapter files, for 15 new `Academic Paper` concept files
total (13 + 3, minus the 1 duplicate pair counted as a single skip).
Double materiality was again the largest single cluster: [Baumüller &
Sopp
(2022)](esg_disclosure_wiki/academic_sources/baumuller-sopp-2022-double-materiality-non-financial-to-sustainability-reporting.md)
(earlier EU regulatory history), [Dunfjäll
(2025)](esg_disclosure_wiki/academic_sources/dunfjall-2025-materiality-in-transition-csrd.md)
(CSRD implementation challenges), [Wan
(2025)](esg_disclosure_wiki/academic_sources/wan-2025-stakeholder-oriented-reporting-double-materiality-gri-critique.md)
(GRI-based stakeholder-imbalance critique), and [Correa-Mejía,
Correa-García & García-Benau
(2026)](esg_disclosure_wiki/academic_sources/correa-mejia-correa-garcia-garcia-benau-2026-double-materiality-early-adoption-eu.md)
(voluntary early-adoption determinants) extended [Materiality
Assessment](esg_disclosure_wiki/topics/materiality-assessment.md) to
eleven double-materiality sources — still the wiki's most thoroughly
triangulated single concept, and still no new `Topic` page needed.
Circular economy was the second cluster: [Hassan
(2025)](esg_disclosure_wiki/academic_sources/hassan-2025-circular-economy-esg-manufacturing-business-models.md)
(manufacturing-sector E-vs-S/G asymmetry), [Cudečka-Puriņa et al.
(2022)](esg_disclosure_wiki/academic_sources/cudecka-purina-et-al-2022-sdgs-circular-economy-industrial-symbiosis.md)
(industrial symbiosis/regional cooperation), [Munonye & Munonye
(2026)](esg_disclosure_wiki/academic_sources/munonye-munonye-2026-beyond-greenwashing-circular-economy-metrics-esg-investing.md)
(anti-greenwashing CE metrics argument, cross-referenced into
[Greenwashing & Claims
Substantiation](esg_disclosure_wiki/topics/greenwashing-and-claims-substantiation.md)),
[Qian, Gao & Chen
(2023)](esg_disclosure_wiki/academic_sources/qian-gao-chen-2023-green-supply-chain-circular-economy-iiot-blockchain.md)
(IIoT-blockchain verification architecture), and [Mukhiyayeva et al.
(2025)](esg_disclosure_wiki/academic_sources/mukhiyayeva-et-al-2025-economic-efficiency-natural-resource-use-esg-circular-economy.md)
(cross-country resource-efficiency modelling) extended [Circular
Economy](esg_disclosure_wiki/topics/circular-economy.md) to 18 sources,
still the wiki's most extensively populated single topic. The remaining
sources extended [Corporate Governance & Board
Diversity](esg_disclosure_wiki/topics/corporate-governance-and-board-diversity.md)
([Monteiro, Cepêda & Ferreira da Silva
(2024)](esg_disclosure_wiki/academic_sources/monteiro-cepeda-ferreira-da-silva-2024-gender-diversity-workforce-reports-esg.md)
and [Paolone, Pozzoli, Chhabra & Di Vaio
(2024)](esg_disclosure_wiki/academic_sources/paolone-pozzoli-chhabra-di-vaio-2024-cultural-gender-diversity-esg-knowledge-sharing-banks.md),
both finding non-additive/non-mediating diversity effects) and [Human
Rights Due
Diligence](esg_disclosure_wiki/topics/human-rights-due-diligence.md)
([Gupta & Jaiswal
(2026)](esg_disclosure_wiki/academic_sources/gupta-jaiswal-2026-human-capital-disclosure-diversity-inclusion-india.md)
on selective human-capital disclosure, also cross-referenced into
Corporate Governance & Board Diversity, plus the two Hartono
dissertation chapters above). No new `type` values were needed — all 15
new files fit the existing `Academic Paper` type. Updated
`academic_sources/index.md` (new entries across "Business case,
financial performance & materiality", "Carbon disclosure &
performance", "Environmental / circular economy", "Social &
governance", and "Greenwashing & controversy" — no new category
needed), `topics/index.md` unchanged at 20 topics, root `index.md`, and
this file to reflect the new counts (113 total ingested sources, 99
academic papers, 20 topics). 10 files remain unprocessed in
`raw_sources/` — next batch should continue from file #46 in the same
lexicographic sort unless told otherwise.

Eleventh-batch note (2026-07-17, fifth and closing batch of the day):
processed the final 10 files of the 55-file drop, closing it out —
0 files remain unprocessed in `raw_sources/` as of this batch. One
duplicate situation surfaced: `sustainability-17-01619-v2.pdf` and
`sustainability-17-01619-v2 (1).pdf` have identical page counts,
identical extracted text, and identical file size, but are not
MD5-identical (likely a re-save with a different embedded timestamp) —
treated as a duplicate pair regardless, since content is what matters
for ingestion purposes, not the hash. This yields 9 genuinely new files,
none of which matched any of the 99 already-ingested academic papers or
either practitioner guide by title/author/DOI check. Circular economy
was again the largest cluster: [Khan
(2024)](esg_disclosure_wiki/academic_sources/khan-2024-circular-esg-model-regenerative-transition.md)
(conceptual, not-yet-validated circular-ESG coordinate model),
[Telukdarie & Nyathi
(2026)](esg_disclosure_wiki/academic_sources/telukdarie-nyathi-2026-esg-circular-business-models-sector-specific.md)
(longitudinal five-sector empirical pathway study), and [Bogdan, Rus &
Matica
(2025)](esg_disclosure_wiki/academic_sources/bogdan-rus-matica-2025-double-materiality-circularity-fast-fashion.md)
(cross-referenced; primary fit is Materiality Assessment) extended
[Circular Economy](esg_disclosure_wiki/topics/circular-economy.md) to
21 sources, still the wiki's most extensively populated single topic.
[Materiality Assessment](esg_disclosure_wiki/topics/materiality-assessment.md)
gained its assurance/audit leg — [Appelbaum, Duan, Hu & Sun
(2023)](esg_disclosure_wiki/academic_sources/appelbaum-et-al-2023-double-materiality-audit-assurance.md)
— plus Bogdan, Rus & Matica as its primary fit, taking the
double-materiality cluster to thirteen sources. [ESG & Financial
Performance: the Business
Case](esg_disclosure_wiki/topics/esg-financial-performance-business-case.md)
gained a large-sample negative-result complication to Friede, Busch &
Bassen's meta-study aggregate — [Escobar-Saldívar,
Villarreal-Samaniego & Santillán-Salgado
(2026)](esg_disclosure_wiki/academic_sources/escobar-saldivar-et-al-2026-esg-components-stock-returns-firm-size.md).
[Carbon Disclosure &
Performance](esg_disclosure_wiki/topics/carbon-disclosure-and-performance.md)
gained a sector-targeted Chinese case with a novel media-attention
moderator — [Yin, Xiao, Cao & Zhang
(2023)](esg_disclosure_wiki/academic_sources/yin-et-al-2023-esg-disclosure-carbon-performance-heavy-pollution.md).
[Greenwashing & Claims
Substantiation](esg_disclosure_wiki/topics/greenwashing-and-claims-substantiation.md)
gained a third "washing" variant — [Baker, Larcker, McClure, Saraph &
Watts
(2023)](esg_disclosure_wiki/academic_sources/baker-et-al-2023-diversity-washing.md)
on "diversity washing" — the first source in this topic to extend the
washing concept explicitly into the Social pillar via a large-sample,
disclosure-vs-workforce-composition measurement rather than a
controversy-incidence proxy. [Stakeholder Engagement & Supply Chain
Accountability](esg_disclosure_wiki/topics/stakeholder-engagement-and-supply-chain-accountability.md)
gained its first supplier-diversity/inclusion source — [Goodman, Wise,
Hyseni, Gilbert & Blanck
(2024)](esg_disclosure_wiki/academic_sources/goodman-et-al-2024-disability-inclusion-supplier-diversity.md)
— cross-referenced into Corporate Governance & Board Diversity.
[Corporate Sustainability Strategy
Implementation](esg_disclosure_wiki/topics/corporate-sustainability-strategy-implementation.md)
gained its first academic-paper companion to the previously
guide-chapter-only Ditlev-Simonsen source — [Alhazemi
(2025)](esg_disclosure_wiki/academic_sources/alhazemi-2025-esg-social-sustainability-metrics-sem-pls.md)
— cross-referenced into Corporate Governance & Board Diversity. No new
`type` values were needed — all 9 sources fit the existing `Academic
Paper` type, and no new `Topic` page was needed either; every source
extended an existing topic. Updated `academic_sources/index.md` (new
entries across "Business case, financial performance & materiality",
"Carbon disclosure & performance", "Environmental / circular economy",
"Social & governance", "Greenwashing & controversy" — no new category
needed), `topics/index.md` unchanged at 20 topics, root `index.md`, and
this file to reflect the final counts for this drop (122 total ingested
sources, 108 academic papers, 20 topics). `raw_sources/` is fully
processed as of this batch.
