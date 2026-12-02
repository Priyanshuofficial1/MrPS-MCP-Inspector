# MrPS MCP Inspector

**A lightweight security auditor for local Model Context Protocol server configurations.**

This project is a MrPS-maintained downstream customization of the MIT-licensed [Decoy Scan](https://github.com/decoy-run/decoy-scan) project. The original scanner implementation and license notices remain attributed to Decoy.

## Run locally

```bash
npm test
node bin/cli.mjs --help
```

After installation from this package, the command is `mrps-mcp-inspector`. The scanner is intended for configurations and servers you own or are authorized to audit. Review any active probes before pointing it at live tools.

## Scope

The inherited scanner checks MCP host configurations, risky tools, prompt-injection indicators, data-flow concerns, manifest changes, secrets, transport and permission issues, and maps findings to agentic security guidance. See the implementation and tests for the exact checks.

## Project status

MrPS package identity and documentation customized; upstream tests are used as the regression baseline.

## Attribution and license

Based on Decoy Scan by Decoy Run, licensed under MIT. The original `LICENSE` is preserved. MrPS branding does not claim authorship of the upstream implementation.
