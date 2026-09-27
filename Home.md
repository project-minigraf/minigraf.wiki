# Minigraf Wiki

Welcome to the Minigraf wiki. Use the sidebar or the links below to navigate.

## Tutorials

A step-by-step introduction to Minigraf's Datalog dialect, driven by a real-world
e-commerce storyline. Each section builds on the last.

- [Setup — Install Minigraf and load the Corestore dataset](Tutorial-Setup)
- [1. Basic transact + query](Tutorial-01-Basic-Transact-Query)
- [2. `:as-of` — time travel by transaction time](Tutorial-02-As-Of)
- [3. `:valid-at` and `:any-valid-time` — time travel by valid time](Tutorial-03-Valid-At)
- [4. Recursive rules](Tutorial-04-Recursive-Rules)
- [5. Negation — `not` and `not-join`](Tutorial-05-Negation)
- [6. Aggregates, `:with`, and window functions](Tutorial-06-Aggregates)
- [7. Expression clauses and predicates](Tutorial-07-Expressions)
- [8. Prepared queries with bind slots](Tutorial-08-Prepared-Queries)
- [9. Disjunction — `or` and `or-join`](Tutorial-09-Disjunction)
- [10. User-defined functions](Tutorial-10-UDFs)
- [11. Marketplace — multi-seller queries](Tutorial-11-Marketplace)

## Cookbook

Problem-oriented recipes for common Minigraf patterns. Each recipe is self-contained:
a one-line problem statement, the Datalog (or Rust API where needed), and brief notes.

- [Graph Traversal Patterns](Cookbook-Graph-Traversal) — neighbors, transitive closure,
  reachability, leaf detection, degree, property graphs, edge reification
- [Audit and Time-Travel Idioms](Cookbook-Time-Travel) — point-in-time, time-interval,
  time-point lookup, and time-interval lookup across both time axes
- [Bitemporal Modeling](Cookbook-Bitemporal-Modeling) — bounded facts, retroactive
  corrections, future-dating, overlapping periods, lifecycle end
- [Application Workflow Patterns](Cookbook-Application-Workflows) — agent memory,
  offline-first state, task DAGs, GraphRAG, multi-tenant fleet patterns

## Pages

- **[Datalog Reference](Datalog-Reference)** — Complete syntax reference: facts, queries, recursive rules, bi-temporal operators, value types, and the EDN command syntax
- **[Time travel visualizer](https://project-minigraf.github.io/minigraf-visualizer/)** — Browser app that draws a database's history over transaction time and valid time. Cookbook recipes and tutorial sections link to it with their data already loaded.
- **[Architecture](Architecture)** — Module structure, EAV data model, file format (v7), WAL layout, storage internals, and cross-platform workspace crates
- **[Use Cases](Use-Cases)** — Detailed guides for the three primary deployment targets: AI agents, mobile apps, and WASM/browser
- **[Comparison](Comparison)** — Side-by-side comparison with XTDB, Cozo, Datomic, GraphLite, petgraph, IndraDB, SurrealDB, and time-series databases; temporal vs. time-series explainer
- **[Learning Resources](Learning-Resources)** — Curated links for Datalog, temporal databases, and SQLite internals
- **[Performance Tuning](Performance-Tuning)** — cost model, configuration knobs, query patterns, and benchmark reference

## Packages

| Platform | Package |
|---|---|
| Rust | [crates.io/crates/minigraf](https://crates.io/crates/minigraf) |
| Browser WASM | [@minigraf/browser on npm](https://www.npmjs.com/package/@minigraf/browser) |
| WASI (Node.js) | [@minigraf/wasi on npm](https://www.npmjs.com/package/@minigraf/wasi) |
| Node.js | [minigraf on npm](https://www.npmjs.com/package/minigraf) |
| Python | [minigraf on PyPI](https://pypi.org/project/minigraf) |
| Java/JVM | [minigraf-jvm on Maven Central](https://central.sonatype.com/artifact/io.github.project-minigraf/minigraf-jvm) |
| Android | [minigraf-android on Maven Central](https://central.sonatype.com/artifact/io.github.project-minigraf/minigraf-android) |
| iOS / macOS | Swift Package Manager: [minigraf-swift](https://github.com/project-minigraf/minigraf-swift) |
| C | [minigraf-c releases](https://github.com/project-minigraf/minigraf-c/releases) |

## Quick links

- [Repository](https://github.com/project-minigraf/minigraf)
- [README](https://github.com/project-minigraf/minigraf/blob/main/README.md)
- [ROADMAP.md](https://github.com/project-minigraf/minigraf/blob/main/ROADMAP.md)
- [BENCHMARKS.md](https://github.com/project-minigraf/minigraf/blob/main/docs/BENCHMARKS.md)
- [PHILOSOPHY.md](https://github.com/project-minigraf/minigraf/blob/main/PHILOSOPHY.md)
- [CONTRIBUTING.md](https://github.com/project-minigraf/minigraf/blob/main/CONTRIBUTING.md)
- **[Time travel visualizer](https://project-minigraf.github.io/minigraf-visualizer/)** — See Minigraf's bi-temporal history in your browser
- **[Demo: Temporal Reasoning](https://github.com/adityamukho/temporal_reasoning)** — Working AI agent using Minigraf's bi-temporal model
