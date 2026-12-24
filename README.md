# eaapulse-mcp

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-karimdjermoun-svg-eaapulse-mcp-a80684bd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-karimdjermoun-svg-eaapulse-mcp-a80684bd)

<!-- live-badge-marketplace-mesh -->
[![EAAPulse Live Trust Badge](https://eaapulse.com/badge/eaapulse.com.svg)](https://eaapulse.com/badges) [![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-EAAPulse%20WCAG%2FEAA%20Action-2088FF?logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/eaapulse-wcag-2-2-eaa-pre-audit)

> **Embed your own live badge:** [Generate a free SVG trust badge at eaapulse.com/badges](https://eaapulse.com/badges) · **CI/CD Gate:** [Install from GitHub Marketplace](https://github.com/marketplace/actions/eaapulse-wcag-2-2-eaa-pre-audit)
<!-- /live-badge-marketplace-mesh -->


Zero-dependency MIT Model Context Protocol (MCP) server for automated **WCAG 2.2 AA & EU EAA** technical pre-audits and Annex V Accessibility Statement outlines.

> **Compliance Notice:** Automated technical pre-audit and starter outline only — **NOT legal certification** and NOT an overlay widget.

## Cursor / Claude Code / Windsurf Setup
```json
{
  "mcpServers": {
    "eaapulse": {
      "command": "npx",
      "args": ["-y", "eaapulse-mcp"]
    }
  }
}
```

## Read-Only Tools
- `check_url_wcag`: Live WCAG 2.2 AA technical pre-audit via `GET https://eaapulse.com/api/check?ref=mcp`
- `check_eaa_readiness`: Key EU EAA readiness flags + canonical `report_url`
- `generate_eaa_statement_outline`: Offline Directive (EU) 2019/882 Annex V starter outline

## Run in CI + Live Badge

Use the matching [eaapulse-cli GitHub Action](https://github.com/karimdjermoun-svg/eaapulse-cli) to gate CI, and this MCP server (`npx -y eaapulse-mcp`) to run the same checks from Cursor, Claude Code, or Windsurf:

```yaml
name: EAAPulse WCAG 2.2 & EAA Pre-Audit
on: [push, pull_request]
jobs:
  eaapulse:
    runs-on: ubuntu-latest
    steps:
      - uses: karimdjermoun-svg/eaapulse-cli@v0.1.0
        with:
          url: https://your-app.vercel.app
          strict: "true"
```

Show a live badge in your README (the image shows the latest stored result for that target, or 'Check Score' if none is stored yet):

```markdown
[![EAAPulse WCAG 2.2 technical pre-audit badge](https://eaapulse.com/badge/eaapulse.com.svg?size=micro)](https://eaapulse.com/badges)
```

Create your own badge at [eaapulse.com/badges](https://eaapulse.com/badges). EAAPulse is an automated technical pre-audit, not legal certification, not legal advice, and not an accessibility overlay (see notice above).

## Live Research & Free Browser Tools

- **2026 Primary Research:** [EU E-Commerce EAA Readiness Index](https://eaapulse.com/benchmarks/eu-ecommerce-eaa-index) — Across 52 reachable EU e-commerce storefronts, average technical score is **73.4/100**, **28.8%** have missing image alt text, and only **40.4%** link an accessibility statement.
- **Free Browser Utilities:**
  - [EAA Applicability Checker](https://eaapulse.com/tools/eaa-applicability) — Check EU Accessibility Act scope, microenterprise exemptions, and national enforcement timelines.
  - [WCAG 2.2 Contrast Audit](https://eaapulse.com/tools/wcag-contrast-audit) — Verify AA/AAA foreground-background contrast ratios for text and UI components.
- **Live Keyless Scanner:** [eaapulse.com](https://eaapulse.com) — Instant WCAG 2.2 AA & EAA technical pre-audit for any public URL.

## License
MIT
