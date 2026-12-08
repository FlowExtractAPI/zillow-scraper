**[Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63)** collects **Zillow property listings — for sale, for rent or recently sold — anywhere in the United States**. Type a location and get every matching listing as structured data: **price and price changes, address and coordinates, beds, baths, size, Zestimate and rent estimate, tax-assessed value, days on market, the listing agent and brokerage, and every photo on the listing**.

Perfect for **agents and brokerages**, **investors and analysts** and **proptech teams** who need complete regional listing data, not a capped sample.

## What does Zillow Scraper do?

| | |
|---|---|
| 🔎 **No URL wrangling** | Enter `Austin, TX` or `78704` — or paste a Zillow search URL if you prefer. |
| 🗺️ **Large areas are handled** | Zillow serves only so many listings per search. Big areas are split into smaller ones automatically, so a whole city or county comes back complete instead of capped. |
| 📸 **The full photo gallery** | Around **30 photos per listing** on average, at full size — not one thumbnail. |
| 🎛️ **Filters built in** | Price, beds, baths, square feet, lot size, year built, HOA, property type, keywords, sort order. |
| 💸 **Pay for what you keep** | No charge for empty pages, duplicates, or out-of-area rows the Actor filters out. |
| ♻️ **Resumes itself** | An interrupted run continues where it stopped instead of re-collecting — and re-charging for — what you already have. |
| 📐 **Output that matches its docs** | Every field listed below is a field the Actor emits, checked automatically before release. |

### What data can you extract from Zillow?

| Category | Fields |
|---|---|
| Identity | `zpid`, `propertyId`, `palsId`, `detailUrl` |
| Status | `statusType`, `statusText`, `homeStatus`, `marketingStatus`, `listingCategory`, `listingSubTypes`, `isRelaxedResult` |
| Address & location | `address`, `streetAddress`, `city`, `state`, `zipcode`, `latitude`, `longitude` |
| Price | `price`, `priceText`, `priceChange`, `priceReduction`, `datePriceChanged`, `currency` |
| Valuation | `zestimate`, `rentZestimate`, `taxAssessedValue` |
| Property | `homeType`, `bedrooms`, `bathrooms`, `livingArea`, `lotAreaValue`, `lotAreaUnit`, `daysOnZillow` |
| Listing agent | `brokerName`, `agentName`, `agentPhotoUrl` |
| Media | `mainImage`, `photos`, `photoCount`, `has3DModel`, `hasVideo` |

### Why use Zillow Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **network routing** without managing infrastructure — there is no proxy setting to configure.

## How to scrape Zillow

1. Open [Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63) in Apify Console.
2. Type a city, ZIP code, county or neighbourhood into **Location** (add more under **Locations**).
3. Pick **Listing type** — `buy`, `rent` or `sold`.
4. Add any filters you need and set **Max results** (start small: `100`).
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Zillow?

A small run fee when the Actor starts, then a per-property charge for each listing saved:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Property scraped | $0.002 | $0.0016 | $0.0013 | $0.001 |
| Actor start (per run) | $0.005 | $0.005 | $0.005 | $0.005 |

- **1,000 listings** cost about **$2** on the FREE plan price and **$1** on GOLD (+ the run fee); on BRONZE the total is $1.605.
- Nothing is charged for pages that return nothing, for duplicates, or for out-of-area rows.
- Set `maxResults`, or a maximum spend on the run: the Actor subtracts the run fee and then collects only what your limit covers, stopping at a planned number.
- The "Property Listing" event text on the Pricing tab still says there is no per-run start fee. That sentence is outdated and Apify does not let us edit it; the $0.005 Actor start fee in the table above applies to every run.

## Input and output examples

### Input

Everything for sale in one city:

```json
{
  "location": "Austin, TX",
  "listingType": "buy",
  "maxResults": 500
}
```

Rentals under $2,500 with at least 2 bedrooms:

```json
{
  "location": "78704",
  "listingType": "rent",
  "maxPrice": 2500,
  "minBeds": 2,
  "maxResults": 200
}
```

Recently sold houses across several ZIP codes:

```json
{
  "locations": ["78701", "78702", "78703"],
  "listingType": "sold",
  "homeTypes": ["houses"],
  "maxResults": 300
}
```

A search you already built on Zillow:

```json
{
  "startUrls": [
    { "url": "https://www.zillow.com/austin-tx/?searchQueryState=..." }
  ],
  "maxResults": 1000
}
```

| Field | Type | Description |
|---|---|---|
| `location` | string | A city, ZIP code, county or neighbourhood — `"Austin, TX"`, `"78704"`, `"Travis County, TX"` |
| `listingType` | string | `buy` (for sale), `rent` or `sold`. Default `buy` |
| `locations` | array | More places to search in the same run, same filters applied to each |
| `maxResults` | integer | Cap per location or URL. Default `100`; `0` means no limit. Also your cost ceiling |
| `startUrls` | array | Zillow search URLs copied from your browser; every Zillow filter carries over. Can be combined with locations |
| `extractionMethod` | string | `SUBDIVIDE` (default) splits areas too large for one search; `PAGINATION` runs one search and stops at Zillow's limit — faster for small areas |

### Filters — all optional

- **Size and price** — `minPrice`, `maxPrice`, `minBeds`, `maxBeds`, `minBaths`, `maxBaths`, `minSqft`, `maxSqft`, `minLotSize`, `maxLotSize`, `minYearBuilt`, `maxYearBuilt`, `maxHoaFee`
- **Property** — `homeTypes`, `hasPool`, `hasAirConditioning`, `isWaterfront`, `singleStory`, `hasGarage`, `minParkingSpots`, `has3dTour`
- **Listing** — `keywords`, `sortBy`, `listedWithin`, `openHousesOnly`, `includePending`, and the for-sale toggles `foreclosure`, `auction`, `agentListed`, `ownerPosted`, `newConstruction`

Leave anything blank to skip it. The for-sale toggles, `minParkingSpots` and `includePending` apply to for-sale searches, not rentals. Every filter is checked against live results before release.

### Output

One record per property. Every field appears on every record; a field with no value is `null` rather than missing.

```json
{
  "zpid": "97557004",
  "detailUrl": "https://www.zillow.com/homedetails/27006-Rocky-Rim-San-Antonio-TX-78266/97557004_zpid/",
  "statusType": "FOR_SALE",
  "statusText": "House for sale",
  "address": "27006 Rocky Rim, San Antonio, TX 78266",
  "city": "San Antonio",
  "state": "TX",
  "zipcode": "78266",
  "latitude": 29.703697,
  "longitude": -98.29464,
  "price": 1175000,
  "priceText": "$1,175,000",
  "priceChange": -25000,
  "priceReduction": "$25,000 (Apr 3)",
  "zestimate": 1183300,
  "rentZestimate": 5017,
  "taxAssessedValue": 1175610,
  "homeType": "SINGLE_FAMILY",
  "bedrooms": 4,
  "bathrooms": 5,
  "livingArea": 3672,
  "lotAreaValue": 1.09,
  "lotAreaUnit": "acres",
  "daysOnZillow": 46,
  "brokerName": "Keller Williams Heritage",
  "agentName": "Marcus Soliz TREC #786473",
  "photoCount": 42,
  "photos": ["https://photos.zillowstatic.com/fp/…-p_e.jpg", "…"]
}
```

### Field reference

| Field | Type | Description |
|---|---|---|
| `zpid` | string | Zillow property id — the stable unique identifier for a listing |
| `propertyId` | string | Internal listing id for this search result |
| `palsId` | string | Zillow internal listing id |
| `detailUrl` | string | Absolute URL of the property page on Zillow |
| `statusType` | string | Listing status (FOR_SALE, FOR_RENT, RECENTLY_SOLD, …) |
| `statusText` | string | Human-readable status, e.g. "Active" or "House for rent" |
| `homeStatus` | string | Detailed status code, e.g. FOR_SALE, PENDING, SOLD |
| `homeStatusForHDP` | string | Status as shown on the property page |
| `rawHomeStatusCd` | string | Raw status code from the listing feed |
| `marketingStatus` | string | Simplified marketing status, e.g. "For Sale by Agent" |
| `listingCategory` | string | Broad category, e.g. ForSale or ForRent |
| `listingCategoryText` | string | Readable category, e.g. "For Sale (Broker)" |
| `listingSubTypes` | array | Listing sub-types, e.g. ["FSBA"] for sale-by-agent |
| `isRelaxedResult` | boolean | True when Zillow returned this as a nearby match rather than a direct hit |
| `address` | string | Full address as one string |
| `streetAddress` | string | Street line only |
| `city` | string | City |
| `state` | string | Two-letter state code |
| `zipcode` | string | ZIP code |
| `isUndisclosedAddress` | boolean | True when the exact address is withheld |
| `latitude` / `longitude` | number | Coordinates |
| `price` | number | Sale price, or monthly rent for rentals |
| `priceText` | string | Price exactly as displayed, e.g. "$1,175,000" or "$1,895/mo" |
| `priceForHDP` | number | Price used on the property page |
| `priceChange` | number | Change since the last price update, negative for a cut |
| `priceReduction` | string | Readable price-cut summary, e.g. "$25,000 (Apr 3)" |
| `datePriceChanged` | string | ISO timestamp of the last price change |
| `currency` / `country` | string | Currency and country codes |
| `shouldShowRequestOnPrice` | boolean | True when the listing hides its price behind a request |
| `shouldShowZestimateAsPrice` | boolean | True when the estimate stands in for a list price |
| `zestimate` | number | Zillow's estimated market value |
| `rentZestimate` | number | Zillow's estimated monthly rent |
| `taxAssessedValue` | number | Tax-assessed value |
| `homeType` | string | SINGLE_FAMILY, CONDO, TOWNHOUSE, APARTMENT, … |
| `bedrooms` / `bathrooms` | number | Bedrooms and bathrooms |
| `livingArea` | number | Interior area in square feet |
| `lotAreaValue` / `lotAreaUnit` | number / string | Lot size and its unit (sqft or acres) |
| `daysOnZillow` | number | Days listed on Zillow (-1 when unknown) |
| `timeOnZillow` | number | Milliseconds listed on Zillow |
| `isZillowOwned`, `isFeatured`, `isShowcaseListing`, `isPremierBuilder`, `isNonOwnerOccupied`, `isPreforeclosureAuction`, `isUnmappable` | boolean | Listing flags |
| `has3DModel` / `hasVideo` | boolean | 3D home tour / video tour available |
| `brokerName` | string | Listing brokerage |
| `agentName` | string | Listing agent, usually with licence number |
| `agentPhotoUrl` | string | Listing agent photo URL |
| `mainImage` | string | Primary listing photo URL |
| `photos` | array | Every listing photo URL, full size |
| `photoCount` | number | Number of photos in `photos` |
| `hasImage` | boolean | True when the listing has at least one photo |
| `_source` | string | Always `zillow_scraper` |
| `source_url` | string | The search this record came from |
| `scrapedAt` | string | ISO timestamp of collection |
| `proxyMode` | string | Network route used for the request |
| `charged` | boolean | True when this result was billed; see `chargeSkipReason` when false |
| `chargeSkipReason` | string | Why a result was delivered without being billed. Absent on billed results |
| `_error` | string | Only on an explanatory row when a search could not run (e.g. a bad location); listing rows never carry it |

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |
| **[Crexi Scraper](https://apify.com/dz_omar/crexi-scraper?fpr=smcx63)** | Cap Rate, NOI, OM Status & Broker Emails |
| **[Keller Williams Scraper](https://apify.com/dz_omar/kw-scraper?fpr=smcx63)** | kw.com Sale, Rent & Sold Listings |
| **[Rent.com Scraper](https://apify.com/dz_omar/rent-com-scraper?fpr=smcx63)** | Floor Plans, Photos & Availability |
| **[Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63)** | Any Search URL, No Result Cap & France |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Are duplicates removed?

Yes, within a run. When a large area is split, neighbouring pieces overlap; the same listing is saved and billed once.

### Does `maxResults` apply to the whole run?

No — per location or URL. Three locations at 100 each is up to 300 listings. With `maxResults` set, `sortBy: "days"` gives the newest listings rather than an arbitrary slice.

### How are rentals priced?

Rentals put the monthly rent in `price`; `priceText` keeps the displayed form, e.g. `"$1,895/mo"`.

### Does it include property-page details like school ratings or tax history?

No. The Actor reads search results; fields shown only on an individual property page — full description, price-history table, school ratings, tax history — are not included.

### What happens with a bad location?

The run still succeeds, with one row explaining what went wrong (it carries `_error`), so a typo never costs you a failed run.

### What happens if a run is interrupted?

Restarting continues from where it stopped instead of re-collecting — and re-charging for — what you already have.

### Who uses it?

🧑‍💼 Agents and brokerages building listing lists, 📈 investors tracking price cuts, days on market and rent-to-value, 🏢 proptech teams feeding a CRM or valuation model, 🗺️ researchers assembling complete regional datasets, and 🤖 developers calling it from a workflow.

### Is it legal to scrape Zillow?

The Actor processes publicly available listing information. Comply with Zillow's terms and applicable data-protection laws when you store or use the data. This is not legal advice.

### Can I use Zillow Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — listing information visible to any visitor, no login, no cookies.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — nothing is retained beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Zillow is implied.

---

*Zillow Scraper — by FlowExtract API. Turn any website into structured data.*
