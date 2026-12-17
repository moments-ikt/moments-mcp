# Moments Events MCP Server

[![mcptry](https://mcptry.com/badge/community.moments/events)](https://mcptry.com/servers/community.moments/events)

Official Model Context Protocol (MCP) manifest and integration guide for **[Moments](https://moments.community)** — real-time local events, concerts, culture, food, sports, workshops, and free activities across **53 cities worldwide**.

- **Endpoint (Streamable HTTP, JSON-RPC 2.0):** `https://moments.community/api/v1/public/mcp`
- **Authentication:** None required (100% read-only public endpoint, no API key needed)
- **Official MCP Registry ID:** `community.moments/events`
- **MCP Server Card (SEP-1649):** `https://moments.community/.well-known/mcp/server-card.json`
- **A2A Agent Card:** `https://moments.community/.well-known/agent-card.json`
- **LLMs Manifest:** `https://moments.community/llms.txt`

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http moments-events https://moments.community/api/v1/public/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "moments-events": {
      "url": "https://moments.community/api/v1/public/mcp"
    }
  }
}
```

### Claude Desktop / Claude.ai
Add a custom remote MCP connector pointing to:
```
https://moments.community/api/v1/public/mcp
```

---

## Available Read-Only Tools

| Tool | Description |
|---|---|
| `list_cities` | Lists all 53 supported cities, slugs, IANA time zones, and canonical URLs. |
| `search_events` | Search upcoming public events by city, date range (`from`/`to`), window (`today`/`tomorrow`/`weekend`/`week`/`free` or Norwegian aliases), category, free admission, or text query. |
| `get_event` | Fetch full structured metadata for one public event UUID (venue, local time, admission, canonical URL). |
| `plan_itinerary` | Group upcoming events into morning, afternoon, and evening itinerary slots in the city's local time zone. |
| `get_calendar_subscription` | Return live `webcal://` / `.ics` calendar feeds, RSS feeds, markdown digests, and embeddable widgets for any city. |
| `get_city_stats` | Return 30-day live event counts, venue counts, source diversity, and confirmed free-event statistics per city. |

---

## Open Urban Culture Datasets (`CC-BY-4.0`)

- **Hugging Face:** https://huggingface.co/datasets/BigMike1997/moments-urban-culture-index
- **Kaggle:** https://www.kaggle.com/datasets/bigmike1997/moments-global-urban-culture-and-live-events-index
- **Zenodo Academic DOI:** https://doi.org/10.5281/zenodo.25307812
- **Live Data Catalog:** https://moments.community/data

## Privacy & Security

- Read-only public event catalog — no write actions, no user tracking, no credentials required.
- All third-party organizer text and links are explicitly annotated as untrusted public data.
- Security grade: **A (100/100)** on [mcptry.com](https://mcptry.com/servers/community.moments/events).
