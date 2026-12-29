<p align="center">
  <a href="https://jdogo.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://jdogo.dev/assets/readme/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://jdogo.dev/assets/readme/hero-light.svg">
      <img alt="JDogo 3.0 — Stop paying for punctuation" src="https://jdogo.dev/assets/readme/hero.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Stop paying for punctuation.</strong><br>
  The open-source, lossless, JSON-compatible data format for LLMs, MCP agents, and massive data pipelines — byte-identical across 11 languages.<br>
  <b>Smaller</b> (about half the tokens of JSON) · <b>Exact</b> (answers computed and checked, not counted by the model) · <b>Current</b> (only what changed, fresh answers in long agent sessions)
</p>

<p align="center">
  <a href="https://jdogo.dev/playground"><strong>Playground</strong></a> ·
  <a href="https://youtu.be/r4_eN3yPzdk"><strong>▶ Watch Film (1:47)</strong></a> ·
  <a href="https://jdogo.dev/docs">Docs</a> ·
  <a href="https://jdogo.dev/benchmarks">Benchmarks</a> ·
  <a href="https://jdogo.dev/docs/sdks">All 11 Languages</a> ·
  <a href="https://github.com/jdogo-dev/jdogo/discussions"><strong>Discussions</strong></a>
</p>

---

### Measured — Not Promised (format: JDogo 3.0.1 · Spec 2.3.2; 3.1.x writes the same bytes)

| Metric | JDogo 3.0.1 | Comparison |
|---|---|---|
| **Prompt tokens** (60 production payloads, `o200k`) | **−53.6%** vs JSON | **−30.9%** vs TOON 4.4 |
| **Exact round trips** (200 cases incl. torture tests) | **200 / 200** | TOON `192/200` · Avro `161/200` |
| **Wire & massive logs** (200 payloads) | **−66.0% raw · −30.8% gzip** | **−20.5% smaller than gzipped Avro**, zero schema registry |
| **Codec speed** (2,000 rows, Java compiled schema) | **0.91 ms** encode · **2.06 ms** decode | Faster than JSON (`1.41 ms`) · **6.6× faster decode than TOON** |
| **Zero-code MCP Proxy** (`@jdogo/mcp-proxy`) | **−29.0%** Claude Code cost | **−18.6%** Codex · **−12.1%** Antigravity |
| **Adaptive handles on real MCP tools** (proxy 4.0, 720 runs) | **40–90% less** per correct answer | vs whole tables as TOON or JSON, in Codex, Claude Code and Antigravity |
| **Long agent sessions, data changing every turn** (proxy 4.4) | **316 / 432** correct (Claude Haiku) · **90 / 96** (Codex) | vs `182/432` and `76/96` with raw JSON; simulated workloads |
| **A week of log files as one table** (`lens`, proxy 4.5) | **−43% to −62%** per correct answer (Claude Haiku 4.5, Sonnet 5) | **−4% to −10%** Gemini, vs each agent's own shell; every lens answer right; Codex not measured |
| **Exact counting with `ask()`** (5 models × 50 queries) | **250 / 250** exact (**−94.0%** tokens) | vs `222/250` reading rows (`513` vs `8,546` avg tokens) |

<sub>Arithmetic between columns (`price * qty`) is exact since proxy 4.4.1; 4.4.0 used floating point and could be off while the answer said checked, so upgrade if you pinned it.</sub>

```bash
npx -y @jdogo/mcp-proxy -- <your-mcp-server>   # Zero-code MCP agent proxy
pip install jdogo                               # Python 3.9+ (PyPI)
npm install jdogo                               # TypeScript / Node 18+ (npm)
```

---

### All 14 Repositories · 11 Native Languages

| Repository | Language / Role | Registry |
|---|---|---|
| [**jdogo**](https://github.com/jdogo-dev/jdogo) | Hub: benchmarks, playground API, demos, cross-language fuzzing | [jdogo.dev](https://jdogo.dev) |
| [**jdogo-spec**](https://github.com/jdogo-dev/jdogo-spec) | Spec 2.3.2 & shared conformance fixtures (305 vectors) | Apache-2.0 |
| [**jdogo-python**](https://github.com/jdogo-dev/jdogo-python) | Python 3.9+ · FastAPI, Flask, pandas, LangChain, `ask()` | [PyPI](https://pypi.org/project/jdogo/) |
| [**jdogo-mcp-proxy**](https://github.com/jdogo-dev/jdogo-mcp-proxy) | `@jdogo/mcp-proxy`: zero-code MCP proxy — handles, exact `jdogo_ctx` answers, delta sync, `lens` (many files as one table since 4.5), fresh answers | [npm](https://www.npmjs.com/package/@jdogo/mcp-proxy) · [MCP registry](https://registry.modelcontextprotocol.io) |
| [**jdogo-js**](https://github.com/jdogo-dev/jdogo-js) | TypeScript / JS · Express, Next.js, Vercel AI SDK | [npm](https://www.npmjs.com/package/jdogo) |
| [**jdogo-java**](https://github.com/jdogo-dev/jdogo-java) | Java 17+ & Kotlin · compiled schema (`0.91 ms`), Spring Boot, Jackson, CLI | [Maven Central](https://central.sonatype.com/artifact/dev.jdogo/jdogo-core) |
| [**jdogo-go**](https://github.com/jdogo-dev/jdogo-go) | Go 1.26+ native codec | [pkg.go.dev](https://pkg.go.dev/github.com/jdogo-dev/jdogo-go/v3) |
| [**jdogo-rust**](https://github.com/jdogo-dev/jdogo-rust) | Rust 1.75+ native codec + `serde` | [crates.io](https://crates.io/crates/jdogo) |
| [**jdogo-csharp**](https://github.com/jdogo-dev/jdogo-csharp) | C# / .NET 8+ native codec | [NuGet](https://www.nuget.org/packages/JDogo) |
| [**jdogo-dart**](https://github.com/jdogo-dev/jdogo-dart) | Dart 3.5+ & Flutter native codec | [pub.dev](https://pub.dev/packages/jdogo) |
| [**jdogo-swift**](https://github.com/jdogo-dev/jdogo-swift) | Swift 5.9+ native codec | [SwiftPM](https://swiftpackageindex.com/jdogo-dev/jdogo-swift) |
| [**jdogo-php**](https://github.com/jdogo-dev/jdogo-php) | PHP 8.1+ native codec | [Packagist](https://packagist.org/packages/jdogo/jdogo) |
| [**jdogo-ruby**](https://github.com/jdogo-dev/jdogo-ruby) | Ruby 3.1+ native codec | [RubyGems](https://rubygems.org/gems/jdogo) |

---

<p align="center">
  <a href="https://youtu.be/r4_eN3yPzdk">
    <img src="https://raw.githubusercontent.com/jdogo-dev/jdogo/main/docs/images/readme/launch-film-thumb.jpg" alt="Watch JDogo 3.0 Official Launch Film on YouTube (−53.6% tokens, smaller than Avro, zero code changes)" width="85%">
  </a><br>
  <sub><a href="https://youtu.be/r4_eN3yPzdk">▶ Watch the official JDogo 3.0 launch film on YouTube (1:47)</a></sub>
</p>
