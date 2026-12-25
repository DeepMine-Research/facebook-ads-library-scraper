# Facebook Ads Library Scraper

## Switch from Apify's Facebook Ads Scraper in 10 seconds

**From $0.10/1K Meta ads, all-in, $0 start, no login. 34x cheaper than the most used Facebook ads library scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("apify/facebook-ads-scraper").call(run_input=run_input)
+ run = client.actor("deepmine/meta-ad-library").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/meta-ad-library -->
| Price per 1,000 ads | This Actor | `apify/facebook-ads-scraper` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.13** | $5.80 | 44x |
| Starter | **$0.13** | $5.00 | 38x |
| Scale | **$0.11** | $4.20 | 38x |
| Business | **$0.10** | $3.40 | 34x |
| Start fee | **$0** | None listed | |

USD per 1,000 ads, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** `startUrls`, `resultsLimit`, `isDetailsPerAd`, `activeStatus`, `sorting` and the date filters are read as they are. Saved Curious Coder inputs (`urls`, `count`, `limitPerSource`, `scrapeAdDetails`) are read too. Ad details are in the price. Not offered: product prices from the advertiser's store.

**Ready to import:** [n8n](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/n8n/meta-ads.json), [Make](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/make/meta-ads.json) and [MCP](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/mcp/meta-ads.json) files for this job, the [switch guide](https://preternix.com/switch/facebook-meta/) on [preternix.com](https://preternix.com), or [all templates](https://preternix.com/templates/).

Search the public Meta Ad Library and get advertiser, creative, platform, and date fields. The Python, Node.js, curl, n8n, and MCP examples call [`deepmine/meta-ad-library`](https://apify.com/deepmine/meta-ad-library) on Apify.

**GitHub topics:** `apify` `apify-actor` `web-scraping` `facebook-ads-library` `facebook-ads-scraper` `meta-ad-library` `ad-intelligence` `competitive-intelligence` `ad-spy` `mcp` `n8n`

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

### Switch from Curious Coder in 10 seconds

Change the Actor ID to `deepmine/meta-ad-library`. The last column says what happens to a saved input.

<!-- price-sync: ignore -->
| You use today | Starter | Business | Cheaper | Your input |
| --- | ---: | ---: | ---: | --- |
| `curious_coder/facebook-ads-library-scraper` | $0.75 to **$0.13** | $0.75 to **$0.10** | **5x** | `urls`, `count` and `limitPerSource` are read as they are |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. "Cheaper" is the smallest gap over the Free, Starter, Scale and Business plans, rounded down. Start fees and add-ons of the other Actors are left out. Compare a small run with the columns your code reads before you move a schedule.

## Copy-paste quickstart

Each snippet runs [Meta Ad Library](https://apify.com/deepmine/meta-ad-library) by its permanent Actor ID, `wzZZyjZ3cBiGxpCix`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("wzZZyjZ3cBiGxpCix").call(  # Meta Ad Library
    run_input={
        "searchQueries": ["protein powder"],
        "country": "US",
        "maxAdsPerQuery": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('wzZZyjZ3cBiGxpCix').call( // Meta Ad Library
  {
    searchQueries: ['protein powder'],
    country: 'US',
    maxAdsPerQuery: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/wzZZyjZ3cBiGxpCix/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries":["protein powder"],"country":"US","maxAdsPerQuery":10}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/wzZZyjZ3cBiGxpCix/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"searchQueries\":[\"protein powder\"],\"country\":\"US\",\"maxAdsPerQuery\":10}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "c480ec3a-3ff1-5b08-96bd-c234ea5ce162",
      "name": "Meta Ad Library",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/wzZZyjZ3cBiGxpCix/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"searchQueries":["protein powder"],"country":"US","maxAdsPerQuery":10}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-meta-ad-library": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/meta-ad-library"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 active US ads for one keyword.
- [`advertiser-active-ads.json`](examples/presets/advertiser-active-ads.json): 25 active ads from one advertiser Page ID, with ad details.
- [`instagram-video-ads.json`](examples/presets/instagram-video-ads.json): 25 US video ads shown on Instagram for one keyword.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/meta-ad-library` works too (`deepmine~meta-ad-library` in REST URLs).

## How it works

Compare public ad creatives by advertiser or keyword. The example passes a public Meta Ad Library search URL for protein powder and asks for up to ten ads. Field availability depends on what Meta publishes for the region and ad category.

The three command line examples run the Actor and print its default dataset as a JSON array. Apify stores the results under your account, so you can inspect the dataset later or pass the JSON to another program.

## Quick start

Set `APIFY_TOKEN` in your shell using a token from [Apify integrations](https://console.apify.com/settings/integrations). Run one command from the repository root. Each command starts a separate run.

| Client | Requirement | Command |
| --- | --- | --- |
| [Python](examples/python/run.py) | Python 3.10+ | `python3 examples/python/run.py` |
| [Node.js](examples/node/run.mjs) | Node.js 20+ | `node examples/node/run.mjs` |
| [curl](examples/curl/run.sh) | Bash and curl 7.55+ | `bash examples/curl/run.sh` |

Append `--dry-run` to print the input without a token or API call, or pass the path to your JSON input. For long jobs, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the completed run's dataset. The synchronous endpoint waits up to 300 seconds.

## Actor input

The commands and n8n workflow use this [example input](examples/input.json):

```json
{
  "startUrls": [
    "https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=US&media_type=all&search_type=keyword_unordered&q=protein%20powder"
  ],
  "maxAdsPerQuery": 10,
  "includeAdDetails": false
}
```

Find more options in the [hosted input form](https://apify.com/deepmine/meta-ad-library/input-schema). Set a small result limit while testing. Runs are billed under your Apify account.

## MCP for Claude Desktop and Cursor

These snippets launch the official [Apify MCP server](https://docs.apify.com/mcp) with `npx` and select this Actor as a tool. The MCP server requires Node.js 22 or later. Merge the `mcpServers` entry into the configuration for [Claude Desktop](mcp/claude_desktop_config.json) or [Cursor](mcp/cursor_mcp.json). Replace `YOUR_APIFY_TOKEN` in your local copy and restart the client.

Example prompt:

> Find up to 10 active ads for protein powder in the United States. Return advertiser, headline, and ad URL.

## n8n workflow

Import [workflow.json](n8n/workflow.json) in n8n. In the **Run Actor** HTTP Request node, create or select a **Header Auth** credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your actual token. Run **Manual Trigger** to fetch the default dataset. Edit the JSON body to change the search.

## Output fields

This sample is a real dataset item from the November 27, 2026 benchmark, with only the fields below shown. Values vary by result.

```json
{
  "pageName": "Just Ingredients Shop",
  "headline": "Just Ingredients Protein Powder",
  "adLibraryUrl": "https://www.facebook.com/ads/library/?id=1694952298821099",
  "landingUrl": "https://justingredients.com/collections/electrolytes",
  "format": "Video",
  "platforms": [
    "Facebook",
    "Instagram",
    "Audience Network",
    "WhatsApp",
    "Threads"
  ],
  "isActive": true,
  "startedAt": "2026-10-08"
}
```

| Field | Meaning |
| --- | --- |
| `pageName` | Advertiser page name. |
| `headline` | Ad headline when available. |
| `adLibraryUrl` | Public link to the Ad Library record. |
| `landingUrl` | Advertised destination when available. |
| `format` | Reported creative format. |
| `platforms` | Publisher platforms for the ad. |
| `isActive` | Whether the ad is active. |
| `startedAt` | Date the ad started. |

See the [Actor page](https://apify.com/deepmine/meta-ad-library) for more fields. Apify datasets can also be exported as CSV or XLSX.

## Pricing

USD per 1,000 results or events, checked against [Apify pricing](https://apify.com/deepmine/meta-ad-library/pricing) on December 24, 2026. Your Apify plan sets the price.

| Event | Free | Starter | Scale | Business |
| --- | ---: | ---: | ---: | ---: |
| Base (ads) | $0.13 | $0.13 | $0.11 | $0.10 |

Optional ad details are included in the ad event. Some reach fields are available only for ads shown in particular regions. See the Store page for current rates.

## Benchmark

Historical Apify cloud measurements, November 27, 2026. A US protein powder search and a US Nike advertiser URL, both with ad details off. The suite targeted 10 rows per case. Times are means for reported runs; field fill is the share of selected fields that had values. N/A means there was no measurement.

| Actor | Mean time | Field fill | Complete cases |
| --- | ---: | ---: | ---: |
| `deepmine/meta-ad-library` | 3.05 s | 80.4% | 2/2 |
| `curious_coder/facebook-ads-library-scraper` | 7.84 s | 80.0% | 0/2 (both hit the spending cap, 20/20 rows returned) |
| `automation-lab/facebook-ads-library` | 18.15 s | 80.4% | 2/2 |
| `jmlp/meta-ad-library-scraper` | 6.49 s | 80.0% | 2/2 |

Inspect the [historical inputs](bench/cases.json) with `python3 bench/reproduce.py --dry-run`. Run `python3 bench/reproduce.py` to replay both inputs on the current build and measure wall time and row count. Replay starts two billable runs. Times and results can change as sources update.

## FAQ

### Can I pass a Meta Ad Library URL directly?

Yes. Put the public link in `startUrls`. For a keyword search in JSON, use `searchQueries` and `country`.

### How do I include inactive ads in a keyword search?

Set `activeStatus` to `all`, or use `inactive` for ads that have stopped. Availability depends on the library.

### Can I see how long an ad ran?

Use the start date and the `daysActive` field when available.

### Are more ad details billed separately?

No. `includeAdDetails` requests extra fields when available, such as EU reach for eligible ads. It makes additional requests but has no separate event price.

### How much do 10,000 ads cost?

The ad events cost $1.30 on Starter or $1.00 on Business.

## Local checks

Install `pytest` and `jsonschema`, then run `python3 -m pytest -q` with Node.js and Bash on your path. The tests use captured schema constraints and do not run the Actor. Set `COMPANION_CHECK_LIVE=1` to also compare the examples and pricing snapshot with public Apify metadata.

The companion code is available under the [MIT License](LICENSE).
