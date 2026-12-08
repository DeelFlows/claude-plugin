# Carousels, Products, media and Flows

## Contents

1. Media rules (headers and cards)
2. Products Carousel (`carousel.product_ids`)
3. Custom carousel (`carousel.cards`)
4. Single-Product Card (`single_product_id`)
5. FLOW buttons
6. Call on WhatsApp button
7. Not available, and what to do instead

## 1. Media rules

- Every media file is a **public, permanent https `media_url`**. DeelFlows uploads it to Meta at submit time and links to it on every send. There is no upload tool and no Meta handle input: if the Operator attaches a file in the chat, ask them to host it (their website, CDN, or a Catalog Product photo via `product_upsert`) and give you the link.
- `template_save_draft` **downloads each link once** (public addresses only, no redirects, 8 seconds) and blocks the save when it answers an error (403, 404), serves a web page instead of the file, has the wrong type, or is over the size limit. A timeout only warns (`MediaNotVerified`). This catches the problem before it costs a daily submission.
- Good sources: a Catalog Product photo (`product_list` → `data.photos`), or a file on the Operator's own site or CDN. Refused or risky: Meta CDN links copied from WhatsApp (`*.fbcdn.net`, `*.whatsapp.net`; they expire within days), signed links (S3 `X-Amz-Expires`; warning), Google Drive and Dropbox preview pages (a web page, not the file; on Dropbox use `?dl=1`).
- Formats: IMAGE as .jpg or .png (≤ 5 MB; WebP, GIF and HEIC are refused), VIDEO as .mp4 with H.264 + AAC (≤ 16 MB), DOCUMENT as .pdf (≤ 100 MB).
- The media is the sample Meta reviews. A Journey `send_template` step or `broadcast_prepare` passes the real file per send in `header_media`, so one media template can serve many projects or products (`copywriting-library.md` §2).
- Recommended shapes from Meta's 2026 guide: a single image at a wide 1.91:1 to 12:7 ratio, a video at portrait 5:7, carousel images at 17:10. Keep the subject centred, because carousels crop.
- If `template_submit` still fails on media (`details.reason` UpstreamFailed, "answered HTTP 403"), the link stopped being readable after the save. Save again with another `media_url` and submit the new confirmation; no daily submission was used.

## 2. Products Carousel (`carousel.product_ids`)

Use it to show 2–10 Catalog Products: listings, projects, units or store items.

1. Call `catalog_list`, then `product_list`. Pick Products that each have a photo, and note their `product_id` and `page_url`.
2. Save with no `header_text`, `header_media`, `footer` or top-level `buttons`:

```json
{
  "name": "matching_projects_en",
  "language": "en",
  "category": "MARKETING",
  "template_group_key": "matching_projects",
  "body": "Hi {{firstName}}, here are new projects that match your search. Swipe to compare and tap Details for floor plans. Reply STOP to opt out.",
  "carousel": {
    "product_ids": ["<product_id 1>", "<product_id 2>", "<product_id 3>"],
    "card_bodies": [
      "*Marina Bay* Limassol, 2-bed from EUR 320,000",
      "*Akropolis View* Athens, 1-bed from EUR 210,000",
      "*Spree Lofts* Berlin, studios from EUR 290,000"
    ],
    "card_buttons": [
      {
        "type": "URL",
        "text": "Details",
        "url": "https://agency.example/projects/{product_id}?utm_source=whatsapp"
      },
      { "type": "QUICK_REPLY", "text": "Interested" }
    ]
  },
  "variable_examples": { "firstName": "Layla" }
}
```

- `card_bodies` is optional. If you leave it out, each card shows `*Product name*` plus one short detail. A long description is replaced by the name alone. Each body is ≤ 160 characters.
- `card_buttons` (1–2, required by Meta) go on every card. In a URL, `{product_id}` becomes each card's Product id. A url of exactly `{product_page_url}` becomes the Product's public DeelFlows page (the `page_url` from `product_list`). The Product must be Published, so use `product_generate_page` first.
- A card's link is fixed when the template is created. Changing a Product later does not change an approved card.

## 3. Custom carousel (`carousel.cards`)

Use it for lifestyle images or videos, or for links that are not Products.

```json
{
  "name": "summer_menu_en",
  "language": "en",
  "category": "MARKETING",
  "body": "Hi {{firstName}}, our summer menu is here. Swipe for two new dishes, available until 31 August. Reply STOP to opt out.",
  "carousel": {
    "cards": [
      {
        "header": {
          "format": "IMAGE",
          "media_url": "https://restaurant.example/menu/sea-bass.jpg"
        },
        "body": "*Grilled sea bass* with lemon and herbs",
        "buttons": [
          { "type": "QUICK_REPLY", "text": "Book a table" },
          {
            "type": "URL",
            "text": "Menu",
            "url": "https://restaurant.example/menu"
          }
        ]
      },
      {
        "header": {
          "format": "IMAGE",
          "media_url": "https://restaurant.example/menu/mezze.jpg"
        },
        "body": "*Summer mezze* for two to share",
        "buttons": [
          { "type": "QUICK_REPLY", "text": "Book a table" },
          {
            "type": "URL",
            "text": "Menu",
            "url": "https://restaurant.example/menu"
          }
        ]
      }
    ]
  },
  "variable_examples": { "firstName": "Selin" }
}
```

Rules: 2–10 cards. All cards use the same header format, the same button types in the same order, and 1–2 buttons each (QUICK_REPLY, URL, PHONE_NUMBER). Card body ≤ 160 characters. MARKETING only. The bubble body stays short (≤ 200 characters), tells the reader to swipe, and ends with "Reply STOP to opt out" because a carousel has no footer. The card count is fixed at creation. Carousels crop images to a wide 17:10 frame: keep the subject centred.

## 4. Single-Product Card (`single_product_id`)

Use it to put one Product in the spotlight.

- Pass `single_product_id`. The Product's first photo becomes the IMAGE header. If you omit `body`, it becomes `*Name*` plus one detail. Otherwise, write your own body.
- Footer and buttons work as usual (URL to the product page, QUICK_REPLY "Reserve", PHONE_NUMBER "Call an advisor").
- `header_text` or `header_media` replaces the photo (you get an `IgnoredInput` warning). Do not combine it with `carousel`.

```json
{
  "name": "back_in_stock_linen_shirt_en",
  "language": "en",
  "category": "MARKETING",
  "single_product_id": "<product_id>",
  "body": "Good news, {{firstName}}: the *Linen Overshirt* is back in stock in all sizes. Reserve yours before the weekend.",
  "footer": "Reply STOP to opt out",
  "buttons": [
    {
      "type": "URL",
      "text": "Shop now",
      "url": "https://shop.example/p/linen-overshirt"
    },
    { "type": "QUICK_REPLY", "text": "Unsubscribe" }
  ],
  "variable_examples": { "firstName": "Noura" }
}
```

## 5. FLOW buttons

Use a FLOW button for structured answers inside WhatsApp: lead qualification (budget, timeline, unit type), webinar registration, booking a consultation slot.

1. `flow_list`: only Flows with `status: "Published"` and a `meta_flow_id` work. If none fits, build one with `flow_create` and, after the Operator approves, publish it with `flow_publish`; an `UnknownFlow` issue means exactly this step is missing.
2. Add one button: `{ "type": "FLOW", "text": "Check availability", "flow_id": "<flow uuid>" }`. Leave `navigate_screen` out: DeelFlows opens the Flow's first screen, using the screen id the Flow was published with. To open a later screen, pass its `key` from `flow_list` (`include_definition: true`); an unknown screen comes back as an `UnknownFlow` issue that lists the valid ids. Use `"flow_action": "data_exchange"` only for endpoint-driven Flows, and then without `navigate_screen`.
3. At most one FLOW button per template, and only at the top level (not on carousel cards).
4. Submitted answers come back as the `DFWhatsAppFlowSubmitted` event, which a Journey can branch on.

## 6. Call on WhatsApp button

`whatsapp_call_button: true` adds WhatsApp's "Call on WhatsApp" button: one tap
starts a WhatsApp voice call to the business. Use it for consultant calls,
clinic questions and support (see `copywriting-library.md` §5 E).

- It is the only button: no `buttons`, no carousel. Use a PHONE_NUMBER button when you also need quick replies.
- The WhatsApp number needs WhatsApp Calling enabled in Meta Business Manager; the save warns, so confirm it with the Operator.
- Templates made in the dashboard as "call permission" show `whatsapp_call_button: true` in `template_list`. Pass it again when editing them, or the save refuses (it would drop the button).

## 7. Not available, and what to do instead

| Wanted                                   | Instead                                                                                                     |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| LOCATION header (a map pin)              | Address as fixed text plus a URL button to the map, or a PHONE_NUMBER button.                               |
| FLOW button on carousel cards            | A top-level FLOW button on a single-media template, or URL buttons on the cards.                            |
| Uploading a file attached in the chat    | Ask the Operator to host it and share the link, or add it as a Catalog Product photo with `product_upsert`. |
| Editing an Approved template             | A versioned copy (`<name>_v2`), submitted and then used by Journeys and Broadcasts.                         |
| Limited-time offer countdown             | A real end date in _bold_ in the body plus COPY_CODE.                                                       |
| A unique coupon per contact in COPY_CODE | `{{couponCode}}` in the body (a user property filled by the Operator's system).                             |
| Catalog / multi-product (MPM) buttons    | A Products Carousel with URL buttons.                                                                       |
| One-time password (AUTHENTICATION)       | The Operator's auth provider. Not a DeelFlows template.                                                     |
| More than 10 cards                       | Split into themed carousels, or link to a page.                                                             |
