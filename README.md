<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mmobomb-scraper"><img src="images/banner.png" alt="MMOBomb Scraper API by Piloterr – scrape MMOBomb data as JSON" width="100%"></a>
</p>

# MMOBomb Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mmobomb-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr MMOBomb Scraper API** lets you extract public data from MMOBomb as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **MMOBomb Game API** — Read a free-to-play game from MMOBomb by id or page URL: genre, platforms, developer, publisher, release date, status, image and summary.
- **MMOBomb Search API** — Search free-to-play games on MMOBomb by name: genre, platforms, developer, publisher, release date, image and summary, 20 games per page.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [MMOBomb Game API](#mmobomb-game-api) | `/v2/mmobomb/game` | 100 | Read a free-to-play game from MMOBomb by id or page URL |
| [MMOBomb Search API](#mmobomb-search-api) | `/v2/mmobomb/search` | 100 | Search free-to-play games on MMOBomb by name |

## Table of contents

- [How it works](#how-it-works)
- [MMOBomb Game API](#mmobomb-game-api)
- [MMOBomb Search API](#mmobomb-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mmobomb-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## MMOBomb Game API

Read a free-to-play game from MMOBomb by id or page URL: genre, platforms, developer, publisher, release date, status, image and summary.

`GET | POST https://api.piloterr.com/v2/mmobomb/game` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | MMOBomb game id or game URL on mmobomb.com. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mmobomb/game",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "452",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MmobombGame = {
  id?: string;
  url?: string;
  genre?: string;
  image?: string;
  price?: number;
  title?: string;
  status?: string;
  summary?: string;
  currency?: string;
  platform?: string;
  developer?: string;
  platforms?: string[];
  publisher?: string;
  release_date?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "452",
});

const response = await fetch(`https://api.piloterr.com/v2/mmobomb/game?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MmobombGame;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mmobomb/game
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "452"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "452",
  "url": "https://www.mmobomb.com/call-of-duty-warzone",
  "genre": "Shooter",
  "image": "https://www.mmobomb.com/g/452/thumbnail.jpg",
  "price": 0,
  "title": "Call of Duty: Warzone",
  "status": "Live",
  "summary": "One of the most popular FPSes in the world is now a free-to-play battle royale: Call of Duty: Warzone. Strive to become the last squad st…",
  "currency": "USD",
  "platform": "Windows",
  "developer": "Infinity Ward",
  "platforms": [
    "Windows"
  ],
  "publisher": "Activision",
  "release_date": "2020-03-10",
  "price_display": "Free"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | MMOBomb game id. |
| `url` | string | MMOBomb page of the game. |
| `genre` | string | Game genre. |
| `image` | string | Thumbnail URL. |
| `price` | integer | Always 0. |
| `title` | string | Game title. |
| `status` | string | MMOBomb status such as Live; null on calls by page URL. |
| `summary` | string | Short description. |
| `currency` | string | Currency code, USD. |
| `platform` | string | The platform when there is only one, otherwise null. |
| `developer` | string | Developer. |
| `platforms` | string[] | Platforms of the game. |
| `publisher` | string | Publisher. |
| `release_date` | string | Release date as YYYY-MM-DD. |
| `price_display` | string | Always Free. |

## MMOBomb Search API

Search free-to-play games on MMOBomb by name: genre, platforms, developer, publisher, release date, image and summary, 20 games per page.

`GET | POST https://api.piloterr.com/v2/mmobomb/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A game name or part of it, or an mmobomb.com URL with a q argument, such as the next link of an earlier response. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mmobomb/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "overwatch",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MmobombSearch = {
  results?: {
    id?: string;
    url?: string;
    genre?: string;
    image?: string;
    price?: number;
    title?: string;
    status?: unknown;
    summary?: string;
    currency?: string;
    platform?: string;
    developer?: string;
    platforms?: string[];
    publisher?: string;
    release_date?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "overwatch",
});

const response = await fetch(`https://api.piloterr.com/v2/mmobomb/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MmobombSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mmobomb/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "overwatch"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "9",
      "url": "https://www.mmobomb.com/world-of-warships",
      "genre": "Shooter",
      "image": "https://www.mmobomb.com/g/9/thumbnail.jpg",
      "price": 0,
      "title": "World of Warships",
      "status": null,
      "summary": "World of Warships is a free-to-play 3D naval action MMO (developed by the team that created World of Tanks) based on epic sea battles of …",
      "currency": "USD",
      "platform": "PC (Windows)",
      "developer": "Wargaming",
      "platforms": [
        "PC (Windows)"
      ],
      "publisher": "Wargaming",
      "release_date": "2015-07-02",
      "price_display": "Free"
    },
    {
      "id": "224",
      "url": "https://www.mmobomb.com/world-of-warplanes",
      "genre": "Shooter",
      "image": "https://www.mmobomb.com/g/224/thumbnail.jpg",
      "price": 0,
      "title": "World of Warplanes",
      "status": null,
      "summary": "World of Warplanes is the flight combat MMO action game set in the Golden Age of military aviation. The game continues the armored warfar…",
      "currency": "USD",
      "platform": "PC (Windows)",
      "developer": "Wargaming",
      "platforms": [
        "PC (Windows)"
      ],
      "publisher": "Wargaming",
      "release_date": "2013-11-12",
      "price_display": "Free"
    }
  ],
  "pagination": {
    "next": "https://www.mmobomb.com/api1/games?q=war&page=2",
    "page": 1,
    "per_page": 20,
    "total_pages": 2,
    "total_results": 29
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Up to 20 games whose title contains the name: id, title, url, price, price_display, currency, image, genre, platform, platforms, developer, publisher, release_d |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].genre` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].status` | null |  |
| `results[].summary` | string |  |
| `results[].currency` | string |  |
| `results[].platform` | string |  |
| `results[].developer` | string |  |
| `results[].platforms` | string[] |  |
| `results[].publisher` | string |  |
| `results[].release_date` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page (games on this page), total_results, total_pages and next, the URL of the following page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Game | Search |
|---|---|---|
| cURL (Bash) | [`game`](examples/curl/game.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`game`](examples/php/game.php) | [`search`](examples/php/search.php) |
| C# | [`game`](examples/csharp/Game.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`game`](examples/go/game.go) | [`search`](examples/go/search.go) |
| Java | [`game`](examples/java/GameExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`game`](examples/ruby/game.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`game`](examples/nodejs/game.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — MMOBomb plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mmobomb-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape MMOBomb?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/mmobomb/game` **100**, `/v2/mmobomb/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=mmobomb-scraper) for plans.

### What data does the MMOBomb API return?

Each endpoint returns structured JSON: **MMOBomb Game** — `id`, `url`, `genre`, `image`, `price`, `title`; **MMOBomb Search** — `results[]`, `results[].id`, `results[].url`, `results[].genre`, `results[].image`, `results[].price`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mmobomb-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mmobomb-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mmobomb-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mmobomb-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>MMOBomb is a trademark of its respective owner. This repository is not affiliated with or endorsed by MMOBomb. Examples are released under the MIT license.</sub>
