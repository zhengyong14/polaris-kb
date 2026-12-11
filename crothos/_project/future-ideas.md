# Crothos: Future Ideas

Ideas for after the core is done. Nothing here is designed or scheduled yet. Each idea goes through its own requirements and plan before it's built.

## Chat channel: decided direction

Use chat as a second way to talk to Crothos: notifications out, and short templated messages in that get recorded.

**Decision (2026-11-17): Telegram first, built behind a channel interface, so another app can be added later.**

| | Telegram | WhatsApp |
|---|---|---|
| Cost | Free | Template messages charged; roughly RM0.056 each in Malaysia according to one third-party source |
| Account | Bot created in a few minutes | Meta business account, business phone number, likely a second number |
| Receiving messages | The bot fetches new messages itself, so it works behind Tailscale with no public URL | Meta calls your server, so it needs a public HTTPS endpoint |
| Fit with home hosting | Works as is | Needs Cloudflare Tunnel or similar, and the Spring Boot 4 upgrade first |

Rough shape, to be designed properly later:

- `platform` gets a messaging channel capability. Telegram is the first implementation; others plug in behind the same interface.
- Each module declares its chat commands in its module description, the same way it declares permissions. Examples: `exp 12.50 lunch`, `todo buy milk`.
- A chat account is linked to a Crothos user, so permissions apply to chat commands too.
- Notifications from any module, such as the daily brief, price moves or budget warnings, go out through the same channel.
- This replaces the "Telegram delivery" item in the requirements' extras list.

## Module ideas

| Module | What it does | What it teaches |
|---|---|---|
| **Portfolio tracker** (recommended next) | Holdings, buy and sell history, profit/loss, dividends, valued with the market module's prices | First real use of one module's data by another through a published contract; CSV import of broker statements with Spring Batch |
| Study tracker (CFA, PMP) | Flashcards with spaced repetition, daily review queue, progress per topic, exam countdown | A scheduling algorithm, a daily queue-building job, streaks in Redis |
| Expense and budget | Statement import, auto-categorising, monthly budget, warnings near the limit | File import, categorisation rules, monthly reports |
| To-do and calendar | Tasks and reminders, added by chat message | Reminder jobs, chat commands |
| Japanese vocab and JPY watch | Vocab cards and a MYR/JPY rate alert before trips | Reuses the study tracker and notifications |

## Open question

The best next module is the one that would actually get opened every week. To answer before choosing: in a normal week, what gets checked, tracked or calculated by hand that should just show up automatically?

## Sources

- [WhatsApp webhooks overview (Meta)](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview)
- [About the WhatsApp Business Platform (Meta)](https://developers.facebook.com/documentation/business-messaging/whatsapp/about-the-platform)
- [Pricing on the WhatsApp Business Platform (Meta)](https://developers.facebook.com/docs/whatsapp/pricing)
- [WhatsApp API pricing Malaysia (respond.io)](https://respond.io/es/blog/whatsapp-api-pricing-malaysia)
- [WhatsApp API pricing guide 2026 (Chakra HQ)](https://chakrahq.com/article/whatsapp-api-pricing-guide/)
