# Feefo Reviews Scraper: Python & JavaScript examples

Download the reviews of any company or product on Feefo as JSON, CSV or Excel, with separate ratings for the service and for each product bought.

These examples use the [Feefo Reviews Scraper](https://apify.com/knagymate/feefo-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Feefo.

## What you get

- Service rating and product ratings (1-5) in the same record, because one Feefo review can cover both
- Review title and text, purchase date, review date and helpful votes
- The merchant's public replies with their date
- Merchant summary in every row: average service rating, number of reviews and how many have 1, 2, 3, 4 or 5 stars
- Filter by star rating, service or product reviews, and reviews with photos, or stop at a cutoff date for scheduled runs

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Online shops and brands:** see which products get low ratings and what buyers write about them
- **Travel companies:** compare your service and tour ratings with other operators on Feefo
- **Customer service teams:** collect new 1 and 2 star reviews and check which ones have a reply
- **NLP and sentiment research:** review texts from verified purchases with star ratings as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.feefo.com/en-GB/reviews/wellbeing-escapes"
        }
    ],
    "maxReviewsPerMerchant": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/feefo-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("reviewDate"), item.get("ratings"), item.get("reviewText"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.feefo.com/en-GB/reviews/wellbeing-escapes"
    }
  ],
  maxReviewsPerMerchant: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/feefo-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.reviewDate, item.ratings, item.reviewText);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.10 |
| 1,000 reviews | $5.00 | $2.00 |
| 10,000 reviews | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/feefo-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Only reviews written on or after the cutoff date. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/feefo-reviews-scraper) |
| Find complaints | Only reviews with a 1 or 2 star service rating, together with the merchant's replies. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/feefo-reviews-scraper) |
| Reviews of one product | A product page link returns only the reviews of that product, here one Hoseasons holiday location. Keep the `?sku=` part of the link. | [one-product.json](examples/one-product.json) | [Run it](https://apify.com/knagymate/feefo-reviews-scraper) |
| Product reviews of a brand | The newest product reviews of a vacuum cleaner brand, without service reviews. Group them by `products[].productName`. | [product-reviews-of-a-brand.json](examples/product-reviews-of-a-brand.json) | [Run it](https://apify.com/knagymate/feefo-reviews-scraper) |
| Reviews with customer photos | Reviews that Feefo lists as having customer photos or videos. The links are in `media` and `products[].media`. | [reviews-with-photos.json](examples/reviews-with-photos.json) | [Run it](https://apify.com/knagymate/feefo-reviews-scraper) |
| Compare two companies | Two UK tour operators in one run, 25 newest reviews each. Group the results by `merchantSummary.merchantName`. | [compare-companies.json](examples/compare-companies.json) | [Run it](https://apify.com/knagymate/feefo-reviews-scraper) |

## FAQ

**Which links work?** Merchant review pages such as `https://www.feefo.com/en-GB/reviews/wellbeing-escapes`, with or without the `en-GB` part, and product review pages that have `?sku=` in the link. Company names or search words alone don't work.

**What are the limits?** `maxReviewsPerMerchant` is the number of reviews per link; it is 100 by default. Several links can go into one run.

**Why do I get only a summary row?** No review matched your filters. Some brands have product reviews only; set `reviewType` to `PRODUCT` for them (the average rating in their merchant summary is then 0). To get no row at all in this case, set `alwaysReturnSummary` to `false`.

**Does the cutoff date catch every new review?** Not always. The run stops at the first review older than `cutoffDate`, and Feefo's newest-first order is not strictly by review date, so some reviews can be missed. If you need all of them, leave `cutoffDate` empty, set `maxReviewsPerMerchant` high enough and filter by `reviewDate` yourself.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Feefo and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [TUI Reviews Scraper](https://apify.com/knagymate/tui-reviews-scraper): hotel reviews from TUI, with category ratings, traveler type and recommendation rate.
- [Loveholidays Reviews Scraper](https://apify.com/knagymate/loveholidays-reviews-scraper): hotel reviews from all 10 loveholidays markets, including the UK, Ireland and Germany.
- [Landal GreenParks Reviews Scraper](https://apify.com/knagymate/landal-reviews-scraper): holiday park reviews from Landal GreenParks, with star ratings and sub-ratings.
- [TripAdvisor Reviews Scraper](https://apify.com/knagymate/tripadvisor-reviews-scraper): hotel, restaurant and attraction reviews from TripAdvisor, with exact timestamps and owner replies.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
