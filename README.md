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

## License
MIT
