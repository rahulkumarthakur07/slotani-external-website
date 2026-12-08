---
name: storefront-npm-sdk
description: >-
  Use the published npm package rahulbarahitestnpm (Slotani storefront SDK) on
  custom Next.js, Vite, or React sites: baseUrl, SlotaniProvider, hooks, guest
  booking OTP, and public API limits. Use when building or debugging external
  business websites, installing the package, or extending the SDK in
  npmPackage/testforslotaninpm.
---

# Using `rahulbarahitestnpm` (Slotani storefront SDK)

## When to use

- A merchant wants their **own domain** and **custom design**, but profile, services, reviews, and booking stay on Slotani.
- You are wiring data or booking in Next.js (App Router), Vite + React, or plain React.
- You need to know which hooks exist and which APIs are **not** public yet.

Published npm name: **`rahulbarahitestnpm`** (source: `npmPackage/testforslotaninpm/`).

Install **`rahulbarahitestnpm@^0.1.5`** for new projects.

Future branded name may be `@slotani/storefront`.

**Booking UI:** SDK is data + hooks only.
Follow **`booking-wizard-contract.md`** for step order and API wiring.
Merchant **design** is fully custom (do not clone `/b/` or demo themes).

## Install and entries

```bash
npm install rahulbarahitestnpm@^0.1.5
```

| Import | Use for |
| --- | --- |
| `rahulbarahitestnpm` | `createSlotaniClient`, types, `normalizeSlotaniBaseUrl`, no React |
| `rahulbarahitestnpm/react` | `SlotaniProvider`, hooks (`"use client"` only) |

React >= 18 is an optional peer dependency.

## Configure `baseUrl` (preferred)

Pass a **host or site URL**.
The SDK normalizes to `https://…/api` (or `http://localhost…/api`).

```tsx
import { SlotaniProvider } from "rahulbarahitestnpm/react";

<SlotaniProvider business="himalaya-unisex" baseUrl="slotani.com">
  {children}
</SlotaniProvider>
```

```ts
import { createSlotaniClient } from "rahulbarahitestnpm";

const client = createSlotaniClient({
  baseUrl: process.env.NEXT_PUBLIC_SLOTANI_BASE_URL ?? "qa.slotani.com",
  business: "himalaya-unisex",
});
```

Env (any of these, same normalization):

- `SLOTANI_BASE_URL` / `NEXT_PUBLIC_SLOTANI_BASE_URL` / `VITE_SLOTANI_BASE_URL`
- Legacy: `*_SLOTANI_API_BASE_URL` (full `…/api`)

Helpers: `normalizeSlotaniBaseUrl`, `resolveApiBaseUrl`, `clientConfigFromEnv`.

## CORS (custom domain)

**Handoff when the site build is done:** ask the merchant to **visit Slotani → Dashboard → Brand settings → Custom booking website**, enter the **live domain** (site origin), turn **Allow bookings from this website** on, and save.
Booking from the custom site does not work reliably until this step.

- Backend caches active origins and merges them with env `FRONTEND_URL` CORS (`customStorefrontCorsService.ts` in Slotani backend).
- If the browser blocks API calls with a CORS error, check that toggle and that the URL origin matches the live site (including port for localhost).
- Do not ask merchants to paste origins into server `.env` for their own site; use brand settings instead.
- Skill detail: `skills/custom-storefront-cors/SKILL.md`

## Business identifier

- Use the business **`publicSlug`** (same as Slotani web paths under `/b/:businessSlug`).
- Set it on the provider (`business="…"`) or on the client (`business` in config).
- Hooks use the provider slug unless you pass an override to `useBusiness(slug)`.

## Server vs client (Next.js App Router)

| Layer | Import |
| --- | --- |
| Server Components, `generateMetadata`, route handlers | `createSlotaniClient` from `rahulbarahitestnpm` only |
| Client UI with hooks | `rahulbarahitestnpm/react` in a file with `"use client"` |

Example server fetch:

```ts
const client = createSlotaniClient({ baseUrl: "slotani.com", business: slug });
const business = await client.getBusiness();
```

## Hooks and what they call

All hooks need `<SlotaniProvider business="slug" baseUrl="…">` unless you only use the core client.

| Hook | Data source |
| --- | --- |
| `useBusiness` | `GET /v1/public/businesses/:slug` |
| `useGallery` | Gallery/cover/logo from business payload |
| `useOutlets` | `activeSessions[]` on business |
| `useTeam` | `publicTeamMembers` / `resolvedTeamMembers` (preview) |
| `useContact`, `useLocation`, `useSocialLinks` | Derived from business |
| `useReviews` | `POST /v1/public/businesses/:slug/reviews/search` |
| `useOutletPublic` | `GET /v1/outlets/:outletId/public` |
| `useServices` | `sessionServices` on outlet public |
| `useWorkingHours` | Outlet operating fields only (not full weekly API) |
| `useBookingSettings` | `allowAppointment`, `allowQueueNow`, flags on outlet public |
| `useAvailability` | `GET /v1/outlets/:id/available-slots` |
| `useGuestBooking` | `POST …/bookings/guest` + `…/bookings/guest/verify` |

Full matrix and gaps: `npmPackage/testforslotaninpm/COMPATIBILITY.md`.

## Guest booking flow (browser)

Slotani owns validation.
The SDK only calls the API.

1. `useOutlets()` or `getBusiness()` → pick `outletId` (`activeSessions[].id`).
2. `useOutletPublic(outletId)` → services, staff/resources, booking flags.
3. `useAvailability({ outletId, date, serviceIds, resourceId })` → slots (advisory UI).
4. `sendOtp({ name, email, preferredTime, serviceIds, … })`.
5. `verifyBooking({ …same fields, otp })` → booking payload from Slotani.

Staff on the wire: **`outletResourceId`**.
The SDK maps legacy **`sessionResourceId`** for you.

Do not log OTPs.
Do not recompute slot math in the site.

## Errors

```ts
import { isSlotaniApiError } from "rahulbarahitestnpm";

if (isSlotaniApiError(err)) {
  // err.status, err.code, err.message, err.body
}
```

Show user-friendly copy in the UI.
Guest booking endpoints are rate limited on the server.

## Outlet public API shape (0.1.2+)

Slotani returns **`GET /v1/outlets/:id/public`** as **`{ outlet: { sessionServices, sessionResources, … } }`**.

**0.1.1 and below** treated the body as flat, so `useServices` / team hooks saw empty lists.

**0.1.2+** unwraps in `normalizeOutletPublicResponse` (`src/normalize.ts`).

Availability slots use **`slotTime`** on the wire; the client maps to **`start`** for booking UI.

Use **`rahulbarahitestnpm@^0.1.5`** (includes **0.1.4** device id + outlet/slot normalization).

**Guest booking:** stable UUID v4 **`x-slotani-device-id`** on every browser API call (SDK **0.1.4+** auto; or `deviceId` / `headers` on provider). Without it, verify returns `DEVICE_ID_REQUIRED`.

**Staff:** `outletResourceId` or `serviceStaffAssignments[]` on send/verify — see `booking-wizard-contract.md`.

## Guest confirmation on Slotani web

After `verifyBooking`, use `bookingId` + `cancellationToken` from the response.

- Full page: `{SLOTANI_WEB}/bookings/:bookingId/confirmation?cancellationToken=…`
- Custom sites: set `NEXT_PUBLIC_SLOTANI_WEB_ORIGIN` (local dev usually `http://localhost:3000`, not the `:5001` API port).
- Optional iframe modal on the merchant site; always offer "open in new tab" as fallback.

## What the package does **not** do (v0.1)

- No prebuilt checkout UI (data layer only; see `booking-wizard-contract.md` for behavior you implement).
- No business-wide services list endpoint (use per-outlet public).
- No full weekly hours / holidays public API (partial outlet fields only).
- No admin/owner APIs (never put JWT or API keys in the public site).

## Extending the SDK (repo contributors)

1. Prove the route in `backend/src/routes` and `frontend/src/api`.
2. Update `COMPATIBILITY.md`.
3. Add method on `SlotaniClient` + optional hook.
4. Add vitest in `tests/client.test.ts`.
5. `npm run build && npm test` in `npmPackage/testforslotaninpm`.

## Related agent docs

- Repo: https://github.com/rahulkumarthakur07/slotani-external-website
- Prompt: https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/prompt.txt
- Playbook: https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/storefront-custom-website.md
- Booking contract: https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/booking-wizard-contract.md

## Do / don't

**Do**

- Use `baseUrl="slotani.com"` (or QA) for production vs staging.
- Keep booking submission on Slotani guest OTP APIs.
- Request CORS allowlist for the merchant's custom domain on the Slotani API team.
- Use `next/image` or equivalent for gallery URLs returned by the API.

**Don't**

- Call `/v1/businesses/:id/...` owner routes from the public site.
- Duplicate availability or queue placement logic.
- Invent prices, services, or staff not returned by public endpoints.
- Import `rahulbarahitestnpm/react` in server entry points.