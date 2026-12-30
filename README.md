# TikTok Scraper

Structured data from [TikTok](https://tiktok.com). TikTok scraper for videos and photo posts: search by keyword, or paste a profile, hashtag, sound or post link. Get every post with its caption and engagement stats, the sound used and the creator profile with follower counts, ready for JSON or CSV export.

**[TikTok Scraper on Apify →](https://apify.com/blackfalcondata/tiktok-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by published within, region, post type, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each video.

**Incremental mode** — Only get new or changed videos since your last run. Content hash per video — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged videos as well as new and changed ones. Skip videos that are posted again under a new ID.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per video to reduce output size.

**Result cap** — Choose how many videos to return. Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare videos across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured videos from TikTok on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor videos, track trends, and analyze market dynamics with structured, deduplicated data from TikTok.

**Change monitoring**
Use incremental mode to monitor new and changed videos across scheduled runs.

**AI / LLM training data**
Structured JSON per video is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "cooking",
  "maxResults": 100,
  "sortBy": "relevance",
  "publishedWithin": "any",
  "country": "auto",
  "includeDetails": false,
  "descriptionMaxLength": 0,
  "compact": false,
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "skipReposts": false,
  "emitUnchanged": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5,
  "descriptionFormat": "all"
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Keyword or hashtag to search TikTok for, e.g. "cooking". Use a JSON array for several keywords in one run, e.g. ["cooking","baking"]. A video found by two keywords is delivered once. Required if no startUrls provided. |
| `startUrls` | array | `[]` | Paste TikTok pages to collect posts from: a profile (tiktok.com/@username), a hashtag (tiktok.com/tag/cooking), a sound (tiktok.com/music/name-123), a single video or photo post (tiktok.com/@username/video/123), a search page (tiktok.com/search?q=cooking) or a discover page (tiktok.com/discover/cooking). When provided, startUrls REPLACE the keyword field; unsupported URLs are skipped, and if none is supported the run stops with an input error. |
| `maxResults` | integer | `100` | Maximum total videos to collect across all keywords (0 = everything TikTok returns). TikTok shows a limited number of videos per keyword, typically 100 to 250, so a run can end below this number. Add more keywords to get more. |
| `sortBy` | enum | `"relevance"` | Order TikTok ranks the videos in. Applies to keyword searches; profile, hashtag and sound pages keep TikTok's own order. |
| `publishedWithin` | enum | `"any"` | Only videos published in this period. |
| `country` | enum | `"auto"` | Region the search is made from. TikTok ranks videos differently per region. Automatic uses the region that answers best. |
| `includeDetails` | boolean | `false` | Also fetch the spoken text of each video that has a caption track, with time codes. Videos without a caption track are delivered without a transcript. |
| `postType` | enum | `"all"` | Videos, photo posts or both. |
| `minViews` | integer | `0` | Only posts with at least this many views. 0 = no minimum. |
| `minLikes` | integer | `0` | Only posts with at least this many likes. 0 = no minimum. |
| `minComments` | integer | `0` | Only posts with at least this many comments. 0 = no minimum. |
| `minShares` | integer | `0` | Only posts with at least this many shares. 0 = no minimum. |
| `publishedAfter` | string | — | Only posts published on or after this day (UTC). |
| `publishedBefore` | string | — | Only posts published on or before this day (UTC). |
| `descriptionMaxLength` | integer | `0` | Truncate the video caption to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against the previous run. stateKey is optional: by default it is derived from the search inputs (keywords, start URLs, region, sorting, period, post type and minimum counts), so different searches never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | With incremental mode, skip a video when the same creator already posted the same caption at the same length in an earlier run. |
| `emitUnchanged` | boolean | `false` | With incremental mode, also emit videos that have not changed since the last run. |
| `notifyOnlyChanges` | boolean | `false` | With incremental mode, only send notifications for new and updated videos. Has no effect otherwise. |
| `notificationLimit` | integer | `5` | Maximum number of videos included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |
| `descriptionFormat` | enum | `"all"` | Which version of the caption to include. `all` keeps every variant; the others keep only the selected one. |

---

## Output fields

The full schema lists 60 fields. Output depends on your settings and the data available for each video.

- `listingId`
- `id`
- `videoId`
- `url`
- `portalUrl`
- `finalUrl`
- `postPage`
- `searchQuery`
- `inputSource`
- `keyword`
- `region`
- `title`
- `description`
- `postType`
- `images`
- `language`
- `location`
- `locationAddress`
- `hashtags`
- `mentions`
- `publishedAt`
- `uploadedAt`
- `uploadedAtFormatted`
- `durationSeconds`
- `isAd`
- `duetEnabled`
- `stitchEnabled`
- `playCount`
- `likeCount`
- `commentCount`
- `shareCount`
- `views`
- `likes`
- `comments`
- `shares`
- `bookmarks`
- `authorUsername`
- `authorDisplayName`
- `channel`
- `video`
- `song`
- `transcriptAvailable`
- `transcriptText`
- `transcriptSegments`
- `transcriptLanguage`
- `transcriptSource`
- `subtitleSources`
- `error`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `authorEmail`
- `onScreenText`
- `isAiGenerated`

---

## Sample output

One object per video. Example record:

```json
{
  "listingId": "7000000000000000001dac7bf628d8c4e2e920f26dc8b84ccad9c245e1b2f97125",
  "id": "7000000000000000002",
  "videoId": "7000000000000000002",
  "url": "https://www.tiktok.com/@creator_1/video/7000000000000000002",
  "portalUrl": "https://www.tiktok.com/@creator_1/video/7000000000000000002",
  "finalUrl": "https://www.tiktok.com/@creator_1/video/7000000000000000002",
  "postPage": "https://www.tiktok.com/@creator_1/video/7000000000000000002",
  "searchQuery": "sourdough bread",
  "inputSource": "sourdough bread",
  "keyword": "sourdough bread",
  "region": "SG",
  "title": "Sourdough Bread Recipe for Beginners Step-by-Step Tutorial INGREDIENTS • 500g unbleached bread flour (4 cups) • 350g water (1½ cups) • 100g active sourdough starter (⅓ cup) • 10g s…"
}
```

*Truncated — this record has 57 fields. See Output fields for the complete list.*

**[Try TikTok Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/tiktok-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor start | $0.005 |
| Result | $0.000045 |

See the [actor on Apify](https://apify.com/blackfalcondata/tiktok-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape TikTok?**
Use this actor on Apify to extract structured data from tiktok.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get TikTok data as JSON, CSV, or Excel?**
The actor writes each video to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape TikTok?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check TikTok's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each video gets a content hash. On subsequent runs, only new or changed videos are emitted — saving time, compute, and storage.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [TikTok Scraper](https://apify.com/blackfalcondata/tiktok-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
