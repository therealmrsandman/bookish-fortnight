# CLAUDE.md

This repo is the `mrsandman-osint` Claude Code plugin marketplace. It holds one plugin, `plugins/osint`.

## Checks

Run before every commit:

```bash
cd plugins/osint && npm ci && npm test
cd plugins/osint && npm run build   # commit any dist/ change this produces
claude plugin validate .
claude plugin validate plugins/osint
```

## Rules

- Never hand-edit `plugins/osint/dist/`. Change `server/` and rebuild.
- Keep the plugin description identical in `plugins/osint/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- Bump the osint version in `plugin.json` for every plugin change.
- Follow the guardrails in `plugins/osint/README.md`.
- Keep network calls out of `npm test`; `.github/workflows/osint-live.yml` covers live services.
