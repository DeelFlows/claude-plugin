# Contact import reference

## `subscriber_import_csv` arguments

Preview (saves nothing):

```json
{
  "csv": "Phone,Name,Budget,Locations,Timeline,Consultation,Tags\n+357 99 123456,Lena,450k,\"Limassol; Paphos\",0-3 months,2026-12-14 10:00,webinar-dec-2026",
  "column_mapping": {
    "Phone": "phone",
    "Name": "firstName",
    "Budget": "budgetMax",
    "Locations": "preferredLocations",
    "Timeline": "purchaseTimeline",
    "Consultation": "consultationAt",
    "Tags": "tags"
  },
  "default_country_code": "CY",
  "duplicate_strategy": "update",
  "consent": {
    "source": "Limassol launch webinar registration form",
    "collected_at": "2026-12-01T00:00:00Z",
    "note": "Form checkbox: agree to receive WhatsApp updates"
  }
}
```

Confirm: identical arguments plus `"confirmation_id": "<from preview>"`.

- `column_mapping` targets: `phone`, a user property name, `tags`,
  `user_group`, `skip`. Unmapped headers are skipped.
- `duplicate_strategy`: `update` (fill and overwrite the mapped values) or
  `skip` (leave existing Contacts untouched). There is no "merge only empty
  fields".
- Tags cells split on `,` `;` `|`. Add one batch tag (e.g.
  `import-2026-12-webinar`) to every row so the batch is easy to find:
  add a `Tags` column if the file has none.

## Header synonyms

| Target             | English                            | Arabic                                   | Turkish                     |
| ------------------ | ---------------------------------- | ---------------------------------------- | --------------------------- |
| phone              | phone, mobile, whatsapp, cell, tel | الهاتف، الجوال، رقم الواتساب، رقم الهاتف | telefon, cep, gsm, whatsapp |
| firstName          | first name, name, given name       | الاسم، الاسم الأول                       | ad, isim                    |
| lastName           | last name, surname                 | اسم العائلة، الكنية                      | soyad                       |
| email              | email, e-mail                      | البريد الإلكتروني                        | e-posta                     |
| budgetMax          | budget, max budget                 | الميزانية                                | bütçe                       |
| preferredLocations | location, area, city               | المنطقة، المدينة                         | bölge, şehir, konum         |
| nationality        | nationality                        | الجنسية                                  | uyruk                       |

## Phones

The preview normalises to E.164 (`+` country code number):

- `00` prefix → `+`; `(0)` after a code (`+44 (0)7700…`) dropped; trunk `0`
  dropped when the default country applies.
- Arabic-Indic and Persian digits (`٠١٢…`, `۰۱۲…`) converted.
- Spreadsheet damage handled: `="0501234567"`, a leading `'`, and several
  numbers in one cell (the first is used).
- A national number that already starts with the calling code is not
  doubled (`35799123456` with default CY stays `+35799123456`).

Phone problems (the preview's `invalid_rows` gives `row`, `column` and
`reason`; `subscriber_import_status` also gives a `code`):

| Reason starts with                                                            | code                   | Fix                                                           |
| ----------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------- |
| "The phone is empty." (also `-`, `N/A`)                                       | `missing_phone`        | Drop the row or find the number                               |
| "The phone has no country code."                                              | `missing_country_code` | Set `default_country_code`, or add codes for mixed countries  |
| "The phone is not a valid number"                                             | `invalid_phone`        | Check the source; often a landline, a typo or a missing digit |
| "The phone was saved by a spreadsheet in scientific notation" (`9.71501E+11`) | `invalid_phone`        | The digits are lost: re-export the column as text             |
| "The same phone is on line N"                                                 | `duplicate_row`        | Merge the two rows; only the first is imported                |

## Values by property type

| Type        | Accepted                                                                             | Refused                                                                             |
| ----------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- | ------------------------ |
| number      | `450000`, `450k`, `1.2m`, `€450,000`, `450.000,50`, `AED 1,200,000`                  | `450.000` (ambiguous), text                                                         |
| boolean     | yes/no, true/false, 1/0, y/n, نعم/لا, evet/hayır                                     | anything else                                                                       |
| date        | `2026-12-14`, `14/12/2026` (day first), `14.12.2026`                                 | `12/14/2026` reads as invalid month                                                 |
| datetime    | `2026-12-14T10:00:00Z`, `2026-12-14 10:00` (no zone = UTC), or a date (midnight UTC) | `14/12/2026 10:00` (day-first with a time), free text like "next Tuesday"           |
| select      | one option, any case                                                                 | values not in options (options are fixed: normalise the cell to an existing option) |
| multiSelect | options separated by `,` `;` `                                                       | `                                                                                   | any value not in options |
| email       | a valid address                                                                      |                                                                                     |

A refused cell makes the row invalid; the reason names the column, target
and type, e.g. `Column "Budget" (budgetMax, number): Not a number. Write
digits only, for example 450000 or 12.5.` Only the first refused cell of a
row is reported, so re-preview after fixing.

Because select and multiSelect options can't be extended, check the distinct
values in those columns **before** creating the property, and normalise
spellings (e.g. `limassol`, `Limasol`, `ليماسول` → `Limassol`) in the CSV.

## After the import

- `created`, `updated`, `skipped`, `failed` + `failed_rows` (≤ 5,000 rows),
  or a queued job:

```json
{ "import_job_id": "<uuid>" }
```

`subscriber_import_status` returns `status` (`queued`, `running`,
`completed`, `failed`), `processed_rows` of `total_rows`, counts, `errors` (row, column, code, reason, up to
200), `has_error_file` and `next_step`. The dashboard's import page lets
the Operator download the error rows as CSV, fix them and re-import.

- Imported Contacts are **Not opted in**. Ways they become Opted in: they
  reply to or tap a button on a utility or service message, submit a
  WhatsApp Flow with an opt-in question, or the website form posts to
  REST `POST /api/v1/contacts` with `subscribed: true`. An Operator can also
  import with consent from the dashboard.

## Small edits instead of a file

Up to 50 Contacts: `subscriber_upsert`:

```json
{
  "subscribers": [
    {
      "phone": "+971501234567",
      "properties": {
        "firstName": "Omar",
        "budgetMax": "1.2m",
        "budgetCurrency": "AED"
      },
      "add_tags": ["dubai-expo"]
    },
    {
      "phone": "+905321234567",
      "properties": { "firstName": "Elif", "language": "tr" },
      "add_tags": ["dubai-expo"]
    }
  ],
  "on_existing": "update"
}
```

If it returns `confirmation`, show it and call `subscriber_apply` with the
copied `confirmation_id`, `subscriber_count`, `journey_names` and
`broadcast_names`.

## REST alternative (CRM or scripts)

`POST /api/v1/contacts/import` (async job, poll
`GET /api/v1/contacts/import/{jobId}`, errors at
`GET /api/v1/contacts/import/{jobId}/errors.csv`), or
`POST /api/v1/contacts/bulk` (up to 1,000 per call, with `consentSource`).
See the crm-integrator skill.
