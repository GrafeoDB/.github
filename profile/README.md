<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-dark.svg">
  <img alt="GrafeoDB: The embeddable graph database, and everything built around it." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-light.svg" width="100%">
</picture>

**Embeddable graph database built in pure Rust.** Dual data models (LPG + RDF), six query languages, HNSW vector search, MVCC transactions. Among the fastest embedded graph databases in our [graph-bench](https://github.com/GrafeoDB/graph-bench) suite (which includes workloads inspired by the [LDBC Social Network Benchmark](https://ldbcouncil.org/benchmarks/snb/)), with a low memory footprint. Now in beta.

<a href="https://grafeo.dev/playground/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/playground-dark.png">
  <img alt="The Grafeo Playground: Pied Piper's people and companies, drawn next to the GQL query that returns them" src="../assets/playground-light.png">
</picture>
</a>

<sup>Try it live in the <a href="https://grafeo.dev/playground/">Playground</a>, learn the basics at <a href="https://grafeo.dev/playground/learn">Learn</a>, or work in the <a href="https://ide.grafeo.dev">IDE</a>.</sup>

## Why Grafeo?

- **6 query languages**: GQL (ISO), Cypher, Gremlin, GraphQL, SPARQL, SQL/PGQ. Use what you know or want to learn.
- **LPG + RDF in one engine**: Property graphs and triples with optimized storage for each.
- **Vector search**: HNSW indexes with scalar, binary, and product quantization. SIMD-accelerated.
- **Embeddable**: Link as a library (Rust, Python, Node.js, Go, C#, Dart, WASM) or run as a server. No external processes.
- **Fast and lean**: Among the fastest embedded graph databases in our [graph-bench](https://github.com/GrafeoDB/graph-bench) suite (includes LDBC-inspired workloads), with a lower memory footprint than other in-memory databases. Push-based vectorized execution, morsel-driven parallelism, columnar storage with zone maps.

## Quick Start

```bash
uv add grafeo                 # Python
cargo add grafeo              # Rust
npm install @grafeo-db/js     # Node.js
dotnet add package Grafeo     # C#
dart pub add grafeo           # Dart
```

```python
import grafeo

db = grafeo.GrafeoDB()

# Pied Piper's first year: a founder, two engineers and a rival
db.execute("""
    INSERT (richard:Person {name: 'Richard Hendricks'})-[:FOUNDED {date: DATE '2014-03-01'}]->(pp:Company {name: 'Pied Piper'}),
           (:Person {name: 'Bertram Gilfoyle'})-[:WORKS_AT]->(pp),
           (:Person {name: 'Dinesh Chugtai'})-[:WORKS_AT]->(pp),
           (:Person {name: 'Gavin Belson'})-[:RIVAL_OF]->(richard)
""")

# Who works for the company that Gavin Belson's rival founded?
for row in db.execute("""
    MATCH (:Person {name: 'Gavin Belson'})-[:RIVAL_OF]->(founder)-[:FOUNDED]->(company)<-[:WORKS_AT]-(engineer)
    RETURN founder.name, company.name, engineer.name
"""):
    print(row)
```

The [Playground](https://grafeo.dev/playground/) opens with the whole Pied Piper story: people, companies, products and events from 2014 on, in every query language.

## Ecosystem

<a href="https://grafeo.dev">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-dark.svg">
  <img alt="Grafeo: A graph &amp; vector database in Rust, built for speed and low memory use." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-light.svg" width="100%">
</picture>
</a>
<p>
<a href="https://github.com/GrafeoDB/grafeo"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-dark.svg"><img alt="grafeo" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/grafeo-web"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-web-dark.svg"><img alt="grafeo-web" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-web-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/grafeo-server"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-server-dark.svg"><img alt="grafeo-server" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-server-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/grafeo-cuda"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-cuda-dark.svg"><img alt="grafeo-cuda" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-cuda-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/graph-ui"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-graph-ui-dark.svg"><img alt="graph-ui" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-graph-ui-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/graph-bench"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-graph-bench-dark.svg"><img alt="graph-bench" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-graph-bench-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/boltr"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-boltr-dark.svg"><img alt="boltr" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-boltr-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/gql-wire-protocol"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-gwp-dark.svg"><img alt="gwp" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-gwp-light.svg"></picture></a>
</p>

The React parts the Grafeo apps share (graph view, query editor, results and inspector) are on npm as [@grafeo-db/ui](https://www.npmjs.com/package/@grafeo-db/ui).

<a href="https://grafeo.ai">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-ai-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-ai-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-ai-dark.svg">
  <img alt="Grafeo AI: Memory for AI agents, an MCP server and LangChain and LlamaIndex integrations." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-grafeo-ai-light.svg" width="100%">
</picture>
</a>
<p>
<a href="https://github.com/GrafeoDB/grafeo-memory"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-memory-dark.svg"><img alt="grafeo-memory" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-memory-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/grafeo-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-mcp-dark.svg"><img alt="grafeo-mcp" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-mcp-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/grafeo-langchain"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-langchain-dark.svg"><img alt="grafeo-langchain" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-langchain-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/grafeo-llamaindex"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-llamaindex-dark.svg"><img alt="grafeo-llamaindex" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-grafeo-llamaindex-light.svg"></picture></a>
</p>

<a href="https://kosmeo.dev">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-kosmeo-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-kosmeo-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-kosmeo-dark.svg">
  <img alt="Kosmeo: Graph layout for node-link views, in Rust, WebAssembly and Python." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-kosmeo-light.svg" width="100%">
</picture>
</a>
<p>
<a href="https://github.com/GrafeoDB/kosmeo"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-kosmeo-dark.svg"><img alt="kosmeo" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-kosmeo-light.svg"></picture></a>
</p>

<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-anywidgets-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-anywidgets-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-anywidgets-dark.svg">
  <img alt="anywidgets: Graph and 3D vector viewers for Python notebooks." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/project-anywidgets-light.svg" width="100%">
</picture>
<p>
<a href="https://github.com/GrafeoDB/anywidget-graph"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-anywidget-graph-dark.svg"><img alt="anywidget-graph" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-anywidget-graph-light.svg"></picture></a>
<a href="https://github.com/GrafeoDB/anywidget-vector"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-anywidget-vector-dark.svg"><img alt="anywidget-vector" src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/repo-anywidget-vector-light.svg"></picture></a>
</p>

### In the browser

- **[Playground](https://grafeo.dev/playground/)**: query in 6 languages, see the graph and explore the schema, all client-side through WebAssembly.
- **[Learn](https://grafeo.dev/playground/learn)**: a 7-step tour of queries, query plans, vectors and 3D.
- **[IDE](https://ide.grafeo.dev)**: a graph database IDE in the browser, with query tabs, transactions, vector search and 3D, and no server.

## Links

- [grafeo.dev](https://grafeo.dev), [Documentation](https://docs.grafeo.dev), [Playground](https://grafeo.dev/playground/), [IDE](https://ide.grafeo.dev), [grafeo.ai](https://grafeo.ai), [kosmeo.dev](https://kosmeo.dev)
- [crates.io grafeo](https://crates.io/crates/grafeo), [crates.io kosmeo](https://crates.io/crates/kosmeo)
- [PyPI grafeo](https://pypi.org/project/grafeo/), [grafeo-memory](https://pypi.org/project/grafeo-memory/), [grafeo-langchain](https://pypi.org/project/grafeo-langchain/), [grafeo-llamaindex](https://pypi.org/project/grafeo-llamaindex/), [grafeo-mcp](https://pypi.org/project/grafeo-mcp/), [kosmeo](https://pypi.org/project/kosmeo/)
- [npm @grafeo-db/js](https://www.npmjs.com/package/@grafeo-db/js), [@grafeo-db/web](https://www.npmjs.com/package/@grafeo-db/web), [@grafeo-db/ui](https://www.npmjs.com/package/@grafeo-db/ui), [kosmeo](https://www.npmjs.com/package/kosmeo)
- [Docker Hub](https://hub.docker.com/r/grafeo/grafeo-server), [NuGet Grafeo](https://www.nuget.org/packages/Grafeo), [pub.dev grafeo](https://pub.dev/packages/grafeo)
