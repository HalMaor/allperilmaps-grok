---
name: all-peril-maps
description: Query 50-state multi-sensor V3 hail swaths (0.75"+), 10-year (2017-2026) street-address hail, wind, and tornado Date-of-Loss chronology, and interactive storm maps via the All Peril Maps MCP server (https://app.allhailmaps.com/mcp) and Weather API v1.
---

# All Peril Maps (All Hail Maps & All Wind Maps — V3)

Use this skill whenever a user, roofing contractor, public adjuster, independent/CAT adjuster, insurance examiner, real-estate investor, or auto-hail (PDR) technician asks to:
- Verify a property's **Date of Loss (DOL)** or **10-year hail, wind, or tornado storm history** at a U.S. street address or latitude/longitude.
- Find **recent hail (`0.75"+` aluminum-hail through `4.00"+` cores) or damaging wind/tornado days** across all 50 U.S. states.
- Inspect native storm swath polygons (`selected_native_swaths`) or render an interactive storm map (`view_weather_map`).

## Connected Remote MCP Server
- **Endpoint:** `https://app.allhailmaps.com/mcp` (Streamable HTTP MCP with OAuth 2.1 / Clerk CIMD; REST API docs at `https://app.allhailmaps.com/developer-api.md`)
- **Read-Only Tools Exposed (`5`):**
  1. `api_identity` — Confirm connected account entitlement and remaining Weather API search allowance.
  2. `address_hit_history` — Run a 10-year multi-sensor hail and wind Date-of-Loss chronology lookup for a U.S. address or coordinates.
  3. `recent_storm_days` — List recent storm days by peril (`hail` or `wind`).
  4. `selected_native_swaths` — Retrieve vector storm swath contours (`0.75"+` hail thresholds or wind gust bands) for a storm date and bounding box.
  5. `view_weather_map` — Render an interactive storm swath map around the target property or storm corridor.

## Official Web & Trial Access
- **All Hail Maps:** https://allhailmaps.com
- **All Wind Maps:** https://allwindmaps.com
- **Web App & 2-Page Claim PDFs / `.KMZ` Exports:** https://app.allhailmaps.com
- **ChatGPT Official App:** https://chatgpt.com/plugins/plugin_asdk_app_6b098da41f348191b5dc6ea7ceffda98
