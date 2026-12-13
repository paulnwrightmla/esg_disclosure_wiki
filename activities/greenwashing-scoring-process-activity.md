# Activity: Build a Greenwashing Scoring Process from the Knowledge Graph

**Type:** Formative, individual activity
**Time:** ~2–3 hours over one week

---

## What you're doing

You've been given a knowledge graph built from the ESG course materials (guides + topic readings). It maps 218 nodes (108 academic papers, 47 topic and practitioner-guide pages, and 63 shared concepts such as standards, theories and governance ideas) joined by 776 connections in 10 communities.

Your task: use the graph to **design a scoring process for evaluating whether a sustainability report shows signs of greenwashing** — and then test it on a real report.

This is not an essay task. The point is to demonstrate that you understand *why* greenwashing connects to governance, regulation, and assurance practice — not just that you can describe what greenwashing is.

---

## Resources provided

All three files are in `outputs/graphify-out/`.

- `graph.html` — interactive visualization of the graph. Click nodes to explore connections.
- `GRAPH_REPORT.md` — text summary: most-connected nodes, cross-community bridges, community groupings.
- `graph.json` — the raw graph data.
- Access to run `graphify query "<question>"` and `graphify explain "<node name>"` yourself (add `--graph outputs/graphify-out/graph.json`), to interrogate the graph directly.

Start with the `Greenwashing & Claims Substantiation` node — it is one of the two most connected nodes in the graph (38 connections) and bridges eight of the other nine communities, linking academic evidence, practitioner guidance (the Gold Standard Guide), standards/regulation, and governance/accountability. Use it as your entry point, then follow the edges outward.

---

## What to submit — three parts

### 1. Scoring instrument
A table of criteria for evaluating a sustainability report for greenwashing risk. For **each criterion**, state:
- The criterion itself (what you're checking for, and how it's scored — e.g. a scale, a flag, a yes/no)
- The specific graph node(s) or edge(s) it comes from
- A one- or two-sentence justification of *why* that graph element supports this criterion

Generic criteria that could have been written without the graph (e.g. "check if claims are vague") will not score well unless tied to a specific node.

### 2. Process trace
Evidence of how you actually explored the graph to arrive at your criteria. This can be:
- A log of the `graphify query` / `graphify explain` commands you ran and what came back, or
- Annotated screenshots of your path through `graph.html`

This is what lets your marker check that your traceability claims in Part 1 reflect real exploration, not something written after the fact.

### 3. Applied test
Pick a real sustainability report (your own choice, or one provided in class). Run your scoring process against it. Show the resulting scores/flags, and justify each one by reference back to your specific criteria.

---

## How this will be assessed (shared criteria)

You'll get verbal feedback based on:

1. **Sound argument** — is each criterion backed by clear evidence/citation from the graph?
2. **Genuine traceability** — does the process trace show real exploration behind the criteria, not justification invented afterward?
3. **Usability** — does the scoring process actually work when applied to a real report?

---

## AI use policy

You may use generative AI to **polish or rephrase your writing** — this is fine, especially if English isn't your first language.

You may **not** use generative AI to generate the criteria, the traceability claims, or the test results themselves. The thinking has to be yours: which nodes you explored, what you found, and how it shaped your scoring process. This is exactly what the process trace (Part 2) is there to demonstrate.
