# The first thing I would fix

**The in-app AI assistant ("OtoGPT Asistan") is not grounded in OtoGPT — it gives wrong
advice and sends customers away.** In the demo session it knows the vehicle (it greets
"TIGGO'nuz için buradayım" and reads that mileage is missing), but not the services
available through OtoGPT's partner network, or verified facts. Asked how to book the legal inspection, it told the user to call the
**CHERY authorised dealer** and even called it "MOT" — in Turkey the periodic muayene is
done **only at TÜVTÜRK** (private cars at 3 years, then every 2; commercial yearly), so a
user following it risks a late-inspection penalty. Told "my car is at 45,000 km", it
answered **"İMMEDİYAT BAKIMI YAPILMASI GEREKİYOR!"** without any service history and again
pointed to the dealer "this week" — no OtoGPT button anywhere. The mileage the user typed
was not saved (Araçlarım still shows *Kilometre: Kayıtlı değil*) and the chat starts empty
when reopened. This matters most because the assistant is live, it is the most visible
"AI" in an AI-branded app, it hurts trust with confident wrong answers on legal and
safety topics, and it sends bookings to businesses outside its partner network. The fix fits the existing stack:
give the OpenRouter assistant a server-side system prompt and tools that know the services in
OtoGPT's partner network and a small verified-facts list (muayene = TÜVTÜRK, etc.), let it read and write
the vehicle record through the .NET API (so mileage told in chat is saved), end every
answer with an in-app next step (Bakım, Sigorta → Teklif al, station map), never invent
urgency without history, and gate every prompt change behind an eval set of real
questions like the three above. The assistant follows the same rules as the reminders
feature: station CTAs only where supply exists (else "notify me"), and fleet drivers can
add a mileage reading (when their fleet allows it) but never change fleet-owned vehicle fields.
