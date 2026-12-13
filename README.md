# ESG Disclosure Wiki

The instructor knowledge base for an ESG Disclosure course module. It
gathers academic research, practitioner reporting guidance and
synthesis pages into a structured, cross-linked reference that supports
designing lectures, reading lists and learner activities.

**Start at [index.md](index.md).**

## What's here

| Folder | What it holds |
| --- | --- |
| [`topics/`](topics/index.md) | 20 synthesis pages that connect sources around a theme (e.g. materiality, greenwashing, board diversity). The best place to start reading. |
| [`academic_sources/`](academic_sources/index.md) | 108 summaries of peer-reviewed and working papers, each linked to the topics it feeds. |
| [`guides/`](guides/index.md) | Two practitioner guides summarised chapter by chapter, plus one practitioner article on IFRS S1/S2. |
| [`activities/`](activities/index.md) | Learner-facing activities built on the wiki. |
| [`outputs/graphify-out/`](outputs/graphify-out/GRAPH_REPORT.md) | A knowledge graph of the topic pages and the papers they cite ([interactive view](outputs/graphify-out/graph.html)). |

Two files sit at the root alongside the index:

- [`OKF_SCHEMA.md`](OKF_SCHEMA.md) sets out the conventions: page types,
  front matter, Harvard citations, and the ingest, query and lint
  workflows.
- [`log.md`](log.md) is the change history, newest first.

## How pages are written

Every page is Markdown with YAML front matter (`type`, `title`,
`description`, and optionally `resource`, `tags`, `timestamp`). The page
types are `Topic`, `Academic Paper`, `Practitioner Guide` and
`Practitioner Article`. Each page ends with a `# Citations` section in
Cite Them Right Harvard style. See [OKF_SCHEMA.md](OKF_SCHEMA.md) for
the detail.

## How it's maintained

The wiki is maintained with Claude working directly on the files. New
source PDFs are dropped into a local `raw_sources/` folder (not in this
repository), processed into pages here, and recorded in `log.md`.
