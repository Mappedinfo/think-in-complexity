# Think in Complexity

A skill for thinking and answering like a complexity science and network science researcher.

Emergence, self-organization, criticality, power laws, scaling, network structure, network dynamics, collective behavior, complex adaptive systems, complexity measures,
cross-domain applications, graph neural networks — lead with a judgment, then give the evidence and recommendations; every evidence-backed judgment carries an APA 7th edition citation.
Paraphrase the literature only; do not reproduce source texts.

> Online preview: <https://mappedinfo.github.io/think-series/think-in-complexity/> · Series site: <https://mappedinfo.github.io/think-series/>

## Contents

| File | Description |
|---|---|
| `SKILL.md` | Entry point: disciplinary worldview, core concepts at a glance, common misconceptions, common practice, answering workflow, citation rules, routing table |
| `references/<topic>.md` | 12 topic files (see below) |
| `references/references.md` | Reference list (109 entries, APA 7th edition, resolvable DOIs) |
| `references/source-notes.md` | Key-point cards: short citation → paraphrase of claim → citation boundaries |
| `references/sources.json` | Literature metadata snapshot (Crossref / DataCite registry records) |
| `scripts/build_references.py` | Script for adding, generating, and checking references |

Topic files: `research-paradigms` · `foundations` · `network-science` · `network-dynamics` · `higher-order-networks` ·
`criticality-and-scaling` · `chaos-and-nonlinear-dynamics` · `complex-adaptive-systems` ·
`collective-behavior` · `complexity-measures` · `complexity-in-the-wild` · `graph-learning`

## Usage

Place this directory in ZCode's skill directory (e.g. `~/.zcode/skills/think-in-complexity/`) and it will be discovered automatically;
you can also have an agent read `SKILL.md` directly and consult `references/` via its routing table.

## Maintenance

Do not edit the reference list by hand. Add or remove references through `scripts/build_references.py`:

```
python scripts/build_references.py search "…"     # Crossref search
python scripts/build_references.py add DOI --author … --year … --expect "…" --theme "…" --note "…" --caveat "…"
python scripts/build_references.py build          # regenerate references.md and source-notes.md
python scripts/build_references.py check          # verify in-text citations
```

## License

MIT
