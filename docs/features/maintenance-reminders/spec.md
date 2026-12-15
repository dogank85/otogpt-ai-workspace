# Spec — Maintenance Reminders (Bakım hatırlatmaları)

Status: **Ready to build (v1)** · Owner: AI Product Owner · Tasks: [`tasks.md`](tasks.md)

## 1. Problem

Drivers forget time- and mileage-based car duties: periodic service, oil change, seasonal
tire swap, the legal inspection (muayene) and insurance renewal. Missing them costs money
(fines for late muayene or lapsed traffic insurance, engine wear) and, for fleets,
downtime. OtoGPT already sells every one of these services, but today the app is
**passive**: the user must remember and come to us.

What the demo app shows today (see `docs/app-map.md`):
- The vehicle screen has **Kilometre: "Kayıtlı değil"** — we usually do not know mileage.
- Insurance already invites "add your policy and see how many days are left until expiry",
  so expiry-date thinking already exists in the product.
- B2B drivers see "Bakım hakkınız: Tanımlı değil — Filo yöneticinizden talep edebilirsiniz":
  the fleet manager controls maintenance rights.

## 2. Goal

Tell each user **the right thing, at the right time, with one tap to the OtoGPT service
that solves it** — and turn reminders into bookings.

## 3. Target users (priority order)

1. **B2C owner** — owns the car, pays for service; highest direct conversion. Can enter
   dates and mileage.
2. **B2B fleet driver** — the demo persona. Cannot edit vehicle data; reminder must route
   to "request from fleet manager" when they have no right for the service.
3. Fleet manager and stations — **not in v1** (see §6).

## 4. Reminder types and rules (v1)

| Type | Trigger | Default rule (admin-configurable) | Lead times | Tap goes to |
| --- | --- | --- | --- | --- |
| Insurance renewal — Trafik / Kasko | Policy end date (from "Poliçe ekle") | Expiry date | 30, 7, 1 days before | Sigorta → Teklif al (quote) |
| Inspection (muayene) | Next inspection date (user-entered) | Date | 30, 7 days before | Muayene info / nearest point; Ekspertiz/Bakım station list if no muayene booking yet |
| Periodic maintenance | Last service date **and/or** km | Every 12 months **or** 15,000 km, whichever first | 14 days / 1,000 km before | Bakım → Periyodik bakım |
| Oil & filter | Last oil change date and/or km | Every 12 months **or** 10,000 km | 14 days / 1,000 km before | Bakım → Yağ ve filtre |
| Seasonal tire change | Calendar (no user data needed) | Winter: 15 Nov · Summer: 1 Apr (Istanbul time) | On the date | Lastik → nearest tire station |

Rules:
- **Date first, km second.** Km is optional; without km we remind by date only and show a
  soft prompt "Kilometrenizi ekleyin, daha doğru hatırlatalım" (B2C) — never block.
- Km entered by the user is stored as a dated **odometer reading**; projected km uses the
  average of the last readings (no telematics in v1).
- Intervals are **defaults by reminder type**, editable per vehicle by B2C users and by
  admins globally. Manufacturer-specific schedules are not in v1.
- One push per reminder per lead time, max **1 reminder push per user per day**
  (bundle the rest in the in-app list), quiet hours 21:00–09:00 Istanbul time.
- Every push respects OS permission and an in-app opt-out toggle per reminder type.
- B2B: if the driver has no right for the target service, the CTA is
  "Filo yöneticinden talep et" instead of booking.

## 5. User experience (v1)

1. **Araçlarım → "Hatırlatmalar" card** on the vehicle screen: upcoming items with
   due date/km and status (Yaklaşıyor / Gecikti / Tamamlandı).
2. **Setup in < 30 s:** user adds what they know — last service date, last oil change,
   muayene date, current km. Insurance dates come from existing "Poliçe ekle".
3. **Push (FCM)** → deep link (go_router) to the reminder detail → primary CTA to the
   related service screen with the vehicle pre-selected.
4. **Bell (notifications) screen** lists reminders alongside other notifications.
5. **Mark as done** (optionally with new km/date) → next occurrence is scheduled.
6. **Admin panel:** edit default intervals and lead times; see aggregate counts
   (sent, opened, converted). No per-user browsing beyond existing admin permissions.

## 6. Out of scope for v1 (next)

| Later | Why not now |
| --- | --- |
| Fleet-manager dashboard and fleet-wide reminders | Needs fleet admin UX + permissions; v2 after driver flow proves value |
| Automatic km from telematics/OBD/UTTS or fleet systems | Integration work; v1 learns from user-entered km |
| Model-specific service schedules | Needs data source per make/model |
| AI assistant answers ("bakımım ne zaman?") via OpenRouter | Easy follow-up once reminder data exists via the API |
| SMS / e-mail channels | Push + in-app first |
| Station-side reminders / auto-booking | Needs booking-slot API |

## 7. Acceptance criteria

API (.NET)
- [ ] A user can create/update a vehicle's reminder inputs (last service date, last oil
      change date, muayene date, odometer reading) only for vehicles they are authorised for;
      B2B drivers can add odometer readings but cannot change fleet-owned vehicle fields.
- [ ] `GET /vehicles/{id}/reminders` returns upcoming reminders with type, due date,
      due km (nullable), status and `deepLink`.
- [ ] A scheduled job (daily, 08:00 Europe/Istanbul) computes due reminders and enqueues
      pushes; it is **idempotent** (re-running the same day sends nothing twice).
- [ ] Push frequency cap (1/user/day), quiet hours and per-type opt-out are enforced in
      the API, with unit tests for each rule.
- [ ] Policy expiry reminders use existing policy data; no duplicate policy storage.

Mobile (Flutter)
- [ ] Vehicle screen shows the Reminders card with empty, upcoming and overdue states.
- [ ] Tapping a push opens the right reminder via a go_router deep link, cold and warm start.
- [ ] Each reminder CTA opens the correct service screen (table in §4); B2B without a
      right shows "Filo yöneticinden talep et".
- [ ] "Mark as done" updates the list without restart.

Admin (React)
- [ ] Admin can view/edit default intervals and lead times; changes are audited.

Cross-cutting
- [ ] No client calls Supabase for reminder data (verified in review).
- [ ] Sentry captures job failures; job logs contain no PII.
- [ ] All new code has tests; CI green; SonarQube quality gate passes.

## 8. Success metrics

| Metric | Target (first 60 days) |
| --- | --- |
| **North star:** reminder → booking/quote conversion within 14 days | ≥ 8% of reminders sent |
| Push open rate (reminders) | ≥ 20% |
| Vehicles with at least one reminder input added | ≥ 30% of active B2C vehicles |
| Vehicles with km entered | ≥ 15% (tells us if km-based reminders are viable) |
| Guardrail: reminder opt-out rate | ≤ 5% |
| Guardrail: push permission revoked after a reminder | no increase vs baseline |

## 9. Open questions (for the team)

1. Is there a muayene booking/partner flow in the app (the brief lists "araç muayenesi")?
   If not, the muayene CTA goes to an info screen + station map.
2. Do fleets already send mileage to OtoGPT (fleet integration)? If yes, B2B km-based
   reminders can use it in v1.5.
3. Are there existing notification preference settings to extend, or is this the first?
