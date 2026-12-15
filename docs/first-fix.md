# The first thing I would fix

**Missing vehicle data has no path to resolution, and it silently weakens every
service.** On the demo account the vehicle screen shows *Kilometre: Kayıtlı değil* and
*Şasi No: Kayıtlı değil*, the Bakım tab says *Tanımlı değil — Filo yöneticinizden talep
edebilirsiniz*, and both insurance policies are *Kayıtlı değil*. These are dead ends: the
driver is told to "ask the fleet manager" but there is no button to do so, and they cannot
enter the mileage themselves. This matters most because mileage and dates are exactly the
data that make OtoGPT proactive (maintenance reminders, tire and insurance timing,
accurate service quotes); without them the app can only wait for the user. The fix is
small and high-leverage: let the driver add an odometer reading (stored as a dated
reading, not overwriting fleet data) and turn every "ask your fleet manager" text into a
one-tap request that reaches the fleet admin. It is also the prerequisite for the
maintenance-reminders feature in this repo.

*Runner-up:* the Map shows "Bu alanda istasyon yok" at the default zoom while Home lists
stations 3.2 km away — the map should open zoomed to include the nearest stations.
