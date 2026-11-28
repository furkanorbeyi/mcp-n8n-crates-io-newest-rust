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
  "id": "uftp",
  "name": "uftp",
  "updated_at": "2026-11-28T11:30:30.557250Z",
  "versions": null,
  "keywords": null,
  "categories": null,
  "badges": [],
  "created_at": "2026-11-28T11:30:30.557250Z",
  "downloads": 0,
  "recent_downloads": 0,
  "default_version": "0.0.0",
  "num_versions": 1,
  "yanked": false,
  "max_version": "0.0.0",
  "newest_version": "0.0.0",
  "max_stable_version": "0.0.0",
  "description": "USEF Flex Trading Protocol (UFTP, LF Energy Shapeshifter) in Rust: messages, signing and flows between DSOs and aggregators. Not the UDP multicast file-transfer tool.",
  "homepage": null,
  "documentation": null,
  "repository": "https://github.com/hupe1980/uftp",
  "links": {
    "version_downloads": "/api/v1/crates/uftp/downloads",
    "versions": "/api/v1/crates/uftp/versions",
    "owners": "/api/v1/crates/uftp/owners",
    "owner_team": "/api/v1/crates/uftp/owner_team",
    "owner_user": "/api/v1/crates/uftp/owner_user",
    "reverse_dependencies": "/api/v1/crates/uftp/reverse_dependencies"
  },
  "exact_match": false,
  "trustpub_only": false,
  "_sourceUrl": "https://crates.io/api/v1/crates?sort=new&per_page=25",
  "_extractedAt": "2026-11-28T11:32:31.401Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~crates-io-newest-rust/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
