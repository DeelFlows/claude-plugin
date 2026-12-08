# Tool arguments (exact shapes)

Shapes come from the TypeBox schemas in
`packages/api-server/src/mcp/tools/templates.*.ts`. Unknown fields are
rejected, and no tool takes a Workspace id.

## Contents

1. template_list
2. template_save_draft
3. template_submit
4. Self-heal table

## 1. template_list (read)

```json
{ "search": "webinar" }
{ "status": "Rejected" }
{ "template_id": "<uuid>" }
{ "template_group_key": "webinar_reminder" }
{ "status": "Approved", "limit": 20, "cursor": "<next_cursor>" }
```

- Without `template_id` or `template_group_key` you get **summaries**: the body cut to 280 characters (`body_truncated: true`), button types and labels, the header, `variables`, `card_count`, no samples or card contents. 50 per page by default.
- With `template_id` or `template_group_key` (or `"detail": "full"`) you get everything `template_save_draft` needs: `variable_examples`, `buttons` with `url`, `phone_number`, `code` (COPY_CODE), `flow_id`, `navigate_screen`, and `cards`. 10 per page by default.
- Output: `templates`, `detail`, `total`, `has_more`, `next_cursor` (pass it as `cursor` while `has_more` is true).
- Each template: `template_id`, `name`, `status` (Draft | PendingReview | Approved | Rejected | Disabled), `category`, `language`, `template_group_key`, `meta_template_name`, `rejection_reason`, `quality_score`, `body`, `variables`, `header` (`format`, `text`, or `has_media`, `media_url`, `media_url_durable`), `footer`, `buttons`, `whatsapp_call_button`, `card_count`, `updated_at`.
- `media_url_durable: false` means the stored link is a temporary Meta CDN copy or a signed link. When editing, ask the Operator for a permanent link instead of passing it back.

## 2. template_save_draft (write; never reaches Meta)

Every field (an illustration, not one valid template: give only one header and
either buttons or the call button):

```json
{
  "template_id": "<uuid, only to edit a Draft or Rejected template>",
  "name": "viewing_reminder_en",
  "language": "en",
  "category": "UTILITY",
  "template_group_key": "viewing_reminder",
  "header_text": "Your viewing on {{viewingDate}}",
  "header_media": {
    "format": "IMAGE | VIDEO | DOCUMENT",
    "media_url": "https://..."
  },
  "body": "Hi {{firstName}}, ...",
  "footer": "Reply STOP to opt out",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Confirm" },
    {
      "type": "URL",
      "text": "Open",
      "url": "https://agency.example/v/{{viewingRef}}",
      "url_example": "8f2k"
    },
    {
      "type": "PHONE_NUMBER",
      "text": "Call the office",
      "phone_number": "+35799123456"
    },
    { "type": "COPY_CODE", "code": "WELCOME10" },
    { "type": "FLOW", "text": "Book a slot", "flow_id": "<flow uuid>" }
  ],
  "whatsapp_call_button": false,
  "carousel": {
    "cards": [
      {
        "header": { "format": "IMAGE", "media_url": "https://..." },
        "body": "...",
        "buttons": [{ "type": "QUICK_REPLY", "text": "Interested" }]
      }
    ],
    "product_ids": ["<uuid>"],
    "card_bodies": ["..."],
    "card_buttons": [
      {
        "type": "URL",
        "text": "Details",
        "url": "https://agency.example/projects/{product_id}"
      }
    ]
  },
  "single_product_id": "<product uuid>",
  "variable_examples": {
    "firstName": "Layla",
    "viewingDate": "Thu 12 Dec, 6:00 PM"
  },
  "allow_removing_parts": false
}
```

Rules:

- One header: `header_text` or `header_media` (or the Product photo of `single_product_id`).
- `carousel` takes `cards` or `product_ids`, and has no header, footer, top-level buttons or call button.
- `whatsapp_call_button: true` adds WhatsApp's "Call on WhatsApp" button and must be the only button. The number needs WhatsApp Calling on in Meta Business Manager.
- `template_group_key: null` removes the key; leaving it out keeps the stored one.
- `body` may be omitted only with `single_product_id`.
- COPY_CODE has no `text` (WhatsApp fixes the label); `code` is the real code everyone receives, ≤ 20 characters, no spaces. `example` is its older name: pass one of them.
- FLOW: leave out `flow_action` (default `navigate`) and `navigate_screen` (default: the first screen).
- `url_example` is the sample value of the tag at the end of `url`, not a full link.

Output: `template_id`, `saved`, `created`, `name`, `meta_name`, `language`,
`template_group_key`, `category`, `body` (echo it to submit), `preview`
{ `header`, `header_media`, `body`, `footer`, `buttons`, `cards` }, `variables`
[{ `name`, `source` (user_property | global_shortcode | event_property |
unknown), `example` }], `issues`, `warnings` [{ `field`, `code`, `message`,
`index?`, `path?` }], `available_merge_tags` (only with an unknown tag),
`confirmation_id`, `confirmation_expires_at`, `next_step`.

## 3. template_submit (commit; reaches Meta)

```json
{
  "confirmation_id": "<from the save>",
  "template_name": "<name from the save>",
  "language": "<language from the save>",
  "body": "<body from the save, character for character>"
}
```

Output: `template_id`, `meta_template_name`, `already_submitted`, `next_step`.
Errors before Meta come back as `InvalidInput` with `details.reason` (the cause)
and `details.reached_meta: false`; they use no daily submission.

## 4. Self-heal table

| Result                                                                   | Do this                                                                                                                                        |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `saved: false` with `issues`                                             | Fix every issue (use `path`), then save the **whole** template again.                                                                          |
| `MissingMedia` "answered HTTP 403/404"                                   | The link is private or gone. Ask for a public link that opens in a private browser window.                                                     |
| `MediaFormatMismatch` "serves a web page"                                | A Drive/Dropbox/website preview page. Ask for the direct file link (on Dropbox `?dl=1`).                                                       |
| `TooLong` on a media header                                              | The file is over 5 MB (image), 16 MB (video) or 100 MB (PDF). Ask for a compressed file.                                                       |
| `InvalidUrl` "Meta CDN link"                                             | A copied WhatsApp/Facebook link that expires. Use the original file.                                                                           |
| `MediaNotVerified` warning                                               | The check timed out. Ask the Operator to open the link before you submit.                                                                      |
| `UnknownMergeTag`                                                        | Pick from `available_merge_tags`. Do not guess near-matches; ask if unsure.                                                                    |
| `EventOnlyMergeTag` warning                                              | Fine for a Journey triggered by that event. For a Broadcast, use a user property or fixed text.                                                |
| `OptOutNotAutomatic` warning                                             | Relabel the button `Stop` or `Unsubscribe`, or have the Journey handle that reply.                                                             |
| `VariantMismatch` warning                                                | Align merge tags, header format and button order with the other languages, or use another group key.                                           |
| `UnknownFlow`                                                            | Publish the Flow with `flow_publish` (or build it with `flow_create` first), or fix `navigate_screen` to an id the message lists.              |
| Error "language ... Use ar"                                              | Use the suggested code (`details.suggestions`).                                                                                                |
| Error "a name Meta reads as the same" / "already has this name"          | Choose another name, or pass that `template_id` to edit it.                                                                                    |
| Error "This template has ... which this edit leaves out"                 | Read it with `template_list` (`template_id`) and pass those parts again. `allow_removing_parts: true` only if the Operator wants them removed. |
| Error "Only a template that is Draft or Rejected can be edited"          | Save a versioned copy (`<name>_v2`, own `template_group_key`), submit it, then point Journeys and Broadcasts at it.                            |
| Error "... which an assistant cannot edit" (LOCATION, CATALOG, MPM, OTP) | Edit it in the dashboard.                                                                                                                      |
| `confirmation_id: null`, `next_step` says submission is off              | Saved only. An Operator submits it from the dashboard.                                                                                         |
| Submit `details.reason` ConfirmationExpired / ConfirmationInvalid        | Save again (same content), show the preview, use the new confirmation. No submission was used.                                                 |
| Submit `details.reason` ConfirmationMismatch                             | Copy `name`, `language` and `body` exactly from the save. No submission was used.                                                              |
| Submit `details.reason` UpstreamFailed (media wording)                   | Fix `media_url`, save, submit the new confirmation. No submission was used.                                                                    |
| Submit `UpstreamFailed` "Meta did not accept the template"               | Read Meta's explanation, make the smallest fix, save, submit. This one counted.                                                                |
| Submit `RateLimited`                                                     | Today's 5 are used. Drafts stay saved; submit tomorrow.                                                                                        |
| `template_list` shows Rejected                                           | Map `rejection_reason` with `meta-approval-rules.md` §3, fix, save, submit. Never resubmit unchanged content.                                  |
