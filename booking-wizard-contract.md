# Guest booking wizard — behavior contract (all custom storefronts)

**Permanent raw URL:**
https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/booking-wizard-contract.md

Use this with **`rahulbarahitestnpm`** (`npm install rahulbarahitestnpm@^0.1.5`).

---

## Design vs structure (read this first)

| | Your site |
| --- | --- |
| **Structure (required)** | Step order, API fields, outlet locking, staff rules, slot honesty, OTP verify, confirmation tokens — below |
| **Design (fully custom)** | Colors, fonts, layout (list vs grid), full-screen vs inline, animations, copy, reference sites |

Do **not** clone Slotani hosted `/b/...` pages or another merchant's reference site unless the merchant asks.

Do **not** copy the Aarohi demo storefront visuals as a template for every project.

The demo under `Projetct/slotanicustomfront` is one **reference implementation** of this contract, not a design system.

Ask the merchant for **2–3 design references** and implement their brand.

---

## Required step flow

Implement these logical steps (labels and chrome are up to you).

| Step | Purpose | SDK / API |
| --- | --- | --- |
| 1. Branch | Pick exactly **one** `outletId` for the whole checkout | `useOutlets()` / `activeSessions[]` |
| 2. Services | Multi-select from that outlet | `useOutletPublic(outletId)` → `sessionServices` |
| 3. Team (optional) | Skip if `sessionResources` empty | Same outlet public → `sessionResources` |
| 4. Date & time | Pick date + slot | `useAvailability({ outletId, date, serviceIds, resourceId? })` |
| 5. Guest | Name, email, notes (notes optional) | Local form state |
| 6. Verify | Email OTP | `useGuestBooking` → `sendOtp` then `verifyBooking` |
| 7. Confirmed | Show reference + optional Slotani deep link | Response: `bookingId`, `cancellationToken`, `preferredTime`, `status` |

**Outlet lock:** after step 1, do not change outlet without resetting the wizard (clear services, staff, slot, OTP).

---

## Services step

- Load services only from **`GET /v1/outlets/:outletId/public`** (not a business-wide catalog API).
- Group by `categoryTitle` / category fields when the API provides multiple groups.
- Show `imageUrl` when present.
- UI may be list, 2-column list, cards, etc. — merchant choice.

---

## Team step (same rules as Slotani web booking)

- **Single stylist for all services** when one resource can perform every selected service (intersection of `resourceIds` on each service).
- **Per-service stylist** when no single resource can do all selected services (`serviceStaffAssignments` on wire).
- **Any available** is valid (omit `outletResourceId` / omit assignment for that service).
- Disable stylists who cannot perform the selected services (hint only; server validates on verify).

Wire on **sendOtp** and **verifyBooking** (same body fields):

- One stylist for all: `outletResourceId`
- Per service: `serviceStaffAssignments: [{ outletServiceId, outletResourceId }, …]`

---

## Date and time step

- Show **all** slots returned for the day, not only bookable ones.
- Mark **unavailable** slots (`available === false`) clearly (e.g. disabled + red) — do not hide them.
- If **no bookable slots**, show a **date changer** (prev/next day, calendar, "try tomorrow").
- Times are **advisory** until `verifyBooking` succeeds.

---

## Guest OTP

- Browser must send stable **`x-slotani-device-id`** (UUID v4) on API calls.
- SDK **0.1.4+** sets this automatically in the browser (`getSlotaniDeviceId()`).
- Or pass `deviceId` / `headers` on `SlotaniProvider` / `createSlotaniClient`.
- Without device id, verify often returns **`DEVICE_ID_REQUIRED`**.
- Do not log OTPs.

---

## After confirmation

- Build guest URL: `{SLOTANI_WEB_ORIGIN}/bookings/{bookingId}/confirmation?cancellationToken=…`
- `SLOTANI_WEB_ORIGIN` = Slotani **frontend** (e.g. `https://slotani.com`), not `{baseUrl}/api`.
- Offer **view on Slotani** (new tab or iframe modal) plus on-site success UI on the merchant domain.

---

## Env (typical Next.js)

```bash
NEXT_PUBLIC_SLOTANI_BASE_URL=https://slotani.com/api
# or localhost:5001 for dev (SDK normalizes to /api)
NEXT_PUBLIC_SLOTANI_WEB_ORIGIN=https://slotani.com
```

CORS: merchant production origin must be on the Slotani API allowlist.

---

## Reference code (optional)

Monorepo demo (structure + one design — do not treat as global theme):

- Wizard: `Projetct/slotanicustomfront/src/components/booking-wizard.tsx`
- Helpers: `src/lib/booking/wizard-helpers.ts` (port or reimplement in your repo)

Slotani canonical web wizard (behavior reference, not visual clone):

- `frontend/src/components/booking/BookingWizard.tsx`

---

## Checklist before go-live

- [ ] `rahulbarahitestnpm@^0.1.5` (or latest)
- [ ] Outlet public unwrap works (services and staff populate)
- [ ] Device id header on guest verify
- [ ] Full OTP book on production/QA environment
- [ ] Confirmation link opens Slotani guest page with token
- [ ] Merchant design matches their brief, not default demo styling