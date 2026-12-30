# Investing.com Scraper API

Scrape Investing.com with a JSON API. This repo has working Python examples for DataGuru's Investing.com scraper APIs: Investing.com Market Search and Investing.com Stock Details.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.0018 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## Investing.com APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [Investing.com Market Search](#investing-com-market-search) | Search Investing.com by company name or ticker and get matching stocks, ETFs, indices, funds, bonds, currencies, commodities and crypto with their symbol, exchange, country and page URL. | $0.0018 | [https://dataguru.cc/apis/investing-market-search/](https://dataguru.cc/apis/investing-market-search/) |
| [Investing.com Stock Details](#investing-com-stock-details) | Get a stock's quote from its Investing.com page, including price, change, volume, market cap, key ratios, company profile, earnings, analyst consensus, technical summary and dividends. | $0.0029 | [https://dataguru.cc/apis/investing-stock-details/](https://dataguru.cc/apis/investing-stock-details/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/investing-com-scraper-api.git
cd investing-com-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py investing-market-search
```

## Examples

Every example covers all 2 Investing.com APIs. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O investing-com.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### Investing.com Market Search

Search Investing.com by company name or ticker and get matching stocks, ETFs, indices, funds, bonds, currencies, commodities and crypto with their symbol, exchange, country and page URL.

- Endpoint: `POST https://api.dataguru.cc/api/v1/investing/markets/search`
- Price: $0.0018 per request ($1.80 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/investing-market-search/
- Documentation: https://dataguru.cc/documentation/investing-market-search/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | integer | no | Maximum number of results to return (1-100). Default: `20`. |
| `query` | string | yes | Company name, keyword or ticker, e.g. "apple" or "TSLA". |

**Response fields:** `query`, `total_results`, `returned_results`, `results`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/investing/markets/search" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "apple"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "query": "apple",
  "total_results": 93,
  "returned_results": 20,
  "results": [
    {
      "id": "6408",
      "name": "Apple Inc",
      "symbol": "AAPL",
      "asset_type": "equities",
      "type_label": "Stock - NASDAQ",
      "exchange": "NASDAQ",
      "country": "USA",
      "url": "https://www.investing.com/equities/apple-computer-inc"
    },
    {
      "id": "959642",
      "name": "Apple Hospitality REIT Inc",
      "symbol": "APLE",
      "asset_type": "equities",
      "type_label": "Stock - NYSE",
      "exchange": "NYSE",
      "country": "USA",
      "url": "https://www.investing.com/equities/apple-hospitality-reit-inc"
    },
    {
      "id": "1210734",
      "name": "T-Rex 2X Long Apple Daily Target ETF",
      "symbol": "AAPX",
      "asset_type": "etf",
      "type_label": "ETF - NYSE",
      "exchange": "NYSE",
      "country": "USA",
      "url": "https://www.investing.com/etfs/aapx"
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "Investing.com Market Search",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### Investing.com Stock Details

Get a stock's quote from its Investing.com page, including price, change, volume, market cap, key ratios, company profile, earnings, analyst consensus, technical summary and dividends.

- Endpoint: `POST https://api.dataguru.cc/api/v1/investing/stocks/details`
- Price: $0.0029 per successful request ($2.90 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/investing-stock-details/
- Documentation: https://dataguru.cc/documentation/investing-stock-details/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `stock_url` | string | yes | Full Investing.com stock URL (e.g. https://www.investing.com/equities/apple-computer-inc). |

**Response fields:** `url`, `id`, `name`, `short_name`, `symbol`, `isin`, `exchange`, `exchange_full_name`, `country`, `currency`, `is_market_open`, `is_delayed`, `price`, `market_cap`, `price_change_percent`, `key_stats`, `profile`, `earnings`, `analyst_consensus`, `technical_summary`, `dividends`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/investing/stocks/details" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_url": "https://www.investing.com/equities/apple-computer-inc"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "url": "https://www.investing.com/equities/apple-computer-inc",
  "id": "6408",
  "name": "Apple Inc",
  "short_name": "Apple",
  "symbol": "AAPL",
  "isin": null,
  "exchange": "NASDAQ",
  "exchange_full_name": "Nasdaq Stock Exchange",
  "country": "United States",
  "currency": "USD",
  "is_market_open": true,
  "is_delayed": false,
  "price": {
    "last": 332.18,
    "change": -0.49,
    "change_percent": -0.15,
    "previous_close": 332.67,
    "open": 332.42,
    "day_high": 332.92,
    "day_low": 330.38,
    "fifty_two_week_high": 360.83,
    "fifty_two_week_low": 243.42,
    "bid": null,
    "ask": null,
    "volume": 1927737,
    "average_volume": 42513918,
    "last_update": "2026-12-15T14:35:39Z",
    "extended_hours": null
  },
  "market_cap": 4817273011180.0,
  "price_change_percent": {
    "1d": -0.15,
    "1w": -6.2957,
    "1m": -6.8796,
    "3m": 0.1268,
    "6m": 11.9223,
    "ytd": 22.0334,
    "1y": 21.0317,
    "3y": 67.9202,
    "5y": 85.0307
  },
  "key_stats": {
    "Prev. Close": "332.67",
    "Open": "332.42",
    "Day's Range": "330.38 - 332.92",
    "52 wk Range": "243.42 - 360.83",
    "Volume": "1.81M",
    "Average Vol. (3m)": "42.72M",
    "1-Year Change": "21.8%",
    "Book Value / Share": "7.68",
    "Market Cap": "4.82T",
    "Shares Outstanding": "14.53B",
    "Revenue": "478.83B",
    "Net Income": "132.18B",
    "EPS": "9.01",
    "Next Earnings Date": "Feb 04, 2027",
    "Dividend (Yield)": "1.08 (0.3%)",
    "Relative Strength Index (14d)": "37.54",
    "P/E Ratio": "36.9x",
    "Return on Assets": "34.6%",
    "Return on Equity": "142.3%",
    "Gross Profit Margin": "48.8%",
    "Price/Book": "43.1x",
    "EBITDA": "171.49B",
    "EV/EBITDA": "27.9x",
    "Beta": "1.07"
  },
  "profile": {
    "sector": "Technology",
    "industry": "Computers, Phones & Household Electronics",
    "employees": 167000,
    "equity_type": "ORD",
    "description": "Apple Inc. designs, manufactures, and markets smartphones, personal computers, tablets, wearables, and accessories. The company offers iPhone, a line of smartphones; Mac, a line of personal computers; iPad, a line of multi-purpose tablets; and wearables, home, and accessories, including Apple Watch, AirPods, Beats products, Apple Vision Pro, Apple TV 4K, HomePod, and Apple HomeView, as well as…",
    "address": "One Apple Park Way MS 927-4GC, Cupertino, 95014, United States",
    "phone": "+1 555-0100",
    "website": "https://www.apple.com",
    "executives": [
      {
        "name": "Timothy Donald Cook",
        "title": "Executive Chairman of the Board",
        "age": 66,
        "since": 2026
      },
      {
        "name": "John Ternus",
        "title": "CEO & Director",
        "age": 50,
        "since": 2026
      }
    ]
  },
  "earnings": {
    "latest_release": {
      "date": "2026-11-02",
      "date_type": "official",
      "fiscal_year": 2026,
      "fiscal_quarter": 4,
      "eps_actual": 2.1,
      "eps_forecast": 1.99,
      "eps_surprise_percent": 5.53,
      "revenue_actual": 114480000000.0,
      "revenue_forecast": 113380000000.0,
      "revenue_surprise_percent": 0.97
    },
    "next_release": {
      "date": "2027-02-04",
      "date_type": "tentative",
      "fiscal_year": 2026,
      "fiscal_quarter": null,
      "eps_actual": null,
      "eps_forecast": 2.9,
      "eps_surprise_percent": null,
      "revenue_actual": null,
      "revenue_forecast": 156170000000.0,
      "revenue_surprise_percent": null
    }
  },
  "analyst_consensus": {
    "recommendation": "buy",
    "target_price_mean": 350.33,
    "target_price_high": 425.0,
    "target_price_low": 250.0,
    "upside_percent": 5.31,
    "analysts": 44,
    "buy": 26,
    "hold": 12,
    "sell": 6,
    "last_rating_date": "2026-12-14"
  },
  "technical_summary": [
    {
      "interval": "30 Minutes",
      "summary": "Strong Sell",
      "moving_averages": "Strong Sell",
      "moving_averages_buy": 0,
      "moving_averages_sell": 12,
      "indicators": "Strong Sell",
      "indicators_buy": 0,
      "indicators_sell": 9,
      "as_of": "2026-12-15T14:34:47.697Z"
    },
    {
      "interval": "Hourly",
      "summary": "Strong Sell",
      "moving_averages": "Strong Sell",
      "moving_averages_buy": 0,
      "moving_averages_sell": 12,
      "indicators": "Strong Sell",
      "indicators_buy": 0,
      "indicators_sell": 8,
      "as_of": "2026-12-15T14:34:47.697Z"
    },
    {
      "interval": "5 Hours",
      "summary": "Strong Sell",
      "moving_averages": "Strong Sell",
      "moving_averages_buy": 0,
      "moving_averages_sell": 12,
      "indicators": "Strong Sell",
      "indicators_buy": 0,
      "indicators_sell": 7,
      "as_of": "2026-12-15T14:34:47.697Z"
    }
  ],
  "dividends": [
    {
      "ex_date": "2026-11-12",
      "amount": 0.27,
      "type": "Quarterly",
      "payment_date": "2026-11-16",
      "yield_percent": 0.3037
    },
    {
      "ex_date": "2026-08-10",
      "amount": 0.27,
      "type": "Quarterly",
      "payment_date": "2026-08-13",
      "yield_percent": 0.3447
    },
    {
      "ex_date": "2026-05-11",
      "amount": 0.27,
      "type": "Quarterly",
      "payment_date": "2026-05-14",
      "yield_percent": 0.3682
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "Investing.com Stock Details",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [CA State Bar](https://github.com/dataguru-cc/california-state-bar-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Direct Macro](https://github.com/dataguru-cc/direct-macro-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [GitHub](https://github.com/dataguru-cc/github-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [PubMed](https://github.com/dataguru-cc/pubmed-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [SHEIN](https://github.com/dataguru-cc/shein-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Taobao](https://github.com/dataguru-cc/taobao-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TikTok](https://github.com/dataguru-cc/tiktok-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [TrustRadius](https://github.com/dataguru-cc/trustradius-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [USPTO](https://github.com/dataguru-cc/uspto-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Walmart](https://github.com/dataguru-cc/walmart-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [WIPO](https://github.com/dataguru-cc/wipo-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [Yelp](https://github.com/dataguru-cc/yelp-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
