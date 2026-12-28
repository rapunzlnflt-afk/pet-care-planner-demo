# Pawfolio — Demo

The cut-down demo of Pawfolio, linked from the CleartrackApps storefront so people can try Pawfolio in the browser with sample pets.

**Live demo URL:** https://cleartrackapps.com/pet-care-planner-demo/
**Full app repo:** https://github.com/rapunzlnflt-afk/pet-care-planner

## This repo is NOT auto-synced with the full app

The full Pawfolio app lives in a separate repo (`pet-care-planner`). The two are independent — committing to one does NOT update the other.

**If you change a feature, color, font, or layout in the full app and want it in the demo too, you must commit it here separately.** Always keep the demo's restrictions intact (see below).

## Demo restrictions (preserve all of these)

These differentiate the demo from the paid full version:

- `DEMO_MODE = true` flag at the top of the inline script
- Green demo banner at the top with "Get Pawfolio free →" CTA linking to the Pawfolio app page (`cleartrackapps.com/pet-care-planner/`)
- `DS.clear()` runs on every page load, so data resets on refresh. It removes only keys with the `pawfolioDemo:` prefix. The paid app shares this origin, so never call `localStorage.clear()` here
- **Export** button disabled
- **Import** button replaced with a disabled label (and the JS listener uses `?.addEventListener` so it doesn't crash on the missing input)
- **Check for updates** button disabled
- **Print / Export** sitter sheet button disabled (both main and preview)
- **Share as a link** sitter button shown disabled (demo v3.21.0, mirrors app v3.47.0: "Give it to your sitter" is a compact button that opens a popup with Print, Share as a link and Send to a Pawfolio sitter; Print and Share stay disabled)
- **Tidier pet cards** (mirrors app v3.47.0): in Pet Sitter Info each pet card starts collapsed to the name, species and a one-line summary of included sections, and opens on tap. Inside, the "What to include" chips sit in one row, followed by grouped sections (Feeding, one combined Medications & supplements list, Walks, the extra sections, Additional notes).
- **Clearer pet sections and dark-mode popup** (demo v3.22.0, mirrors app v3.48.0): each included section (Feeding, Medications & supplements, Walks, etc.) sits in its own soft panel with a larger heading and accent bar; field labels inside are smaller than the heading. The "Give it to your sitter" popup now follows dark mode.
- Backup-reminder "Export now" button disabled
- Service worker registration skipped
- Silent daily update check skipped
- **Sitter mode / Send to a sitter** (mirrors app v3.40.0) run against a local fake inbox (`pawfolioDemoInbox` in demo storage). `window.PAWFOLIO_INTAKE_FN_URL` is set to `demo-offline:pawfolio-sitter-inbox` and `PawfolioIntake.register/lookupCode/submit/list/ack` are replaced before use, so nothing goes to Supabase. Encryption is real. Sample sitter Happy Tails Pet Sitting, code `WAGS-2468`; sample clients Maya Chen and Jordan Lee (Jordan arrives as a new form when Sitter mode is turned on). Client card **Print** disabled.
- **Live dose link in Sitter mode** (mirrors app v3.41.0): sample client Maya Chen's latest form carries a `doseShare`, so her card shows a **Today's doses** button and a **Doses** badge in Clients. In the demo the button shows a labeled demo note (and can open the Medications dose-sharing preview); it never opens the sample URL, so nothing goes to Supabase. On the client side, Send to a sitter's review shows the Pawfolio Complete "Set up dose sharing" path with a demo note and never sends a `doseShare`.
- **Addresses and directions** (mirrors app v3.41.0): sample clients have clearly fake addresses (Maya Chen, 1234 Sample Willow Ln, Granbury, TX; Jordan Lee, 5678 Example Cedar Ct, Granbury, TX), shown on one line in Clients and matched by search. Client cards show Call, Text, Directions (Apple Maps on iPhone/iPad, Google Maps elsewhere). Pet Sitter Info has a Home address field; the sample owner Sam Rivera's is 1208 Pecan Hollow Dr, Granbury, TX 76048, and it prefills Send to a sitter.
- **Clients map** (mirrors app v3.42.0): Clients > **Map** shows sample clients as pins around Granbury, TX, with Open client, Directions, Move pin, a "No address yet" list, and Plan a route (Apple Maps on iPhone/iPad iOS 18.4+ with a Google Maps fallback, Google Maps elsewhere). Leaflet is vendored in `vendor/leaflet/` (no CDN) and loads only when the map opens; tiles are OpenStreetMap. Extra sample clients: Priya Patel (42 Sample Harbor Dr), Ben Ortiz (77 Example Ranch Rd) and Casey Morgan (no address). Sample addresses have preset spots (`DEMO_GEO`), so no geocoding request is sent for them; any other address goes through the same OpenStreetMap Nominatim lookup as the app. Moved pins reset on refresh like all demo data. The map sits between the demo banner and buy bar.
- **Separate clients on shared devices** (mirrors app v3.42.1): a form only updates a client when the clientId and the owner name both match, so two people sending from the same browser get two cards. On a client card, a previous version has **Make this a separate client** (with a confirm), which moves it into its own client card. Try it on Maya Chen's earlier version. Like all demo data, it resets on refresh.
- **What to include, per pet** (mirrors app v3.45.0): each pet card in Pet Sitter Info has section chips (Feeding, Medications & supplements, Walks & exercise, Potty breaks / Litter box, Habitat & enclosure, Sleep & crate, Grooming, Play & comfort) with species presets. Choices apply to the (disabled) printed sheet and to Send to a Pawfolio sitter. Sample data: Bella has potty and sleep notes; Miso has litter box and play notes, and her walk note is kept but switched off. "Send to a sitter" is now "Send to a Pawfolio sitter".
- **Pawfolio Handbook link** (demo v3.23.0, mirrors app v3.43.1): the menu has a Pawfolio Handbook button above Check for updates, linking to the same public PDF as the full app (`cleartrackapps.com/pawfolio/Pawfolio-Handbook.pdf`).
- **Timeline PDF** (demo v3.23.0, mirrors app v3.49.0/v3.50.0): Timeline **Print** stays enabled. When printing can't happen (iOS Home Screen apps, where iOS 27 ignores print; a refused popup in Instagram, Pinterest or Facebook's in-app browser; or print not starting within about a second) the same sheet is turned into a PDF on the device and offered through the share sheet (Print, Save to Files) or Open PDF. html2canvas 1.4.1 (MIT) is vendored in `vendor/html2canvas/` and loads only when needed; nothing is uploaded. Page breaks fall between entries, never inside one. The sitter-sheet Print, and so the sitter PDF fixes in app v3.51.0/v3.52.0, stay out of the demo.
- **Given on a dose that just went missed** (demo v3.23.0, mirrors app v3.54.0): Given and Skip buttons carry the dose they were drawn for. If the screen sat open past the 90-minute grace (a locked phone), Given records that missed dose at the tap time, with the same rules and Undo as "It was given - record the time", instead of logging the next dose. Skip leaves it missed; the doses-due popup says "Not recorded in time".
- **Doses-due popup stays open** (demo v3.26.0, mirrors app v3.43.6): "Given at a different time" from the doses-due popup returns to the popup after Cancel, tapping outside or saving, so the other due doses are still there.
- **Tidier dose box** (demo v3.33.2, mirrors app v3.63.3): next dose time with a Give early button beside it, then Last given with Change time, then Dose history. The app also shows "Shared with sitter" there.
- **Timeline PDF page breaks** (demo v3.26.0, mirrors app v3.54.1): pages break only in the gap between two Timeline entries, so an entry is never split across pages. An entry taller than half a page falls back to the blank-row search.
- **Pet Chores** (demo v3.32.0, mirrors app v3.62.0): Pet Chores tab (tagged "Part of Pawfolio Complete") with Today, Activity, Chores and Family, from `chores-core.js` (byte-identical copy of the app's file, do not edit here). Sample household (fictional): Mom (owner), Dad, Ava and Leo, with chores for Bella and Miso and a week of check-offs. Family links are simulated: nothing goes to Supabase, link secrets stay in memory, and Send link shows a demo note instead of the share sheet. **See their page** opens the family link page on top of the demo, using the same rules as the app (check-off only, one tap per check-off, undo your own within 5 minutes, a turned-off link shows "This link was turned off"). Chores are stored under the `DS` prefix (`pawfolioDemo:pawfolioChores`) and reset on refresh; "Start fresh" starts with no chores.
- **To-Do List** (demo v3.33.0, mirrors app v3.63.0): Pet Chores is renamed To-Do List (sidebar and heading; file names and storage keys unchanged). Everyone can **Skip** a chore with a reason picked from a short list (Bad weather, Pet not feeling well, Vet's instructions, Pet is away, Ran out of food or supplies, Not needed today, Other with a short note); skips show as "Skipped by Dad · Bad weather". **Activity** shows the last 7 days day by day (Done by / Skipped by / Missed) plus this week's counts and a skips-by-reason line. The sample week includes a few skips with different reasons and a couple of missed. "See their page" uses the app's family heading ("For Bella & Miso today", "Ava · Shared by Mom from Pawfolio").
- **Not mirrored on purpose:** pet time zone (app v3.53.0; demo doses are local and reset on refresh, so there is no saved schedule to travel with), device-limit and renewal wording (app v3.53.1; the demo has no license), and saved-vet archive/reorder (app v3.38.0; the demo has no Veterinarians card on Overview).

## Files

| File | Purpose |
|------|---------|
| `index.html` | The demo page |
| `icon-192.png`, `icon-512.png` | Paw logo (same as full app) |
| `intake-crypto.js` | Sitter intake encryption, byte-identical copy of the app's file (do not edit here) |
| `chores-core.js` | To-Do List (formerly Pet Chores) UI and rules, byte-identical copy of the app's file (do not edit here) |

## Releasing a new demo version

1. Bump `<meta name="app-version" content="X.X.X">` near the top of `index.html`
2. Make your changes — keep all the restrictions above intact
3. Commit to `main`

GitHub Pages auto-deploys from `main`. Live demo updates ~1 minute after pushing.
