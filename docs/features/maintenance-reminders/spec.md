# Spec — Maintenance Reminders (Bakım hatırlatmaları)

Status: **Ready to build (v1)** · Owner: AI Product Owner · Tasks: [`tasks.md`](tasks.md)

## 1. Problem

Drivers forget time- and mileage-based car duties: periodic service, oil change, seasonal
tire swap, the legal inspection (muayene) and insurance renewal. Missing them costs money
(fines for late muayene or lapsed traffic insurance, engine wear) and, for fleets,
downtime. OtoGPT already offers each of these through its partner network, but today the app is
**passive**: the user must remember and come to us.

What the demo app shows today (see `docs/app-map.md`):
- The vehicle screen has **Kilometre: "Kayıtlı değil"** — we usually do not know mileage.
- Insurance already invites "add your policy and see how many days are left until expiry",
  and the "Yeni poliçe ekle" form stores **Başlangıç / Bitiş** dates — the data for
  renewal reminders already exists.
- B2B drivers see "Bakım hakkınız: Tanımlı değil — Filo yöneticinizden talep edebilirsiniz":
  the fleet manager controls maintenance rights.
- In the demo account the map shows **no Bakım or Lastik stations in Istanbul** (wash and
  UTTS only). The team confirmed Bakım/Lastik are moving to a new system in a **soft
  launch**, so supply will appear area by area. A reminder that leads to an empty list is
  worse than no reminder.
- Fleet mileage is not collected today; one fleet customer has asked for it, and the team
  said fleets will ask drivers to enter it **if it unlocks a useful feature**. Reminders
  are that feature.
- The AI assistant answers "when is my next service?" with invented urgency and sends the
  user to the brand dealer; mileage told in chat is not saved (see `docs/first-fix.md`).
  Users clearly ask this question — the product just has no reliable answer yet.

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

Priority order = build order. Insurance comes first because its data already exists and
it is fulfilled online (no station needed).

| # | Type | Trigger | Default rule (admin-configurable) | Lead times | Tap goes to |
| --- | --- | --- | --- | --- | --- |
| 1 | Insurance renewal — Trafik / Kasko | Policy **Bitiş** date (existing "Poliçe ekle" form) | Expiry date | 30, 7, 1 days before | Sigorta → Teklif al (quote) |
| 2 | Inspection (muayene) | Next inspection date (user-entered, or derived from first-registration date) | Private car: first at 3 years, then every 2 · Commercial (common for fleets): every year — by registration type | 30, 7 days before | Info card: "done only at TÜVTÜRK", late fee 5%/month, link to TÜVTÜRK booking (no in-app muayene service today) |
| 3 | Periodic maintenance | Last service date **and/or** km | Every 12 months **or** 15,000 km, whichever first | 14 days / 1,000 km before | Bakım → Periyodik bakım (if a station is nearby) |
| 4 | Oil & filter | Last oil change date and/or km | Every 12 months **or** 10,000 km *(to confirm with service partners)* | 14 days / 1,000 km before | Bakım → Yağ ve filtre (if a station is nearby) |
| 5 | Seasonal tire change | Calendar (no user data needed) | Winter: 15 Nov · Summer: 1 Apr (Istanbul time) | On the date | Lastik → nearest tire station (if any) |

**Supply rule (never send users to an empty list):** before showing a station CTA, the API
checks for an active station offering that service within 25 km of the user's district (see §4 "Location for
the supply rule"). If none, the CTA becomes **"Yakınımda istasyon açılınca haber ver"** (notify me when
one opens). The API stores two things: a **subscription** (user, service, district) so the
promise is kept — when an active station opens in that district, subscribers get **one**
push ("Bölgenizde bakım istasyonu açıldı") and the subscription closes; it is deleted with
the account — and an aggregate **demand signal** (service × district) that the
partnerships team sees in the admin panel. Reminders then double as data for where to sign
new stations.

**Same rule outside reminders (separate quick win, not part of MR-01…MR-14; uses the
service-level notify-me endpoint):** when the Bakım or Lastik
tab, or a map filter, has no active station near the user, show an honest empty state
instead of an empty map — **"Bakım hizmeti bölgenizde çok yakında. İstasyonlar açıldığında
size haber verelim." [Haber ver]** — using the same supply check and demand signal. One
rule across the app: never show an empty list; say "coming soon" and collect demand.

**Intervals are owned by humans, never generated live by AI.** Defaults live in the API,
are edited only by admins, and are audited. Wrong intervals cost customers money.

**Mileage has one home:** the vehicle's odometer readings in the .NET API. The vehicle
screen, reminders and (in v2) the assistant all read and write that one record.

Rules:
- **Date first, km second.** Km is optional; without km we remind by date only and show a
  soft prompt "Kilometrenizi ekleyin, daha doğru hatırlatalım" (B2C) — never block.
- Km entered by the user is stored as a dated **odometer reading**; projected km uses the
  average of the last readings (no telematics in v1); km-projected reminders need at least
  two readings at least 14 days apart, otherwise the reminder is date-only.
- Intervals are **defaults by reminder type**, editable per vehicle by B2C users and by
  admins globally. Manufacturer-specific schedules are not in v1.
- One push per reminder per lead time, max **1 reminder push per user per day**
  (bundle the rest in the in-app list), quiet hours 21:00–09:00 Istanbul time.
- Every push respects OS permission and an in-app opt-out toggle per reminder type.
- B2B: if the driver has no right for the target service, the CTA is
  "Filo yöneticinden talep et" instead of booking. **v1 outcome:** an info sheet telling
  the driver to ask their fleet manager (no in-app request flow yet — that is the
  fleet-manager v2 item).
- **Location for the supply rule:** the user's district from their last station search /
  map position; if unknown, the CTA defaults to "notify me". Radius 25 km.

**Fleet mileage collection (v1, per fleet):** admins set each fleet's mode —
`Off` (default) · `Optional` (drivers may add km) · `MonthlyRequest` (drivers get one push
a month: "Güncel kilometrenizi girin", counted in the daily push cap). For fleets with
`Optional` or `MonthlyRequest`, km-based reminders work for their drivers the same as for
B2C. Pilot with the fleet that asked for mileage tracking.

**Who can edit what (v1):**

| Input | B2C owner | B2B fleet driver |
| --- | --- | --- |
| Odometer reading (km) | add | add **only when the fleet's mileage mode is not `Off`** (stored as a reading; fleet vehicle fields stay read-only) |
| Last service / last oil change date | edit | edit (own reminder inputs only) |
| Muayene date | edit | read-only if the fleet provides it, else edit |
| Policy dates | via existing Poliçe ekle | via existing Poliçe ekle |
| Per-vehicle intervals | edit | read-only (fleet/admin defaults) |
| Opt-out per reminder type | yes | yes |

## 5. User experience (v1)

1. **Araçlarım → "Hatırlatmalar" card** on the vehicle screen: upcoming items with
   due date/km and status (Yaklaşıyor / Gecikti / Tamamlandı).
2. **Setup in < 30 s:** user adds what they know — last service date, last oil change,
   muayene date, current km. Insurance dates come from existing "Poliçe ekle".
3. **Push (FCM)** → deep link (go_router) to the reminder detail → primary CTA to the
   related service screen with the vehicle pre-selected.
4. **Bell (Bildirimler) screen** — exists today, empty, promising "Randevu, hizmet ve
   poliçe hareketleriniz burada görünecek" — lists reminders; per-type opt-out goes into
   the existing **Bildirim ayarları**.
5. **Mark as done** (optionally with new km/date) → next occurrence is scheduled.
6. **Admin panel:** edit default intervals and lead times; see aggregate counts
   (sent, opened, converted). No per-user browsing beyond existing admin permissions.

## 6. Out of scope for v1 (next)

| Later | Why not now |
| --- | --- |
| Fleet-manager dashboard and fleet-wide reminders | Needs fleet admin UX + permissions; v2 after driver flow proves value |
| Automatic km from telematics/OBD/UTTS or fleet systems | Integration work; v1 learns from user-entered km |
| Model-specific service schedules | Needs data source per make/model |
| **v2: AI assistant on reminder data** — "bakımım ne zaman?" answered from the API (not guessed), mileage told in chat saved to the vehicle record, every answer ends with the reminder's CTA | Needs the assistant grounding fix first (`docs/first-fix.md`); the reminder API built here is its data source |
| Automatic fleet mileage feed (integration with fleet systems) | v1 collects km from drivers when the fleet turns it on (see §4 "Fleet mileage collection") |
| SMS / e-mail channels | Push + in-app first |
| Station-side reminders / auto-booking | Needs booking-slot API |

## 7. Acceptance criteria

API (.NET)
- [ ] A user can create/update a vehicle's reminder inputs (last service date, last oil
      change date, muayene date, odometer reading) only for vehicles they are authorised for;
      B2B drivers can add odometer readings but cannot change fleet-owned vehicle fields.
- [ ] `GET /vehicles/{id}/reminders` returns upcoming reminders with type, due date,
      due km (nullable), status and `deepLink`.
- [ ] A scheduled job (daily, 08:00 Europe/Istanbul) computes due reminders and queues
      pushes for release at 09:00 (end of quiet hours); it is **idempotent** (re-running the same day sends nothing twice).
- [ ] Push frequency cap (1/user/day), quiet hours and per-type opt-out are enforced in
      the API, with unit tests for each rule.
- [ ] Policy expiry reminders use existing policy data; no duplicate policy storage.
- [ ] Supply rule: a station CTA is returned only if an active station for that service
      exists within 25 km; otherwise the CTA is "notify me", which stores a per-user
      subscription (user, service, district) and an aggregate demand signal; when a station
      opens in that district, each subscriber gets one push and the subscription closes.
- [ ] Fleet mileage collection mode (`Off` / `Optional` / `MonthlyRequest`) is stored per
      fleet, editable by admins; `MonthlyRequest` sends at most one km-request push per
      driver per month (within the daily cap); `Off` hides km input for that fleet's drivers.
- [ ] Muayene interval follows the vehicle's registration type (private 3 + every 2 years,
      commercial yearly), with unit tests for both.

Mobile (Flutter)
- [ ] Vehicle screen shows the Reminders card with empty, upcoming and overdue states.
- [ ] Tapping a push opens the right reminder via a go_router deep link, cold and warm start.
- [ ] Each reminder CTA opens the correct service screen (table in §4); B2B without a
      right shows "Filo yöneticinden talep et".
- [ ] "Mark as done" updates the list without restart.

Admin (React)
- [ ] Admin can view/edit default intervals and lead times and each fleet's mileage
      collection mode; changes are audited.
- [ ] Admin shows the reminder funnel (sent → opened → CTA tapped) and the demand-signal
      table (service × district, aggregate only).

Cross-cutting
- [ ] No client calls Supabase for reminder data (verified in review).
- [ ] Sentry captures job failures; job logs contain no PII.
- [ ] Delivery is safe under concurrency and retries: the daily cap is enforced atomically
      (one dispatcher or a DB-level unique key per user/day), each push has an idempotency
      key so a crash after FCM accepts it does not resend, and eligibility (vehicle still
      assigned to this driver, opt-out) is re-checked at send time.
- [ ] Reminder tables are not readable/writable by client roles through Supabase
      (RLS denies `anon`/`authenticated`); verified in the migration task.
- [ ] Analytics events emitted by the API: `reminder_sent`, `reminder_opened`,
      `reminder_cta_tapped` (with CTA kind), `notify_me_requested`; admin shows the funnel
      and the demand-signal table by district.
- [ ] All new code has tests; CI green; SonarQube quality gate passes.

## 8. Success metrics

| Metric | Target (first 60 days) |
| --- | --- |
| **North star:** reminder → in-app booking/quote conversion within 14 days (attributed when the CTA was tapped; TÜVTÜRK links and "notify me" excluded) | ≥ 8% of reminders sent |
| Push open rate (reminders) | ≥ 20% |
| Vehicles with at least one reminder input added | ≥ 30% of active B2C vehicles |
| Vehicles with km entered | ≥ 15% (tells us if km-based reminders are viable) |
| Demand signals collected ("notify me when a station opens") | Reported weekly by district to partnerships — no target, it is a discovery metric |
| Guardrail: reminder opt-out rate | ≤ 5% |
| Guardrail: push opt-out in app settings after a reminder | no increase vs baseline |

## 9. Questions asked (e-mail, 15 Dec) — answered

| Question | Team's answer | Effect on this spec |
| --- | --- | --- |
| Are Bakım / Lastik partner stations live, or is the empty map demo-only? | Moving to a new system; **soft launch**, so not visible in demo accounts | Supply rule stays (rollout is area by area); "notify me" demand data now shows where to roll out next. Insurance still ships first |
| Can fleets send mileage to OtoGPT? | Not required today; **one fleet asked for it**; collection differs per company; fleets will ask drivers to enter it if it unlocks a useful feature | Per-fleet mileage collection setting in v1 (§4); that fleet is the natural **pilot customer** |

Answered by exploring the app: no in-app muayene service (CTA = TÜVTÜRK info + link);
notification settings already exist (extend them).
