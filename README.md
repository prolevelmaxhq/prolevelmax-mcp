# ProLevelMax MCP

[ProLevelMax](https://prolevelmax.com) is a hosted MCP server for public posts, comments, profiles and trends across 157 platforms, including Reddit, TikTok, Instagram, X, YouTube, Xiaohongshu (RedNote) and Douyin. Connect an AI assistant, inspect a source for a price quote, then decide whether to run it. You pay from a prepaid balance with no monthly subscription.

[Connect your client](#supported-clients) · [Reddit comments and nested replies](#reddit-mcp-server-for-comments-and-nested-replies) · [REST examples](#rest-quick-start) · [Pricing](#pricing)

## Quick start

1. Add `https://prolevelmax.com/mcp` as a remote MCP server (Streamable HTTP). Choose OAuth, sign in to ProLevelMax and review the requested access. See [client instructions](#supported-clients) for other options.
2. Check the connection with this prompt. A successful tool response includes a source ID and description.

   ```text
   Use ProLevelMax to call only procli_discover with query "reddit" and limit 1.
   Show the source ID and description. Stop before running or scheduling anything.
   ```

3. Choose a source and check its price with `procli_inspect`. Use `procli_run` when you are ready for a billed request.

This repository contains documentation and client configurations. ProLevelMax hosts the server. Clients that support agent skills can use [SKILL.md](https://prolevelmax.com/SKILL.md). For direct HTTP requests, see the [REST API](#rest-quick-start) and [OpenAPI specification](https://prolevelmax.com/openapi.json).

## Reddit MCP server for comments and nested replies

ProLevelMax can read comments and nested replies on public Reddit posts without a monthly subscription. Each page of comments or replies costs **$0.003 per call**. Reading one page and expanding one collapsed branch once costs **$0.006**. The total for a thread depends on how many pages and branches you request.

[Preview a post by URL](https://prolevelmax.com/reddit-comment-export) · [Check a one-page quote](https://prolevelmax.com/signup?next=%2Fdashboard%23sources%2Ftry%2Fprocli_reddit_b) · [中文指南](https://prolevelmax.com/zh/guides/reddit-full-comment-threads)

### Get a quote before collecting

Use the ID immediately after `/comments/` in the post URL. For example, `/r/example/comments/abc123/title/` gives `abc123`. A comment permalink may include another ID at the end. Replace `POST_ID` below with the post ID.

```text
Use only ProLevelMax procli_inspect. Set scraper to procli_reddit_b
and input to {"post_id":"POST_ID","sort_type":"NEW"}.
Show the billing unit and quote.maxCharge for one page.
Stop there. Do not run a collection or create a schedule.
```

After you approve the quote, ask your assistant to run that input once. Check a returned comment ID and permalink against the original post. If the page is empty, verify the post ID and public visibility before spending more.

### Get the next page or expand a reply

The values below are **source IDs** for the `scraper` field of `procli_inspect` and `procli_run`. Keep the same `post_id` and sort order throughout.

| Goal | Source and fields | Value to send | Price |
| --- | --- | --- | --- |
| Read the first page | [`procli_reddit_b`](https://prolevelmax.com/data/reddit/post-comments) | `post_id` and `sort_type`, e.g. `NEW` | $0.003/call |
| Read the next page | `procli_reddit_b` | Pass the previous `page.after` as `after` | $0.003/call |
| Expand a collapsed branch | [`procli_reddit_h`](https://prolevelmax.com/data/reddit/comment-replies) | Pass that branch’s `more.cursor` as `cursor` | $0.003/call |

Suppose a page returns `page.after = A` and one branch contains `more.cursor = B`. Choose the request you need. Replace `abc123`, `A` and `B` with your actual values. Send the chosen arguments to `procli_inspect` first.

**Next page of comments**

```json
{"scraper":"procli_reddit_b","input":{"post_id":"abc123","sort_type":"NEW","after":"A"}}
```

**One page of replies under the chosen comment**

```json
{"scraper":"procli_reddit_h","input":{"post_id":"abc123","sort_type":"NEW","cursor":"B"}}
```

Skip a step if its token is missing. Deduplicate by comment ID. If pages or collapsed branches remain, describe the results as a sample. Use `procli_runs_get` to read more rows from an existing run. Fetching another page from Reddit requires a new run.

[Connect an assistant and check the first page](https://prolevelmax.com/guides/first-reddit-query-mcp) · [Follow a Reddit comment thread](https://prolevelmax.com/guides/reddit-full-comment-threads) · [Current rates](https://prolevelmax.com/pricing)

## Supported clients

### Claude Code

Run this command, then use `/mcp` in Claude Code to sign in.

```bash
claude mcp add --scope user --transport http prolevelmax https://prolevelmax.com/mcp
```

If you use an API key instead, supply an `Authorization` header through the [client setup instructions](https://prolevelmax.com/docs).

### Codex

Add the server. If Codex requests sign-in, run `codex mcp login prolevelmax` and complete the authorization in your browser.

```bash
codex mcp add prolevelmax --url https://prolevelmax.com/mcp
```

For API key authentication, set `PLM_API_KEY` in your local environment and use this alternative command.

```bash
codex mcp add prolevelmax --url https://prolevelmax.com/mcp --bearer-token-env-var PLM_API_KEY
```

### Cursor

One-click install with OAuth sign-in (no key): use **Install in Cursor** on the [docs page](https://prolevelmax.com/docs), confirm in Cursor, then sign in to ProLevelMax and click **Allow**.

For manual API key setup, open **Settings → MCP → Add New MCP Server** or use the local [`mcp.json`](./mcp.json) template. Replace the key placeholder only in your private configuration.

```json
{
  "mcpServers": {
    "prolevelmax": {
      "url": "https://prolevelmax.com/mcp",
      "headers": { "Authorization": "Bearer sk_procli_..." }
    }
  }
}
```

### VS Code

One-click install with OAuth sign-in (no key): use **Install in VS Code** on the [docs page](https://prolevelmax.com/docs), confirm in VS Code, then sign in to ProLevelMax and click **Allow**.

For manual setup, add the following to `.vscode/mcp.json`. VS Code starts OAuth sign-in on the first connection.

```json
{
  "servers": {
    "prolevelmax": {
      "type": "http",
      "url": "https://prolevelmax.com/mcp"
    }
  }
}
```

### Claude.ai and Claude Desktop

Open Connectors and look for ProLevelMax. If your workspace allows custom connectors, you can also add `https://prolevelmax.com/mcp` directly. Sign in and approve access.

### ChatGPT (web)

If your plan and workspace support custom MCP apps, add `https://prolevelmax.com/mcp` with OAuth, sign in and select ProLevelMax in your chat. See the [connection guide](https://prolevelmax.com/guides/first-reddit-query-mcp) for a first check.

### Other clients

For clients that support remote MCP over Streamable HTTP, use `https://prolevelmax.com/mcp` with OAuth or a Bearer key. Clients that can send HTTP requests directly can also use the [REST API](#rest-quick-start).

## Authentication

Choose one authentication method. Keep keys in your local secret store and out of chats, logs and commits.

- **OAuth 2.1** with PKCE (S256) and dynamic client registration. Authorization server metadata: [`https://prolevelmax.com/.well-known/oauth-authorization-server`](https://prolevelmax.com/.well-known/oauth-authorization-server). Protected resource metadata: [`https://prolevelmax.com/.well-known/oauth-protected-resource`](https://prolevelmax.com/.well-known/oauth-protected-resource). Scope: `mcp`.
- **API key** as a Bearer token: `Authorization: Bearer sk_procli_...`. The REST API uses this method only.

API keys and connected apps are listed in the [dashboard](https://prolevelmax.com/dashboard) and can be removed at any time. You can set daily or monthly spending limits per key or connected app.

## MCP tools

| Tool | What it does |
| --- | --- |
| `procli_discover` | Find sources for a request, in English or Chinese |
| `procli_inspect` | Input fields, price and quote for a source |
| `procli_run` | Run a source (charges your balance) and get a preview, the total, the cost, the balance and download links |
| `procli_runs_get` | Run status and results, in pages |
| `procli_balance` | Check the current balance |
| `procli_schedule_create` | Preview the cost of a daily or weekly schedule, then save it with user confirmation |
| `procli_schedule_list` | List schedules with their next and last runs |
| `procli_schedule_delete` | Delete a schedule |

## REST quick start

Create a key in the [dashboard](https://prolevelmax.com/dashboard) and set `PLM_API_KEY` locally. These Bash examples use the same source IDs as MCP. Replace `abc123` with your public post ID in both requests.

**1. Find a source**

```bash
curl -sS https://prolevelmax.com/v1/discover \
  -H "Authorization: Bearer $PLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"reddit comments"}'
```

**2. Inspect the first page and check the maximum charge**

```bash
curl -sS https://prolevelmax.com/v1/inspect \
  -H "Authorization: Bearer $PLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scraper":"procli_reddit_b","input":{"post_id":"abc123","sort_type":"NEW"}}'
```

Read `quote.maxCharge` before continuing. You can also use either [pagination example](#get-the-next-page-or-expand-a-reply) as the JSON body for `/v1/inspect`.

**3. Run one page (billed)**

Only run this command if you accept the quote for the exact input above. A direct REST request starts the job without a separate confirmation prompt.

```bash
curl -sS https://prolevelmax.com/v1/run \
  -H "Authorization: Bearer $PLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"scraper":"procli_reddit_b","input":{"post_id":"abc123","sort_type":"NEW"}}'
```

The result includes `runId`, `items`, `count`, `cost`, `wallet` and `download` links. For long jobs add `"async": true` to get a `202` with a `runId`, then poll `GET /v1/runs/:id`.

**4. Download results**

Replace `RUN_ID` with the returned `runId`. Available formats are CSV, XLSX and JSON.

```bash
curl -sS -o results.csv "https://prolevelmax.com/v1/runs/RUN_ID/download?format=csv" \
  -H "Authorization: Bearer $PLM_API_KEY"
```

Check a key and its balance with `GET https://prolevelmax.com/v1/whoami`. Schedules are at `/v1/schedules`. Full endpoint list, pagination and error codes: [docs](https://prolevelmax.com/docs) and [openapi.json](https://prolevelmax.com/openapi.json).

## Example prompts

- Quote one page of comments on this public Reddit post. Wait for approval, then summarise the main arguments and link to the comments you used.
- Pull the comments on the top TikTok videos for the hashtag #homeespresso and group them into the most common questions.
- Find recent Xiaohongshu notes for the keyword "露营装备" and list the products people mention most.
- Check Reddit every Monday for posts that mention our brand and flag the negative ones.

## Pricing

Pay per use from one prepaid balance. No subscription.

- Each source is billed either per call, or per result plus a per-run fee with a per-run minimum.
- Use `procli_inspect` or `POST /v1/inspect` to get a quote. The charge cannot exceed the quote for the same input.
- MCP runs with a quote above $0.10 require confirmation. For smaller runs, explicitly ask the assistant to stop after the quote if you want to review it first.
- Failed runs are free. See [billing and error details](https://prolevelmax.com/docs).
- New users get $1 in credit for verifying their email and another $1 for their first data. Each reward is available once per person. No card required.

Rates for each platform: [prolevelmax.com/pricing](https://prolevelmax.com/pricing).

## Data scope and limits

- Public data only. Private accounts, messages and anything that needs someone's login are not collected.
- Up to 5 concurrent jobs per account (20 for Enterprise accounts), across all keys and connections.
- ProLevelMax keeps results for 7 days if you have never topped up your account and for 30 days after your first top-up.

## Support

- Email: [toph@prolevelmax.com](mailto:toph@prolevelmax.com)
- Contact page: [prolevelmax.com/contact](https://prolevelmax.com/contact)
- Roadmap and feature requests: [prolevelmax.com/roadmap](https://prolevelmax.com/roadmap)

## Links

- Docs: [prolevelmax.com/docs](https://prolevelmax.com/docs)
- Agent Skill: [prolevelmax.com/SKILL.md](https://prolevelmax.com/SKILL.md)
- OpenAPI: [prolevelmax.com/openapi.json](https://prolevelmax.com/openapi.json)
- Pricing: [prolevelmax.com/pricing](https://prolevelmax.com/pricing)

## License

[MIT](./LICENSE)
