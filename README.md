# Tesco Product Scraper

Scrape Tesco product pages with SerpApi's Tesco Product API. Look up a product of Tesco's online shops in the United Kingdom, Ireland, and Hungary by its Tesco product ID, and get its GTIN, title, link, brand, images, rating, reviews, price, unit price, price before a discount, deposit return charge, offers with Clubcard prices and their first and last days, badges, and categories, whether it's unavailable, its highlights and description, and the product information Tesco shows: ingredients, allergens, nutrition table, guideline daily amounts, storage, origin, pack size, net contents, servings, recycling, dietary information, additives, warnings, preparation and usage, and other information. For Marketplace products, get the specifications, dimensions, energy class, seller, delivery options, return period, other sellers with their prices, and variants, and for products with reviews, the number of reviews per star rating and up to 10 of the newest reviews.

## How to scrape Tesco product pages

Get the details of a Tesco product with a simple GET request:

```text
https://serpapi.com/search?engine=tesco_product&product_id=322261843&api_key=SERPAPI_API_KEY
```

- `product_id` is the Tesco ID of the product, e.g., `322261843` for Nescafe Original Instant Coffee 190g: the number at the end of its link on Tesco, `https://www.tesco.com/shop/en-GB/products/322261843`. It's also the `product_id` of the products in the [Tesco Search API](https://serpapi.com/tesco-search-api?utm_source=github_tesco_product_scraper) results.
- `api_key` is your SerpApi API key. Replace `SERPAPI_API_KEY` with it.
- `tesco_domain` sets the Tesco online shop of the product, and with it the country, language, and currency of the results: `tesco.com` for the United Kingdom (default), `tesco.ie` for Ireland, or `bevasarlas.tesco.hu` for Hungary.
- `seller_id` gets the offer of another Marketplace seller of the product, by the `id` of a seller in `other_sellers`, e.g., `trn:tesco:seller:uuid:c7056237-9b9e-4eaa-a7d1-fb57f5608770` for Crampton and Moore, one of the sellers of the Samsung UE65U8020HKXXU 65" U8020H 4K HDR LED Smart TV, `326772281`.

`price` is the regular price, and Clubcard prices are in `offers`, e.g., Nescafe Original Instant Coffee 190g at £6.25, with the offer "£4.50 Clubcard Price" at £23.68/kg from 2026-11-24 to 2026-12-28.

Set `tesco_domain` to the shop that the product ID comes from: `254656543`, Tesco British Semi Skimmed Milk 2.272L, 4 Pints on tesco.com, returns no product with `tesco_domain=tesco.ie`.

[Register at SerpApi](https://serpapi.com?utm_source=github_tesco_product_scraper) to get your API key, and keep it private.

### Playground

Try the request live in the [SerpApi Playground](https://serpapi.com/playground?engine=tesco_product&product_id=322261843&utm_source=github_tesco_product_scraper).

[![Tesco Product API results in the SerpApi Playground](images/playground.png)](https://serpapi.com/playground?engine=tesco_product&product_id=322261843&utm_source=github_tesco_product_scraper)

## Code examples

The code examples read your API key from the `SERPAPI_API_KEY` environment variable:

```bash
export SERPAPI_API_KEY="SERPAPI_API_KEY"
```

Each example gets the Nescafe Original Instant Coffee 190g product and prints its title, price, and unit price, followed by the description, unit price, and last day of each offer.

### curl integration

Send the request with curl, which prints the full JSON response:

```bash
curl --get https://serpapi.com/search \
 --data-urlencode engine="tesco_product" \
 --data-urlencode product_id="322261843" \
 --data-urlencode api_key="$SERPAPI_API_KEY"
```

### JavaScript integration

Install the [SerpApi JavaScript library](https://github.com/serpapi/serpapi-javascript) and set your project to use ES modules:

```bash
npm install serpapi
npm pkg set type=module
```

Create an `index.js` file:

```javascript
import { getJson } from "serpapi";

const results = await getJson({
  engine: "tesco_product",
  api_key: process.env.SERPAPI_API_KEY,
  product_id: "322261843",
});

const product = results.product_results ?? {};
console.log(product.title, product.price ?? "", product.price_unit ?? "");
for (const offer of product.offers ?? []) {
  console.log(offer.description, offer.price_unit ?? "", "until", offer.end_date);
}
```

Run it with `node index.js`.

### Python integration

Install the [SerpApi Python library](https://github.com/serpapi/serpapi-python):

```bash
pip install serpapi
```

Create a `main.py` file:

```python
import os
import serpapi

client = serpapi.Client(api_key=os.getenv("SERPAPI_API_KEY"))
results = client.search({
    "engine": "tesco_product",
    "product_id": "322261843",
})

product = results.get("product_results", {})
print(product.get("title"), product.get("price"), product.get("price_unit"))
for offer in product.get("offers", []):
    print(offer["description"], offer.get("price_unit"), "until", offer["end_date"])
```

Run it with `python main.py`.

### Ruby integration

Install the [SerpApi Ruby library](https://github.com/serpapi/serpapi-ruby):

```bash
gem install serpapi
```

Create a `main.rb` file:

```ruby
require "serpapi"

client = SerpApi::Client.new(engine: "tesco_product", api_key: ENV.fetch("SERPAPI_API_KEY"))
results = client.search(product_id: "322261843")

product = results.fetch(:product_results, {})
puts "#{product[:title]} #{product[:price]} #{product[:price_unit]}"
product.fetch(:offers, []).each do |offer|
  puts "#{offer[:description]} #{offer[:price_unit]} until #{offer[:end_date]}"
end

client.close
```

Run it with `ruby main.rb`.

### PHP integration

Install the [SerpApi PHP library](https://github.com/serpapi/serpapi-php):

```bash
composer require serpapi/serpapi-php
```

Create an `index.php` file:

```php
<?php
require 'vendor/autoload.php';

use SerpApi\Client;

$client = new Client(getenv('SERPAPI_API_KEY'), 'tesco_product');
$results = $client->search([
  'product_id' => '322261843',
]);

$product = $results->product_results ?? null;
echo ($product->title ?? '') . ' ' . ($product->price ?? '') . ' ' . ($product->price_unit ?? '') . PHP_EOL;
foreach ($product->offers ?? [] as $offer) {
  echo $offer->description . ' ' . ($offer->price_unit ?? '') . ' until ' . $offer->end_date . PHP_EOL;
}
```

Run it with `php index.php`.

### Go integration

Create a Go module and install the [SerpApi Go library](https://github.com/serpapi/serpapi-golang):

```bash
go mod init example.com/tescoproduct
go get github.com/serpapi/serpapi-golang
```

Create a `main.go` file:

```go
package main

import (
	"fmt"
	"os"

	"github.com/serpapi/serpapi-golang"
)

func main() {
	setting := serpapi.NewSerpApiClientSetting(os.Getenv("SERPAPI_API_KEY"))
	setting.Engine = "tesco_product"
	client := serpapi.NewClient(setting)

	results, err := client.Search(map[string]string{
		"product_id": "322261843",
	})
	if err != nil {
		panic(err)
	}

	product, _ := results["product_results"].(map[string]interface{})
	price, _ := product["price"].(string)
	priceUnit, _ := product["price_unit"].(string)
	fmt.Println(product["title"], price, priceUnit)
	offers, _ := product["offers"].([]interface{})
	for _, item := range offers {
		offer := item.(map[string]interface{})
		offerPriceUnit, _ := offer["price_unit"].(string)
		fmt.Println(offer["description"], offerPriceUnit, "until", offer["end_date"])
	}
}
```

Run it with `go run .`.

### Rust integration

Create a Cargo project and add the [SerpApi Rust library](https://github.com/serpapi/serpapi-rust) and Tokio:

```bash
cargo new tescoproduct && cd tescoproduct
cargo add serpapi tokio --features tokio/full
```

Replace `src/main.rs` with:

```rust
use serpapi::serpapi::Client;
use std::collections::HashMap;
use std::env;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut default = HashMap::new();
    default.insert("api_key".to_string(), env::var("SERPAPI_API_KEY")?);
    default.insert("engine".to_string(), "tesco_product".to_string());
    let client = Client::new(default)?;

    let mut parameter = HashMap::new();
    parameter.insert("product_id".to_string(), "322261843".to_string());

    let results = client.search(parameter).await?;
    let product = &results["product_results"];
    println!(
        "{} {} {}",
        product["title"].as_str().unwrap_or_default(),
        product["price"].as_str().unwrap_or_default(),
        product["price_unit"].as_str().unwrap_or_default()
    );
    if let Some(offers) = product["offers"].as_array() {
        for offer in offers {
            println!(
                "{} {} until {}",
                offer["description"].as_str().unwrap_or_default(),
                offer["price_unit"].as_str().unwrap_or_default(),
                offer["end_date"].as_str().unwrap_or_default()
            );
        }
    }
    Ok(())
}
```

Run it with `cargo run`.

### Other programming languages

Official libraries are also available for [Java](https://github.com/serpapi/serpapi-java), [.NET](https://github.com/serpapi/serpapi-dotnet), [Swift](https://github.com/serpapi/serpapi-swift), and [C++](https://github.com/serpapi/serpapi-cpp). See [SerpApi integrations](https://serpapi.com/integrations?utm_source=github_tesco_product_scraper) for setup guides, or use a simple GET request from any programming language.

### Errors

Failed requests return an HTTP error status and a JSON body with an `error` message. The most common are `401` for an invalid API key, `400` for a missing or invalid parameter, such as a missing `product_id`, and `429` when you exceed your hourly throughput limit or run out of searches. Invalid values also return `400`, e.g., "`product_id` parameter must contain only digits." for `abc`, "`product_id` parameter can not exceed 20 digits.", "Unsupported `tesco.de` tesco_domain parameter.", or "Invalid `seller_id` parameter." for `bad seller!`. See [API status and error codes](https://serpapi.com/api-status-and-error-codes?utm_source=github_tesco_product_scraper) for the full list.

A request without a product still returns `200`, with `search_metadata.status` set to `Success`, `search_information.product_results_state` set to `Fully empty`, and the error "Tesco hasn't returned any results for this query.", so check for `error` before reading `product_results`. This happens for a product ID that Tesco doesn't have, e.g., `999999999`, and for a product ID from another shop, e.g., `207494105`, Kuntej ESL félzsíros tej 2,8% 1 l on the Hungarian shop, without `tesco_domain=bevasarlas.tesco.hu`, or `254656543`, Tesco British Semi Skimmed Milk 2.272L, 4 Pints on tesco.com, with `tesco_domain=tesco.ie`.

## Output formats: JSON and Markdown

Choose structured JSON for applications or Markdown for LLMs and AI agents:

- JSON is the default output and is useful when you need individual result fields.
- Add `output=md` to receive Markdown instead, which is more token-efficient.

Markdown is plain text, not JSON: YAML front matter with the search metadata and parameters, followed by the thumbnail of the product linked to Tesco, a list of the other fields of the product, with the description on one line, numbered lists of the badges, categories, images, highlights, and the product's other lists, e.g., its ingredients in bold, characteristics, or preparation and usage, and tables of the offers, nutrition, guideline daily amounts, origin, specifications, delivery options, with free delivery as Free, other sellers, with each seller's name linked to the seller's offer in Markdown, and variants, each linked to its page in Markdown. Then a table of the number of reviews per star rating and a table of the reviews. The prices as numbers, in the `extracted_` fields, are only in the JSON response. Read the response body as text instead of parsing it.

| Client | Markdown request |
|--------|------------------|
| curl | `--data-urlencode output="md"` |
| Python | `client.search({..., "output": "md"})` |
| PHP | `$client->md([...])` |
| Go | `client.Md(map[string]string{...})` |
| Rust | `client.md(parameter).await?` |

If your SDK doesn't have a Markdown helper yet, send a plain HTTP request with `output=md` and read the body as text. Learn more about [Markdown output](https://serpapi.com/markdown-output?utm_source=github_tesco_product_scraper).

## Tesco Product API parameters

See the [Tesco Product API documentation](https://serpapi.com/tesco-product-api?utm_source=github_tesco_product_scraper) for more details.

| Name | Description | Requirement |
|------|-------------|-------------|
| **Search query** | | |
| `product_id` | The Tesco ID of the product: the number at the end of its link on Tesco (e.g., `322261843` for `https://www.tesco.com/shop/en-GB/products/322261843`). It's also the `product_id` of the products in the Tesco Search API results. An ID with other characters than digits (e.g., `abc`) or more than 20 digits returns a `400` error, and an ID that the shop doesn't have (e.g., `999999999`) returns an error without results. | Required |
| **Localization** | | |
| `tesco_domain` | The Tesco online shop of the product, which sets the country, language, and currency of the results: `tesco.com` for the United Kingdom (default), `tesco.ie` for Ireland, or `bevasarlas.tesco.hu` for Hungary. Set it to the shop that the product ID comes from: an ID from another shop returns an error without results. Other values (e.g., `tesco.de`) return a `400` error. | Optional |
| **Advanced parameters** | | |
| `seller_id` | The Marketplace seller whose offer to get, for products that several sellers sell, as the `id` of a seller in `other_sellers` (e.g., `trn:tesco:seller:uuid:c7056237-9b9e-4eaa-a7d1-fb57f5608770`). For a seller that doesn't sell the product, you get the offer of the product's default seller, as on Tesco, and for products that Tesco sells itself, `seller_id` is ignored. Invalid values (e.g., `bad seller!`) return a `400` error. | Optional |
| **SerpApi parameters** | | |
| `engine` | Set to `tesco_product`. | Required |
| `api_key` | Your private SerpApi API key. | Required |
| `no_cache` | Set to `true` to request fresh results instead of using the one-hour cache. Can't be combined with `async`. | Optional |
| `async` | Set to `true` for later retrieval through the [Searches Archive API](https://serpapi.com/search-archive-api?utm_source=github_tesco_product_scraper). Can't be combined with `no_cache` or used with Ludicrous Speed enabled. | Optional |
| `zero_trace` | Enterprise only. Set to `true` to skip storing search parameters, files, and metadata on SerpApi servers. | Optional |
| `output` | Set to `json` (default), `html` for an HTML page that SerpApi renders from the results, instead of Tesco's page, or `md` for Markdown. | Optional |
| `json_restrictor` | Limit the JSON response to the fields you need. See the [JSON Restrictor](https://serpapi.com/json-restrictor?utm_source=github_tesco_product_scraper) documentation. | Optional |

## Available data on Tesco product pages (JSON response)

`product_results` describes the product, with its prices in the shop's currency and its texts in the shop's language, and `reviews_results` has the number of reviews per star rating and the newest reviews. The field guides below describe the possible fields and their types; they aren't literal API responses.

### What you get depends on the product

Some fields appear only for some products:

| Product | Fields |
|---------|--------|
| A product with reviews | `rating`, `reviews`, and `reviews_results`, e.g., 4.7 from 3894 reviews for Nescafe Original Instant Coffee 190g. 21 of the 37 products in the responses had them |
| A product with offers | `offers`, with the description, unit price, and first and last days of each offer, and `clubcard` set to `true` for Clubcard offers, e.g., £4.50 Clubcard Price at £23.68/kg from 2026-11-24 to 2026-12-28 for Nescafe Original Instant Coffee 190g. 17 of the 37 products had them |
| A product with a discount other than a Clubcard price | `old_price`, the price before the discount, e.g., £389.99 for the SHARP 50 Inch 4K UHD QLED Smart TV with Freely – 50HM5245K at £319.00, with the offer Save £70.99 |
| A product with a deposit return charge, e.g., bottled water, on the Irish and Hungarian shops | `deposit`, e.g., €0.25 for Deep River Rock Still Water 1.5L at €1.65, or 50 Ft for Mizse szénsavmentes természetes ásványvíz 1,5 l at 155 Ft |
| A food or drink | `ingredients`, `allergens`, `nutrition`, and `guideline_daily_amounts`, as far as Tesco shows them, e.g., for Cadbury Dairy Milk Chocolate Fingers Biscuits 114g. 22 of the 37 products had `nutrition` |
| A Marketplace product, sold and delivered by another seller | `seller`, `delivery_options`, and `return_days`, and for some, `specifications`, `dimensions`, `energy_class`, `other_sellers`, and `variants`, e.g., the Samsung UE65U8020HKXXU 65" U8020H 4K HDR LED Smart TV, sold by PRC Direct at £499.00, with 2 other sellers. 8 of the 37 products were Marketplace products |
| A product Tesco shows but can't sell | `unavailable` set to `true` and `unavailable_reason`, e.g., This product's currently out of stock for Tesco Filtered Semi Skimmed Milk 2 Litre |

`product_id` is Tesco's ID of the product, e.g., 322261843, and `link` links to the product on the shop, e.g., `https://www.tesco.com/shop/en-GB/products/322261843`. Prices are strings as displayed, in the shop's currency and format, e.g., £6.25, €1.65, or 1990 Ft, and floats in the `extracted_` fields, e.g., 6.25. The unit of `price_unit` depends on the product and the shop, e.g., kg, litre, or each on tesco.com, and kg or l on the Hungarian shop, so compare `extracted_price_unit` only between products with the same unit. `search_metadata.tesco_product_url` links to the product on Tesco.

### Product details

`product_results` describes the product with these fields:

```json
{
  "product_results": {
    "product_id": "String - Tesco product ID, e.g., 322261843",
    "gtin": "String - Barcode (GTIN) of the product, e.g., 08445291963764",
    "title": "String - Title of the product, e.g., Nescafe Original Instant Coffee 190g",
    "link": "String - Link to the product on the Tesco shop, with the seller when seller_id selects one of the product's sellers",
    "brand": "String - Brand of the product, as named on Tesco, e.g., NESCAFE",
    "thumbnail": "String - Link to the main image of the product",
    "rating": "Float - Average rating out of 5, e.g., 4.7",
    "reviews": "Integer - Number of reviews, e.g., 3894",
    "price": "String - Regular price, as displayed, e.g., £6.25, €1.65, or 1990 Ft",
    "extracted_price": "Float - Price as a number, e.g., 6.25",
    "old_price": "String - Price before a discount other than a Clubcard price, as displayed, e.g., £389.99",
    "extracted_old_price": "Float - Price before the discount as a number, e.g., 389.99",
    "price_unit": "String - Price per unit, as displayed, e.g., £32.90/kg, £0.77/litre, or £499.00/each",
    "extracted_price_unit": "Float - Price per unit as a number, e.g., 32.9",
    "deposit": "String - Deposit return charge, as displayed, e.g., €0.25 or 50 Ft",
    "extracted_deposit": "Float - Deposit return charge as a number, e.g., 0.25",
    "offers": [
      {
        "description": "String - Offer, as written on Tesco, e.g., £4.50 Clubcard Price, 239 Ft kedvezmény 6 db vásárlása esetén Clubcarddal, or Save £70.99",
        "clubcard": "Boolean - true for a Clubcard offer",
        "price_unit": "String - Price per unit with the offer, as displayed, e.g., £23.68/kg",
        "start_date": "String - First day of the offer, in YYYY-MM-DD format, e.g., 2026-11-24",
        "end_date": "String - Last day of the offer, in YYYY-MM-DD format, e.g., 2026-12-28"
      }
    ],
    "badges": "Array[String] - Badges of the product: Clubcard Price, Aldi Price Match, Everyday Low Price, New, or Marketplace",
    "categories": "Array[String] - Categories of the product, from the broadest, e.g., Groceries & Essentials, Drinks, Coffee, Instant Coffee",
    "unavailable": "Boolean - true for a product Tesco shows but can't sell",
    "unavailable_reason": "String - Tesco's reason why the product is unavailable, in the shop's language, e.g., This product's currently out of stock",
    "images": "Array[String] - Links to the images of the product",
    "highlights": "Array[String] - Highlights of the product, e.g., Full & Bold Flavour",
    "description": "String - Description of the product, with its paragraphs separated by line breaks"
  }
}
```

Every product in the responses had `product_id`, `gtin`, `title`, `link`, `brand`, `thumbnail`, `categories`, `images`, and `description`, and all but one unavailable Marketplace product, Giffard Creme de Fraise des Bois Fraise, had `price` and `price_unit`. Offers are written in the shop's language, e.g., 239 Ft kedvezmény 6 db vásárlása esetén Clubcarddal until 2026-12-16 for Szentkirályi szénsavmentes természetes ásványvíz 1500 ml at 239 Ft on the Hungarian shop. Some offers have no `price_unit`, like this one, and offers other than Clubcard offers have no `clubcard`. An unavailable product can still have a price and offers, e.g., Cadbury Dairy Milk Chocolate Fingers Biscuits 114g at £2.25, out of stock, with the offer £1.00 Better than Half Price Clubcard Price.

### Product information

Products can have the product information Tesco shows for them, in the shop's language:

```json
{
  "product_results": {
    "ingredients": "String - Ingredients of the product, as written on Tesco",
    "ingredients_in_bold": "Array[String] - Parts of the ingredients that Tesco shows in bold, usually allergens, e.g., MILK, WHEAT, SOYA",
    "allergens": "String - Allergy information, as written on Tesco, e.g., Contains: Milk or Tartalmazhat mustárt, szóját és dióféléket.",
    "nutrition": {
      "headers": "Array[String] - Headers of the columns of the nutrition table, e.g., Per 100ml, Per 200ml, %RI*, RI*",
      "rows": [
        {
          "name": "String - Name of the row, e.g., Energy",
          "values": "Array[String] - Values of the row, one per header, in the same order, or null, e.g., 209kJ / 50kcal"
        }
      ]
    },
    "guideline_daily_amounts": {
      "title": "String - Serving of the amounts, e.g., Per 200ml",
      "items": [
        {
          "name": "String - Name of the nutrient, e.g., Fat",
          "value": "String - Amount of the nutrient in the serving, e.g., 3.6g",
          "percent": "Float - Percentage of an adult's reference intake, e.g., 5.0",
          "level": "String - Level of the nutrient, e.g., low or medium"
        }
      ]
    },
    "storage": "String - Storage instructions, e.g., Store in a cool, dry place.",
    "origin": [
      {
        "title": "String - Title of the origin information, e.g., Produce of",
        "value": "String - Origin of the product, e.g., Produced in the U.K., using milk from the U.K."
      }
    ],
    "pack_size": "String - Pack size, e.g., 190G",
    "net_contents": "String - Net contents, as written on Tesco, e.g., 190g ℮",
    "number_of_uses": "String - Number of servings or uses, as written on Tesco, e.g., 55 Servings",
    "recycling": "String - Recycling information of the packaging, e.g., Jar. Recycle",
    "characteristics": "Array[String] - Dietary information, e.g., Suitable for Vegans",
    "additives": "Array[String] - Additive information, as written on Tesco",
    "warnings": "Array[String] - Warnings, e.g., Think 25: Please be prepared to show ID when receiving age restricted deliveries.",
    "preparation_and_usage": "Array[String] - Preparation and usage instructions, e.g., Serve chilled",
    "other_information": "Array[String] - Other information about the product, e.g., Packaged in a protective atmosphere."
  }
}
```

Which of these fields a product has depends on what Tesco shows for it: 22 of the 37 products in the responses had `nutrition`, 16 `ingredients`, and 13 `allergens`, and 7 products on the British and Irish shops had `guideline_daily_amounts`. Nutrition tables are Tesco's, so their columns and rows vary, e.g., 100 ml termékben, 1 adagban (250 ml), and RI*% (1 adagban) on the Hungarian shop, or Typical Composition mg/L for the minerals of Deep River Rock Still Water 1.5L. Values can be null, and notes under the table are rows with "-" as values, e.g., * Reference intake of an average adult (8400 kJ / 2000 kcal). In `guideline_daily_amounts`, `title`, `percent`, and `level` can be missing, e.g., Stockwell & Co Instant Coffee 100G had only Salt at <0.01g. `ingredients_in_bold` has whatever Tesco shows in bold, which can include the label INGREDIENTS:.

### Marketplace products

Marketplace products, sold and delivered by other sellers, can also have these fields:

```json
{
  "product_results": {
    "specifications": [
      {
        "name": "String - Name of the specification, e.g., Display Type",
        "value": "String - Value of the specification, e.g., LED"
      }
    ],
    "dimensions": {
      "height": "Float - Height of the product, e.g., 83.12",
      "width": "Float - Width of the product, e.g., 144.41",
      "depth": "Float - Depth of the product, e.g., 7.68",
      "unit": "String - Unit of the dimensions, e.g., cm"
    },
    "energy_class": "String - Energy efficiency class, e.g., F",
    "seller": {
      "id": "String - ID of the seller of the offer, for seller_id, e.g., trn:tesco:seller:uuid:ae3dd045-9b46-4334-a6d5-a6ba117be40f",
      "name": "String - Name of the seller, e.g., PRC Direct",
      "badges": "Array[String] - Badges of the seller, e.g., DISPATCHES ON TIME, Top seller"
    },
    "delivery_options": [
      {
        "type": "String - Type of delivery, e.g., STANDARD, EXPRESS, or SPECIALIST_STANDARD",
        "start_date": "String - Earliest delivery day, in YYYY-MM-DD format, e.g., 2026-12-09",
        "end_date": "String - Latest delivery day, in YYYY-MM-DD format, e.g., 2026-12-10",
        "cutoff": "String - Time to order by for the delivery, e.g., 01:00 PM",
        "price": "String - Delivery charge, as displayed, only when delivery isn't free, e.g., £3.00",
        "extracted_price": "Float - Delivery charge as a number, 0.0 for free delivery"
      }
    ],
    "return_days": "Integer - Number of days to return the product, e.g., 30",
    "other_sellers": [
      {
        "id": "String - ID of the seller, for seller_id",
        "name": "String - Name of the seller, e.g., Crampton and Moore",
        "badges": "Array[String] - Badges of the seller, e.g., Top seller",
        "price": "String - Price of the seller's offer, as displayed, e.g., £499.00",
        "extracted_price": "Float - Price as a number, e.g., 499.0",
        "old_price": "String - Price of the seller's offer before a discount, as displayed",
        "extracted_old_price": "Float - Price before the discount as a number",
        "serpapi_link": "String - SerpApi link to the product with the seller's offer"
      }
    ],
    "variants": [
      {
        "product_id": "String - Tesco product ID of the variant, e.g., 380014129",
        "title": "String - Title of the variant",
        "attributes": [
          {
            "name": "String - Name of the attribute, e.g., colour or size",
            "value": "String - Value of the attribute, e.g., Black"
          }
        ],
        "selected": "Boolean - true for the product of the request, only on its variant",
        "serpapi_link": "String - SerpApi link to the variant"
      }
    ]
  }
}
```

All 8 Marketplace products in the responses had `seller`, `delivery_options`, and `return_days`, and the Marketplace badge and category. `seller` is the seller of the offer in `price`: the product's default seller, e.g., PRC Direct at £499.00 for the Samsung UE65U8020HKXXU 65" U8020H 4K HDR LED Smart TV, or the seller you set with `seller_id`. `other_sellers` lists the product's other sellers, e.g., Crampton and Moore at £499.00 and SPATIAL at £619.00, and their `serpapi_link` gets the product with the seller's offer, with that seller in `seller` and the default seller in `other_sellers`. Free delivery has no `price`, e.g., EXPRESS and STANDARD delivery of the Samsung TV from 2026-12-09 to 2026-12-10 if ordered by 01:00 PM, while EXPRESS delivery of PlastiKote - Fast Dry Enamel Paint B47 Bottle Crème De La Crème 59ml cost £3.00. `variants` lists the variants of the product in the same order for each of them, e.g., 7 TVs for the HYE 50" Inch 4K QLED Ultra HD HDR Frameless Smart TV Tizen OS - 50QLEDS2008, and only some variants have `attributes`, e.g., colour Black and size 32" for the HYE 32" Inch 2K QLED Tizen OS WiFi Frameless Smart TV - 32QLEDS1008, `380014129`.

### Reviews

`reviews_results` has the number of reviews per star rating and up to 10 of the newest reviews:

```json
{
  "reviews_results": {
    "ratings": [
      {
        "stars": "Integer - Star rating, from 1 to 5",
        "count": "Integer - Number of reviews with the rating, e.g., 3276"
      }
    ],
    "reviews": [
      {
        "title": "String - Title of the review",
        "text": "String - Text of the review",
        "rating": "Integer - Rating of the review, out of 5",
        "date": "String - Date and time of the review, in UTC, in ISO 8601 format, e.g., 2026-10-16T06:45:34.000Z",
        "source": "String - Brand whose website the review comes from, for reviews that Tesco shows from other websites, e.g., NESCAFE or Samsung"
      }
    ]
  }
}
```

`ratings` has all 5 star ratings, from 1 to 5, including those without reviews, and adds up to `reviews`, e.g., 97, 30, 70, 421, and 3276 reviews for the 3894 reviews of Nescafe Original Instant Coffee 190g. The reviews have no reviewer's name.

## AI agents and no-code

### MCP

Give AI agents and assistants a Tesco product details tool with the hosted [SerpApi MCP server](https://github.com/serpapi/serpapi-mcp) at `https://mcp.serpapi.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_API_KEY"
```

Codex, which reads the key from `SERPAPI_API_KEY`:

```bash
codex mcp add serpapi --url https://mcp.serpapi.com/mcp --bearer-token-env-var SERPAPI_API_KEY
```

Other MCP clients:

```json
{
  "mcpServers": {
    "serpapi": {
      "type": "http",
      "url": "https://mcp.serpapi.com/SERPAPI_API_KEY/mcp"
    }
  }
}
```

The server's engine catalog doesn't include the `tesco_product` engine yet, but its `search` tool passes any engine through to SerpApi. Ask your agent to get the price and Clubcard offers of a Tesco product with the `tesco_product` engine, e.g., product ID 322261843 for Nescafe Original Instant Coffee 190g. The resulting tool call looks like this:

```json
{
  "name": "search",
  "arguments": {
    "params": {
      "engine": "tesco_product",
      "product_id": "322261843"
    }
  }
}
```

See the [MCP integration guide](https://serpapi.com/integrations/mcp?utm_source=github_tesco_product_scraper) for more clients and self-hosting.

### CLI

Get Tesco product details from your terminal or from AI agent workflows with the [SerpApi CLI](https://github.com/serpapi/serpapi-cli):

```bash
brew tap serpapi/homebrew-tap
brew install serpapi-cli
```

The CLI picks up `SERPAPI_API_KEY` from your environment. You can also run `serpapi login` to save a key.

```bash
serpapi search engine=tesco_product product_id=322261843
serpapi search engine=tesco_product product_id=326772281 --fields "product_results.{title, price, seller, other_sellers}"
serpapi search engine=tesco_product product_id=322261843 output=md
```

### No-code tools

Use SerpApi APIs without writing code:

- [NoCodeSerpApi](https://nocodeserpapi.com/)
- [SerpApi with n8n](https://serpapi.com/blog/tag/n8n/)
- [SerpApi with Make](https://serpapi.com/blog/tag/make/)
- [More integrations](https://github.com/serpapi/serpapi-integrations/)

## Use cases

- Track Clubcard prices with their first and last days, e.g., Nescafe Original Instant Coffee 190g at £4.50 instead of £6.25 until 2026-12-28, or Hovis Seed Sensations Seven Seeds Sliced Bread 800g at €2.00 instead of €2.55 on the Irish shop, also until 2026-12-28.
- Compare unit prices across brands and pack sizes with `extracted_price_unit`, keeping to products with the same unit, e.g., £11.50/kg for Stockwell & Co Instant Coffee 100G, £13.25/kg for Tesco Gold Instant Coffee 200G, £21.63/kg for Nescafe Original Instant Coffee 300g, and £32.90/kg for the 190g jar.
- Include deposit return charges in price comparisons on the Irish and Hungarian shops, e.g., €0.25 on top of €1.65 for Deep River Rock Still Water 1.5L, or 50 Ft on top of 155 Ft for Mizse szénsavmentes természetes ásványvíz 1,5 l.
- Monitor the stock of your products with `unavailable` and Tesco's reason, e.g., Tesco Filtered Semi Skimmed Milk 2 Litre and Cadbury Dairy Milk Chocolate Fingers Biscuits 114g, both out of stock.
- Compare the prices and delivery of the Marketplace sellers of a product, e.g., the Samsung UE65U8020HKXXU 65" U8020H 4K HDR LED Smart TV at £499.00 from PRC Direct and Crampton and Moore, and £619.00 from SPATIAL.
- Check that your brand's products show the right GTIN, allergens, and nutrition on Tesco, e.g., GTIN 08445291963764 for Nescafe Original Instant Coffee 190g, or MILK, WHEAT, and SOYA in bold in the ingredients of Cadbury Dairy Milk Chocolate Fingers Biscuits 114g.
- Monitor the ratings of your products and competing brands, with the number of reviews per star rating, e.g., 4.7 stars from 3894 reviews for Nescafe Original Instant Coffee 190g, 3276 of them with 5 stars.
- Give AI agents and shopping assistants a tool to look up the price, Clubcard offers, ingredients, and allergens of a Tesco product.

## Related scrapers

- [Tesco Scraper](https://github.com/serpapi/tesco-scraper): Tesco search results, with the product IDs for this API
- [Amazon Fresh Scraper](https://github.com/serpapi/amazon-fresh-scraper): grocery search results for a delivery ZIP code
- [Amazon Product Scraper](https://github.com/serpapi/amazon-product-scraper): Amazon product pages by ASIN
- [Google Shopping Scraper](https://github.com/serpapi/google-shopping-scraper): products and prices from Google Shopping

## Contact

Feel free to reach out at [contact@serpapi.com](mailto:contact@serpapi.com).
