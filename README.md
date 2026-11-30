# PDF Datasheet to Specs JSON: Any Manufacturer (AI)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/datasheet-to-specs) ![Pricing](https://img.shields.io/badge/pricing-pay%20per%20result-green) ![AI](https://img.shields.io/badge/AI-LLM%20powered-purple)

Turns any manufacturer's PDF datasheet into structured specs: attributes with value, unit, min / typ / max and test conditions, part numbers, certifications, dimensions. Electronics, power supplies, industrial parts, building products. Pay per datasheet.

**Run it on Apify (no install, no API key to manage):** [PDF Datasheet to Specs JSON: Any Manufacturer (AI)](https://apify.com/phonic_lily/datasheet-to-specs)

## Example input
```json
{
  "datasheets": [
    "https://www.ti.com/lit/ds/symlink/lm317.pdf",
    "https://www.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF"
  ],
  "attributes": [
    "input voltage range",
    "output current",
    "operating temperature",
    "efficiency"
  ]
}
```

## Example output (real run, shortened)
```json
{
  "datasheet_url": "https://www.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF",
  "pages": 4,
  "text_truncated": false,
  "manufacturer": "Mean Well",
  "product_name": "LRS-350 series",
  "product_family": "LRS Series",
  "category": "Switching Power Supply",
  "part_numbers": [
    "LRS-350-3.3",
    "LRS-350-5",
    "LRS-350-12",
    "LRS-350-15"
  ],
  "attributes_count": 51,
  "attributes": [
    {
      "group": "Electrical",
      "name": "Input voltage range",
      "value": "115VAC or 230VAC (select by switch)",
      "unit": null,
      "min": null,
      "typ": null,
      "max": null,
      "conditions": null,
      "page": 1
    },
    {
      "group": "Environmental",
      "name": "Operating temperature",
      "value": "-25~+70",
      "unit": "°C",
      "min": -25,
      "typ": null,
      "max": 70,
      "conditions": "With full load",
      "page": 1
    },
    {
      "group": "Performance",
      "name": "Efficiency",
      "value": "Up to 89",
      "unit": "%",
      "min": null,
      "typ": null,
      "max": 89,
      "conditions": null,
      "page": 1
    },
    {
      "group": "Electrical",
      "name": "Surge input withstand",
      "value": "300VAC",
      "unit": "VAC",
      "min": 300,
      "typ": null,
      "max": null,
      "conditions": "5 seconds",
      "page": 1
    }
  ],
  "certifications": [
    "IEC/UL 62368-1",
    "EN61558-1",
    "EN61558-2-16",
    "IEC61558-1"
  ],
  "dimensions": "215*115*30mm (L*W*H)",
  "weight": "0.76Kg",
  "document_date_or_revision": "2025-09-12",
  "summary": "Mean Well LRS-350 series is a 350W single output switching power supply with selectable AC input voltage 115VAC/230VAC, operating temperature -25~+70°C, up to 89% efficiency, built-in cooling fan, and full protection features.",
  "ai_model": "openai/gpt-4.1-mini",
  "ai_tokens": 11565,
  "parsed_at": "2026-11-26T15:39:56.613Z"
}
```
Full items: [`example-output.json`](example-output.json).

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/datasheet-to-specs').call(run_input={"datasheets": ["https://www.ti.com/lit/ds/symlink/lm317.pdf", "https://www.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF"], "attributes": ["input voltage range", "output current", "operating temperature", "efficiency"]})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~datasheet-to-specs/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d @example-input.json
```
It also works as a tool for AI agents through the Apify MCP server: `https://mcp.apify.com?tools=phonic_lily/datasheet-to-specs`.

## Use this tool when…

- you build a **product catalogue, a PIM or a comparison table** and the specs only exist in manufacturers' PDF datasheets;
- you **compare components** from several brands (power supplies, regulators, sensors, motors, valves, panels) on the same attributes;
- you feed an **e-commerce or procurement system** that needs clean attribute / value / unit rows.

## What it does

For each PDF link, the Actor downloads the datasheet, extracts its text page by page, and has an AI model return:

- **manufacturer, product name, family, category**;
- **part numbers** / ordering codes printed in the sheet;
- **attributes**: `group`, `name`, `value` exactly as printed, `unit`, numeric `min` / `typ` / `max`, test `conditions` and the `page` where it is printed;
- **certifications** (CE, UL, RoHS, IP rating, ISO…), dimensions, weight, document revision.

Any manufacturer, any layout: no template to configure.

Long datasheets are read in parts of a few pages and merged, so a 45-page sheet is read in full: tested on the TI LM317 (45 pages, 224 attributes) and the Mean Well LRS-350 (4 pages, 60+ attributes).

Give a list of **attributes you need** and every record answers them first (null when the sheet does not state the value), so the rows line up in one table across brands.

## Quick start

```json
{
  "datasheets": [
    "https://www.ti.com/lit/ds/symlink/lm317.pdf",
    "https://www.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF"
  ],
  "attributes": ["input voltage range", "output current", "operating temperature", "efficiency"]
}
```

## Output (one item per datasheet)

| field | meaning |
|---|---|
| `manufacturer`, `product_name`, `category` | identity of the product |
| `part_numbers[]` | ordering codes |
| `attributes[]` | `group`, `name`, `value`, `unit`, `min`, `typ`, `max`, `conditions`, `page` |
| `certifications[]` | standards and approvals |
| `summary` | one sentence with the key figures |
| `pages`, `text_truncated` | size of the document; `text_truncated` is true only when part of a very long document could not be read |

## Honest scope

- **Scanned PDFs without a text layer are skipped and not billed** (no OCR).
- Values are copied as printed; the `page` field lets you check each one.
- Links must return the PDF itself (not a viewer page). Files over 40 MB are skipped and not billed.

## Pricing

Pay per datasheet parsed. The AI call runs through Apify's OpenRouter integration and is billed to your Apify account at OpenRouter rates.

## More AI research Actors

- [EU Tender Bid/No-Bid Qualifier](https://apify.com/phonic_lily/tender-bid-qualifier): scores EU public tenders (TED) against your company profile: go, no-go or check.
- [Privacy Policy & Terms Change Explainer](https://apify.com/phonic_lily/policy-change-explainer): explains what changed in a privacy policy or terms page since an earlier version.
- [Company Tech Stack & Hiring Signals](https://apify.com/phonic_lily/job-posting-tech-signals): reads a company's open jobs and returns its tech stack, teams hiring and buying signals.
- [Podcast & YouTube Sponsor Finder](https://apify.com/phonic_lily/podcast-youtube-sponsor-finder): lists the sponsors of any podcast or YouTube channel, with codes, counts and dates.

## Data sources
- **PDF datasheets**: downloaded from the links you give; text extracted locally with unpdf (MIT)

## Feedback
Found a wrong result or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/datasheet-to-specs.html](https://adminglobalcostdata.github.io/datasets/datasheet-to-specs.html).

Same theme:
- [EU Tender Bid Qualifier: Go/No-Go on TED Tenders](https://github.com/adminglobalcostdata/tender-bid-qualifier)
- [Privacy Policy & Terms Change Explainer (AI)](https://github.com/adminglobalcostdata/policy-change-explainer)
- [Company Tech Stack & Hiring Signals from Job Posts](https://github.com/adminglobalcostdata/job-posting-tech-signals)
- [Podcast & YouTube Sponsor Finder - Ads, Codes](https://github.com/adminglobalcostdata/podcast-youtube-sponsor-finder)
