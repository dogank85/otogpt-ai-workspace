# App Map (demo account walkthrough)

Captured on iOS, 15 Dec 2026, with the **B2B fleet-driver** demo account
(vehicle `34 TST 127 · CHERY TIGGO`). No source code was available; this map describes
what a user sees. Screens marked *not captured* exist in the brief/stack but were not
reached in the demo session. Screenshots are not committed (they show account data).

## Navigation

Bottom bar (5 items, go_router shell):

| Tab | Label | Purpose |
| --- | --- | --- |
| 1 | Ana Sayfa | Home: greeting, active vehicle, service switcher, nearby stations |
| 2 | Araçlarım | My vehicle(s): plate, make/model, vehicle info |
| 3 | QR Kod (center, raised) | Check-in at a station with a QR code |
| 4 | Harita | Map of stations with filters |
| 5 | Profil | Account and settings *(not captured)* |

Header on Home (all states): avatar initials, "İyi günler, {name}", `{plate} · {make model}`,
**AI assistant** button (robot), **notifications** bell.

## Home — service switcher ("Hizmetlerimiz")

The hero area changes colour and content per selected service:

| Service | Hero content | Below the hero |
| --- | --- | --- |
| **Yıkama** (wash, blue) | "Kalan yıkama hakkınız **100 / 100**", progress bar, "Tüm haklarım >" | "Yakındaki istasyonlar" + "Haritada gör >"; filter chips Yakınlık / Puan / Şu an açık; station cards (photo, distance, rating, "20:00'ye kadar açık", service type) |
| **Lastik** (tire) | *not captured* | — |
| **Bakım** (maintenance, green) | "Bakım hakkınız: **Tanımlı değil** — Filo yöneticinizden talep edebilirsiniz." | "Bakım hizmetleri": Periyodik bakım · Yağ ve filtre · Klima bakımı · Arıza tespiti |
| **Sigorta** (insurance, purple) | "Poliçeleriniz: Kasko — Kayıtlı değil, Trafik — Kayıtlı değil", **Teklif al** | "Poliçelerim" empty state: "Kasko ve trafik poliçenizi ekleyin, bitişine kaç gün kaldığını burada görün." **+ Poliçe ekle** |
| **UTTS** (orange) | "UTTS Montajı — Aracınızın UTTS montajını uzman noktalarımızda güvenle yaptırın." | "Yakındaki montaj noktaları" (Yakınlık / Puan), cards with "Montaj için arayın" |

Services named in the brief but not visible in the switcher: asistans, ekspertiz, araç
muayenesi, araç kiralama (may be behind scroll, profile, or B2C-only).

## Araçlarım (My vehicles)

- Title "Araçlarım — Size tanımlı aracın bilgileri" (single assigned vehicle for B2B).
- Plate card (TR plate style) + make/model.
- **Araç bilgileri:** Kilometre — *Kayıtlı değil*; Şasi No — *Kayıtlı değil*; Araç sınıfı — Suv.
- Note: "Bu bilgiler filonuzdan gelir. Eksik ya da yanlışsa filo yöneticinize bildirin."
  → B2B driver cannot edit vehicle data.
- **Lastik Durumu** — "Lastik durumu ve basınç takibi" — badge *Yakında* (coming soon).

## Harita (Map)

- Search: "İl, ilçe veya istasyon adı yaz".
- Filter chips: Tümü · Yıkama · Lastik · Bakım.
- Google Maps, "my location" button.
- Observed: banner **"Bu alanda istasyon yok — Uzaklaştır"** at the default zoom while
  Home lists stations 3.2–3.5 km away.

## Main user flows

1. **Use a wash right:** Home (Yıkama) → pick nearby station (or Map) → go to station →
   **QR Kod** check-in → right decremented (100/100 → 99/100). *(QR step not captured.)*
2. **Maintenance (B2B):** Home → Bakım → choose service type → if no right: request from
   fleet manager (text only today; no in-app request button seen).
3. **Insurance:** Home → Sigorta → **Teklif al** (get quote) or **Poliçe ekle** (add an
   existing policy to track days to expiry).
4. **UTTS install:** Home → UTTS → nearby install point → call to book.
5. **Find a station:** Harita → filter by service → station.
6. **Ask the AI assistant:** robot button in header *(not captured)*.

## Hooks for maintenance reminders

| Existing element | Reminder use |
| --- | --- |
| Bell icon | Reminders appear in the notifications list |
| Araçlarım vehicle screen | New "Hatırlatmalar" card; km entry lives here |
| Sigorta "Poliçe ekle" (expiry date) | Insurance renewal reminders need no new input |
| Bakım service tiles | CTA targets for periodic service / oil & filter |
| Lastik tab + "Lastik Durumu (Yakında)" | Seasonal tire reminder target |
| "Filo yöneticinizden talep edebilirsiniz" | B2B CTA when the driver has no right |
