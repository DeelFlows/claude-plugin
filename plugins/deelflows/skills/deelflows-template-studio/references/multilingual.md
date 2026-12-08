# Multilingual templates

## Mechanics

- Make **one template per language**, each saved with its own `template_save_draft` call. Name them `<slug>_<lang>` (`webinar_reminder_en`, `webinar_reminder_ar`) and give them the same `template_group_key` (`webinar_reminder`). A Journey or Broadcast then sends each contact the variant in their language. `template_list` with `template_group_key` shows the whole set.
- Use `language` codes from Meta's list: `en`, `en_US`, `en_GB`, `ar`, `tr`, `de`, `el`, `ru`, `fr`, `es` and others. A regional Arabic code such as `ar_AE` is not accepted: the error names the closest accepted code (`details.suggestions`, here `ar`).
- The save compares each variant with the others of its `template_group_key` and warns (`VariantMismatch`) when merge tags, header format, buttons or card count differ, or when two variants share a language.
- Meta never translates and judges each variant on its own: category, samples and duplicates.
- **Budget:** 5 submissions per Workspace per day, counting every submission Meta receives. Five languages use the whole day, and one rejection then waits until tomorrow. Save and preview every variant, get approval for all of them, then submit the most important language first.

## Workflow

1. Write the **intent brief** once: goal, audience, offer, deadline, CTA, category.
2. Write each language **natively from the brief**. Do not translate the English output line by line, because idioms, word order and length differ.
3. Keep the same merge tags, buttons (types and order) and media across the variants, so a Journey can swap them freely.
4. Give native samples in each variant's `variable_examples` (`"firstName": "ليلى"` for Arabic, `"Ayşe"` for Turkish, `"Lukas"` for German).
5. Check each variant against every limit separately. Button labels in German and Russian get long; the limit is 25 characters.

## Arabic (RTL)

- Use Modern Standard Arabic that reads naturally across the Gulf and MENA, with a warm business register. Avoid word-for-word translations of English hooks.
- **Static text must be Arabic.** Latin project or brand names are fine mid-sentence. Do not start or end a line with a Latin word, a number or a merge tag, or WhatsApp's bidirectional rendering reorders it. Write `مشروع *Marina Bay* في ليماسول`, not a line that begins with `Marina Bay`.
- Use Western digits for prices, dates and codes, and write the currency as a word or code: `بسعر يبدأ من 320,000 يورو`. Write dates out in full: `الخميس 12 ديسمبر، 6:00 مساءً`.
- Greetings: `مرحباً {{firstName}}،` or `أهلاً {{firstName}}،`. Note the Arabic comma `،`.
- Buttons (≤ 25 characters): `احجز مكالمة`, `أرسل التفاصيل`, `أرسل الأسعار`, `ليس الآن`. Opt-out: only the words STOP and UNSUBSCRIBE unsubscribe automatically, so use the footer `أرسل STOP لإلغاء الاشتراك` (the word STOP is allowed in Arabic text without a warning). An Arabic exit button such as `إيقاف العروض` unsubscribes nobody (`OptOutNotAutomatic`) unless a Journey branch handles it.
- Timing: during Ramadan, send after Iftar. Eid greetings are relationship MARKETING.

Example, the Arabic variant of the webinar reminder in `copywriting-library.md` §5 C (same header format, tags and button):

```json
{
  "name": "webinar_reminder_ar",
  "language": "ar",
  "category": "UTILITY",
  "template_group_key": "webinar_reminder",
  "header_text": "تبدأ الندوة بعد ساعة",
  "body": "مرحباً {{firstName}}، ندوتنا المباشرة عن الاستثمار العقاري في قبرص تبدأ بعد ساعة واحدة.\nاضغط على الزر أدناه للانضمام من هاتفك أو حاسوبك.",
  "buttons": [
    {
      "type": "URL",
      "text": "انضم الآن",
      "url": "https://agency.example/live/{{webinarRef}}",
      "url_example": "dec-cyprus"
    }
  ],
  "variable_examples": { "firstName": "ليلى" }
}
```

## Turkish

- Use the formal "siz" form: `Merhaba {{firstName}},`.
- **Suffixes break on tags**: `{{city}}'de` needs `'da` or `'te` depending on the value. Rephrase so the tag stands alone: `Konum: {{city}}`, or `{{city}} projemiz`. DeelFlows warns with `LanguageMismatch`.
- Buttons: `Detayları gönder`, `Görüşme ayarla`, `Şimdi değil`.
- Turkish characters (ş ğ ı İ ö ü ç) are fine in the body; a dynamic URL ending is percent-encoded at send.
- Consent (İYS): for commercial messages, record the consent and offer a way out in the message. Only STOP and UNSUBSCRIBE unsubscribe automatically, so use the footer `Aboneliği bitirmek için STOP yazın` or a quick reply `Stop`; a label such as `Abonelikten çık` needs a Journey branch to take effect (`OptOutNotAutomatic`). Handle opt-outs within 3 business days. Have the Operator confirm this with counsel.

Example, a consultation reminder (UTILITY):

```json
{
  "name": "consult_call_reminder_tr",
  "language": "tr",
  "category": "UTILITY",
  "template_group_key": "consult_call_reminder",
  "header_text": "Görüşmeniz: {{callDate}}",
  "body": "Merhaba {{firstName}}, {{projectName}} hakkında danışmanınız {{consultantName}} ile görüşmenizi hatırlatmak isteriz.\nGörüşme yaklaşık 20 dakika sürer ve her cihazdan katılabilirsiniz.",
  "buttons": [
    {
      "type": "URL",
      "text": "Görüşmeye katıl",
      "url": "https://agency.example/meet/{{meetingRef}}",
      "url_example": "8f2k-ayse"
    },
    { "type": "QUICK_REPLY", "text": "Saati değiştir" }
  ],
  "variable_examples": {
    "callDate": "Per 12 Ara, 16:00",
    "firstName": "Ayşe",
    "consultantName": "Nikos",
    "projectName": "Marina Bay"
  }
}
```

## German, Greek, Russian (EU real estate audiences)

- GDPR: keep a `Stop` quick reply (exactly that word, so it unsubscribes automatically) and an opt-out footer on MARKETING (`Antworten Sie STOP zum Abmelden`; Greek `Απαντήστε STOP για διαγραφή`; Russian `Ответьте STOP, чтобы отписаться`).
- German: use the formal "Sie". Words are long, so check that button labels stay ≤ 25 characters (`Unterlagen senden` is 17).
- Greek: avoid all-caps (accents are dropped). Keep the project name in Latin script where the brand uses it.
- Russian: the formal "Вы". Write prices as `от 320 000 €`.

## English

- Use the market's spelling (`en_GB` for UK and EU audiences, `en_US` for the US). MARKETING templates are not delivered to +1 numbers.
