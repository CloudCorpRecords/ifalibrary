# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.ifa-wisdom/library MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_library`, `get_odu`, `get_orixa`, `list_studies`, `list_articles`, `get_article`, `get_glossary` — the kept captured surface, 7 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `ifalibrary error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
