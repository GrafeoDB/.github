<picture>
  <source media="(max-width: 556px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 844px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-narrow-dark.svg">
  <source media="(max-width: 556px), (min-width: 768px) and (max-width: 844px)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-dark.svg">
  <img alt="GrafeoDB: The embeddable graph database, and everything built around it." src="https://raw.githubusercontent.com/GrafeoDB/.github/main/.github/readme/header-light.svg" width="100%">
</picture>

**Embeddable graph database built in pure Rust.** Dual data models (LPG + RDF), six query languages, HNSW vector search, MVCC transactions. Among the fastest embedded graph databases in our [graph-bench](https://github.com/GrafeoDB/graph-bench) suite (which includes workloads inspired by the [LDBC Social Network Benchmark](https://ldbcouncil.org/benchmarks/snb/)), with a low memory footprint. Now in beta.

<a href="https://playground.grafeo.dev">
  <img alt="The Grafeo Playground: a social network graph next to the GQL query that returns it" src="../assets/playground.png">
</a>

<sup>Try it live in the <a href="https://playground.grafeo.dev">Playground</a>, learn the basics at <a href="https://playground.grafeo.dev/learn">Learn</a>, or work in the <a href="https://ide.grafeo.dev">IDE</a>.</sup>

## Why Grafeo?

- **6 query languages**: GQL (ISO), Cypher, Gremlin, GraphQL, SPARQL, SQL/PGQ. Use what you know or want to learn.
- **LPG + RDF in one engine**: Property graphs and triples with optimized storage for each.
- **Vector search**: HNSW indexes with scalar, binary, and product quantization. SIMD-accelerated.
- **Embeddable**: Link as a library (Rust, Python, Node.js, Go, C#, Dart, WASM) or run as a server. No external processes.
- **Fast and lean**: Among the fastest embedded graph databases in our [graph-bench](https://github.com/GrafeoDB/graph-bench) suite (includes LDBC-inspired workloads), with a lower memory footprint than other in-memory databases. Push-based vectorized execution, morsel-driven parallelism, columnar storage with zone maps. Also benchmarked with [ann-benchmarks](https://github.com/GrafeoDB/ann-benchmarks).

## Quick Start

```python
import grafeo

db = grafeo.GrafeoDB()

# Build a graph
db.execute("INSERT (:Person {name: 'Alice', age: 30})-[:KNOWS {since: 2020}]->(:Person {name: 'Bob', age: 25})")
db.execute("INSERT (:Person {name: 'Bob'})-[:KNOWS]->(:Person {name: 'Carol', age: 28})")

# Traverse it
for row in db.execute("""
    MATCH (p:Person)-[:KNOWS]->(friend)-[:KNOWS]->(fof)
    WHERE fof <> p
    RETURN p.name, fof.name AS friend_of_friend
"""):
    print(row)
```

## Ecosystem

### Core

| Project | Description | Install |
|---------|-------------|---------|
| [**grafeo**](https://github.com/GrafeoDB/grafeo) | Embeddable graph database engine | `uv add grafeo` / `cargo add grafeo` / `npm install @grafeo-db/js` / `dotnet add package Grafeo` / `dart pub add grafeo` |
| [**grafeo-server**](https://github.com/GrafeoDB/grafeo-server) | HTTP server & web UI: REST API, transactions, ~40MB Docker image | `docker pull grafeo/grafeo-server` |
| [**grafeo-web**](https://github.com/GrafeoDB/grafeo-web) | Browser-based Grafeo via WebAssembly with IndexedDB persistence | `npm install @grafeo-db/web` |

### Visualization

| Project | Description | Install |
|---------|-------------|---------|
| [**anywidget-graph**](https://github.com/GrafeoDB/anywidget-graph) | Interactive graph visualization for notebooks (Marimo, Jupyter, VS Code, Colab) | `uv add anywidget-graph` |
| [**anywidget-vector**](https://github.com/GrafeoDB/anywidget-vector) | 3D vector/embedding visualization with 6D encoding | `uv add anywidget-vector` |
| [**anywidget-archimate**](https://github.com/StevenBtw/anywidget-archimate) | Interactive ArchiMate model viewer for notebooks | `uv add anywidget-archimate` |

### AI & Integrations

The AI packages have their own front page: [grafeo.ai](https://grafeo.ai).

| Project | Description | Install |
|---------|-------------|---------|
| [**grafeo-memory**](https://github.com/GrafeoDB/grafeo-memory) | AI memory layer. Extract, reconcile, and search memories from conversations, by meaning and by time. No Docker, no Neo4j, one `.grafeo` file + one LLM | `uv add grafeo-memory` |
| [**grafeo-mcp**](https://github.com/GrafeoDB/grafeo-mcp) | Use Grafeo as an MCP server, expose to AI agents over stdio or HTTP | `uv add grafeo-mcp` |
| [**grafeo-langchain**](https://github.com/GrafeoDB/grafeo-langchain) | LangChain GraphStore & GraphVectorStore for knowledge-graph RAG | `uv add grafeo-langchain` |
| [**grafeo-llamaindex**](https://github.com/GrafeoDB/grafeo-llamaindex) | LlamaIndex PropertyGraphStore with structured + vector queries | `uv add grafeo-llamaindex` |

### Wire Protocols (for Grafeo Server)

| Project | Description | Install |
|---------|-------------|---------|
| [**gwp**](https://github.com/GrafeoDB/gql-wire-protocol) | GQL Wire Protocol: gRPC wire protocol for GQL (ISO/IEC 39075) with client bindings in 5 languages | `cargo add gwp` |
| [**boltr**](https://github.com/GrafeoDB/boltr) | Bolt Wire Protocol: pure Rust Bolt v5.x implementation for Neo4j driver compatibility | `cargo add boltr` |

### Playground

| Project | Description |
|---------|-------------|
| [**Playground**](https://playground.grafeo.dev) | Interactive browser playground: query in 6 languages, visualize graphs, explore schemas, all client-side via WebAssembly |
| [**Learn**](https://playground.grafeo.dev/learn) | A 7-step tour: queries, query plans, vectors and 3D |
| [**IDE**](https://ide.grafeo.dev) | A graph database IDE in the browser: query tabs, transactions, vector search, 3D, no server |

### Benchmarking

| Project | Description |
|---------|-------------|
| [**graph-bench**](https://github.com/GrafeoDB/graph-bench) | Benchmark suite: 65 benchmarks (LDBC-inspired SNB, graph analytics, ACID, vector, hybrid) across 10 graph database engines |
| [**ann-benchmarks**](https://github.com/GrafeoDB/ann-benchmarks) | Fork of [ann-benchmarks](https://github.com/erikbern/ann-benchmarks) extended with a Grafeo HNSW adapter for vector search benchmarking |

## Links

- [grafeo.dev](https://grafeo.dev)
- [Documentation](https://docs.grafeo.dev)
- [Playground](https://playground.grafeo.dev)
- [IDE](https://ide.grafeo.dev)
- [grafeo.ai](https://grafeo.ai)
- [Docker Hub](https://hub.docker.com/r/grafeo/grafeo-server)
- [crates.io](https://crates.io/crates/grafeo)
- [PyPI grafeo](https://pypi.org/project/grafeo/)
- [PyPI grafeo-memory](https://pypi.org/project/grafeo-memory/)
- [PyPI grafeo-langchain](https://pypi.org/project/grafeo-langchain/)
- [PyPI grafeo-llamaindex](https://pypi.org/project/grafeo-llamaindex/)
- [PyPI grafeo-mcp](https://pypi.org/project/grafeo-mcp/)
- [npm @grafeo-db/js](https://www.npmjs.com/package/@grafeo-db/js)
- [npm @grafeo-db/web](https://www.npmjs.com/package/@grafeo-db/web)
- [NuGet Grafeo](https://www.nuget.org/packages/Grafeo)
- [pub.dev grafeo](https://pub.dev/packages/grafeo)
