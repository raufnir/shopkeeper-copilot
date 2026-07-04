<div align="center">

# 🛒 Shopkeeper Copilot

**Customers get instant, accurate answers about products and prices on WhatsApp. The owner updates prices by just texting a bot in plain language. Both read the exact same live catalog — no delay, no sync step.**

[![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp_Business_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://business.whatsapp.com/)
[![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://www.google.com/sheets/about/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)

</div>

---

## The problem

A small shop owner wants a WhatsApp presence customers can message any time — but can't staff it 24/7, and every time a price changes, updating it across however staff currently communicate it is slow and error-prone. Customers end up with stale prices, or nobody answers WhatsApp outside working hours at all.

## What this does

Two n8n workflows sharing one Google Sheet as the single source of truth:

1. **Customer WhatsApp Agent** — answers customer questions about products and prices using only the live catalog, with per-customer conversation memory so it doesn't repeat itself.
2. **Owner Price-Update Bot (Telegram)** — the owner just texts their bot in plain language — *"tomato is now 45"*, *"add ginger at 90 under vegetables"* — and an AI parses the product and price, matches it against the existing catalog, and writes the update straight back to the shared sheet.

The moment the owner sends an update, the very next customer message on WhatsApp reflects it. No cache, no webhook race, no "give it a few minutes."

```mermaid
flowchart LR
    subgraph Customer["Customer side"]
    WA[WhatsApp Message] --> TXT{Text Message?}
    TXT -- yes --> READ1[Read Catalog]
    READ1 --> AGENT1[Customer AI Agent]
    AGENT1 --> REPLY1[Reply on WhatsApp]
    TXT -- no --> REPLY2["Please send text"]
    end
    subgraph Owner["Owner side"]
    TGO[Telegram Message] --> OWNER{Sender is Owner?}
    OWNER -- yes --> READ2[Read Catalog]
    READ2 --> EXTRACT[AI Extracts Product + Price]
    EXTRACT --> VALID{Valid Update?}
    VALID -- yes --> WRITE[(Update Catalog)]
    WRITE --> CONFIRM["Confirm: Tomato 50 -> 45"]
    VALID -- no --> CLARIFY[Ask to Rephrase]
    OWNER -- no --> IGNORE[Silently Ignored]
    end
    WRITE -. same live sheet .-> READ1
```

## Why this is engineered, not a script

- **Zero sync lag.** Both workflows read the same sheet fresh on every single message — there is no cache and no separate "push update" step to forget.
- **Owner-only guard on the admin path.** Anyone who isn't the configured owner messaging the update bot is silently ignored — never parsed, never actioned.
- **Fuzzy, forgiving product matching.** Casual phrasing, different capitalization, and minor typos still resolve to the right catalog row — and genuinely new products get added cleanly rather than creating near-duplicate rows.
- **The AI never invents a price.** The customer agent is scoped to answer strictly from the current catalog contents, not from general knowledge or prior conversation assumptions.
- **Graceful everywhere.** Non-text messages get a clear "please send text" instead of silence; AI failures get a fallback reply instead of the customer being left hanging; unparseable owner updates get a clarification request instead of a bad write.

## Tech stack

`n8n` · `WhatsApp Business Cloud API` · `Telegram Bot API` · `OpenRouter` (GPT-5) · `Google Sheets API` (shared live catalog)

## Repository contents

```
shopkeeper-copilot/
├── README.md  <- you are here
└── workflows/
    ├── 1-setup-seed-grocery-catalog.json           <- one-time: creates + seeds the catalog sheet
    ├── 2-grocery-customer-whatsapp-agent.json      <- customer-facing WhatsApp agent
    └── 3-grocery-price-update-telegram-admin.json  <- owner-facing Telegram price updater
```

All three `.json` files are real, importable n8n workflow exports. Real credentials, IDs, and instance-specific details have been redacted and replaced with clearly marked placeholders (search for `<YOUR_` or `<redacted`) — reconnect your own before running.

---

<div align="center">

## 💬 Want something like this built for your business?

I build production-grade n8n automation systems — not demos, systems that handle the messy edge cases, get tested before they go live, and keep working after handoff.

[![Chat on WhatsApp](https://img.shields.io/badge/Chat_on_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/+8801796553402)
[![GitHub](https://img.shields.io/badge/GitHub-raufnir-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/raufnir)

**More automation builds:** [ap-autopilot](https://github.com/raufnir/ap-autopilot) · [never-miss-a-lead](https://github.com/raufnir/never-miss-a-lead) · [cod-rto-reduction-system](https://github.com/raufnir/cod-rto-reduction-system)

</div>
