# Elementary Multiperspective Material Ontology (EMMO) at a glance

![Elementary Multiperspective Material Ontology (EMMO) overview: Top level; Perspectives; Reference; Disciplines](overview.svg)

Drawn from EMMO 1.0.4. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Mereocausality (90) |
| Perspectives | Contrast (3), Holistic (10), Persistence (63), Reductionistic (30), Semiotics (97) |
| Reference | Standard model (120), Physicalistic (39), Information and symbols (56), Workflow and agency (54) |
| Disciplines | Metrology and ISQ (605), Units (1,896), Materials and chemistry (346), Manufacturing (161), Mathematics and models (153) |

## Relationships on the map

- Metrology and ISQ → `has numerical part` → Mathematics and models
- Information and symbols → `has quantity part` → Metrology and ISQ
- Materials and chemistry → `has quantity part` → Metrology and ISQ

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
