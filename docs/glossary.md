# Glossary

Use the **code name** in code, the **app label** in Turkish UI copy.

| App label (TR) | English | Code name | Meaning |
| --- | --- | --- | --- |
| Yıkama | Wash | `Wash` | Car wash service at a station |
| Lastik | Tire | `Tire` | Tire change / storage / seasonal swap |
| Bakım | Maintenance | `Maintenance` | Workshop service. Sub-types in app: Periyodik bakım (periodic service), Yağ ve filtre (oil & filter), Klima bakımı (A/C service), Arıza tespiti (diagnostics) |
| Sigorta | Insurance | `Insurance` | Policies + quotes ("Teklif al") |
| Kasko | Comprehensive (own-damage) insurance | `InsuranceType.Kasko` | Optional |
| Trafik sigortası | Compulsory traffic (third-party) insurance | `InsuranceType.Traffic` | Mandatory, yearly |
| Poliçe | Policy | `Policy` | Has an expiry date; app shows "days left" |
| Muayene | Periodic vehicle inspection (TÜVTÜRK) | `Inspection` | Legal inspection; for cars typically every 2 years (first at 3 years) |
| Ekspertiz | Expertise / pre-purchase inspection | `Expertise` | Not legally periodic |
| Asistans | Roadside assistance | `Assistance` | |
| UTTS | National Vehicle Recognition System | `Utts` | Fuel-tag device; installed at partner points ("Montaj") |
| Araç kiralama | Car rental | `Rental` | |
| Hak / Haklarım | Right(s) / entitlement | `Entitlement` | Prepaid quota, e.g. "Kalan yıkama hakkınız 100/100". B2B rights come from fleet manager |
| İstasyon | Station / service point | `Station` | Third type of user; has hours, rating, distance |
| Filo / Filo yöneticisi | Fleet / fleet manager | `Fleet`, `FleetManager` | B2B customer and its admin |
| Plaka | Licence plate | `Plate` | Format e.g. `34 ABC 123`; B2B login id |
| Şasi No | Chassis number / VIN | `Vin` | |
| Kilometre | Odometer (km) | `OdometerReading` (`Km`, `ReadAt`) | Often "Kayıtlı değil" (not registered) today |
| Araç sınıfı | Vehicle class | `VehicleClass` | e.g. Suv |
| Kayıtlı değil / Tanımlı değil | Not registered / not defined | — | Empty state labels |
| Hatırlatma | Reminder | `Reminder` | A due item shown/pushed to the user |
| Bakım planı | Maintenance schedule | `MaintenanceSchedule` | Interval rules for one vehicle |
