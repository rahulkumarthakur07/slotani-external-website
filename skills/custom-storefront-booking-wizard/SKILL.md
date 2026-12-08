---
name: custom-storefront-booking-wizard
description: >-
  Implement guest booking wizards on merchant-owned sites with rahulbarahitestnpm:
  required step order, staff and slot rules, OTP and device id. Use when building
  /book flows on custom Next.js or React storefronts. Visual design is fully
  custom; follow the behavior contract, not a fixed theme.
---

# Custom storefront booking wizard (behavior only)

## When to use

- Merchant site on their own domain books through Slotani guest OTP APIs.
- You need **what steps exist** and **what to send on the wire**, not a shared CSS theme.

**Canonical contract (read first):**

- https://raw.githubusercontent.com/rahulkumarthakur07/slotani-external-website/main/booking-wizard-contract.md

**SDK skill:**

- `storefront-npm-sdk` in this repo (`skills/storefront-npm-sdk/SKILL.md`)

## Structure vs design

| Required (contract) | Custom (merchant) |
| --- | --- |
| Step order, outlet lock | Full-screen vs embedded wizard |
| `useOutletPublic` for services + staff | List, 2-column list, cards, typography |
| Show booked slots, date changer when empty | Brand colors, spacing, animation |
| `serviceStaffAssignments` / `outletResourceId` | OTP UI (boxes vs single field) |
| Device id header, confirmation URL | Success screen layout |

Do **not** treat the Aarohi `slotanicustomfront` demo as the global design system.

It is optional reference code for the contract.

## SDK hooks (minimal)

```tsx
useOutlets();
useOutletPublic(outletId);
useAvailability({ outletId, date, serviceIds, resourceId });
useGuestBooking(outletId); // sendOtp, verifyBooking
```

Install: **`rahulbarahitestnpm@^0.1.5`**.

## Env

```bash
NEXT_PUBLIC_SLOTANI_BASE_URL=…   # API → …/api
NEXT_PUBLIC_SLOTANI_WEB_ORIGIN=… # Slotani web app for guest confirmation links
```

## Optional monorepo reference (not required in merchant repos)

- `Projetct/slotanicustomfront/src/components/booking-wizard.tsx`
- `src/lib/booking/wizard-helpers.ts`
- Slotani web: `frontend/src/components/booking/BookingWizard.tsx` (behavior reference)

## Do / don't

- Do follow `booking-wizard-contract.md` checklist before go-live.
- Do use `^0.1.5` for device id + normalized outlet/slots.
- Don't copy `/b/` or demo salon CSS unless the merchant requests it.
- Don't hide unavailable slots; don't skip device id on guest verify.