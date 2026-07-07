[Auction Properties List With Email](https://apify.com/kawsar/auction-properties-list-with-email?fpr=data)

# Real Estate Auction Properties List: Find Distressed Deals and Flips Instantly

Access an up-to-date, hyper-targeted **auction properties list** with minimal effort. This powerful Apify Actor is built for aggressive real estate investors, cash buyers, hedge funds, and house flippers who need immediate access to distressed assets, county court liquidations, tax lien homes, and bank-owned (REO) auction inventory.

In today's highly competitive housing market, standard retail deals on the MLS are heavily saturated with retail homebuyers. Real estate auctions consistently represent the highest-margin, highest-ROI acquisitions available. Stop wasting time manually checking individual county sheriffs' portals or aggressively clicking through fragmented consumer search maps. Our ultra-fast pipeline bridges directly into the backend inventory databases, pulling active properties flagged for auction down into structured JSON, XML, CSV, or Excel formats.

## Why Real Estate Auctions?

- **Extreme Discounts**: Bank foreclosures, strategic liquidations, and motivated short sellers offload equity immediately at auction, leaving tens of thousands of dollars in margins for the final winning cash buyer.
- **Off-Market Scaling**: Build your next large-scale marketing campaign! Export hundreds of local auction properties instantly and funnel them directly into your real estate CRM or direct mail marketing pipeline.
- **No Agent Drama**: You represent yourself as cash. Find the deal, run the cash-on-cash ROI calculations, and bypass traditional bidding wars with direct bids.
- **Wholesaling Goldmines**: Many properties flagged for an "Upcoming Auction" are technically still owned by a severely motivated seller. Contact their representation immediately to negotiate a preemptive wholesale equity contract before the gavel even drops!

## Target Personas & Core Use Cases

- **House Flippers & Cash Buyers**: Instantly zero in on distressed assets slated for county auction. Calculate rehab costs using precise bed/bath/sqft data and acquire premium under-market flips.
- **Real Estate Wholesalers**: Export massive, multi-state auction property lists to build targeted direct-mail outreach campaigns targeting stressed equity owners.
- **Hedge Funds & Portfolio Acquisitions**: Automate daily scheduled runs across entire state boundaries (such as all active auctions in Florida or Texas) to feed your algorithmic acquisitions machine.
- **Top-Tier Real Estate Brokers**: Track impending real estate liquidations in premium ZIP codes to secure off-market back-end deals for VIP clientele.

## Input Parameters

The scraper offers extreme geographic flexibility, allowing you to narrow down to a block or expand across the entire state.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `postal_code` | string | — | US ZIP code. The most precise analytical location filter. Use this for strict neighborhood targeting. |
| `state_code` | string | `FL` | 2-letter US state code. Example: `FL` for Florida, or `TX`. |
| `city` | string | — | City name. Highly effective when combined with a state_code. |
| `propertyType` | array | — | Narrow by classification. Supported inputs: `single_family`, `condo_townhome`, `multi_family`, `mobile`, `land`, `farm`. |
| `beds_min` / `beds_max` | integer | — | Filter target properties based strictly on bedroom count constraints. |
| `list_price_min` / `max` | integer | — | Target specific appraisal brackets in USD to align with your hard cash reserves. |
| `maxItems` | integer | `5000` | The volume cap on properties to extract per run to control scraping costs. |
| `proxyConfiguration` | object | US Datacenter | Proxy routing to prevent bot protection blocks out of the box. Essential for stability. |

## Example Execution Payload

This exact JSON payload executes a clean auction search across the State of Florida, zeroing tightly in on single-family homes, and caching up to 1,000 properties rapidly.

```
{
    "state_code": "FL",
    "propertyType": ["single_family"],
    "maxItems": 1000,
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyCountry": "US"
    }
}
```

## Output Fields Explained

Unlike complex and nested raw API data, this Actor intelligently flattens the property data. This immediately exposes the precise coordinates, analytical property metrics, and vital representation contact details without requiring any secondary scripting from your development team!

| Extracted Field | Schema Type | Output Description |
| --- | --- | --- |
| `property_id` | string | Permanent tracking ID for avoiding duplicates in your CRM |
| `list_price` | integer | The baseline or starting auction bid price in USD |
| `is_auction` | boolean | Verified metadata tag (Always guarantees `true` for this extractor) |
| `type` / `sub_type` | string | Broad and local property classifications (single_family, condo, etc.) |
| `beds` / `baths_consolidated` | integer | Precise bed and bath counts for ARV (After Repair Value) profiling |
| `sqft` / `lot_sqft` | integer | Property footprint interior and exterior dimension metrics |
| `year_built` | integer | The construction year indicating age and structural framing standards |
| `address_line` / `city` / `state` | string | The complete normalized street addressing block |
| `latitude` / `longitude` | number | Exact GPS coordinates. Perfect for importing directly to MapBox or analytical spatial overlays |
| `primary_photo_url` | string | Direct HQ CDN link to the featured display image |
| `advertiser_1_name` | string | Explicit name of the primary trustee or real estate listing agent overseeing the liquidation |
| `advertiser_1_email` | string | Direct representation contact email where available |
| `advertiser_1_phones` | array | Telephonic numbers corresponding directly to the representation office |

## Automation and Scheduling

**Run Daily Deals Automatically!**
The true power of this Apify actor unlocks when you schedule it. By setting up an Apify generic webhook or utilizing the Zapier integration, you can command this actor to scrape your specific county at 7:00 AM every single morning. When a new property unexpectedly enters the auction registry overnight, the actor can immediately push a Slack alert or email notifying you before your competitors finish their morning coffee!

### Dominate your local market. Start building your definitive real estate auction properties list today!