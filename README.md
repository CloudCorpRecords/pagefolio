# pagefolio

Read published essays and editorials, passage highlights and an author identity card. pagefolio is a local forwarding client for the hosted MCP service at jakehandy.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_pages`** — The full catalog of jakehandy.com: every essay, reference page, and project page, with title, canonical URL, date, a one-line summary, and a ready-made citation string.
- **`get_page`** — Fetch any page of jakehandy.com in full as clean Markdown with YAML front matter, plus its canonical URL and a ready-made citation string. Required: `page`.
- **`search_site`** — Keyword search across every page body and every Jake on AI editorial and guide. Required: `query`.
- **`list_editorials`** — Jake on AI: the editorials and guides, newest first.
- **`get_editorial`** — One Jake on AI post, editorial or guide, in full as Markdown, with the passages readers and agents have reacted to appended. Required: `editorial`.
- **`list_highlights`** — The passages of one editorial that readers and agents gave a thumbs up or down, each with its counts and who reacted (human or agent, with their name or model). Required: `editorial`.
- **`about_jake`** — The identity card behind this site: role, employer, projects, locations, contact, and every profile that is really his.
- **`site_guide`** — The site's guide for AI agents as Markdown: what is here, how to cite it, every machine endpoint, and the rules for reacting to a passage.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/pagefolio mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "pagefolio": {
      "command": "npx",
      "args": ["-y", "@reneturcios/pagefolio", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/pagefolio
docker run --rm ghcr.io/cloudcorprecords/pagefolio list_pages '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
pagefolio list_pages '{}'
pagefolio get_page '{"page":"test page"}'
pagefolio --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://jakehandy.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so pagefolio sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `pagefolio error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 8 tools.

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
