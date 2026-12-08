# Journey blueprints (valid journey_save_draft JSON)

Every `spec` below compiles: CI swaps the placeholders for ids and runs the
same compiler `journey_save_draft` uses (`blueprints.test.ts`), and checks
that no blueprint draws a skip, stale-Segment or missing-consent warning.
The same payload is served live at `deelflows://blueprints/journeys`.

## How to use a blueprint

1. Replace placeholders: `<<template:x>>` with a template id from
   `template_list` (or draft it with `template_save_draft`, then
   `template_submit`), `<<segment:x>>` with a Segment id from `segment_list`
   (or `segment_preview` -> `segment_create`), `<<agent:x>>` with an AI Agent
   id from `agent_list`. `<<segment:opted_in>>` is one Segment per Workspace
   whose only condition is `{"type":"opted_in"}`: the consent guard in front
   of every MARKETING send.
2. Rename custom events (`LeadCreated`, `ConsultBooked`, `WebinarRegistered`,
   ...) to what the Workspace already uses (`event_list`). For a new one, call
   `event_define` with the properties the steps read (dates as type `date`),
   and give the user the `how_to_send` snippet it returns for their CRM,
   booking or webinar tool.
3. Stages: use the exact names from `pipeline_stages_get` (defaults: New, Contacted, Viewing, Proposal, Won, Lost).
4. Create every listed user property with `user_property_create` (exact
   name; `journey_save_draft` refuses `set_user_property` or a
   `user_property` date wait on a property the Workspace does not have).
5. Swap example `media_url`s for the business's real https files (every
   IMAGE / VIDEO / DOCUMENT header template needs `header_media`).
6. Pass the blueprint's `can_run_multiple` with the spec.
7. Cut steps the user does not need. Fewer, better-timed messages beat more.

## Contents

- [real_estate_inbound_lead](#real_estate_inbound_lead) - real estate
- [consult_call_reminders](#consult_call_reminders) - real estate, agencies, clinics, B2B demos
- [webinar_countdown](#webinar_countdown) - real estate investor webinars, education, SaaS
- [real_estate_long_nurture](#real_estate_long_nurture) - real estate (3-12 month cycles)
- [form_qualification_to_deal](#form_qualification_to_deal) - real estate, clinics, agencies, B2B
- [ecommerce_abandoned_checkout](#ecommerce_abandoned_checkout) - ecommerce (Shopify; swap names for WooCommerce / Salla)
- [ecommerce_post_purchase](#ecommerce_post_purchase) - ecommerce
- [clinic_appointment](#clinic_appointment) - clinics, salons, service businesses
- [restaurant_visit_feedback](#restaurant_visit_feedback) - restaurants, cafes, hospitality
- [welcome_series](#welcome_series) - all

## real_estate_inbound_lead

**For:** real estate. **Goal:** Consult call booked within 14 days. **Exit:** Replied (the AI Agent already owns the chat), or moved to slow nurture. **can_run_multiple:** `true`.

**Events to define first** (`event_define`):

- `LeadCreated` (project, source, language, budget), sent by CRM / website form / portal webhook (or MetaLeadCreated for Meta lead ads)

**Segments:**

- opted_in: opted_in only

**Templates:**

- lead_ack (UTILITY: confirms THEIR enquiry about {{project}}, no offer; quick replies: Send brochure / Book a call / Not now)
- lead_nudge_1 (MARKETING, IMAGE header: one project photo + one fact; quick replies Brochure / Call me / Stop)

```json
{
  "trigger": {
    "type": "event",
    "event": "LeadCreated"
  },
  "steps": [
    {
      "type": "deal_upsert",
      "match": "create",
      "stage": "New",
      "title": "WhatsApp lead"
    },
    {
      "type": "add_tags",
      "tags": ["lead"]
    },
    {
      "type": "send_template",
      "template_id": "<<template:lead_ack>>",
      "name": "Instant reply"
    },
    {
      "type": "assign_agent",
      "mode": "ai_agent",
      "agent_id": "<<agent:lead_qualifier>>"
    },
    {
      "type": "deal_upsert",
      "match": "update_latest_open",
      "stage": "Contacted"
    },
    {
      "type": "wait",
      "seconds": 7200
    },
    {
      "type": "split_event",
      "event": "DFWhatsAppMessageReplied",
      "name": "Replied within 2h?",
      "if_true": [
        {
          "type": "add_tags",
          "tags": ["engaged"]
        }
      ],
      "if_false": [
        {
          "type": "wait_local_time",
          "hour": 10,
          "days_of_week": [1, 2, 3, 4, 5]
        },
        {
          "type": "split_segment",
          "segment_id": "<<segment:opted_in>>",
          "name": "Opted in to marketing?",
          "if_true": [
            {
              "type": "send_template",
              "template_id": "<<template:lead_nudge_1>>",
              "header_media": {
                "format": "IMAGE",
                "media_url": "https://cdn.example.com/project/hero.jpg"
              }
            },
            {
              "type": "wait",
              "seconds": 172800
            },
            {
              "type": "split_event",
              "event": "DFWhatsAppMessageReplied",
              "if_true": [
                {
                  "type": "add_tags",
                  "tags": ["engaged"]
                }
              ],
              "if_false": [
                {
                  "type": "add_tags",
                  "tags": ["nurture-slow"]
                }
              ]
            }
          ],
          "if_false": [
            {
              "type": "add_tags",
              "tags": ["call-to-qualify"]
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** Speed to lead: the acknowledgement goes out within a minute and the AI Agent owns the conversation from that moment, so a reply after 2 minutes is answered in seconds (the 2 h split only decides whether to nudge). lead_ack stays UTILITY only while it just confirms their enquiry; a MARKETING version must move inside the opted_in split. Leads who are not opted in get no marketing nudge: tag call-to-qualify for a consultant call. Leads from Click-to-WhatsApp ads wrote first: answer in the Inbox / AI Agent (free entry-point window) instead of this Journey. Tag nurture-slow feeds real_estate_long_nurture.

## consult_call_reminders

**For:** real estate, agencies, clinics, B2B demos. **Goal:** Attended the call. **Exit:** Attended, no-show handled, or rebooked (the new booking's run takes over). **can_run_multiple:** `true`.

**Events to define first** (`event_define`):

- `ConsultBooked` (start_at (date, ISO), start_local (text, already formatted in the client's time zone), join_url, consultant), sent by Booking tool / CRM (Cal.com, Calendly, Zoom, own CRM)
- `ConsultAttended` (no properties), sent by Zoom / CRM after the call

**Templates:**

- booking_confirm (UTILITY: {{consultant}}, {{start_local}}, URL button with {{join_url}}, 'reply to reschedule')
- reminder_24h (UTILITY, quick replies: I'll attend / Reschedule)
- reminder_1h (UTILITY, URL button with the join link)
- post_call_recap (UTILITY: next steps you agreed on the call, reservation form / floor plans; no new offer)
- no_show_rebook (UTILITY: 'sorry we missed you, pick a new time')

```json
{
  "trigger": {
    "type": "event",
    "event": "ConsultBooked"
  },
  "steps": [
    {
      "type": "send_template",
      "template_id": "<<template:booking_confirm>>"
    },
    {
      "type": "deal_upsert",
      "match": "update_latest_open",
      "stage": "Viewing"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": -86400,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:reminder_24h>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": -3600,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:reminder_1h>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": 7200,
      "if_past": "send_now"
    },
    {
      "type": "split_event",
      "event": "ConsultBooked",
      "name": "Rebooked since this booking?",
      "if_true": [
        {
          "type": "add_tags",
          "tags": ["rescheduled"]
        }
      ],
      "if_false": [
        {
          "type": "split_event",
          "event": "ConsultAttended",
          "if_true": [
            {
              "type": "deal_upsert",
              "match": "update_latest_open",
              "stage": "Proposal"
            },
            {
              "type": "send_template",
              "template_id": "<<template:post_call_recap>>"
            }
          ],
          "if_false": [
            {
              "type": "add_tags",
              "tags": ["no-show"]
            },
            {
              "type": "send_template",
              "template_id": "<<template:no_show_rebook>>"
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** if_past skip makes a late booking skip the 24h reminder instead of sending it at once. Each ConsultBooked event starts its own run. Reschedules: the CRM sends ConsultBooked again for the new time, which starts a new run with the right reminders; the old run cannot be cancelled (there are no exit conditions yet), so it may still send its 24h / 1h reminders for the OLD time if they fall before the new one. The 'Rebooked since this booking?' split stops the old run from sending a false no-show message. Keep reminder copy safe for that case ('If this time changed, ignore this message') or tell the Operator. Named tags such as {{start_local}} fill from the event properties of the same name: send start_local already formatted in the client's own time zone.

## webinar_countdown

**For:** real estate investor webinars, education, SaaS. **Goal:** Attended, then booked a 1:1 consult. **Exit:** Consult booked. **can_run_multiple:** `true`.

**Events to define first** (`event_define`):

- `WebinarRegistered` (webinar_id, webinar_title, start_at (date), start_local, join_url, replay_url), sent by Webinar tool (Zoom, WebinarJam, Livestorm) or landing page
- `WebinarAttended` (webinar_id), sent by Webinar tool after the session
- `ConsultBooked` (start_at), sent by Booking tool

**Segments:**

- opted_in: opted_in only

**Templates:**

- webinar_confirm, webinar_reminder_4d, webinar_reminder_1d (quick replies: I'll be there / Send me the replay), webinar_reminder_1h, webinar_live_now: all UTILITY, factual, no promo
- webinar_replay_consult (UTILITY: replay link + 'Book a 1:1' URL button)
- webinar_followup_offer (MARKETING)
- webinar_no_show_replay (UTILITY)

```json
{
  "trigger": {
    "type": "event",
    "event": "WebinarRegistered"
  },
  "steps": [
    {
      "type": "send_template",
      "template_id": "<<template:webinar_confirm>>"
    },
    {
      "type": "add_tags",
      "tags": ["webinar-registered"]
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": -345600,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:webinar_reminder_4d>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": -86400,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:webinar_reminder_1d>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": -3600,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:webinar_reminder_1h>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": 0,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:webinar_live_now>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "start_at",
      "offset_seconds": 10800,
      "if_past": "send_now"
    },
    {
      "type": "split_event",
      "event": "WebinarAttended",
      "if_true": [
        {
          "type": "send_template",
          "template_id": "<<template:webinar_replay_consult>>"
        },
        {
          "type": "wait",
          "seconds": 172800
        },
        {
          "type": "split_event",
          "event": "ConsultBooked",
          "if_false": [
            {
              "type": "wait_local_time",
              "hour": 11,
              "days_of_week": [1, 2, 3, 4]
            },
            {
              "type": "split_segment",
              "segment_id": "<<segment:opted_in>>",
              "if_true": [
                {
                  "type": "send_template",
                  "template_id": "<<template:webinar_followup_offer>>"
                }
              ]
            }
          ]
        }
      ],
      "if_false": [
        {
          "type": "add_tags",
          "tags": ["webinar-no-show"]
        },
        {
          "type": "send_template",
          "template_id": "<<template:webinar_no_show_replay>>"
        }
      ]
    }
  ]
}
```

**Notes:** Someone registering 2 hours before gets only the confirm, 1h and live-now messages because each earlier wait uses if_past skip (skip also skips the template right after it). Every WebinarRegistered event starts its own run, so one Journey serves a monthly webinar series: send webinar_id and start_at per session. split_event WebinarAttended is true for ANY attendance since this run started, so with overlapping sessions run one Journey per webinar instead. Reminders to registrants stay UTILITY only if they are factual; the follow-up offer is MARKETING and goes to opted-in attendees only.

## real_estate_long_nurture

**For:** real estate (3-12 month cycles). **Goal:** Re-engaged lead hands to a consultant. **Exit:** Replied, or dormant after two silent touches. **can_run_multiple:** `false`.

**Segments:**

- nurture_slow: tag has_any [nurture-slow] AND opted_in
- replied_last_24h: whatsapp_activity replied within_hours 24 (a narrow window, so a reply from before this run does not count)

**Templates:**

- project_update (MARKETING, IMAGE or VIDEO header: construction progress, one fact, quick replies Interested / Later / Stop)
- financing_guide (MARKETING, DOCUMENT header: payment plan / residency guide PDF)

```json
{
  "trigger": {
    "type": "segment",
    "segment_id": "<<segment:nurture_slow>>"
  },
  "steps": [
    {
      "type": "wait_local_time",
      "hour": 10,
      "days_of_week": [2, 3, 4]
    },
    {
      "type": "send_template",
      "template_id": "<<template:project_update>>",
      "header_media": {
        "format": "IMAGE",
        "media_url": "https://cdn.example.com/project/progress-q4.jpg"
      }
    },
    {
      "type": "wait_for_segment",
      "segment_id": "<<segment:replied_last_24h>>",
      "timeout_seconds": 1209600,
      "if_joined": [
        {
          "type": "assign_agent",
          "mode": "ai_agent",
          "agent_id": "<<agent:lead_qualifier>>"
        },
        {
          "type": "deal_upsert",
          "match": "update_latest_open",
          "stage": "Contacted"
        },
        {
          "type": "remove_tags",
          "tags": ["nurture-slow"]
        }
      ],
      "if_timeout": [
        {
          "type": "wait",
          "seconds": 1209600
        },
        {
          "type": "wait_local_time",
          "hour": 10,
          "days_of_week": [2, 3, 4]
        },
        {
          "type": "send_template",
          "template_id": "<<template:financing_guide>>",
          "header_media": {
            "format": "DOCUMENT",
            "media_url": "https://cdn.example.com/project/payment-plan.pdf"
          }
        },
        {
          "type": "wait_for_segment",
          "segment_id": "<<segment:replied_last_24h>>",
          "timeout_seconds": 1209600,
          "if_joined": [
            {
              "type": "assign_agent",
              "mode": "ai_agent",
              "agent_id": "<<agent:lead_qualifier>>"
            },
            {
              "type": "remove_tags",
              "tags": ["nurture-slow"]
            }
          ],
          "if_timeout": [
            {
              "type": "remove_tags",
              "tags": ["nurture-slow"]
            },
            {
              "type": "add_tags",
              "tags": ["dormant"]
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** At most 2 marketing templates a month. The trigger Segment includes opted_in, which is the consent guard for every send here. wait_for_segment continues at once when the Subscriber is already in the Segment, so the reply window is 24 hours, not 14 days: an old reply does not skip the nurture. Facts not hype: price from, payment plan %, handover date; yields and residency claims only if legally accurate.

## form_qualification_to_deal

**For:** real estate, clinics, agencies, B2B. **Goal:** Qualified lead becomes a Deal with a consultant. **Exit:** Routed. **can_run_multiple:** `true`.

**Segments:**

- qualified_buyers: user property budget_band in (500k_1m, 1m_plus) AND timeline in (now, 3_months) - the properties the Form binds
- opted_in: opted_in only (the Form's OptIn component, bound to subscribed, records consent)

**Templates:**

- consult_invite (UTILITY reply to their request: booking URL button)
- brochure_followup (MARKETING, DOCUMENT header)

```json
{
  "trigger": {
    "type": "event",
    "event": "DFWhatsAppFlowSubmitted"
  },
  "steps": [
    {
      "type": "wait",
      "seconds": 300
    },
    {
      "type": "split_segment",
      "segment_id": "<<segment:qualified_buyers>>",
      "name": "Budget and timeline qualify?",
      "if_true": [
        {
          "type": "deal_upsert",
          "match": "update_latest_open",
          "stage": "Qualified"
        },
        {
          "type": "add_tags",
          "tags": ["qualified"]
        },
        {
          "type": "assign_agent",
          "mode": "ai_agent",
          "agent_id": "<<agent:lead_qualifier>>"
        },
        {
          "type": "send_template",
          "template_id": "<<template:consult_invite>>"
        },
        {
          "type": "webhook_call",
          "url": "https://crm.example.com/hooks/qualified-lead"
        }
      ],
      "if_false": [
        {
          "type": "split_segment",
          "segment_id": "<<segment:opted_in>>",
          "name": "Opted in to marketing?",
          "if_true": [
            {
              "type": "send_template",
              "template_id": "<<template:brochure_followup>>",
              "header_media": {
                "format": "DOCUMENT",
                "media_url": "https://cdn.example.com/project/brochure.pdf"
              }
            },
            {
              "type": "add_tags",
              "tags": ["nurture-slow"]
            }
          ],
          "if_false": [
            {
              "type": "add_tags",
              "tags": ["form-no-consent"]
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** Qualified is not in the default pipeline: add it with pipeline_stages_set, or use Contacted. The Form is a WhatsApp Flow (flow_create with field_bindings that save budget_band / timeline to user properties and an OptIn bound to subscribed, then flow_publish) sent in a template with a FLOW button. The 300 s wait lets the Segments recompute after the answers land. Every Form submission triggers this Journey (the event does not say which Form): if you run several Forms, make qualified_buyers depend on answers only this Form collects.

## ecommerce_abandoned_checkout

**For:** ecommerce (Shopify; swap names for WooCommerce / Salla). **Goal:** Order within 2 days. **Exit:** Ordered. **can_run_multiple:** `true`.

**Segments:**

- opted_in: opted_in only

**Templates:**

- cart_reminder_1 (MARKETING, IMAGE header, URL button ending in {{checkoutUrl}} (filled from the event), quick reply 'Need help?')
- cart_reminder_2 (MARKETING: objection handling: shipping, returns, reviews; no discount)

```json
{
  "trigger": {
    "type": "event",
    "event": "ShopifyCheckoutStarted"
  },
  "steps": [
    {
      "type": "wait",
      "seconds": 3600
    },
    {
      "type": "split_segment",
      "segment_id": "<<segment:opted_in>>",
      "name": "Opted in to marketing?",
      "if_true": [
        {
          "type": "split_event",
          "event": "ShopifyOrderCreated",
          "name": "Ordered within 1h?",
          "if_false": [
            {
              "type": "send_template",
              "template_id": "<<template:cart_reminder_1>>",
              "header_media": {
                "format": "IMAGE",
                "media_url": "https://shop.example.com/images/cart-hero.jpg"
              }
            },
            {
              "type": "wait",
              "seconds": 82800
            },
            {
              "type": "split_event",
              "event": "ShopifyOrderCreated",
              "if_false": [
                {
                  "type": "wait_local_time",
                  "hour": 11
                },
                {
                  "type": "send_template",
                  "template_id": "<<template:cart_reminder_2>>"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** WooCommerce: WooCommerceCheckoutStarted / WooCommerceOrderCreated. Salla: SallaCartAbandoned / SallaCartRecovered (+ SallaOrderCreated). Two touches fit the 3-level nesting limit with the consent guard; a third (incentive) touch goes in a second Journey or a Broadcast to a Segment of carts still open after 48 h. Never discount on touch 1; never send marketing templates to US (+1) numbers. Each checkout event starts its own run: if the store sends several per cart, the Subscriber may get duplicates (Salla's SallaCartAbandoned is sent once per cart).

## ecommerce_post_purchase

**For:** ecommerce. **Goal:** Review, then repeat purchase. **Exit:** End of sequence. **can_run_multiple:** `true`.

**Segments:**

- opted_in: opted_in only

**Templates:**

- order_confirm (UTILITY: order number, ETA - no promo)
- review_request (UTILITY feedback about THEIR order, no offer: quick replies Loved it / It's OK / Problem)
- replenish_reminder (MARKETING: reorder URL button)

```json
{
  "trigger": {
    "type": "event",
    "event": "ShopifyOrderCreated"
  },
  "steps": [
    {
      "type": "send_template",
      "template_id": "<<template:order_confirm>>"
    },
    {
      "type": "deal_upsert",
      "match": "create",
      "stage": "Won",
      "title": "Online order"
    },
    {
      "type": "wait",
      "seconds": 432000
    },
    {
      "type": "wait_local_time",
      "hour": 18,
      "days_of_week": [0, 1, 2, 3, 4, 6]
    },
    {
      "type": "send_template",
      "template_id": "<<template:review_request>>"
    },
    {
      "type": "wait",
      "seconds": 86400
    },
    {
      "type": "split_event",
      "event": "DFWhatsAppMessageReplied",
      "if_true": [
        {
          "type": "assign_agent",
          "mode": "ai_agent",
          "agent_id": "<<agent:support_concierge>>"
        }
      ],
      "if_false": [
        {
          "type": "wait",
          "seconds": 2160000
        },
        {
          "type": "wait_local_time",
          "hour": 11
        },
        {
          "type": "split_segment",
          "segment_id": "<<segment:opted_in>>",
          "if_true": [
            {
              "type": "send_template",
              "template_id": "<<template:replenish_reminder>>"
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** Replies route to the AI Agent first so a 'Problem' is caught before a public review. The Won stage must exist in pipeline_stages_get (the default pipeline has it). Time the replenishment wait to the product's real usage cycle.

## clinic_appointment

**For:** clinics, salons, service businesses. **Goal:** Patient shows up; recall at the treatment interval. **Exit:** End of sequence. **can_run_multiple:** `true`.

**Events to define first** (`event_define`):

- `AppointmentBooked` (appointment_at (date), appointment_local, doctor, location_url), sent by Booking system / practice software

**Segments:**

- opted_in: opted_in only

**Templates:**

- appointment_confirm (UTILITY)
- appointment_reminder_48h (UTILITY, quick replies Confirm / Reschedule)
- appointment_reminder_2h (UTILITY, location URL button)
- aftercare (UTILITY: care instructions)
- recall_due (MARKETING; UTILITY only when the patient asked for recalls)

**User properties to create first** (`user_property_create`; `journey_save_draft` refuses a property that does not exist):

- `last_visit_at` (date)

```json
{
  "trigger": {
    "type": "event",
    "event": "AppointmentBooked"
  },
  "steps": [
    {
      "type": "send_template",
      "template_id": "<<template:appointment_confirm>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "appointment_at",
      "offset_seconds": -172800,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:appointment_reminder_48h>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "appointment_at",
      "offset_seconds": -7200,
      "if_past": "skip"
    },
    {
      "type": "send_template",
      "template_id": "<<template:appointment_reminder_2h>>"
    },
    {
      "type": "wait_relative_date",
      "source": "event_property",
      "path": "appointment_at",
      "offset_seconds": 86400,
      "if_past": "send_now"
    },
    {
      "type": "send_template",
      "template_id": "<<template:aftercare>>"
    },
    {
      "type": "set_user_property",
      "property": "last_visit_at",
      "from_event_path": "appointment_at"
    },
    {
      "type": "wait",
      "seconds": 15552000
    },
    {
      "type": "wait_local_time",
      "hour": 10,
      "days_of_week": [1, 2, 3, 4, 5]
    },
    {
      "type": "split_segment",
      "segment_id": "<<segment:opted_in>>",
      "if_true": [
        {
          "type": "send_template",
          "template_id": "<<template:recall_due>>"
        }
      ]
    }
  ]
}
```

**Notes:** Health data is sensitive: keep reminders factual, never name the treatment in a template body unless the patient agreed. Reschedule/cancel replies land in the Inbox (assign_agent to a booking agent if one exists). A rebooked appointment is a new AppointmentBooked event and a new run.

## restaurant_visit_feedback

**For:** restaurants, cafes, hospitality. **Goal:** Feedback and a second visit within 30 days. **Exit:** End of sequence. **can_run_multiple:** `true`.

**Events to define first** (`event_define`):

- `VisitCompleted` (branch, bill_value), sent by POS / reservation system

**Segments:**

- opted_in: opted_in only

**Templates:**

- visit_feedback (UTILITY: about THEIR visit, quick replies Loved it / Could be better)
- comeback_offer (MARKETING, IMAGE header: dish of the week)

```json
{
  "trigger": {
    "type": "event",
    "event": "VisitCompleted"
  },
  "steps": [
    {
      "type": "wait",
      "seconds": 7200
    },
    {
      "type": "wait_local_time",
      "hour": 12
    },
    {
      "type": "send_template",
      "template_id": "<<template:visit_feedback>>"
    },
    {
      "type": "wait",
      "seconds": 1209600
    },
    {
      "type": "split_event",
      "event": "VisitCompleted",
      "if_false": [
        {
          "type": "wait_local_time",
          "hour": 11,
          "days_of_week": [3, 4]
        },
        {
          "type": "split_segment",
          "segment_id": "<<segment:opted_in>>",
          "if_true": [
            {
              "type": "send_template",
              "template_id": "<<template:comeback_offer>>",
              "header_media": {
                "format": "IMAGE",
                "media_url": "https://cdn.example.com/menu/dish-of-the-week.jpg"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

**Notes:** split_event VisitCompleted is true only for a later visit: it counts events after this run started, and the visit that triggered entry happened just before. Every visit starts its own run, so a regular may be in several runs at once: keep the comeback offer behind the 'no visit since' split.

## welcome_series

**For:** all. **Goal:** First conversion within 7 days. **Exit:** Converted. **can_run_multiple:** `false`.

**Segments:**

- new_opt_ins: opted_in AND joined recently
- customers: performed the Workspace's purchase/booking event at least once

**Templates:**

- welcome (MARKETING: who we are, what they get, how often, quick replies Browse / Talk to us / Stop)
- showcase (MARKETING, IMAGE header: best seller / featured listing / signature dish / top service)
- social_proof (MARKETING)

```json
{
  "trigger": {
    "type": "segment",
    "segment_id": "<<segment:new_opt_ins>>"
  },
  "steps": [
    {
      "type": "send_template",
      "template_id": "<<template:welcome>>"
    },
    {
      "type": "wait",
      "seconds": 172800
    },
    {
      "type": "wait_local_time",
      "hour": 11
    },
    {
      "type": "send_template",
      "template_id": "<<template:showcase>>",
      "header_media": {
        "format": "IMAGE",
        "media_url": "https://cdn.example.com/featured.jpg"
      }
    },
    {
      "type": "wait",
      "seconds": 259200
    },
    {
      "type": "split_segment",
      "segment_id": "<<segment:customers>>",
      "if_false": [
        {
          "type": "wait_local_time",
          "hour": 11
        },
        {
          "type": "send_template",
          "template_id": "<<template:social_proof>>"
        }
      ]
    }
  ]
}
```

**Notes:** The trigger Segment includes opted_in, which is the consent guard for these sends. Hand off to regular Broadcasts afterwards. Keep can_run_multiple false (welcome once).
