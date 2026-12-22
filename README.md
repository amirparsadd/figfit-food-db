# Fig Fit Food Database

A structured Persian-language food nutrition dataset published by [Fig Fit](https://figfit.ir), consolidated from [Karafs (کرفس)](https://karafs.app), [Zireh (زیره)](https://zireh.app), and [Mankan (مانکن)](https://mankan.me) into one JSON array.

## File

- `food-db.json` — 18,129 foods, serving units, micronutrients, barcodes, photo URLs, Persian descriptions, and traditional temperament (`طبع`) labels.

The format is backward compatible with the original Fig Fit food DB: every legacy field keeps its name, type, and meaning, IDs and units never change, and new fields are optional and additive. Readers that ignore unknown keys see the same data as before.

## Schema

Each entry in the array has the following fields:

| Field | Type | Meaning |
|---|---|---|
| `id` | integer | Stable food ID |
| `name` | string | Persian food name |
| `searchCount` | number | Carried over from the original DB (`0` for new foods) |
| `searchPriorities` | object | Optional map of normalized ingredient query → rank score (`0–100`) |
| `calories` | number | kcal per 100 g |
| `fat`, `carbs`, `protein` | number | Grams per 100 g |
| `sodium` | number | Sodium per 100 g in the units of the source data; `0` = unknown |
| `sugar`, `fiber` | number | Grams per 100 g; `0` = unknown |
| `units` | array | Serving units, each `{ id, name, multiplier, foodId? }`; `multiplier` is in units of 100 g (`0.01` = one gram) |
| `source` | string | Persian label of the provider the food was first created from: `کرفس`, `زیره`, or `مانکن` |
| `sources` | array | Every provider record merged into this food: `{ provider, providerId, fetchedAt? }`, where `provider` is `karafs`, `zireh`, or `mankan` |
| `micros` | object | Micronutrients from Karafs: `potassium`, `calcium`, `magnesium`, `iron`, `phosphorus`, `cholesterol`, `saturatedFat`, `monounsaturatedFat`, `polyunsaturatedFat`, `transFat` (mg or g per 100 g as reported by Karafs; `null` = unknown) |
| `barcodes` | string[] | Product barcodes (GTIN/EAN) from Karafs |
| `image` | string | Absolute URL of the food photo |
| `description` | string | First paragraph of the Mankan article for the food (up to 1,000 characters) |
| `nature` | string | Traditional temperament (`طبع`) label from Zireh, e.g. `معتدل`, `گرم و خشک` |

A food can have any subset of the added fields. Missing means no data from any provider, not zero.

### Example

```json
{
  "id": 2126,
  "name": "پنیر لاکتیکی رامک",
  "searchCount": 5,
  "calories": 180,
  "fat": 14.334,
  "carbs": 0,
  "protein": 12,
  "sodium": 0,
  "sugar": 1.134,
  "fiber": 0,
  "units": [
    { "id": 5156, "multiplier": 0.3, "name": "قوطی کبریت", "foodId": 2126 },
    { "id": 8358, "multiplier": 0.01, "name": "گرم", "foodId": 2126 }
  ],
  "source": "کرفس",
  "sources": [
    { "provider": "karafs", "providerId": "61fba399a2e0b9c74e6d2be3", "fetchedAt": "2026-10-19T21:24:20.716Z" },
    { "provider": "zireh", "providerId": "3487", "fetchedAt": "2026-10-19T21:24:20.716Z" }
  ],
  "micros": { "transFat": 0.167 },
  "barcodes": ["6260074001318"],
  "image": "https://ghorme-sabzi-data.figfit.ir/images/2126.jpg",
  "nature": "سرد و تر"
}
```

## Coverage

| Metric | Count |
|---|---|
| Foods | 18,129 |
| Serving-unit rows | 69,345 |
| From Zireh (`زیره`) | 12,903 |
| From Karafs (`کرفس`) | 3,724 |
| From Mankan (`مانکن`) | 1,502 |
| With `sources` | 18,117 |
| With `micros` | 2,384 |
| With `barcodes` | 1,564 |
| With `image` | 14,960 |
| With `description` | 371 |
| With `nature` | 4,915 |

## Usage

Suitable for food search, nutrition applications, data analysis, and Persian-language NLP projects. Nutritional values, units, and conversion multipliers should be validated before use. Missing values occur (`0` or empty for legacy columns, absent or `null` for added fields).

## License

Database & data: [ODbL 1.0](LICENSE.md) — the same license used by [arak-bus-data](https://github.com/amirparsadd/arak-bus-data). Attribution and share-alike apply when conveying the database or adaptations of it; see `LICENSE.md` for the full terms.

---

Published by [Fig Fit](https://figfit.ir).
