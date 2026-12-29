<p align="center">
  <a href="https://scrapfly.io/scrapers/allegro"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Allegro Scraper for Python. Product listings and search." width="100%">
  </picture></a>
</p>

# Allegro Scraper for Python

Use `scrape_search` to find offers. Pass selected URLs to `scrape_product` to read the listings in detail.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-allegro) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/allegro-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [allegro.py](allegro.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_product` | `urls` | None |
| `scrape_search` | `query` | `max_pages`, `scrape_all_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"query": "QUERY", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "object",
  "properties": {
    "products": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "product_id": {"type": ["string", "null"]},
          "offer_id": {"type": "string"},
          "title": {"type": "string"},
          "price": {"type": ["string", "null"]},
          "currency": {"type": "string"},
          "url": {"type": "string"},
          "image": {"type": "string"},
          "seller": {"type": ["string", "null"]},
          "delivery_info": {"type": ["string", "null"]}
        }
      }
    },
    "scraped_pages": {"type": "integer"},
    "products_count": {"type": "integer"},
    "total_pages": {"type": "integer"},
    "total_count": {"type": "integer"}
  }
}
```

<details>
<summary><code>scrape_product</code> · title, price, images, shipping_info</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "title": {"type": ["string", "null"]},
      "price": {
        "type": "object",
        "properties": {
          "formattedPrice": {"type": ["string", "null"]},
          "formattedPriceParts": {
            "type": ["object", "null"],
            "properties": {"main": {"type": "string"}, "fraction": {"type": "string"}}
          },
          "currency": {"type": ["string", "null"]},
          "coupon": {"type": ["string", "null"]}
        }
      },
      "images": {"type": "array", "items": {"type": "string"}},
      "shipping_info": {
        "type": "object",
        "properties": {
          "shipping_price": {"type": ["string", "null"]},
          "return_policy": {"type": "string"}
        }
      },
      "rating": {
        "type": ["object", "null"],
        "properties": {
          "value": {"type": "number"},
          "label": {"type": "string"},
          "count": {
            "type": "object",
            "properties": {
              "total": {"type": "integer"},
              "deleted": {"type": "integer"},
              "reviews": {"type": "integer"}
            }
          }
        }
      },
      "specifications": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {"key": {"type": "string"}, "value": {"type": "string"}}
        }
      },
      "seller": {
        "type": "object",
        "properties": {
          "name": {"type": ["string", "null"]},
          "rating": {"type": ["string", "null"]},
          "isSuperSeller": {"type": ["boolean", "null"]},
          "url": {"type": ["string", "null"]}
        }
      },
      "reviews": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "id": {"type": "string"},
            "source": {"type": "string"},
            "author": {"type": ["string", "null"]},
            "seller": {"type": "string"},
            "rating": {"type": ["integer", "null"]},
            "content": {"type": ["string", "null"]},
            "pros": {"type": ["string", "null"]},
            "cons": {"type": ["string", "null"]},
            "photos": {"type": "array", "items": {"type": "string"}},
            "datePublished": {"type": ["string", "null"]},
            "votes": {
              "type": "object",
              "properties": {"positive": {"type": "integer"}}
            },
            "language": {"type": "string"},
            "showTranslation": {"type": "boolean"},
            "flags": {"type": "array", "items": {"type": "string"}},
            "productVariant": {"type": "array"}
          }
        }
      },
      "allegro_smart_badge": {"type": ["boolean", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/allegro-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
