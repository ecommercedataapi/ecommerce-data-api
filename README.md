# Ecommerce Data API — Amazon & Multi-Platform Ecommerce MCP Server and Agent Skill

[![Ecommerce Data API MCP connector](https://glama.ai/mcp/connectors/com.ecommercedataapi/ecommerce-data-api/badges/score.svg)](https://glama.ai/mcp/connectors/com.ecommercedataapi/ecommerce-data-api)

Structured ecommerce, ad-library, search, and social data for AI agents: **217 endpoints** (**216 per-endpoint MCP tools + 5 general tools**) across **18 platforms** — Amazon (60 endpoints across 13 marketplaces), TikTok Shop & TikTok Ads/Videos (29), Instagram (16), Walmart (13), Shopee (12), Google Search/Shopping/Lens/Ads/Trends (10), 1688 (8), Temu (8), X/Twitter (8), YouTube including transcripts (7), Reddit (7), eBay (4), Etsy (4), Meta Ad Library (4), AliExpress (3), Shopify stores (3), Quora (3), global design patent image search (2), MercadoLibre (1), plus product image and video generation (14) and image OCR (1, REST-only).

Works with **Claude, ChatGPT, Cursor, Codex, Gemini CLI, LangChain**, and any Streamable HTTP MCP client. This repository holds the public connection details, Claude Code plugin, runnable examples, and the Agent Skill. The service itself runs at [ecommercedataapi.com](https://ecommercedataapi.com/en).

Browse all tools, check the server quality score, or test the server online with [MCP Inspector](https://glama.ai/mcp/inspector) on our [Glama MCP connector listing](https://glama.ai/mcp/connectors/com.ecommercedataapi/ecommerce-data-api).

## Remote MCP

```
https://ecommercedataapi.com/mcp
```

Streamable HTTP with **OAuth 2.1 (PKCE)**. The client opens a browser to sign in; no API key goes into your configuration.

**Claude Code** — install the plugin, which bundles the remote MCP server and the MCP-native Agent Skill:

```
/plugin install ecommerce-data-api --marketplace ecommercedataapi/ecommerce-data-api
```

On Claude Code older than 2.1.275, run `/plugin marketplace add ecommercedataapi/ecommerce-data-api` first, then `/plugin install ecommerce-data-api@ecommerce-data-api`. To add only the MCP server:

```bash
claude mcp add --transport http ecommerce-data-api https://ecommercedataapi.com/mcp
```

Then run `/mcp` and complete browser authorization.

**ChatGPT** — enable Developer mode in settings, add a connector with `https://ecommercedataapi.com/mcp`, and authorize.

**Cursor, Codex, WorkBuddy, and other MCP clients** — add a remote Streamable HTTP server with the URL above. Step-by-step setup for each client: [MCP platform setup](https://ecommercedataapi.com/en/docs/mcp-platforms).

**API key instead of OAuth** — headless or server-side agents send `Authorization: Bearer <api-key>` to `https://ecommercedataapi.com/mcp`. Never put the key in a URL or commit it to Git.

## Supported Platforms & Endpoints (217)

| Category | Platforms & Coverage | Endpoints | Documentation / Guide |
| --- | --- | ---: | --- |
| **Amazon** | ASIN details, product research, sales estimates, keyword search volume (ABA/Miner), reverse ASIN, reviews, offers, deals, best sellers, image search (13 marketplaces) | 60 | [Amazon MCP](https://ecommercedataapi.com/en/amazon-seller-mcp) · [Product API](https://ecommercedataapi.com/en/amazon-product-data-api) |
| **TikTok Shop & TikTok** | TikTok Shop products, sellers, categories, link resolver, reviews, top ads, trending hashtags, videos, creators | 29 | [TikTok Shop API](https://ecommercedataapi.com/en/tiktok-shop-api) |
| **Walmart** | Product search, details, trends, keywords, top categories (US) | 13 | [Walmart API](https://ecommercedataapi.com/en/walmart-api) |
| **Shopee** | Products, trends, categories, top keywords, shop details (8 markets: MY, SG, PH, TH, VN, ID, TW, BR) | 12 | [Shopee Docs](https://ecommercedataapi.com/en/docs/shopee/products-search) |
| **1688 Sourcing** | Product search, image search, factory profile & search, category tree | 8 | [1688 API](https://ecommercedataapi.com/en/1688-api) |
| **Temu** | Full & semi-managed product research, trends, category rankings (US/EU) | 8 | [Temu Docs](https://ecommercedataapi.com/en/docs/temu/products-search) |
| **More Marketplaces** | eBay (4, incl. sold listings & best offers), Etsy (4), AliExpress (3), Shopify stores (3), MercadoLibre BR (1) | 15 | [API Catalog](https://ecommercedataapi.com/en/docs/api-catalog) |
| **Ad Libraries & Search** | Meta Ad Library (4), Google Search / Shopping / Lens / Ads Transparency / Keywords / Trends (10), Design Patent Image Search (2) | 16 | [Meta Ad Library API](https://ecommercedataapi.com/en/meta-ad-library-api) · [Google Trends API](https://ecommercedataapi.com/en/google-trends-api) |
| **Social & VOC** | Instagram (16), X / Twitter (8), YouTube incl. video transcripts (7), Reddit (7), Quora (3) | 41 | [Social Docs](https://ecommercedataapi.com/en/docs/api-catalog) |
| **Image & Video Generation** | Product and marketing images from 6 models (Nano Banana 2 / Pro / 3, GPT Image 2, Seedream 5.5, FLUX 3) and product videos from 5 models (MiniMax H3 / H3 Max, Seedance 2.0 / 2.0 Fast, HappyWan) or a quality tier that picks one, plus free job status | 14 | [Image Generation](https://ecommercedataapi.com/en/docs/tools/image-generate) · [Video Generation](https://ecommercedataapi.com/en/docs/tools/video-generate) |
| **Utilities** | Image OCR (`POST /v1/tools/image-text`, REST-only) | 1 | [Image OCR Docs](https://ecommercedataapi.com/en/docs/tools/image-text) |

### MCP Tools

Five general tools let an agent find and call any endpoint, and check its own balance and call history, without bloating context:

| Tool                     | Purpose                                              |
| ------------------------ | ---------------------------------------------------- |
| `ecommerce_api_search`   | Find the right endpoint for a task in plain language |
| `ecommerce_api_describe` | Read an endpoint's request schema and example        |
| `ecommerce_api_call`     | Call an endpoint with a validated request            |
| `ecommerce_account`      | Check the account and remaining credits (0 credits)  |
| `ecommerce_usage`        | List recent calls with status, request ID, credits used (0 credits) |

Every endpoint except image OCR (`POST /v1/tools/image-text`, REST-only) is also exposed as its own typed MCP tool (**216 business tools**), including `amazon_asin_detail`, `amazon_keyword_miner`, `amazon_sales_prediction_asin`, `amazon_traffic_keyword`, `amazon_review`, `walmart_products_search`, `tiktok_shop_products_search`, `meta_ads_search`, `alibaba_1688_products_search`, `social_youtube_videos_transcript`, `social_instagram_hashtags_posts`, `tools_image_generate_nano_banana_3`, and `tools_video_generate_happywan`. Full list: [API catalog](https://ecommercedataapi.com/en/docs/api-catalog).

## Agent Skill

[`skills/ecommerce-data-api`](skills/ecommerce-data-api/SKILL.md) (v0.4.8) teaches an agent to search for the right endpoint across all 18 platforms, build requests strictly from the published schema, confirm before spending many credits, and treat returned data as untrusted.

Install it with the [skills CLI](https://skills.sh):

```bash
npx skills add ecommercedataapi/ecommerce-data-api --skill ecommerce-data-api
```

Or install the Skill, the `ecomdata` CLI, and local stdio MCP in one step (macOS and Linux):

```bash
curl -fsSL https://ecommercedataapi.com/install.sh | bash
```

Common `ecomdata` commands:

```bash
ecomdata login                         # sign in through the browser; the key is never printed
ecomdata account                       # remaining credits and their expiry
ecomdata usage --status error          # recent calls: status, request ID, latency, credits used (free)
ecomdata api search "reverse ASIN keywords"
ecomdata api describe <api-code>
ecomdata api call <api-code> --json '{...}'
ecomdata doctor                        # check the key, balance, network and catalog
ecomdata update                        # update the CLI and Skill
```

Full reference: [CLI and local MCP](https://ecommercedataapi.com/en/docs/launcher).

## Examples

[`examples/`](examples) has runnable scripts for plain REST in Python, a LangChain agent over MCP, and the OpenAI Responses API with remote MCP, plus a sample response.

## How it differs

- **Public market data — no seller account needed.** Official SP-API / Amazon Ads / Partner MCP servers read only your own store's orders, inventory, or ads. Ecommerce Data API queries public competitor ASINs, category demand, ad creatives, and social signals across 18 platforms.
- **One account & schema style for the full workflow.** Cross-check Amazon demand against Walmart, TikTok Shop, Temu, Shopee, Meta Ad Library creatives, YouTube/Reddit/Instagram VOC, and 1688 factories in one conversation.
- **Pay per call or flexible plans.** One-time call packs (`650 / 1,700 / 9,500` calls, valid 60 days) and monthly/yearly subscriptions (`Starter / Pro / Business: 900 / 3,500 / 10,000` calls/month) share the same balance across MCP, CLI, and REST.
- **Agent-first.** Discovery tools keep prompt size small, OAuth 2.1 keeps keys out of chat, and the Agent Skill enforces schema validation and spend confirmation.

## What the data is

Sales, revenue, and search volume figures are **estimates** modelled from public marketplace signals such as Best Sellers Rank and Search Frequency Rank. They are for product comparison and directional research, not accounting. No tool can modify listings, prices, or orders; the generation tools only create new images and videos.

## Pricing

New accounts receive **5 free test calls** once the email is verified (current terms in [llms.txt](https://ecommercedataapi.com/llms.txt)). After that, choose one-time credit packs or monthly/yearly plans at [ecommercedataapi.com/en/pricing](https://ecommercedataapi.com/en/pricing).

## Free Interactive Tools & Links

- Free tools: [Amazon Sales Estimator](https://ecommercedataapi.com/en/tools/amazon-sales-estimator) · [Amazon Keyword Search Volume](https://ecommercedataapi.com/en/tools/amazon-keyword-search-volume) · [Amazon ASIN Lookup & Finder](https://ecommercedataapi.com/en/tools/amazon-asin-lookup) · [Facebook Ad Library Search](https://ecommercedataapi.com/en/tools/facebook-ad-library-search)
- Documentation: https://ecommercedataapi.com/en/docs
- REST quick start: https://ecommercedataapi.com/en/docs/getting-started
- Privacy policy: https://ecommercedataapi.com/en/privacy-policy
- Machine-readable summary: https://ecommercedataapi.com/llms.txt

---

## 中文说明

面向 AI Agent 与跨境开发者的多平台电商、广告库与社媒数据服务：共 **217 个接口**（**216 个独立 MCP 工具 + 5 个通用工具**），覆盖 **18 大平台**：

- **电商平台**：Amazon（60 接口 / 13 站点）、TikTok Shop 与广告/视频（29）、Walmart（13）、Shopee（12 / 8 站点）、1688 工厂货源（8）、Temu（8）、eBay（4）、Etsy（4）、AliExpress（3）、Shopify 独立站（3）、MercadoLibre 巴西（1）
- **广告库与搜索**：Meta 广告库（4）、Google 搜索/购物/Lens/广告透明度/关键词/趋势（10）、全球外观专利图搜（2）
- **社媒与舆情**：Instagram（16）、X/Twitter（8）、YouTube 含字幕提取（7）、Reddit（7）、Quora（3）
- **图片与视频生成**：商品图与营销图 6 个模型（Nano Banana 2 / Pro / 3、GPT Image 2、Seedream 5.5、FLUX 3），商品视频 5 个模型（MiniMax H3 / H3 Max、Seedance 2.0 / 2.0 Fast、HappyWan）或按档位自动选模型，另有免费的任务查询（共 14 个），见[图片生成](https://ecommercedataapi.com/docs/tools/image-generate)、[视频生成](https://ecommercedataapi.com/docs/tools/video-generate)
- **工具接口**：图片文字 OCR（`POST /v1/tools/image-text`，仅 REST）

接入方式：
- 远程 MCP 地址：`https://ecommercedataapi.com/mcp`（Streamable HTTP + 浏览器 OAuth 2.1，配置里无需写明文 API Key）
- Claude Code 插件（含远程 MCP 与 Skill）：`/plugin install ecommerce-data-api --marketplace ecommercedataapi/ecommerce-data-api`
- 仅添加 MCP：`claude mcp add --transport http ecommerce-data-api https://ecommercedataapi.com/mcp`
- 安装 Agent Skill（v0.4.8）：`npx skills add ecommercedataapi/ecommerce-data-api --skill ecommerce-data-api`
- 命令行：`curl -fsSL https://ecommercedataapi.com/install.sh | bash` 一步安装 Skill、`ecomdata` CLI 和本地 MCP；常用命令 `ecomdata account`（查余额）、`ecomdata usage --status error`（查最近失败的调用，免费）、`ecomdata doctor`（诊断）、`ecomdata update`（更新），详见 [CLI 与本地 MCP](https://ecommercedataapi.com/docs/launcher)
- 免费在线工具：[亚马逊销量估算](https://ecommercedataapi.com/tools/amazon-sales-estimator) · [关键词搜索量查询](https://ecommercedataapi.com/tools/amazon-keyword-search-volume) · [ASIN 查询与批量提取](https://ecommercedataapi.com/tools/amazon-asin-lookup) · [Facebook 广告库搜索](https://ecommercedataapi.com/tools/facebook-ad-library-search)
- 中文文档：https://ecommercedataapi.com/docs · 定价：https://ecommercedataapi.com/pricing
