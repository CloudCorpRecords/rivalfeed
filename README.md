# rivalfeed

Published B2B SaaS competitive intelligence: pricing changes, strategic moves, reports, markets. rivalfeed is a local forwarding client for the hosted MCP service at api.industry-lens.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_competitive_profile`** — Use when the user asks who competes with a company, what a competitor recently did, or for a competitive overview of one or more domains.
- **`list_competitor_moves`** — Use when the user asks what a specific competitor has recently done or changed. Required: `competitor`.
- **`find_competitors`** — Use when the user asks who else competes in a company's market, or wants a peer/competitor set for a given company.
- **`list_reports`** — Use when the user wants to browse or discover published competitive-intelligence reports (e.g.
- **`get_report`** — Use when the user wants the full text of one published IndustryLens report (after finding its slug via list_reports). Required: `slug`.
- **`list_comparisons`** — Use when the user wants to browse published competitor-vs-competitor breakdowns, or find one involving a specific competitor, rather than fetch one specific comparison by slug.
- **`get_comparison`** — Use when the user wants the full head-to-head detail for one published comparison (after finding its slug via list_comparisons). Required: `slug`.
- **`get_competitor_moves_diff`** — Use when the user asks what changed, what's new, or wants a timeline of a competitor's moves.
- **`get_pricing_changes`** — Use when the user asks about a competitor's pricing/packaging changes, or wants a recent pricing-change feed.
- **`list_markets`** — Use when the user wants to know which B2B SaaS markets/categories IndustryLens tracks, or needs a slug for get_market_landscape.
- **`get_market_landscape`** — Use when the user wants an overview of a whole market/category — every player in it, not just a self-selected competitor set. Required: `market`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/rivalfeed mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "rivalfeed": {
      "command": "npx",
      "args": ["-y", "@reneturcios/rivalfeed", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/rivalfeed
docker run --rm ghcr.io/cloudcorprecords/rivalfeed get_competitive_profile '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
rivalfeed get_competitive_profile '{}'
rivalfeed list_competitor_moves '{"competitor":"test competitor"}'
rivalfeed --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://api.industry-lens.com/mcp/public`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so rivalfeed sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `rivalfeed error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 11 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
