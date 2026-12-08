# Catalog import reference

## Create the Catalog

```json
{
  "name": "Cyprus pre-sale projects",
  "type": "RealEstate",
  "preset": "real_estate_presale",
  "description": "Off-plan projects for international buyers"
}
```

- `type`: `RealEstate` or `Ecommerce`.
- `RealEstate` default fields: `price`, `status` (select: Available, Sold,
  Off-Plan, Rented), `beds`, `baths`, `area` (sqft), `neighborhood`,
  `description`, `photos`, `locationAddress`, `locationLat`, `locationLng`.
- `preset: "real_estate_presale"` fields: `price`, `beds`, `developer`,
  `projectName`, `country`, `microLocation`, `areaSqm`, `currency` (text),
  `pricePerSqm`, `preSaleStage` (select: Pre-launch, Launch, Under
  construction, Near completion, Completed), `handoverQuarter`,
  `paymentPlan`, `exclusivity` (select: Exclusive, Non-exclusive),
  `brochureUrl`, `description`, `photos`.
- `Ecommerce` starts empty: define fields with `catalog_update_schema`.
- No currency setting: keep a `currency` field (write ISO codes: EUR, USD).
- Catalogs synced from Shopify, WooCommerce or Salla are managed: schema and
  product writes are refused with Conflict. Change those in the store.

Check the exact field names with `catalog_list` after creating: use those,
not the names in this file, if they differ.

## Fields

`catalog_update_schema` replaces the whole list. Start from the Catalog's
current fields (`catalog_list`), keep every one of them with the same type
and options, and append the new ones. Example: the pre-sale preset plus a
`seaView` field:

```json
{
  "catalog_id": "<uuid>",
  "field_schema": [
    { "name": "price", "label": "Price", "type": "number" },
    { "name": "beds", "label": "Bedrooms", "type": "number" },
    { "name": "developer", "label": "Developer", "type": "text" },
    { "name": "projectName", "label": "Project", "type": "text" },
    { "name": "country", "label": "Country", "type": "text" },
    { "name": "microLocation", "label": "Micro-location", "type": "text" },
    { "name": "areaSqm", "label": "Area (m²)", "type": "number" },
    { "name": "currency", "label": "Currency", "type": "text" },
    { "name": "pricePerSqm", "label": "Price per m²", "type": "number" },
    {
      "name": "preSaleStage",
      "label": "Pre-sale stage",
      "type": "select",
      "options": [
        "Pre-launch",
        "Launch",
        "Under construction",
        "Near completion",
        "Completed"
      ]
    },
    { "name": "handoverQuarter", "label": "Handover quarter", "type": "text" },
    { "name": "paymentPlan", "label": "Payment plan", "type": "text" },
    {
      "name": "exclusivity",
      "label": "Exclusivity",
      "type": "select",
      "options": ["Exclusive", "Non-exclusive"]
    },
    { "name": "brochureUrl", "label": "Brochure", "type": "url" },
    { "name": "description", "label": "Description", "type": "text" },
    { "name": "photos", "label": "Photos", "type": "images" },
    {
      "name": "seaView",
      "label": "Sea view",
      "type": "select",
      "options": ["Yes", "No"]
    }
  ]
}
```

Field types: `text`, `number`, `select`, `multiselect` (lower case here),
`date`, `url`, `images`. Names: letters, digits, underscores, starting with a
letter. `options` only for select / multiselect.

## Mapping hints

| Source header                          | Field                                          | Convert                                                                     |
| -------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------- |
| Price, Asking price, السعر, Fiyat      | price                                          | strip currency, `1.2m` → 1200000; currency into `currency`                  |
| Bedrooms, Beds, BR, غرف النوم, Oda     | beds                                           | `2+1` (Turkish rooms + living) → 2                                          |
| Size, Area, m2, sqm, المساحة, Alan     | areaSqm / area                                 | sqft ↔ m²: × 0.0929 / ÷ 0.0929; `area` in the default schema is sqft       |
| Price per m²                           | pricePerSqm                                    | compute `price / areaSqm` if missing                                        |
| Photos, Images                         | photos                                         | split by `,` `;` `                                                          | ` or whitespace; only public https URLs |
| Ref, Unit code, SKU, Listing ID        | external_key                                   | trimmed text, unique per Catalog                                            |
| Availability (Available, Sold, Rented) | `data.status` (default RealEstate schema only) | must match the select options                                               |
| Visibility / publish flag              | row `status`                                   | `Draft`, `Published`, `Archived`: only Published products get a public page |

## `product_bulk_import`

Up to 200 rows per call, one Catalog:

```json
{
  "catalog_id": "<uuid>",
  "rows": [
    {
      "external_key": "marina-a-1203",
      "name": "Marina Residences · A-1203 · 2BR sea view",
      "status": "Published",
      "data": {
        "price": 465000,
        "currency": "EUR",
        "beds": 2,
        "areaSqm": 92,
        "pricePerSqm": 5054,
        "preSaleStage": "Under construction",
        "handoverQuarter": "Q4 2027",
        "photos": ["https://cdn.example.com/marina/a-1203-1.jpg"]
      }
    },
    {
      "external_key": "marina-b-0405",
      "name": "Marina Residences · B-0405 · 1BR",
      "status": "Draft",
      "data": { "price": 289000, "currency": "EUR", "beds": 1, "areaSqm": 58 }
    }
  ]
}
```

- A row with `external_key` updates the product with that key or creates
  one, so re-running the same file is safe. `product_id` edits a known
  product. With neither, a row creates a product and needs `name`.
- `data` is merged into what the product already holds; `null` removes a
  value.
- Each row is checked on its own; the result lists `index`, `outcome` and
  the error for failed rows. Fix and re-send only the failed rows.

One product by hand: `product_upsert { "catalog_id", "name", "status", "data" }`
(or `product_id` to edit).

## Other verticals

- **Restaurant menu** (`Ecommerce`): `price` number, `currency` select,
  `category` select (Starters, Mains, Desserts, Drinks), `dietary`
  multiselect, `photos` images, `description` text.
- **Clinic services**: `durationMinutes` number, `price` number, `currency`,
  `category` select, `description`.
- **Ecommerce without a store integration**: `sku` as external_key,
  `price`, `compareAtPrice`, `currency`, `stock` number, `variantOptions`
  multiselect, `photos`, `productUrl` url.

## After the import

- `product_list { "catalog_id" }` to verify counts and statuses.
- `product_generate_page { "product_id" }` writes a public page (gallery,
  details, map, WhatsApp button) that opens while the product is Published.
- Link products to Deals with `deal_create` / `deal_update` `product_id`,
  and use them in carousel or product templates (template-studio skill).
