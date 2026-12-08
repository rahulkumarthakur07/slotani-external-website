---
name: slotani-custom-storefront-website
description: >-
  Build and deploy a custom Slotani business website (Next.js or Vite) using
  rahulbarahitestnpm and public APIs while store admin stays in Slotani via MCP
  or dashboard. Use when a merchant wants their own domain, custom brand site,
  or an AI agent playbook for storefront projects.
---

# Slotani custom storefront website (agent playbook)

## When to use

- Merchant says: build my salon/spa/clinic website on **my domain**, but keep Slotani for booking, queue, staff, and admin.
- You need the **full procedure** (not only npm API details).

Read the canonical prompt:

- https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/prompt.txt
- https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/storefront-custom-website.md
- https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/skills/storefront-npm-sdk/SKILL.md

## Quick start for agents

1. Get **`publicSlug`** from the merchant (or parse from `https://slotani.com/b/<publicSlug>`). See `merchant-prompt.txt`. Custom deploy domain is not the business id.
2. Confirm **environment**: production `slotani.com` vs QA `qa.slotani.com` for `baseUrl`.
3. Create **`SLOTANI-PROGRESS.md`** in the site repo (slug, brief, stack, current step).
4. Install **`rahulbarahitestnpm`** and wrap the app with `SlotaniProvider`.
5. Design from the merchant brief (ask for 2–3 reference sites). **Design can be completely custom.**
6. Do **not** copy Slotani's hosted `/b/...` layout unless they ask.
7. Implement **guest booking** per `booking-wizard-contract.md` (structure), not per a single demo theme.
7. Connect **Slotani MCP** (Profile → Integrations → AI assistants) for **store data changes**, not for runtime reads on the public site.
8. Confirm with the merchant before bulk MCP changes (services, prices, gallery).
9. **Before calling the site "done":** merchant must **visit Slotani → Brand settings → Custom booking website**, add their **domain URL**, turn **Allow bookings from this website** on, and save (see `skills/custom-storefront-cors/SKILL.md`).

## Hard boundaries

| Topic | Rule |
| --- | --- |
| Data on the site | Public API + SDK only |
| Booking | Guest OTP via SDK; server validates on verify |
| Secrets | No owner JWT, no sk_/admin keys in the repo |
| Store edits | Dashboard or MCP OAuth, not the website |
| Availability | Display API slots; never own the engine |

## Suggested routes (custom site; not Slotani-hosted)

Merchant may choose paths.
Common pattern:

- `/` home (business profile + gallery + CTA)
- `/services` or per-outlet service list from `useOutletPublic`
- `/team` from `useTeam` + outlet staff
- `/reviews` from `useReviews`
- `/locations` from `useOutlets`
- `/book` wizard — **behavior:** `booking-wizard-contract.md` (outlet → services → staff → time → guest → OTP → confirmed). **Visuals:** merchant references only.

Slotani's **hosted** routes for reference only: `/b/:businessSlug`, `/b/:businessSlug/:outletSlug/book`.

## MCP vs npm

| Job | Tool |
| --- | --- |
| Render profile, book, reviews on custom domain | `rahulbarahitestnpm` |
| Add services, upload gallery, change hours in Slotani | MCP (business audience) or owner dashboard |
| Customer books via ChatGPT | Customer MCP (separate product path; web finish URL for OTP) |

Docs: `mcp-server/docs/01-architecture.md`, skill `slotani-mcp-platform`.

## Before go-live

- [ ] `baseUrl` points at correct Slotani environment.
- [ ] Custom origin allowed in Slotani API CORS (coordinate with ops).
- [ ] Guest booking tested end-to-end (send OTP → verify → confirmation).
- [ ] No secrets in client bundle or env exposed to browser except public `NEXT_PUBLIC_*` base URL.
- [ ] `COMPATIBILITY.md` gaps documented if merchant asked for unsupported data (weekly hours API, etc.).

## Package maintenance

Source: `npmPackage/testforslotaninpm/`.
Publish name: `rahulbarahitestnpm`.
Do not publish without explicit merchant/dev request.