# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.industry-lens/mcp-public MCP server (v0.2.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_competitive_profile`, `list_competitor_moves`, `find_competitors`, `list_reports`, `get_report`, `list_comparisons`, `get_comparison`, `get_competitor_moves_diff`, `get_pricing_changes`, `list_markets`, `get_market_landscape` — the full captured surface, 11 of 11 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `rivalfeed error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
