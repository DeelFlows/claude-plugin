# WhatsApp Flows (in-chat Forms)

A WhatsApp Flow is a form that opens inside WhatsApp from a template button.
Use it to qualify leads (budget, timeline, purpose), book a slot, collect
consent, or take a survey, with answers saved straight onto the Subscriber.

## Contents

- [Build order](#build-order)
- [Components](#components)
- [Field bindings](#field-bindings)
- [Example: buyer profile](#example-buyer-profile)
- [Using the answers](#using-the-answers)
- [Pitfalls](#pitfalls)

## Build order

1. `flow_list` for an existing Flow to reuse; `workspace_get` ->
   `user_properties` for properties to bind to.
2. `flow_create` with `name`, `screens` and `field_bindings`. It saves a Draft
   and returns `publish_issues`; fix them with `flow_update`.
3. `flow_publish` without `confirmation_id` returns a preview (screens,
   inputs, `new_user_properties`). After the Operator says yes, call again
   with the `confirmation_id`. Publishing sends the Flow to Meta and cannot
   be undone.
4. A template with a FLOW button: `template_save_draft` with a button
   `{"type":"FLOW","text":"Tell us what you need","flow_id":"<published flow_id>"}`,
   then `template_submit`.
5. Send that template from a Broadcast or a Journey `send_template` step.
6. React to answers in a Journey (see [Using the answers](#using-the-answers)).
   Read raw answers with `flow_responses_list`.

## Components

| Component                                  | Fields                                                                      | Notes                                                                    |
| ------------------------------------------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| TextHeading, TextSubheading, TextBody      | text                                                                        | Display only                                                             |
| TextInput                                  | name, label, input_type text / number / email / phone / password / passcode |                                                                          |
| TextArea                                   | name, label                                                                 | Free text                                                                |
| DatePicker                                 | name, label                                                                 | Saves a date                                                             |
| Dropdown, RadioButtonsGroup, CheckboxGroup | name, label, options [{value, title}]                                       | At least one option                                                      |
| OptIn                                      | name, label                                                                 | A consent checkbox                                                       |
| Footer                                     | label                                                                       | The button. Every screen ends with one; the last screen's Footer submits |

Every input needs a `name` unique in the Flow. Keep it to one or two screens
and at most five questions: every extra field loses people.

## Field bindings

`{screen_key, component_name, input_type, mode, property_name, options?}`
saves an answer to a user property on submit.

| Component                   | input_type                             |
| --------------------------- | -------------------------------------- |
| TextInput, TextArea         | text (or number, email, phone)         |
| DatePicker                  | date                                   |
| Dropdown, RadioButtonsGroup | select (`options` = the option values) |
| CheckboxGroup               | multiSelect                            |
| OptIn                       | boolean                                |

- `mode: "createNew"` creates the property when the Flow is published.
- `mode: "existing"` writes to a property the Workspace has; the exact name
  from `workspace_get`. A misspelled name is refused.
- **Consent**: an `OptIn` bound with `mode: "existing"` to `subscribed`
  records marketing consent for that Subscriber. This is the right way to
  collect Opt-in inside WhatsApp.

## Example: buyer profile

The `flow_create` input below works as it is (real estate; swap the options
for clinic services, menu preferences or product sizes in other verticals).

```json
{
  "name": "Buyer profile",
  "screens": [
    {
      "key": "PROFILE",
      "title": "Your search",
      "components": [
        {
          "type": "RadioButtonsGroup",
          "name": "budget_band",
          "label": "Budget",
          "required": true,
          "options": [
            { "value": "under_300k", "title": "Under 300k" },
            { "value": "300k_1m", "title": "300k to 1M" },
            { "value": "1m_plus", "title": "Over 1M" }
          ]
        },
        {
          "type": "DatePicker",
          "name": "move_date",
          "label": "When do you plan to buy?"
        },
        {
          "type": "OptIn",
          "name": "marketing_ok",
          "label": "Send me new project launches"
        },
        { "type": "Footer", "label": "Send" }
      ]
    }
  ],
  "field_bindings": [
    {
      "screen_key": "PROFILE",
      "component_name": "budget_band",
      "input_type": "select",
      "mode": "createNew",
      "property_name": "budget_band",
      "options": ["under_300k", "300k_1m", "1m_plus"]
    },
    {
      "screen_key": "PROFILE",
      "component_name": "move_date",
      "input_type": "date",
      "mode": "createNew",
      "property_name": "move_date"
    },
    {
      "screen_key": "PROFILE",
      "component_name": "marketing_ok",
      "input_type": "boolean",
      "mode": "existing",
      "property_name": "subscribed"
    }
  ]
}
```

## Using the answers

- Each submission records the event `DFWhatsAppFlowSubmitted`, with
  `response.<component name>` for every answer (for example
  `response.budget_band`).
- **Route on bound properties, not on the event.** Make Segments on the
  bound user properties (e.g. `budget_band` is `1m_plus`), then in a Journey
  use `wait` 300 (Segments recompute a few minutes after the answers land)
  followed by `split_segment`. The `form_qualification_to_deal` blueprint does this.
- A Journey triggered by `DFWhatsAppFlowSubmitted` starts for **every**
  Flow's submissions: the event does not say which Flow it came from. With
  more than one Flow, trigger on a Segment of a property only this Flow
  sets, or guard the first step with a `split_segment` on it.
- Answers that are not bound are only in the event and in
  `flow_responses_list`.

## Pitfalls

- A FLOW button needs a **Published** Flow; a Draft is refused.
- Publishing is irreversible; to change a published Flow, create a new one
  and point a new template at it.
- `subscribed` must be bound to an `OptIn`, never to a text field.
- Health, ID or payment data does not belong in a Flow unless the business
  has a lawful basis and the Subscriber knows why it is asked.
- Write labels in the Subscriber's language; one Flow per language when the
  audience is mixed (en, ar, tr...). Arabic labels read right to left, but
  option values stay plain ASCII keys.
