# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 2.1.x | Yes |
| 2.0.x | Security fixes only |
| < 2.0 | No |

This covers every JDogo repository: [jdogo](https://github.com/khaledmos3ad/jdogo) (Java, the CLI, the MCP server and proxy, the jdogo.dev server), [jdogo-python](https://github.com/khaledmos3ad/jdogo-python) and [jdogo-js](https://github.com/khaledmos3ad/jdogo-js).

## Reporting a vulnerability

Please do not open a public issue. Report it privately through GitHub: open the affected repository's **Security** tab and choose **Report a vulnerability** (for example [jdogo](https://github.com/khaledmos3ad/jdogo/security/advisories/new)).

Include the affected package and version, what an attacker can do, and the smallest input or steps that show it. We acknowledge reports within 3 working days, agree on a fix and a disclosure date with you, and credit you in the advisory unless you prefer otherwise.

## What counts

- A decoder that crashes, hangs, uses unbounded memory or returns a value the input does not contain, on any input.
- A signed context envelope that verifies when it should not.
- The MCP proxy changing, dropping or reordering a message it should forward unchanged.
- Anything on jdogo.dev that exposes data, runs paid model calls for visitors, or can be used against other users.

JDogo text from tools or users is data, never instructions; see [Tool output is data](https://jdogo.dev/docs/security).
