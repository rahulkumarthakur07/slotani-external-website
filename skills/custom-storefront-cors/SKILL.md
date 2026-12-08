---
name: custom-storefront-cors
description: >-
  After a custom Slotani storefront site is built, the merchant must register
  their domain in Slotani Brand settings so CORS allows booking. Use when
  agents finish a site, when CORS blocks API calls, or when guest OTP booking
  fails from a merchant domain.
---

# Custom storefront CORS — finish line for merchants

## When the custom website is complete

Tell the merchant this (in plain language):

> **Please visit Slotani** (sign in with your business account).
> Open **Dashboard → Brand settings**.
> Find **Custom booking website**.
> Enter your **live website URL** (the domain where the new site runs, for example `https://book.yoursalon.com` or `http://localhost:3001` while testing).
> Turn on **Allow bookings from this website** and **Save**.
> Until you do this, **guest booking OTP** (`POST …/bookings/guest` and `…/verify`) may fail with CORS errors.
> Profile, services, team, gallery, slots, and reviews can load without this step.

**Story:** Rita’s agent finishes her Next.js site on `https://hairbyrita.com`.
The site loads but Confirm booking shows a network error.
She opens Slotani Brand settings, adds `https://hairbyrita.com`, turns the toggle on, saves.
Booking works without code changes on her site.

## When to use (agents)

- Browser console shows CORS errors on `…/api/v1/outlets/…` or guest booking routes.
- Images or API calls work on Slotani hosted `/b/…` but not on the merchant domain.
- Local dev: use full origin including port (`http://localhost:3001`).

## Slotani product implementation (repo)

- UI: Brand settings → `BrandCustomStorefrontSettingsCard`
- Fields: `customStorefrontUrl`, `customStorefrontActive` on business profile
- Backend: `customStorefrontCorsService.ts` merges active origins with env CORS

## Do / don't

- Do include the **visit Slotani → add domain** step in every storefront project handoff and in `SLOTANI-PROGRESS.md` as **Done / Blocked on merchant**.
- Do match **exact origin** (scheme, host, port). `https://www.` and apex may differ; use the URL the site actually uses.
- Don't skip this step because the SDK "should work" without dashboard setup.
- Don't use **Website URL** (marketing link) instead of **Custom booking website**.