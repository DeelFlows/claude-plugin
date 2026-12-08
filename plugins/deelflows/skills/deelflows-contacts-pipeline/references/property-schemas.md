# User property schemas

`user_property_create` input:

```json
{
  "name": "budgetMax",
  "type": "number",
  "display_name": "Max budget",
  "description": "Upper budget in budgetCurrency. Filled by the webinar form and the AI agent."
}
```

Types: `text`, `number`, `boolean`, `phone`, `email`, `date`, `datetime`,
`select`, `multiSelect` (`options` required for the last two, refused for the
rest). There is no url type: use `text`. The name is saved camelCase and is
also the `{{merge tag}}` in templates. Type and options cannot change later;
`user_property_update { "property_id", "display_name"?, "description"? }`
only edits labels.

Choosing a type:

| Need                                | Type        | Why                                                |
| ----------------------------------- | ----------- | -------------------------------------------------- |
| Budget, score, count, area          | number      | `greater_than` etc. work; "450k" imports as 450000 |
| Appointment, consultation, check-in | datetime    | `within_next` / `within_past` for reminders        |
| Birthday, due date                  | date        | `day_month`, `between`                             |
| One answer from a list              | select      | exact match; keep options short and stable         |
| Several answers                     | multiSelect | `has_any` / `has_all` / `has_none`                 |
| Free notes                          | text        | equality only, so avoid it for anything you filter |

Keep option spellings language-neutral (English values) and translate the
labels in the template or Flow. A Contact who answers in Arabic or Turkish is
mapped to the same option by the AI agent or Flow.

## Real estate: resale and pre-sale (international buyers)

```json
[
  {
    "name": "buyerType",
    "type": "select",
    "options": ["Investor", "End user", "Both"],
    "display_name": "Buyer type"
  },
  { "name": "budgetMax", "type": "number", "display_name": "Max budget" },
  {
    "name": "budgetCurrency",
    "type": "select",
    "options": ["EUR", "USD", "GBP", "AED", "SAR", "TRY"],
    "display_name": "Budget currency"
  },
  {
    "name": "preferredLocations",
    "type": "multiSelect",
    "options": [
      "Limassol",
      "Paphos",
      "Larnaca",
      "Nicosia",
      "Athens",
      "Dubai",
      "Istanbul"
    ],
    "display_name": "Preferred locations"
  },
  {
    "name": "propertyType",
    "type": "multiSelect",
    "options": [
      "Apartment",
      "Villa",
      "Townhouse",
      "Penthouse",
      "Land",
      "Commercial"
    ]
  },
  { "name": "bedroomsMin", "type": "number", "display_name": "Min bedrooms" },
  {
    "name": "purchaseTimeline",
    "type": "select",
    "options": [
      "0-3 months",
      "3-6 months",
      "6-12 months",
      "12+ months",
      "Browsing"
    ]
  },
  {
    "name": "financing",
    "type": "select",
    "options": [
      "Cash",
      "Mortgage pre-approved",
      "Needs mortgage",
      "Installment plan"
    ]
  },
  {
    "name": "residencyGoal",
    "type": "select",
    "options": ["Golden Visa", "Permanent residency", "None", "Unsure"]
  },
  {
    "name": "interestedProject",
    "type": "select",
    "options": ["Marina Residences", "Hillside Villas"]
  },
  { "name": "nationality", "type": "text" },
  {
    "name": "language",
    "type": "select",
    "options": ["en", "ar", "tr", "el", "ru", "de", "fr"]
  },
  {
    "name": "leadSource",
    "type": "select",
    "options": [
      "Meta ad",
      "Click-to-WhatsApp",
      "Webinar",
      "Website",
      "Referral",
      "Portal",
      "Event"
    ]
  },
  {
    "name": "webinarStatus",
    "type": "select",
    "options": ["Registered", "Attended", "No-show", "Replay"]
  },
  {
    "name": "consultationAt",
    "type": "datetime",
    "display_name": "Consultation time"
  },
  { "name": "leadScore", "type": "number" },
  {
    "name": "leadTemperature",
    "type": "select",
    "options": ["Hot", "Warm", "Cold"]
  },
  { "name": "leadOwner", "type": "text", "display_name": "Agent" },
  { "name": "leadCreatedAt", "type": "datetime" },
  { "name": "crmId", "type": "text", "display_name": "CRM record id" }
]
```

Notes:

- Use the currency of the listing, not a conversion, and keep it in
  `budgetCurrency`. Arabic-speaking buyers often state budgets in AED or SAR,
  Turkish buyers in TRY, USD or EUR: ask which.
- `nationality` is a property, not the phone's country: an expat with a +971
  number may be Indian, British or Egyptian.
- Pre-sale cycles run months: `purchaseTimeline` drives nurture cadence.
- Rentals: add `moveInDate` (date), `rentBudgetMonthly` (number), `furnished`
  (select), `tenancyLength` (select).

## Clinics (dental, aesthetics, physio)

```json
[
  {
    "name": "treatmentInterest",
    "type": "multiSelect",
    "options": [
      "Cleaning",
      "Whitening",
      "Implants",
      "Invisalign",
      "Botox",
      "Fillers",
      "Physio"
    ]
  },
  { "name": "appointmentAt", "type": "datetime" },
  { "name": "lastVisitAt", "type": "datetime" },
  { "name": "nextDueAt", "type": "date", "display_name": "Recall due" },
  { "name": "branch", "type": "select", "options": ["Downtown", "Marina"] },
  { "name": "insuranceProvider", "type": "text" },
  { "name": "language", "type": "select", "options": ["en", "ar", "tr"] }
]
```

Keep clinical detail out of DeelFlows: interest and schedule only.

## Restaurants

```json
[
  { "name": "birthday", "type": "date" },
  { "name": "visitsCount", "type": "number" },
  { "name": "lastVisitAt", "type": "datetime" },
  { "name": "branch", "type": "select", "options": ["Marina", "Old Town"] },
  {
    "name": "dietary",
    "type": "multiSelect",
    "options": ["Vegetarian", "Vegan", "Halal", "Gluten-free", "Nut allergy"]
  },
  { "name": "partySizeUsual", "type": "number" },
  { "name": "reservationAt", "type": "datetime" }
]
```

## Ecommerce

Store integrations (Shopify, WooCommerce, Salla) already send order and
checkout events; add only what the store doesn't know:

```json
[
  { "name": "ordersCount", "type": "number" },
  { "name": "totalSpent", "type": "number" },
  { "name": "lastOrderAt", "type": "datetime" },
  {
    "name": "favoriteCategory",
    "type": "select",
    "options": ["Women", "Men", "Kids", "Home"]
  },
  { "name": "size", "type": "select", "options": ["XS", "S", "M", "L", "XL"] },
  { "name": "vip", "type": "boolean" }
]
```

## Agencies (managing client Workspaces)

Each client is its own Workspace. Agree a shared core schema (`leadSource`,
`leadScore`, `leadTemperature`, `language`, `leadOwner`, `crmId`) so
reports and recipes carry across clients.

## Setting values on one Contact

```json
{
  "subscribers": [
    {
      "phone": "+35799123456",
      "properties": {
        "buyerType": "Investor",
        "budgetMax": "450k",
        "preferredLocations": "Limassol, Paphos",
        "consultationAt": "2026-12-14T10:00:00Z"
      },
      "add_tags": ["webinar-dec-2026"]
    }
  ],
  "on_existing": "update"
}
```

Reserved names that are refused in `properties`: `subscribed`,
`whatsapp_opt_out`, `tags`, `userGroup`, `phone`, `id`.
