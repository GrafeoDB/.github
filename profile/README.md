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

<!-- org-repos:start (generated in StevenBtw/StevenBtw by: uv run python -m visuals.org) -->
<p>
<a href="https://github.com/GrafeoDB/grafeo">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-dark.svg">
  <img alt="grafeo: The embeddable graph database, written in Rust." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-web">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-web-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-web-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-web-dark.svg">
  <img alt="grafeo-web: Grafeo in the browser through WebAssembly, with IndexedDB persistence. No backend." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-web-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-server">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-server-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-server-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-server-dark.svg">
  <img alt="grafeo-server: Grafeo as a server: REST, GQL Wire Protocol and Bolt in one Rust binary." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-server-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-cuda">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-cuda-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-cuda-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-cuda-dark.svg">
  <img alt="grafeo-cuda: Graph algorithms on the GPU: triangle counting, BFS, PageRank and k-truss." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-cuda-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-ui">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-ui-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-ui-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-ui-dark.svg">
  <img alt="grafeo-ui: React parts for the Grafeo apps: workbench, query editor, graph view in 2D and 3D." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-ui-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/graph-bench">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-graph-bench-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-graph-bench-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-graph-bench-dark.svg">
  <img alt="graph-bench: Embedded graph databases head to head; every answer is checked before it is timed." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-graph-bench-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/boltr">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-boltr-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-boltr-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-boltr-dark.svg">
  <img alt="boltr: The Bolt v5 wire protocol in pure Rust, so Neo4j drivers can connect." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-boltr-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/gql-wire-protocol">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-gwp-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-gwp-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-gwp-dark.svg">
  <img alt="gwp: A gRPC wire protocol for GQL (ISO/IEC 39075), with clients in 5 languages." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-gwp-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-memory">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-memory-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-memory-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-memory-dark.svg">
  <img alt="grafeo-memory: Memory for agents, in one file: a graph with vectors and history, with any LLM." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-memory-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-mcp">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-mcp-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-mcp-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-mcp-dark.svg">
  <img alt="grafeo-mcp: An MCP server that gives agents a Grafeo database: queries, search and graph algorithms." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-mcp-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-langchain">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-langchain-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-langchain-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-langchain-dark.svg">
  <img alt="grafeo-langchain: LangChain graph and vector stores backed by Grafeo, in one file." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-langchain-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/grafeo-llamaindex">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-llamaindex-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-llamaindex-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-llamaindex-dark.svg">
  <img alt="grafeo-llamaindex: A LlamaIndex property graph store backed by Grafeo, in one file." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-grafeo-llamaindex-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/kosmeo">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-dark.svg">
  <img alt="kosmeo: Graph layout for node-link views, in Rust, WebAssembly and Python." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/kosmeo/tree/main/view">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-view-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-view-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-view-dark.svg">
  <img alt="kosmeo-view: React views for kosmeo's layouts: the 2D and 3D graph views, legend and controls." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-kosmeo-view-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/anywidget-graph">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-graph-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-graph-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-graph-dark.svg">
  <img alt="anywidget-graph: Interactive graph visualization for Python notebooks." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-graph-light.svg" width="100%">
</picture>
</a>
<a href="https://github.com/GrafeoDB/anywidget-vector">
<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-vector-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-vector-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-vector-dark.svg">
  <img alt="anywidget-vector: Interactive 3D vector visualization for Python notebooks." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/row-anywidget-vector-light.svg" width="100%">
</picture>
</a>
</p>
<!-- org-repos:end -->

### Websites

- **[grafeo.dev](https://grafeo.dev)**: the Grafeo website, with the [documentation](https://docs.grafeo.dev).
- **[grafeo.ai](https://grafeo.ai)**: Grafeo AI, memory for AI agents, an MCP server and LangChain and LlamaIndex integrations.
- **[kosmeo.dev](https://kosmeo.dev)**: kosmeo, graph layout for node-link views, with its documentation.
- **[Playground](https://grafeo.dev/playground/)**: query in 6 languages, see the graph and explore the schema, all client-side through WebAssembly.
- **[Learn](https://grafeo.dev/playground/learn)**: a 7-step tour of queries, query plans, vectors and 3D.
- **[IDE](https://ide.grafeo.dev)**: a graph database IDE in the browser, with query tabs, transactions, vector search and 3D, and no server.

## Links

- [grafeo.dev](https://grafeo.dev), [Documentation](https://docs.grafeo.dev), [Playground](https://grafeo.dev/playground/), [IDE](https://ide.grafeo.dev), [grafeo.ai](https://grafeo.ai), [kosmeo.dev](https://kosmeo.dev)
- [crates.io grafeo](https://crates.io/crates/grafeo), [crates.io kosmeo](https://crates.io/crates/kosmeo)
- [PyPI grafeo](https://pypi.org/project/grafeo/), [grafeo-memory](https://pypi.org/project/grafeo-memory/), [grafeo-langchain](https://pypi.org/project/grafeo-langchain/), [grafeo-llamaindex](https://pypi.org/project/grafeo-llamaindex/), [grafeo-mcp](https://pypi.org/project/grafeo-mcp/), [kosmeo](https://pypi.org/project/kosmeo/)
- [npm @grafeo-db/js](https://www.npmjs.com/package/@grafeo-db/js), [@grafeo-db/web](https://www.npmjs.com/package/@grafeo-db/web), [@grafeo-db/ui](https://www.npmjs.com/package/@grafeo-db/ui), [kosmeo](https://www.npmjs.com/package/kosmeo)
- [Docker Hub](https://hub.docker.com/r/grafeo/grafeo-server), [NuGet Grafeo](https://www.nuget.org/packages/Grafeo), [pub.dev grafeo](https://pub.dev/packages/grafeo)
