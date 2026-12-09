# BUILD REPORT — rivalfeed

Clean-room rebuild of `com.industry-lens/mcp-public` v0.2.0
(remote-only MCP server at `https://api.industry-lens.com/mcp/public`), regenerated
2026-12-08 as a forwarding client for Publish Wave 36 (the
original build tree was deleted by the 2026-11-27 storage
cleanup; this tree was regenerated from the surviving spec
and parity fixture). Package: `@reneturcios/rivalfeed`
0.1.0, registry name `io.github.CloudCorpRecords/rivalfeed`.

## Surface built

Full surface: **11 of 11 captured tools built**, no omissions.

| Tool | Required fields as served |
|------|---------------------------|
| `get_competitive_profile` | — |
| `list_competitor_moves` | competitor |
| `find_competitors` | — |
| `list_reports` | — |
| `get_report` | slug |
| `list_comparisons` | — |
| `get_comparison` | slug |
| `get_competitor_moves_diff` | — |
| `get_pricing_changes` | — |
| `list_markets` | — |
| `get_market_landscape` | market |

Each served tool carries exactly the keys
`description, inputSchema, name, title`, exactly as captured. The tool literals
were generated programmatically from
`harness/fixtures/rivalfeed.json` by
`publish/wave36-work/gen_wave36.py` (parse + re-serialise,
template substitution into `src/forward.ts`) — never
retyped — and a post-generation check (the
registration-integrity test suite, plus the parity
harness) confirmed the served literals deep-equal the
fixture's 11 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, descriptions, required fields and property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://api.industry-lens.com/mcp/public`.
- Env override `UPSTREAM_BASE_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote:
  no auth header is ever sent, under any environment.
  Tests assert that no `Authorization` header (and no
  `X-API-Key` header) is sent with an empty environment,
  with a key-style variable present, and with
  `AUTHORIZATION` / `API_KEY` variables present.
- Error rendering `rivalfeed error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `isError` and extra fields. tools/call is forwarded as
  streamable-HTTP JSON-RPC: initialize (protocolVersion
  `2025-03-26`) → notifications/initialized → tools/call,
  honouring `Mcp-Session-Id` when issued; plain-JSON and
  SSE replies are both parsed. The forwarding core takes
  an injectable fetch; tests stub the upstream — no live
  network calls in tests.

## Deviations

None.

<!-- VERIFICATION: completed by fill_report.py after prep + gates -->
