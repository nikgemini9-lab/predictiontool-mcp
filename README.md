# PredictionTool MCP server

Live **Polymarket** and **Kalshi** prediction market odds, with PredictionTool's dated **AI probability estimates**, in Claude, Cursor, VS Code, Gemini or any MCP client.

- **Server URL:** `https://predictiontool.ai/mcp`
- **Transport:** Streamable HTTP (remote, hosted)
- **Auth:** none, free, read-only (30 tool calls a minute per IP)
- **Website:** https://predictiontool.ai/mcp-server
- **Official MCP Registry:** `ai.predictiontool/predictiontool`

## Tools

| Tool | What it does |
|---|---|
| `search_markets` | Search live Polymarket and Kalshi markets by topic ("bitcoin", "fed rate cut", "super bowl"). Returns events, open markets, Yes price (implied probability), volume, closing date and links. |
| `get_market` | One market by its Polymarket/Kalshi link or predictiontool.ai slug: Yes price, 24h volume, closing date and, when there is one, the AI estimate with date, confidence, reasons and the gap to the market price. |
| `top_markets` | The busiest live markets now, by category (Politics, Sports, Crypto, Economy, Weather, Culture/Other), with price, AI estimate and gap. |

## Install

**Claude:** Settings → Connectors → Add custom connector → `https://predictiontool.ai/mcp`

**Claude Code**
```bash
claude mcp add --transport http predictiontool https://predictiontool.ai/mcp
```

**Cursor / Windsurf / Cline** (`mcp.json`)
```json
{ "mcpServers": { "predictiontool": { "url": "https://predictiontool.ai/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`)
```json
{ "servers": { "predictiontool": { "type": "http", "url": "https://predictiontool.ai/mcp" } } }
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/nikgemini9-lab/predictiontool-mcp
```

## Example prompts

- "What are the odds the Fed cuts rates in January?"
- "Show the busiest crypto prediction markets and where the AI disagrees with the price."
- "What does PredictionTool's AI say about this Polymarket link?"

## Notes

Prices come from Polymarket's and Kalshi's public APIs. AI estimates are a model's opinion with a date and can be wrong. PredictionTool is independent and not connected to Polymarket or Kalshi; it never places trades or holds money. Nothing here is financial or betting advice.

This repository holds the listing (README, `server.json`). The server itself is hosted at predictiontool.ai.

## License

MIT
