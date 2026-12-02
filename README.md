# DeFiLlama Top Crypto Yield & APY Pools API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://yields.llama.fi/pools` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/defillama-top-yields-pools
- **Apify Actor ID:** `furkan_orbeyi/defillama-top-yields-pools`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-defillama-top-yields-pools": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/defillama-top-yields-pools"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "chain": "Ethereum",
  "project": "lido",
  "symbol": "STETH",
  "tvlUsd": 16093016858,
  "apyBase": 2.27364,
  "apyReward": null,
  "apy": 2.27364,
  "rewardTokens": null,
  "pool": "747c1d2a-c668-4682-b9f9-296708a3dd90",
  "apyPct1D": -0.01384,
  "apyPct7D": -0.11802,
  "apyPct30D": -0.06865,
  "stablecoin": false,
  "ilRisk": "no",
  "exposure": "single",
  "predictions": {
    "predictedClass": "Stable/Up",
    "predictedProbability": 70,
    "binnedConfidence": 2
  },
  "poolMeta": null,
  "mu": 3.38127,
  "sigma": 0.05573,
  "count": 1642,
  "outlier": false,
  "underlyingTokens": [
    "0x0000000000000000000000000000000000000000"
  ],
  "il7d": null,
  "apyBase7d": null,
  "apyMean30d": 2.34875,
  "volumeUsd1d": null,
  "volumeUsd7d": null,
  "apyBaseInception": null,
  "_sourceUrl": "https://yields.llama.fi/pools",
  "_extractedAt": "2026-12-02T12:54:13.727Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~defillama-top-yields-pools/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
