# Contributing to JDogo

Thank you for helping. JDogo is a format with three implementations that must write identical bytes, so a few things work differently from a single-language project.

## Where things live

| Repository | Change it for |
|---|---|
| [jdogo-spec](https://github.com/jdogo-dev/jdogo-spec) | The format's rules and the shared fixtures. Format changes start here. |
| [jdogo](https://github.com/jdogo-dev/jdogo) | The jdogo.dev website and playground, docs, benchmarks, demos, cross-language fuzzers |
| [jdogo-java](https://github.com/jdogo-dev/jdogo-java) | The Java reference implementation, integrations (Spring, MCP), the CLI |
| [jdogo-python](https://github.com/jdogo-dev/jdogo-python) | The Python package |
| [jdogo-js](https://github.com/jdogo-dev/jdogo-js) | The TypeScript / JavaScript package |

## How to contribute

1. **Open an issue first** for anything bigger than a typo, using the bug, feature or spec-change form, so the approach is agreed before you write code.
2. **Fork, branch, and open a pull request** against `main`. Each repository's README lists its setup and test commands; CI must pass.
3. **Changes to how values are written or read** need the spec first: a pull request in jdogo-spec with the rule and fixtures, then one in each implementation.
4. **Title the pull request** in [Conventional Commits](https://www.conventionalcommits.org/) style, for example `fix(decoder): reject a cut-off row` or `docs: explain step columns`.
5. **Keep claims measured.** A number in docs or a README comes from a script or a test, never typed by hand.

Please follow the [code of conduct](CODE_OF_CONDUCT.md). Security issues go through the private process in [SECURITY.md](SECURITY.md), not a public issue.

By contributing you agree that your contribution is licensed under the Apache License 2.0.
