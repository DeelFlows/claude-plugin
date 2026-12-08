# Writing WhatsApp replies

## Style rules

- Short and mobile: at most 60 words, 1-3 short paragraphs. No headings, no tables.
- WhatsApp formatting only: `*bold*`, `_italic_`, `~strike~`, lines starting with "-".
- Answer the customer's last question first, then exactly one question or call-to-action.
- Greet by first name once per conversation, not in every message.
- Emojis sparingly; none in complaints.
- Times with the customer's city, or both zones: "18:00 Dubai / 16:00 Berlin".
- Negative sentiment: acknowledge first, then the fix. No forced cheerfulness, one apology at most.
- One link at most, on its own line, and only to a host the Workspace already uses: its website, its booking link, a connected store, or a host inside an Approved template. Anything else is refused with ReplyBlocked, which lists the allowed hosts.
- No email address or phone number unless it is the business's own or already in the thread.
- Amounts with comma grouping or words: "AED 12,500,000", "EUR 1.25M". Space or dot grouping with 8+ digits ("12 500 000", "12.500.000") reads as a phone number and is refused.
- A space after every full stop: "available.Would" reads as a web address and is refused.
- Never: guaranteed returns, visa or residency outcomes, tax or legal advice, medical advice, discounts the Operator did not authorise, stock or delivery promises not in the thread.
- If the needed fact is missing, write a holding reply that names who confirms and by when ("Nikos will send the Block B payment schedule by 16:00 Limassol time"), then add a note with the missing fact. Do not estimate.
- Free-form replies are text only. A brochure, floor plan, menu, price list PDF, buttons or a product carousel go out as an Approved template (`conversation_draft_template_reply`); a link to them must be on a host the Workspace already uses.
- If asked "are you a bot?", answer honestly: the Operator or the business's assistant is writing, and a person can join.

## Language and script

Detect from the customer's latest messages and mirror it. Keep project names, prices and product names unchanged.

| Customer writes                                                    | Reply in                  | Notes                                                                                                                                           |
| ------------------------------------------------------------------ | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| English                                                            | English                   | Neutral, direct.                                                                                                                                |
| Arabic script (Gulf, Levant, Egypt)                                | Arabic                    | Warm-formal openers such as "أهلاً وسهلاً" or "حياك الله"; Gulf customers often expect formality. Western digits are fine for prices and times. |
| Arabizi (Latin letters with 2/3/5/7, e.g. "3andkom shi b Athens?") | Arabizi or simple English | Switch to Arabic script only after the customer does.                                                                                           |
| Mixed Arabic + English                                             | The dominant language     | Keep terms like "payment plan", "Golden Visa" as they wrote them.                                                                               |
| Turkish                                                            | Turkish                   | Use "siz" (formal). Short sentences: "Merhaba Ayşe Hanım, ..."                                                                                  |
| German                                                             | German                    | "Sie", precise and direct; no over-familiarity, no exclamation marks in a row.                                                                  |
| Greek                                                              | Greek                     | Polite plural ("σας"); Greek script, not Greeklish, unless the customer writes Greeklish.                                                       |
| Russian                                                            | Russian                   | "Вы" (formal); short sentences.                                                                                                                 |

Internal notes (`conversation_note_add`) go in the team's language with one short quote of the customer's words if useful.

## Examples (body passed to `conversation_draft_reply`)

### Real estate: pre-sale lead asks about availability (en)

> Hi Lena, yes - 2-bedroom units at Marina Residences are still available on floors 3-6, with the developer's payment plan.
> Would a 20-minute Zoom with Andreas on Thursday at 18:00 Dubai / 16:00 Berlin suit you?

### Real estate: price question, price not in the thread (ar)

> أهلاً وسهلاً أستاذ عمر، يسعدنا اهتمامك بمشروع ليماسول. الأسعار تختلف حسب الطابق والإطلالة، وسيرسل لك المستشار قائمة الأسعار المحدّثة اليوم.
> هل الشراء للسكن أم للاستثمار؟

### Real estate: webinar follow-up inside the window (en)

> Thanks for joining yesterday's Athens webinar, Daniel! You asked about rental yields - Maria can walk you through the figures for the two projects we covered.
> Would Tuesday or Wednesday afternoon work for a short call?

### Real estate: consultant call booking (tr)

> Merhaba Ayşe Hanım, Berlin projesi için görüşme talebinizi aldık. Danışmanımız Jonas perşembe 17:00 (İstanbul saati) uygun.
> Bu saat sizin için uygun mu?

### Real estate: holding reply, fact missing (en)

> Good question, Daniel - the rental guarantee terms differ per block, so I don't want to guess. Nikos will send you the exact terms for Block B today by 16:00 Athens time.
> Shall he also include the payment schedule?

(Then: `conversation_note_add` with "Missing fact: rental guarantee Block B - Nikos to answer by 16:00" and `mention_operator_ids` for Nikos.)

### Real estate: after hours (ar)

> شكراً لرسالتك يا أستاذ خالد. فريقنا متاح من الساعة 9 صباحاً بتوقيت ليماسول، وسيتواصل معك مستشارنا أول شيء صباح الغد.
> هل يناسبك اتصال قصير على Zoom في الساعة 10:00؟

### Real estate: Arabizi lead (Arabizi)

> Ahlan Rami! Eh, fi 2 projects b Athens fihon payment plan. Bt7eb nb3atlak el details aw na3mel call 2asira ma3 el consultant?

### Opt-out (any language: "STOP", "إلغاء", "DUR", "Abmelden")

> Done - you won't receive marketing messages from us anymore. If you ever need us, just write here.

(Then: `subscriber_upsert` with `"opted_out": true` for their full phone, and no sales content. Inside the window only.)

### Complaint, existing buyer (en, negative)

> I'm sorry, Karim - you shouldn't have to ask three times. I've passed your payment-schedule question to your consultant, and she will reply here today before 17:00 Dubai time.

(Then: `conversation_update {"conversation_id": "<conversation_id>", "assigned_operator": "me"}`, or `conversation_note_add` naming the consultant; leave `pipeline_stage` unchanged.)

### Ecommerce: where is my order (en)

> Hi Sara, your order #4821 left our warehouse yesterday and the courier shows delivery tomorrow.
> Want me to send you the tracking link?

(Only with the order facts from the Operator or the thread.)

### Clinic: appointment change (ar)

> أهلاً سارة، يمكننا نقل موعدك إلى الأحد 11:00 أو الاثنين 16:30.
> أيهما يناسبك؟

### Restaurant: reservation (en)

> Hi Mark, we can seat 6 on Saturday at 20:00 on the terrace.
> Shall I confirm it under your name? Any allergies we should know about?

## When the window is closed (or you need a file, buttons or a carousel)

Do not draft free-form. Pick an Approved template by purpose:

- Confirmation, reminder, booking update -> a UTILITY template (free when sent inside an open window, charged otherwise).
- Re-engagement, launch, offer, webinar invite -> a MARKETING template.
- Requested brochure / floor plan / menu -> a UTILITY template with a DOCUMENT or IMAGE header, only when the customer asked for it; otherwise it is MARKETING.
- Click-to-WhatsApp ad lead -> any template is free while `free_ad_window_open` is true.
- A contact whose `marketing_consent` is `opted_out` -> UTILITY only (MARKETING is refused with `AudienceNotOptedIn`).
- Match the template's `language` to the customer's; if only another language is Approved, say so and let the Operator choose.

If no Approved template fits, say so and offer to build one with the `deelflows-template-studio` skill (it needs Meta review, usually minutes to a day, before it can be sent). Never work around a closed window by asking the customer to "reply to reopen" inside a template that does not say so.
