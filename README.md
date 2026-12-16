# mrsandman-osint

A Claude Code plugin marketplace with one plugin: **osint**, evidence-first open-source intelligence.

- **Passive lookups only:** DNS, RDAP, certificate transparency, Wayback Machine, public page and map capture, geocoding. No port scanning or probing.
- **Every finding is saved as evidence** with its source, fetch time and SHA-256 hash.
- **Reports cite that evidence** and state their coverage and uncertainty.

## Install

```
/plugin marketplace add therealmrsandman/bookish-fortnight
/plugin install osint@mrsandman-osint
```

See [`plugins/osint/README.md`](plugins/osint/README.md) for the tools, case layout and guardrails.

The token plugins (token-meter, token-efficiency-routing) live in the main marketplace: <https://github.com/therealmrsandman/therealmrsandman>.

## Repository layout

| Path | What it holds |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace manifest (`mrsandman-osint`) |
| `plugins/osint/` | The osint plugin: MCP server source, bundled `dist/`, tests |
| `docs/superpowers/` | Design specs and plans |
| `.github/workflows/` | CI: validation, tests, live and exposure checks, CodeQL |

## Project

[Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Accessibility](ACCESSIBILITY.md) · [License](LICENSE)
