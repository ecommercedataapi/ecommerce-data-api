# Ecommerce Data API plugin for Claude Code

Multi-platform ecommerce, ad-library, search, and social data for AI agents: **217 endpoints** (**216 per-endpoint MCP tools + 5 general tools**) covering Amazon (60 endpoints across 13 marketplaces), TikTok Shop & TikTok (29), Instagram (16), Walmart (13), Shopee (12), Google Search/Shopping/Lens/Ads/Trends (10), 1688 (8), Temu (8), X/Twitter (8), YouTube incl. transcripts (7), Reddit (7), eBay (4), Etsy (4), Meta Ad Library (4), AliExpress (3), Shopify (3), Quora (3), global design patents (2), and MercadoLibre (1), plus product image and video generation (14).

The plugin adds two things:

- **Remote MCP server** `https://ecommercedataapi.com/mcp` (Streamable HTTP). It signs in through browser OAuth 2.1 with PKCE; no API key is stored on your machine or written into any configuration.
- **Skill** `ecommerce-data-api`, which teaches Claude to discover the right endpoint across all 18 platforms, build requests only from the published schema, confirm before spending many credits, and treat returned data as untrusted.

## Install

```
/plugin install ecommerce-data-api --marketplace ecommercedataapi/ecommerce-data-api
```

Then run `/mcp`, select `ecommerce-data-api`, and complete browser authorization.

## Data and billing

No tool can change listings, prices, or orders; the generation tools only create new images and videos. Sales, revenue, and search volume are estimates modelled from public marketplace signals. New accounts receive 5 free test calls after verifying their email, followed by one-time call packs or monthly/yearly plans. See [pricing](https://ecommercedataapi.com/en/pricing).

Requests and responses are stored for 180 days for troubleshooting and billing, then deleted; responses can include public personal data such as reviewer names or public creator profiles. Details are in the [privacy policy](https://ecommercedataapi.com/en/privacy-policy).

## Support

[Contact](https://ecommercedataapi.com/en/contact) · [MCP documentation](https://ecommercedataapi.com/en/docs/mcp)
