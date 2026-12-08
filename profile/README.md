<p align="center">
  <a href="https://apiwings.com"><img src="https://apiwings.com/apiwings-logo-horizontal.png" alt="APIWings" width="260"></a>
</p>

<h3 align="center">Publish to every social network with one API.</h3>

<p align="center">
  Instagram, Facebook, Threads, LinkedIn, TikTok, YouTube, Bluesky, X and Pinterest behind one request.<br>
  The API is a hosted service. The SDKs, CLI, MCP server, OpenAPI spec and examples are open, and they are all here.
</p>

<p align="center">
  <a href="https://apiwings.com/docs">Docs</a> ·
  <a href="https://apiwings.com/docs/api">API reference</a> ·
  <a href="https://api.apiwings.com/v1/openapi.json">OpenAPI 3.1</a> ·
  <a href="https://apiwings.com/docs/mcp">MCP server</a> ·
  <a href="https://apiwings.com/#waitlist">Get an API key</a> ·
  <a href="https://apiwings.com/changelog">Changelog</a>
</p>

---

### One request, every network

```bash
curl https://api.apiwings.com/v1/posts \
  -H "Authorization: Bearer $APIWINGS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "profile_id": "PROFILE_ID",
    "content": "We just shipped v2 🚀",
    "platforms": [{ "platform": "linkedin" }, { "platform": "bluesky" }],
    "media_urls": ["https://example.com/launch.jpg"],
    "idempotency_key": "launch-v2-001"
  }'
```

Your users connect their accounts through hosted connect links (with your brand on the pages). Each post is checked against every network's rules before it is accepted, and a signed webhook tells you when it is live, with its URL and the visibility the network reports. A test key (`aw_test_`) runs every check and posts nothing.

### SDKs and tools

| | Install | Repository |
|---|---|---|
| TypeScript / Node.js | `npm install @apiwings/sdk` | [apiwings-node](https://github.com/apiwings/apiwings-node) |
| Python | `pip install apiwings` | [apiwings-python](https://github.com/apiwings/apiwings-python) |
| CLI | `npm install -g @apiwings/cli` | [apiwings-cli](https://github.com/apiwings/apiwings-cli) |
| MCP server | hosted at `https://mcp.apiwings.com/mcp`, or `npx -y @apiwings/mcp` | [apiwings-mcp](https://github.com/apiwings/apiwings-mcp) |
| OpenAPI 3.1 spec | [api.apiwings.com/v1/openapi.json](https://api.apiwings.com/v1/openapi.json) | [apiwings-openapi](https://github.com/apiwings/apiwings-openapi) |
| Examples | Next.js SaaS, webhooks, Python, AI agent with MCP | [apiwings-examples](https://github.com/apiwings/apiwings-examples) |

Any other language works with plain HTTP, or with a client generated from the OpenAPI spec. The [home page](https://apiwings.com) shows the same request in cURL, JavaScript, TypeScript, Python, Go, PHP, Ruby, Java and C#.

### For AI agents

- **Claude:** search for APIWings in Claude's connector directory, or add `https://mcp.apiwings.com/mcp` as a custom connector and sign in.
- **Cursor, VS Code, Claude Code and other MCP clients:** the same URL, or the local package `@apiwings/mcp`. Setup in the [MCP guide](https://apiwings.com/docs/mcp).
- **Official MCP Registry:** `com.apiwings/apiwings`.

### Networks

| Network | `platform` | |
|---|---|---|
| Bluesky | `bluesky` | live |
| LinkedIn (profiles) | `linkedin` | live |
| X | `x` | live, billed at X's own cost |
| Instagram | `instagram` | opens as Meta approves us |
| Facebook Pages | `facebook` | opens as Meta approves us |
| Threads | `threads` | opens as Meta approves us |
| TikTok | `tiktok` | opens as TikTok approves us |
| YouTube | `youtube` | opens as Google approves us |
| Pinterest | `pinterest` | opens as Pinterest approves us |

### Where to go

- **Bug in an SDK, the CLI or the MCP server:** open an issue in that repository.
- **Your account, a failed post or anything about the hosted API:** [support@apiwings.com](mailto:support@apiwings.com) with the `request_id` of the response. Issues are public, so never paste keys or customer data in them.
- **A security problem:** see [SECURITY.md](https://github.com/apiwings/.github/blob/main/SECURITY.md). Please do not open a public issue.

<sub>APIWings is a product of LV Tech Labs, S.L.U. (Barcelona). Not affiliated with Meta, TikTok, Google, LinkedIn, X, Bluesky or Pinterest.</sub>
