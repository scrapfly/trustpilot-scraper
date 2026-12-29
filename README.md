<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-trustpilot-com-reviews"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Trustpilot Scraper for Python. Companies and reviews." width="100%">
  </picture></a>
</p>

# Trustpilot Scraper for Python

To look up a business, use `scrape_search`. Pass company URLs to `scrape_company` for summaries or a single URL to `scrape_reviews` for individual reviews.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-trustpilot-com-reviews) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/trustpilot-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [trustpilot.py](trustpilot.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_company` | `urls` | None |
| `scrape_reviews` | `url` | `max_pages` |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "businessUnitId": {"type": "string"},
      "stars": {"type": "number"},
      "identifyingName": {"type": "string"},
      "displayName": {"type": "string"},
      "logoUrl": {"type": "string"},
      "numberOfReviews": {"type": "integer"},
      "trustScore": {"type": "number"},
      "location": {
        "type": "object",
        "properties": {
          "address": {"type": ["string", "null"]},
          "city": {"type": ["string", "null"]},
          "zipCode": {"type": ["string", "null"]},
          "country": {"type": ["string", "null"]}
        }
      },
      "contact": {
        "type": "object",
        "properties": {
          "website": {"type": ["string", "null"]},
          "email": {"type": ["string", "null"]},
          "phone": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_company</code> · pageUrl, companyDetails, reviews</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "pageUrl": {"type": "string"},
      "companyDetails": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "displayName": {"type": "string"},
          "identifyingName": {"type": "string"},
          "numberOfReviews": {"type": "integer"},
          "trustScore": {"type": "number"},
          "websiteUrl": {"type": "string"},
          "websiteTitle": {"type": "string"},
          "profileImageUrl": {"type": "string"},
          "stars": {"type": "number"}
        }
      },
      "reviews": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "id": {"type": "string"},
            "filtered": {"type": "boolean"},
            "pending": {"type": "boolean"},
            "text": {"type": "string"},
            "rating": {"type": "integer"},
            "title": {"type": "string"},
            "likes": {"type": "integer"}
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_reviews</code> · id, text, rating, title</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "text": {"type": "string"},
      "rating": {"type": "integer"},
      "title": {"type": "string"},
      "likes": {"type": "integer"},
      "consumer": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "displayName": {"type": "string"},
          "imageUrl": {"type": ["string", "null"]},
          "numberOfReviews": {"type": "integer"},
          "countryCode": {"type": "string"}
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/trustpilot-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
