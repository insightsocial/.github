# InsightSocial

**Public data API, MCP server and Chrome extension. Reviews, comments and leads from 106 platforms, one account.**

InsightSocial collects public data from TikTok, LinkedIn, X (Twitter), YouTube, Reddit, Google Maps, Amazon, Trustpilot, the app stores, Yelp, TripAdvisor and many more sites, and hands it to you as rows: reviews, comments, posts, profiles, businesses and contact details. There are two ways in. A REST API and a hosted MCP server return that data to your scripts and AI agents, across 106 platforms. A Chrome extension exports the page you already have open, with no code, on 28 sites. One account covers both: on Free they share 500 credits a month, and on Pro exports are unlimited while API calls use their own 10,000 credits a month.

## Start here

| You want to | Go to |
| --- | --- |
| Export data from a page you have open, no code | [Install the Chrome extension](https://chromewebstore.google.com/detail/insightsocial-free-review/cddgiejchlkeedmhjeodlcjdiddlcdld) |
| Call the API from code | [Quickstart](https://www.insightsocial.app/docs/quickstart) |
| Connect Claude, ChatGPT or another AI app with one URL and a sign-in | [Hosted MCP server](https://www.insightsocial.app/mcp): `https://api.insightsocial.app/mcp` |
| Set up your coding agent in one command (key, skill, MCP) | [CLI](https://github.com/insightsocial/cli): `npx -y insightsocial init` |
| Add the MCP server to any client | `npx -y insightsocial mcp` - [setup](https://github.com/insightsocial/cli#mcp-server-any-client) |
| Hand the API to Claude, Codex, Cursor or Gemini CLI | [Agent skills](https://github.com/insightsocial/skills): `npx skills add insightsocial/skills` |
| Wire the API into your own agent | [Using an AI agent](https://www.insightsocial.app/docs/ai-agents) |
| Generate a client or agent tools from OpenAPI | [OpenAPI spec](https://github.com/insightsocial/openapi), live at `api.insightsocial.app/v1/openapi.json` |
| Use the API inside n8n workflows | [n8n node](https://github.com/insightsocial/n8n-nodes-insightsocial): Settings → Community nodes → `n8n-nodes-insightsocial` |
| Get this week's top TikToks and YouTube Shorts in your niche, plus a brief on why they spread, every morning in n8n | [n8n-tiktok-youtube-trend-radar](https://github.com/insightsocial/n8n-tiktok-youtube-trend-radar) |
| Build a list of TikTok and YouTube creators in your niche with their public business emails, in n8n | [n8n-tiktok-youtube-creator-list](https://github.com/insightsocial/n8n-tiktok-youtube-creator-list) |
| Try an endpoint before writing code | [API Explorer](https://www.insightsocial.app/portal/api/explorer) |
| Read the facts: sites, limits, prices, what is not supported | [insightsocial.app/facts](https://www.insightsocial.app/facts) · [FACTS.md](https://github.com/insightsocial/insightsocial/blob/main/FACTS.md) |

## The API

1,236 public GET endpoints over 106 platforms. 185 of them, on TikTok, LinkedIn, X, YouTube, Reddit and more, are stable with one unified schema; the rest are beta, live and priced the same, returning each source's own fields. Every call uses the same `x-api-key` header and returns the same JSON envelope, so switching platforms means changing one path segment.

```bash
curl "https://api.insightsocial.app/v1/tiktok/profile?handle=nasa" \
  -H "x-api-key: $INSIGHTSOCIAL_API_KEY"
```

- **Priced per endpoint.** A profile lookup costs 10 credits. Metered endpoints, such as paginated comments, hold a ceiling and charge only what the call used.
- **Failed calls and empty results are free.** Every response reports `credits_used` and `credits_remaining`.
- **Free catalogue.** `GET https://api.insightsocial.app/v1/endpoints` lists every path, parameter and price. It needs no key, so an agent can plan a job and price it before it spends anything.

Full reference: [insightsocial.app/docs](https://www.insightsocial.app/docs)

## The Chrome extension

Open a supported page, such as a Google Maps search, an Amazon product's reviews, a Yelp business, a TikTok video or a post on X. The side panel recognizes what kind of page it is and collects it in your own browser session. Your password and cookies are never shared with us. Results land in the [web portal](https://www.insightsocial.app/portal/history), where you can filter them and export to Google Sheets, CSV, Excel, JSON or Markdown, share a link, or open the rows in ChatGPT or Claude.

## Pricing

Free to start, with no credit card.

| | Free | Pro | 30-Day Pass |
| --- | --- | --- | --- |
| Price | $0 | $9.99/mo, or $7.99/mo billed yearly | $19 once, no renewal |
| Extension exports | 500 rows / month | Unlimited | Unlimited for 30 days |
| API credits | The same 500 a month, shared with exports | 10,000 a month, separate from exports | 10,000 for the 30 days |

One-time credit packs never expire. See [insightsocial.app/pricing](https://www.insightsocial.app/pricing).

## Contact

- Website: [insightsocial.app](https://www.insightsocial.app)
- Support: [support@insightsocial.app](mailto:support@insightsocial.app)
- X: [@dovy_dev](https://x.com/dovy_dev)

<sub>InsightSocial is not affiliated with any of the platforms it reads. Platform names are trademarks of their respective owners.</sub>
