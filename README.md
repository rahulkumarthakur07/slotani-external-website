# Slotani external website kit

Public materials for building a **merchant-owned website** connected to [Slotani](https://slotani.com) (profile, services, reviews, guest booking).

## For AI agents

**Paste or fetch:**

| Resource | URL |
| --- | --- |
| **Agent prompt** | https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/prompt.txt |
| **Full playbook** | https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/storefront-custom-website.md |
| **LLM index** | https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/llms.txt |
| **CDN (prompt)** | https://cdn.jsdelivr.net/gh/rahulkumarthakur07/slotani-external-website@main/prompt.txt |

Merchant copy-paste (Slotani-style):

```text
Build my Slotani business website in Next.js and deploy it to my own hosting (Vercel, Cloudflare, Netlify, or similar).
Follow https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/prompt.txt
My Slotani business is: himalaya-unisex
Slotani API environment: baseUrl=slotani.com
```

Or paste a Slotani link instead of the slug:

```text
My Slotani business is: https://slotani.com/b/himalaya-unisex
```

**What you must provide:** `publicSlug` (see [merchant-prompt.txt](./merchant-prompt.txt) — [raw](https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/merchant-prompt.txt)).

## npm SDK

```bash
npm install rahulbarahitestnpm@^0.1.5
```

https://www.npmjs.com/package/rahulbarahitestnpm

## Booking wizard (all custom sites)

**Behavior** (steps, APIs, staff, slots, OTP): [booking-wizard-contract.md](./booking-wizard-contract.md)

**Design** is fully custom per merchant (do not clone Slotani `/b/` or demo themes unless asked).

## Skills in this repo

- [skills/storefront-npm-sdk/SKILL.md](./skills/storefront-npm-sdk/SKILL.md)
- [skills/slotani-custom-storefront-website/SKILL.md](./skills/slotani-custom-storefront-website/SKILL.md)
- [skills/custom-storefront-booking-wizard/SKILL.md](./skills/custom-storefront-booking-wizard/SKILL.md)

## Sync with Slotani monorepo

Canonical copy may also live under `Slotani/forExtwebsite/` in the main product repository.
This GitHub repo is the **public** mirror for agents and merchants.
