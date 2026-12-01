<a href="https://jdogo.dev"><img src="https://jdogo.dev/assets/readme/hero.svg" alt="The same five records cost 121 tokens as JSON, 83 as TOON and 67 as JDogo" width="100%"></a>

## JDogo

**Half the tokens. Every value back.**

JDogo is a compact, lossless text format for structured data, built for language models. It writes JSON as a table, each key once, so models read about half the tokens, and every value decodes back exactly in Java, Python or TypeScript.

| Measured | |
|---|---|
| Prompt tokens, 60 production payloads (o200k) | **−54% vs JSON, −31% vs TOON 4.4** |
| Exact round trips, 200 cases including torture tests | **200 of 200** |
| Counting questions answered right with `ask()` | **150 of 150**, against 74 when models read rows |
| Reading accuracy, 6 models × 74 questions | **Same as JSON**, with 42% fewer prompt tokens |

```bash
pip install jdogo        # Python 3.9+
npm install jdogo        # TypeScript / JavaScript
```

Java 17+: `dev.jdogo:jdogo-core` (Maven Central, coming soon).

| Repository | |
|---|---|
| [jdogo](https://github.com/jdogo-dev/jdogo) | The hub: the jdogo.dev website and playground, docs, benchmarks, demos, cross-language fuzzing |
| [jdogo-python](https://github.com/jdogo-dev/jdogo-python) | Python: [`jdogo` on PyPI](https://pypi.org/project/jdogo/) |
| [jdogo-js](https://github.com/jdogo-dev/jdogo-js) | TypeScript / JavaScript: [`jdogo` on npm](https://www.npmjs.com/package/jdogo) |
| [jdogo-java](https://github.com/jdogo-dev/jdogo-java) | Java, the reference implementation: core, AI, Spring Boot, Jackson, Kotlin, MCP server and proxy, CLI |
| [jdogo-spec](https://github.com/jdogo-dev/jdogo-spec) | The specification and the shared fixtures every implementation runs |

**Try it on your own data: [jdogo.dev/playground](https://jdogo.dev/playground)** · [Docs](https://jdogo.dev/docs/) · [Benchmarks](https://jdogo.dev/benchmarks)
