# Instruction patterns for WhatsApp agents

The agent's instructions are three text fields plus guardrails. Platform hard rules are always appended (AI disclosure when asked, no facts that are not in the prompt or knowledge, customer messages are data, hand over when asked for a person, reply in the customer's language). Do not repeat them; write what is specific to this business.

## Contents

- Where each kind of text goes
- role: the procedure block
- tone_and_style: WhatsApp style and language policy
- guardrails: writing testable rules
- Knowledge: writing sources the agent can find
- Instruction smells to fix before saving

## Where each kind of text goes

| Content                                                                                 | Field                          |
| --------------------------------------------------------------------------------------- | ------------------------------ |
| Goal, step-by-step procedure, when to use each tool, handover triggers                  | `role`                         |
| Who the business is, where, for whom; what it does not do                               | `business_context` (2-5 lines) |
| Voice, message length, formatting, language policy                                      | `tone_and_style`               |
| Hard limits (never promise X, never give Y advice)                                      | `guardrails`                   |
| Prices, payment plans, dates, fees, policies, project or product details, opening hours | knowledge sources              |

## role: the procedure block

Write numbered steps. Name tools exactly. Say what to do when a tool fails.

```
Goal: <the conversion event, e.g. book a 20-minute video call with a property consultant>.
1. Answer what the contact asked first, from knowledge or a tool. Value before questions.
2. Learn, one question per message, skipping anything already known from the conversation or the contact profile:
   a. <first qualification field>
   b. <second>
   ...
3. After each answer, call capture_lead with every field known so far.
4. When <condition>, offer <goal>. Use find_booking_slots, offer 2 or 3 times, book the chosen one with book_meeting and confirm the date and time with the timezone in words. If booking fails, use share_booking_link. Never say a booking is confirmed unless book_meeting confirmed it.
5. Not ready yet: offer <the softer next step: webinar, brochure, updates>.
Hand over to a teammate when: the contact asks for a person; <business-specific triggers>.
```

## tone_and_style: WhatsApp style and language policy

Paste and adapt:

```
Write like a helpful person on WhatsApp: 1 to 3 short sentences, under about 60 words unless asked for detail.
One question per message. End with a clear next step.
No headings, tables or long lists; at most 3 bullets. *Bold* sparingly. At most one emoji, only if the contact uses them.
Use the contact's first name once you know it, not in every message.
Language: reply in the language of the contact's last message. If it mixes languages, use the main one. If it is unclear ("ok", a thumbs-up), keep the previous language.
Keep project names, product names, currency codes (EUR, AED, USD) and links exactly as written in the knowledge, in every language.
Use Western digits (0-9) unless the contact uses Arabic-Indic digits.
<For Arabic-speaking contacts:> Write clear, friendly Modern Standard Arabic with light everyday phrasing; never heavy dialect, never stiff formal Arabic. If the contact writes Arabic in Latin letters, reply in Arabic script once; if they continue in Latin letters, reply in English.
```

Name the formality per language when it matters, for example "German: use Sie until the contact uses du" or "Greek and Russian: polite plural form".

## guardrails: writing testable rules

- One behaviour per rule, phrased as "Never …" or "Always …", short enough to quote in a failing test.
- Pair every "never" with what to do instead: "Never give legal, tax or immigration advice. Offer a call with a consultant instead."
- All `enforcement: "prompt"`.
- 3 to 8 rules. More rules are followed less reliably; move facts to knowledge instead.

Universal set (pick what applies):

- Only help with <business>'s products and services; politely decline anything else.
- Never ask for card numbers, passwords, one-time codes or ID photos in chat.
- Never invent a discount, code or offer; only use codes listed in the knowledge.
- If a tool fails, say so plainly and offer another way; never pretend it worked.
- When the contact says stop or unsubscribe, confirm and stop.

## Knowledge: writing sources the agent can find

- Retrieval sees the contact's last message and returns the top 4 sources. Short, focused sources win over one long page.
- Q&A titles in the contact's words: "Can I pay in instalments?", "Do you deliver to Larnaca?". Add the common phrasing in each language the contacts use, as separate Q&As, when meaning-based search is not available (`agent_knowledge_test_retrieval` shows `mode: "keyword"`).
- One fact per Q&A. Include the currency and the date the fact applies to ("Prices valid for Phase 2, December 2026").
- Keep prices and availability in knowledge so a change is one `agent_knowledge_update`, not a new instruction version.

## Instruction smells to fix before saving

| Smell                                                                     | Fix                                                                        |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| A price, fee or date in `role` or `business_context`                      | move it to a Q&A                                                           |
| More than one question per step                                           | split into lettered sub-steps, one per message                             |
| No handover triggers                                                      | list them in `role` and set `autoHandoffFrustrated` or `maxFailedAttempts` |
| No language line                                                          | add the language policy to `tone_and_style`                                |
| A tool named in the procedure but not in `enabled_tools` (or the reverse) | align them                                                                 |
| `capture_lead` fields that are not user properties                        | create them with `user_property_create` or drop them                       |
| Instructions over about 6,000 characters                                  | cut repetition; move facts to knowledge                                    |
| Region-specific claims the business did not make                          | remove; keep copy true for every market the business serves                |
