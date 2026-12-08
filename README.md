# Kassim Abdullahi

I build working software products by directing AI (Claude Code), and I test them until they hold up. I design them, scope them with clients, check every claim against a source, and ship them. I work remotely.

**Strengths:** product ownership · AI evaluation and model testing · chatbots that answer only from given facts · automation · APIs and integrations · testing and QA · research and fact-checking

---

## Live products

| Product | What it does | Proof |
|---|---|---|
| [Discount Driving School](https://discountdrivingschool.net) (client, paid) | Booking and payment platform for a two-location driving school in Seattle and Kent, WA | Led the build, 135 of 149 commits. Card payments through Clover, with a guard so a retried payment never bills twice. Admin assistant with 18 tools. Chose the chatbot's model with a 10-question accuracy test. |
| [Gemini Accounting](https://geminitax.co) (client, paid in full) | 15-page site and lead system for a Pennsylvania CPA firm | Every lead goes to both email and ClickUp, so one failing service never loses a lead. Support assistant grounded in a 175 KB tax knowledge base, with guardrails against personal tax advice. |
| [Omnybase](https://omnybase.com) | Booking and operations system for service businesses | 100 commits since Nov 9, 2026, with 67 test files. AI intake agent live since Nov 29, 2026. Designed from 224 source-checked facts. |
| [Haulcheck](https://haulcheck-app.pages.dev) (demo) | Trucking management for small carriers, designed from my years as a Class A driver | Audited against a leading competitor: 84 of 106 features working, 20 partial, 0 missing. |
| [NurHabits](https://nurhabits.com) | Habit app with end-to-end encryption | The server stores only encrypted data, and the keys come from the user's passkey. |

## Open source

| Repo | What it proves |
|---|---|
| [llm-fact-check](https://github.com/truthislam/llm-fact-check) | Checks an AI summary against its source. Catches the error the usual "is every number in the source?" check misses: a parser that drops minus signs, so a summary says "every group improved" when 9 of 21 got worse. 16 tests, with a control test. |
| [no-double-charge](https://github.com/truthislam/no-double-charge) | A checkout that never charges a card twice, even when the payment reply is lost and the customer re-types the card. Chaos test over 300 orders: a naive checkout double-charges 96, this one 0. 14 tests, zero dependencies. |
| [ssrf-safe-scanner](https://github.com/truthislam/ssrf-safe-scanner) | Fetches any public page without letting the URL reach a private network. 58 attack tests, zero dependencies. Closed 3 security gaps I found in my own earlier scanner. |
| [passkey-vault](https://github.com/truthislam/passkey-vault) | Encrypted storage keyed by a passkey. The server only ever sees ciphertext. 22 tests. [Live demo](https://passkey-vault.odbaweb.workers.dev) |
| [outreach-engine](https://github.com/truthislam/outreach-engine) | Sends email at 9:00 local time across four US time zones, including the weeks when the server's and US daylight saving times don't line up. Includes a sending ramp, bounce parsing and follow-ups. |
| [form-lead-router](https://github.com/truthislam/form-lead-router) | The lead router behind the Gemini Accounting site: website form → ClickUp task, with email follow-up. |

## Other work

- **Tariq:** voice app where you phone an AI tutor that speaks Arabic. A spoken placement exam sets your level. 142 tests.
- **Lucid:** found that a PDF parser silently flipped minus signs in 12 of 21 table rows, and the AI summarized the wrong numbers with confidence. Added an arithmetic check, so tables that fail it are flagged instead of summarized.
- **BOLCheck:** truck drivers send a photo of the signed bill of lading over WhatsApp, and AI checks it before the truck leaves the dock.
- **Job search automation:** pulls jobs from 14 boards every 4 hours, removes duplicates and scores each posting against my skills.
- **AI agents research:** collected 515 official documents and verified 90 of 90 facts against the saved copies.
- Built and deployed seven client websites for law, accounting, HVAC, dental and consulting firms. Wrote 18 published articles (about 34,000 words).

## How I work

Every number on this page links back to a file, a commit log or a live site. When I'm not sure, I say "I don't know" instead of guessing, and I test AI output before I trust it.

**Background:** AAS in Civil Engineering Technology (Portland Community College). Before this: Class A CDL truck driver, math and English teacher, and special education assistant.
