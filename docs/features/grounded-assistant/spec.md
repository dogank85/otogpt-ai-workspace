# Spec — Grounded OtoGPT Asistan

Status: **Proposed — not in the brief** · Owner: AI Product Owner · Tasks: not planned yet
Evidence: [`first-fix.md`](../../first-fix.md) · [`app-map.md`](../../app-map.md) · Related: [maintenance reminders](../maintenance-reminders/spec.md)

## 1. Problem

The in-app assistant (robot button) is live and is the most visible "AI" in the app, but it
is not grounded in OtoGPT's data, services or verified facts. In the demo session:

| # | User asked | Assistant did | Why it is wrong |
| --- | --- | --- | --- |
| F1 | How do I book muayene? | Told the user to book at the **CHERY dealer** and called it "MOT" | In Turkey muayene is done **only at TÜVTÜRK** (private car: first at 3 years, then every 2; commercial: every year; late fee 5% per month). Following it risks a penalty |
| F2 | "My car is at 45,000 km" | **"İMMEDİYAT BAKIMI YAPILMASI GEREKİYOR!"** and "go to the dealer this week" | No service history exists, so urgency is invented |
| F3 | (any service question) | Always points to the brand dealer; no in-app button | Sends bookings outside OtoGPT's partner network |
| F4 | Mileage told in chat | Not saved (Araçlarım still shows *Kilometre: Kayıtlı değil*) | Chat and vehicle record disagree |
| F5 | Reopen the chat | Chat is empty | No continuity (deferred, see §6) |

Confident wrong answers on legal and safety topics hurt trust in an AI-branded app.

## 2. Goal

Every assistant answer is **correct, grounded in the user's own vehicle data and OtoGPT's
verified facts, and ends with one in-app next step**, never with a referral outside the
partner network.

## 3. Target users (priority order)

1. **B2C owner** — asks about their own car; can save mileage from chat.
2. **B2B fleet driver** — same answers; vehicle data is read-only; mileage only when the
   fleet allows it.
3. Stations, fleet managers — **not in v1**.

## 4. Rules and scope (v1)

**Architecture (follows AGENTS.md §2):** the app sends the message to the .NET API; the API
builds the prompt, calls OpenRouter **server-side**, runs tools, and returns the answer + CTA.
No LLM call or key in Flutter.

| Component | v1 rule |
| --- | --- |
| System prompt | Server-side, versioned in the API repo; Turkish answers; scope limited to the user's vehicles and OtoGPT services |
| Tool: `get_vehicle` | Reads the caller's vehicle record via the API (existing vehicle-access check) |
| Tool: `get_reminders` | Reads `GET /vehicles/{id}/reminders` (maintenance reminders feature) |
| Tool: `add_odometer_reading` | Writes an odometer reading via the same command as reminders. B2C: always. B2B: only if the fleet's mileage mode is not `Off`; never changes fleet-owned vehicle fields. Asks the user to confirm the km before saving |
| Verified facts | A short list owned by humans and edited in the admin panel (e.g. "muayene = TÜVTÜRK only", intervals by registration type, late fee 5%/month). The assistant may state legal/regulatory facts **only** from this list; otherwise it says it is not sure |
| CTA | Every answer ends with **one** in-app CTA chosen by the API, using the **same supply rule as reminders**: a station CTA only if an active station for that service is within 25 km, else "Yakınımda istasyon açılınca haber ver" (notify me). Muayene → TÜVTÜRK info card + link |
| No invented urgency | Words like "acil / hemen / immediately" are allowed only when service history or reminder data shows the item overdue. Without history: neutral answer + prompt to add last service date |
| No outside referrals | Never recommend dealers or businesses outside the partner network by name |
| Privacy | No PII (name, plate, VIN, phone) in prompts sent to OpenRouter or in logs; vehicles are passed as make/model/year/km + opaque IDs |
| Eval gate | ~30 real questions (incl. F1–F3) with expected behaviour. **Any change to the prompt, tools or model must pass the eval in CI before it ships** |
| Kill switch | Flag `grounded_assistant_enabled`; off falls back to the current assistant (assumption: the current assistant can stay behind the flag) |

## 5. User experience (v1)

1. User taps the robot button; greeting uses the selected vehicle (as today).
2. Answers are short, Turkish, and end with a CTA button (e.g. "Periyodik bakım randevusu",
   "Sigorta → Teklif al", "TÜVTÜRK randevu bilgisi", or "Haber ver").
3. When the user mentions km, the assistant asks "45.000 km olarak kaydedeyim mi?"; on yes the
   reading is saved and visible on the vehicle screen and in reminders.
4. B2B driver without permission to add km: "Kilometre bilgisi filo yöneticiniz tarafından
   yönetiliyor."
5. Each answer has thumbs up / down.

## 6. Out of scope for v1 (next)

| Later | Why not now |
| --- | --- |
| Chat history (F5) | Needs storage + retention/KVKK decision; grounding first |
| Voice input | Not needed to fix wrong answers |
| Photo of dashboard warning lights | Needs a vision model, safety review and its own eval set |
| Booking inside chat | Needs booking-slot API; v1 hands off to the existing booking screens |
| Free-form web knowledge | Conflicts with the verified-facts rule |

## 7. Acceptance criteria

API (.NET)
- [ ] `POST /assistant/messages` calls OpenRouter server-side; no client holds a key (review + network capture).
- [ ] Tools enforce the existing vehicle-access check; B2B `add_odometer_reading` returns `403` when the fleet mode is `Off`.
- [ ] Every response contains exactly one CTA chosen by the API using the reminders supply rule.
- [ ] Legal/regulatory statements come only from the verified-facts list.
- [ ] Prompt, tool and log payloads contain no plate, VIN, name or phone (unit test on the payload builder).

Mobile (Flutter)
- [ ] Answer renders with its CTA button; tapping it opens the right screen via go_router with the vehicle preselected.
- [ ] Saved km appears on the vehicle screen without restart.

Admin (React)
- [ ] Admins can view/edit the verified-facts list; changes are audited.

Eval (CI gate)
- [ ] Eval set of ~30 questions lives in the API repo; CI runs it on any prompt/tool/model change.
- [ ] F1 → TÜVTÜRK + correct interval, no dealer, no "MOT". F2 → no urgency claim, offers to save km. F3 → in-app CTA, no outside business.
- [ ] Safety/legal subset must pass 100%; overall pass threshold set by PO.

## 8. Success metrics

| Metric | Target (first 60 days) |
| --- | --- |
| Eval pass rate, safety/legal set | **100%** on every release |
| Answers ending with an in-app CTA | ≥ 95% |
| CTA tap rate | Baseline in first 2 weeks, then target set by PO |
| Answers sending users outside the partner network | → near 0 (sampled weekly) |
| Thumbs-down rate | Lower than the first-2-weeks baseline |

## 9. Open questions

1. Which OpenRouter model, and the monthly cost cap?
2. Who owns the verified-facts list (PO, legal, ops) and how often is it reviewed?
3. Is there any existing assistant logging today, and its retention period (KVKK)?
4. Can the current assistant stay behind a flag as the fallback during rollout?
