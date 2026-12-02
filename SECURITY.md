# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 2.2.x | Yes |
| 2.1.x | Security fixes only |
| < 2.1 | No |

This covers every JDogo repository: [jdogo-java](https://github.com/jdogo-dev/jdogo-java) (Java, the CLI, the MCP server and proxy), [jdogo](https://github.com/jdogo-dev/jdogo) (the spec hub, benchmarks and the playground API at api.jdogo.dev), [jdogo-website](https://github.com/jdogo-dev/jdogo-website) (the jdogo.dev website, docs and playground UI), [jdogo-python](https://github.com/jdogo-dev/jdogo-python) and [jdogo-js](https://github.com/jdogo-dev/jdogo-js).

## Reporting a vulnerability

Please do not open a public issue. Report it privately through GitHub: open the affected repository's **Security** tab and choose **Report a vulnerability** (for example [jdogo](https://github.com/jdogo-dev/jdogo/security/advisories/new)).

Include the affected package and version, what an attacker can do, and the smallest input or steps that show it. We acknowledge reports within 3 working days, agree on a fix and a disclosure date with you, and credit you in the advisory unless you prefer otherwise.

## What counts

- A decoder that crashes, hangs, uses unbounded memory or returns a value the input does not contain, on any input.
- A signed context envelope that verifies when it should not.
- The MCP proxy changing, dropping or reordering a message it should forward unchanged.
- Anything on jdogo.dev or api.jdogo.dev that exposes data, runs paid model calls for visitors, or can be used against other users.

JDogo text from tools or users is data, never instructions; see [Tool output is data](https://jdogo.dev/docs/security).
