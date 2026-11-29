# Crates.io Newest Rust Packages & Downloads API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://crates.io/api/v1/crates?sort=new&per_page=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/crates-io-newest-rust
- **Apify Actor ID:** `furkan_orbeyi/crates-io-newest-rust`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-crates-io-newest-rust": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/crates-io-newest-rust"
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
  "id": "mc-bridge",
  "name": "mc-bridge",
  "updated_at": "2026-11-29T14:32:18.683200Z",
  "versions": null,
  "keywords": null,
  "categories": null,
  "badges": [],
  "created_at": "2026-11-29T14:32:18.683200Z",
  "downloads": 0,
  "recent_downloads": 0,
  "default_version": "0.1.0",
  "num_versions": 1,
  "yanked": false,
  "max_version": "0.1.0",
  "newest_version": "0.1.0",
  "max_stable_version": "0.1.0",
  "description": "Minecraft facade for native code running inside a Java 21 JVM on Windows x64",
  "homepage": null,
  "documentation": null,
  "repository": "https://github.com/Sol1de/mc-bridge",
  "links": {
    "version_downloads": "/api/v1/crates/mc-bridge/downloads",
    "versions": "/api/v1/crates/mc-bridge/versions",
    "owners": "/api/v1/crates/mc-bridge/owners",
    "owner_team": "/api/v1/crates/mc-bridge/owner_team",
    "owner_user": "/api/v1/crates/mc-bridge/owner_user",
    "reverse_dependencies": "/api/v1/crates/mc-bridge/reverse_dependencies"
  },
  "exact_match": false,
  "trustpub_only": false,
  "_sourceUrl": "https://crates.io/api/v1/crates?sort=new&per_page=25",
  "_extractedAt": "2026-11-29T14:33:25.913Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~crates-io-newest-rust/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
