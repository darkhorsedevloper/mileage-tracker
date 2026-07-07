# 🐾 Mileage Tracker

Tax-deduction mileage log for Can I Pet That Dawg LLC — pet sitting, dog
walking, and check-in drives, logged from an iPhone with two taps.

**The app is one Google Apps Script: [`Code.gs`](Code.gs).** No hosting, no
servers — it lives inside a Google Sheet. Two iPhone Shortcuts talk to it.
Full walkthrough: [SETUP.md](SETUP.md) (~15 minutes including the Shortcuts).

## How it works

```
🐾 Start Trip (iPhone tap) ──► logs start point, opens Google Maps
✅ End Trip   (iPhone tap) ──► logs end point, Google computes the
                               driving route + miles, row completes
        11pm nightly       ──► Daily Totals tab: trips, miles, $ deduction
```

- Each trip is one row: date, start/end time, both street addresses
  (reverse-geocoded), the route Google navigated (e.g. "I-85 S"), and miles
- Mileage is the **actual driving-route distance**, not straight-line —
  computed by the Google Maps service built into Apps Script (no API key)
- Trips write to the sheet the instant you tap, so nothing is lost if the
  phone dies mid-day; the 11pm trigger only writes the daily rollup
- Forgot to tap End? The nightly job flags the row `INCOMPLETE` instead of
  guessing — fix it by hand
- A `token` URL parameter keeps strangers out of the endpoint; set your own
  in `SECRET` at the top of `Code.gs`

## The sheet

Two tabs, themed to the brand by `applyTheme()` (creme/blue striped rows,
brown + green header bars, IBM Plex Mono / Space Mono, emoji column icons,
orange mileage, status colors):

| Tab | Contents |
|---|---|
| **Trips** | One row per drive — 📅 🕐 🏁 📍 🎯 🗺️ 🚗 ✅ |
| **Daily Totals** | One row per working day: trips, total miles, deduction $ |

At tax time, Daily Totals *is* the IRS mileage log (date, miles,
destinations). Update `IRS_RATE` in `Code.gs` each January.
