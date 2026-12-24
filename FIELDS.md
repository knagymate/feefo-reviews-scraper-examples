# Output fields of the Feefo Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `recordType` | string | review = one customer review, summary = merchant summary only (no reviews matched) | `review` |
| `reviewId` | string | Feefo review (sale) ID | **personal** |
| `reviewUrl` | string | Permalink of the review on Feefo | **personal** |
| `reviewDate` | string | Date the review was submitted (ISO 8601) | `2026-12-23T19:32:10.776000Z` |
| `lastUpdatedDate` | string | Date of the latest change to the review (ISO 8601) | `2026-12-23T19:32:57.469000Z` |
| `purchaseDate` | string | Date of the purchase or booking the review is about | `2026-12-21` |
| `reviewerName` | string | Display name of the reviewer | **personal** |
| `reviewerRegion` | string | Reviewer's country / region code (e.g. GBR) | **personal** |
| `reviewTitle` | string | Review headline | `Festive Rhine Cruise` |
| `reviewText` | string | Service review text (or the first product review if there is no service review) | `Was excellent and staff were attentive` |
| `verificationState` | string | Feefo verification state, e.g. feefoVerified | `feefoVerified` |
| `helpfulVotes` | integer | Number of 'helpful' votes | `0` |
| `ratings` | object | Star ratings on a 1-5 scale |  |
| `ratings.overall` | number | Service rating, or the average product rating if there is no service rating | `5` |
| `ratings.service` | number | Service (merchant) rating | `5` |
| `ratings.product` | number | Average rating of the reviewed products | `5` |
| `serviceSubRatings` | object | Merchant-specific service sub-ratings, e.g. {"Delivery": 5} |  |
| `media` | array | Customer photos and videos attached to the review |  |
| `media[].mediaType` | string | IMAGE or VIDEO |  |
| `media[].url` | string | Full-size image or video player URL | **personal** |
| `media[].thumbnailUrl` | string | Thumbnail URL | **personal** |
| `media[].caption` | string | Caption supplied by the customer | **personal** |
| `merchantReplies` | array | Public replies posted by the merchant |  |
| `merchantReplies[].author` | string | Name of the merchant employee who replied | **personal** |
| `merchantReplies[].replyDate` | string | Reply date (ISO 8601) | `2026-12-23T10:03:20.812000Z` |
| `merchantReplies[].replyText` | string | Reply text | **personal** |
| `products` | array | Product reviews left in the same review |  |
| `products[].productName` | string | Product name | `Enchanting Rhine and Yuletide Markets River Cruise` |
| `products[].productSku` | string | Product SKU | `RCX` |
| `products[].productUrl` | string | Product page on the merchant's website | `https://www.rivieratravel.co.uk/river-cruises/enchanting-rhi…` |
| `products[].productReviewsUrl` | string | Product review page on Feefo | `https://www.feefo.com/reviews/riviera-travel/products/enchan…` |
| `products[].productReviewId` | string | Feefo product review ID | **personal** |
| `products[].rating` | number | Product rating (1-5) | `5` |
| `products[].reviewText` | string | Product review text | `Riviera Staff and Crew go above and beyond what is expected…` |
| `products[].reviewDate` | string | Product review date (ISO 8601) | `2026-12-23T19:32:10.776000Z` |
| `products[].helpfulVotes` | integer | Helpful votes | `0` |
| `products[].subRatings` | object | Product sub-ratings, e.g. {"Accommodation": 5} |  |
| `products[].media` | array | Customer photos and videos attached to the review |  |
| `products[].media[].mediaType` | string | IMAGE or VIDEO | `IMAGE` |
| `products[].media[].url` | string | Full-size image or video player URL | **personal** |
| `products[].media[].thumbnailUrl` | string | Thumbnail URL | **personal** |
| `products[].media[].caption` | string | Caption supplied by the customer | **personal** |
| `products[].merchantReplies` | array | Public replies posted by the merchant |  |
| `products[].merchantReplies[].author` | string | Name of the merchant employee who replied | **personal** |
| `products[].merchantReplies[].replyDate` | string | Reply date (ISO 8601) | `2026-12-23T10:03:21.636000Z` |
| `products[].merchantReplies[].replyText` | string | Reply text | **personal** |
| `merchantSummary` | object | Merchant details and aggregated ratings |  |
| `merchantSummary.merchantId` | string | Feefo merchant identifier (URL slug) | `riviera-travel` |
| `merchantSummary.merchantName` | string | Merchant name | `Riviera Travel` |
| `merchantSummary.startUrl` | string | Input URL | `https://www.feefo.com/en-GB/reviews/riviera-travel` |
| `merchantSummary.actualUrl` | string | Canonical Feefo review page URL | `https://www.feefo.com/en-GB/reviews/riviera-travel` |
| `merchantSummary.websiteUrl` | string | Merchant's own website | `https://www.rivieratravel.co.uk` |
| `merchantSummary.logoUrl` | string | Merchant logo URL | `https://www.feefo.com/api/merchant-image/riviera-travel-logo…` |
| `merchantSummary.telephone` | string | Merchant phone number | **personal** |
| `merchantSummary.streetAddress` | string | Street address | `New Manor, 328 Wetmore Road` |
| `merchantSummary.city` | string | City | `Burton-on-Trent` |
| `merchantSummary.region` | string | Region / county | `Surrey` |
| `merchantSummary.postalCode` | string | Postal code | `DE14 1SP` |
| `merchantSummary.countryCode` | string | ISO country code | `GB` |
| `merchantSummary.productSku` | string | Product SKU when a product review page was scraped |  |
| `merchantSummary.numberOfReviews` | integer | Total reviews of the merchant (or product) on Feefo | `60480` |
| `merchantSummary.matchingReviews` | integer | Reviews matching the selected filters | `60480` |
| `merchantSummary.averageRating` | number | Average merchant rating (1-5) | `4.8` |
| `merchantSummary.serviceRatingDistribution` | object | Service rating distribution (all time) |  |
| `merchantSummary.serviceRatingDistribution.count` | integer | Number of ratings | `62313` |
| `merchantSummary.serviceRatingDistribution.oneStar` | integer | 1-star ratings | `1664` |
| `merchantSummary.serviceRatingDistribution.twoStars` | integer | 2-star ratings | `211` |
| `merchantSummary.serviceRatingDistribution.threeStars` | integer | 3-star ratings | `830` |
| `merchantSummary.serviceRatingDistribution.fourStars` | integer | 4-star ratings | `3936` |
| `merchantSummary.serviceRatingDistribution.fiveStars` | integer | 5-star ratings | `55672` |
| `merchantSummary.productRatingDistribution` | object | Product rating distribution (all time) |  |
| `merchantSummary.productRatingDistribution.count` | integer | Number of ratings | `64574` |
| `merchantSummary.productRatingDistribution.oneStar` | integer | 1-star ratings | `207` |
| `merchantSummary.productRatingDistribution.twoStars` | integer | 2-star ratings | `515` |
| `merchantSummary.productRatingDistribution.threeStars` | integer | 3-star ratings | `2422` |
| `merchantSummary.productRatingDistribution.fourStars` | integer | 4-star ratings | `18037` |
| `merchantSummary.productRatingDistribution.fiveStars` | integer | 5-star ratings | `43393` |
