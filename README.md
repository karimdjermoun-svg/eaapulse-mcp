# eaapulse-mcp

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

## Live Research & Free Browser Tools

- **2026 Primary Research:** [EU E-Commerce EAA Readiness Index](https://eaapulse.com/benchmarks/eu-ecommerce-eaa-index) — Across 52 reachable EU e-commerce storefronts, average technical score is **73.4/100**, **28.8%** have missing image alt text, and only **40.4%** link an accessibility statement.
- **Free Browser Utilities:**
  - [EAA Applicability Checker](https://eaapulse.com/tools/eaa-applicability) — Check EU Accessibility Act scope, microenterprise exemptions, and national enforcement timelines.
  - [WCAG 2.2 Contrast Audit](https://eaapulse.com/tools/wcag-contrast-audit) — Verify AA/AAA foreground-background contrast ratios for text and UI components.
- **Live Keyless Scanner:** [eaapulse.com](https://eaapulse.com) — Instant WCAG 2.2 AA & EAA technical pre-audit for any public URL.

## License
MIT
