# ifalibrary

Ifa wisdom library: search and read the 256 Odus, Orixa profiles, studies, blog and glossary. ifalibrary is a local forwarding client for the hosted MCP service at www.ifa-wisdom.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_library`** — Busca por termo em toda a biblioteca: os 256 Odus (nomes yorubá e lucumí), os Orixás (grafias do Brasil, de Cuba e da Nigéria), os Estudos, os posts do blog e o glossário. Required: `query`.
- **`get_odu`** — Devolve um dos 256 Odus pelo slug (ex.: "ogbe", "oyeku", "ogbe-oyeku"; formas antigas como "eji-ogbe" são normalizadas). Required: `slug`.
- **`get_orixa`** — Devolve o perfil de um Orixá pelo slug (ex.: "exu", "oxum", "xango", "iemanja") no idioma pedido, com a nomenclatura yorubá / lucumí / brasileira lado a lado (citada) e os Estudos ligados a ele. Required: `slug`.
- **`list_studies`** — Lista os Estudos publicados: recontos de patakís citados por edição e página (Tratado) ou por título exato do mito (Prandi), em duas trilhas (Odu e Orixá).
- **`list_articles`** — Lista os posts publicados do blog (mais novo primeiro), com resumo, categoria, tags e URL.
- **`get_article`** — Devolve um post do blog pelo slug, em Markdown com links absolutos, mais os posts relacionados. Required: `slug`.
- **`get_glossary`** — O glossário do site (mais de 70 termos: Odu, Aché, ebó, babalawo, patakí…), com as variantes de grafia do Candomblé, da Santería e da Nigéria.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/ifalibrary mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "ifalibrary": {
      "command": "npx",
      "args": ["-y", "@reneturcios/ifalibrary", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/ifalibrary
docker run --rm ghcr.io/cloudcorprecords/ifalibrary search_library '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
ifalibrary search_library '{"query":"test query"}'
ifalibrary get_odu '{"slug":"example-slug"}'
ifalibrary --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.ifa-wisdom.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so ifalibrary sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `ifalibrary error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 7 tools.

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
