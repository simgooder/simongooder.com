---
name: add-itinerary
description: Use when adding a new trip or itinerary to this project's itinerary.json. Triggers on requests like "add a trip", "new itinerary", "add itinerary", "plan a trip", "add a new trip to the itinerary". Covers the trip + segment JSON schema, ID generation, and validation.
---

# Add an Itinerary

This project is a static PWA that renders trips from `itinerary.json` (in the repo root). Adding a new itinerary means adding one trip object to the `trips` array in that file. The app sorts trips itself (current → future → past), so array order does not matter, but keep it roughly chronological for readability.

## Data file

- **File:** `itinerary.json` (repo root)
- Do **not** touch `profile` when adding a trip.
- Preserve the existing formatting: 2-space indent, keys in the same order as existing trips.

### File structure

The file has two top-level keys: `profile` (read-only) and `trips` (where you add). Here's how a trip fits in:

```json
{
  "profile": {
    "timezone": "America/Toronto",
    "currency": "CAD"
  },
  "trips": [
    {
      "id": "porto-retreat-2026",
      "name": "Porto Retreat 2026",
      "description": "A work retreat to Porto.",
      "currency": "EUR",
      "timeline": ["2026-02-07", "2026-02-14"],
      "timezone": "Europe/Lisbon",
      "segments": [
        {
          "name": "Flight to Munich",
          "type": "Flight",
          "vendor_name": "Air Canada",
          "flight_number": "AC 9098",
          "origin": "Montreal",
          "destination": "Munich",
          "departure_date": "2026-02-07",
          "departure_time": "08:10 PM",
          "arrival_date": "2026-02-08",
          "arrival_time": "09:30 AM",
          "note": "1:25 layover in MUC"
        },
        {
          "name": "Flight to Porto",
          "type": "Flight",
          "vendor_name": "Lufthansa",
          "flight_number": "LH 1782",
          "origin": "Munich",
          "destination": "Porto",
          "departure_date": "2026-02-08",
          "departure_time": "10:55 AM",
          "arrival_date": "2026-02-08",
          "arrival_time": "12:50 PM",
          "note": ""
        }
      ]
    },
    {
      "id": "spanish-vacation-2025",
      "name": "Spanish vacation 2025",
      "...": "..."
    }
  ]
}
```

Note: segments and notes are omitted from subsequent trips for brevity. New trips get appended to the `trips` array.

## Trip object schema

```json
{
  "id": "unique-kebab-case-id",
  "name": "Display Name",
  "description": "One-line description.",
  "currency": "EUR",
  "timeline": ["2026-10-02", "2026-10-13"],
  "timezone": "Europe/Paris",
  "travel_groups": [{"1": ["Sim", "Kel"]}, {"2": ["Steve", "Brenda"]}],
  "notes": [
    { "title": "Things to do", "body": "• <a href='...'>Place</a>" }
  ],
  "segments": []
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Lowercase letters, numbers, hyphens only. Generated from the name (see below). Must be unique across all trips. |
| `name` | yes | Display name, e.g. "Spanish Vacation 2025". |
| `description` | yes | Short description shown under the trip title. |
| `currency` | yes | One of: `USD`, `EUR`, `GBP`, `CAD`, `JPY`, `AUD`, `CHF`. |
| `timeline` | yes | Exactly 2 ISO dates `["YYYY-MM-DD", "YYYY-MM-DD"]`, start ≤ end. Should match the first/last segment dates. |
| `timezone` | yes | IANA name, e.g. `Europe/Madrid`, `Asia/Tokyo`, `America/Vancouver`. |
| `travel_groups` | no | Array of single-key objects mapping group id → traveller names. Used with `travellers` on segments. |
| `notes` | no | Array of `{ "title", "body" }`. `body` may contain HTML (links, `•` bullets, `\n`). |
| `segments` | yes | Array of segment objects, in chronological order. |

### Generating the trip `id`

Mirror `generateTripId()` in `app.js`:

1. Lowercase and trim the name.
2. Replace every run of non-alphanumeric characters with a single hyphen.
3. Strip leading/trailing hyphens.

Examples: `"Porto Retreat 2026"` → `porto-retreat-2026`, `"Birthday in Japan 2025"` → `birthday-in-japan-2025`.

## Segment schema

Segment `type` is one of: `Flight`, `Train`, `Bus`, `Drive`, `Hotel`, `Event`.

### Common fields (all types)

| Field | Notes |
|---|---|
| `type` | Required. `Flight` \| `Train` \| `Bus` \| `Drive` \| `Hotel` \| `Event`. |
| `name` | Optional display name. If empty, the app derives one from type + destination. |
| `vendor_name` | e.g. "Air Canada", "Renfe", "Marriott". |
| `destination` | Required. City/place name. |
| `note` | Optional free text (seat numbers, booking refs, contact info, etc.). |
| `travellers` | Optional array of travel-group ids, e.g. `["1", "2"]`. Only meaningful if the trip has `travel_groups`. |
| `places_id` | Optional; leave `""` unless a real value exists. |
| `images` | Optional array of image objects for tickets, boarding passes, booking confirmations, etc. |
| `documents` | Optional array of document objects (PDF tickets, confirmations). See "Attaching documents" below. |

### Attaching images to segments

Use the `images` field to attach ticket screenshots, QR codes, booking confirmations, or other documents to a segment. Images are stored in the repo and referenced by relative path.

**Folder convention:**
- **`temp/`** — Import working files. Raw screenshots the user drops here for you to read and extract booking details. These are *not* shown in the app.
- **`img/`** — Curated images attached to segments via the `images` field. These *are* displayed in the app (thumbnails in the detail modal, tap to view full-size). Use this for QR codes, ticket screenshots, or any image the user wants to see when viewing the trip.

When the user provides screenshots, extract details from them into segment fields. If the user specifically wants an image shown in the app (e.g. a QR code for check-in), copy it to `img/` and reference it via the `images` field.

**Image object format:**

```json
"images": [
  { "src": "img/boarding-qr.png", "caption": "QR code for check-in" }
]
```

| Field | Required | Notes |
|---|---|---|
| `src` | yes | Relative path to the image file from the repo root. |
| `caption` | no | Short label shown below the thumbnail and in the lightbox view. |

**Guidelines:**
- Store curated images in `img/` (create if needed). Keep `temp/` for import-only files.
- Supported formats: PNG, JPEG, GIF, WebP.
- Keep images reasonable in size (aim for < 1 MB each) for offline caching.
- A small 📷 icon appears on segment blocks that have images.
- Tapping a thumbnail opens a full-screen lightbox view.

### Attaching documents (PDFs)

PDF tickets and other files use a separate `documents` field — do **not** put them in `images`, because the gallery renders everything there with `<img>`, and a PDF will not display.

```json
"documents": [
  {
    "src": "img/louvre-tix.pdf",
    "thumbnail": "img/louvre-tix-p1.png",
    "caption": "Louvre tickets - 5 holders, 04/10/2026 11:30"
  }
]
```

| Field | Required | Notes |
|---|---|---|
| `src` | yes | Relative path to the file. PDFs render in an in-app iframe viewer. |
| `thumbnail` | no | PNG/JPG preview. Without it the tile falls back to a 📄 icon. |
| `caption` | no | Shown in the tile tooltip and the viewer header. |

**Multi-page PDFs (one ticket per page).** Don't split a multi-page PDF into separate files just to give each ticket its own tile: every extracted page re-embeds the fonts and colour profile, so N single-page PDFs cost far more than the one original (measured: a 578 KB 5-page ticket became 5 × 548 KB). Instead, attach one tile per ticket, all pointing at the same file with a `#page=N` fragment:

```json
"documents": [
  { "src": "img/louvre-tix.pdf",         "thumbnail": "img/louvre-tix-simon-p1.png",  "caption": "Simon Gooder - ticket ...350, 32 EUR (p.1)" },
  { "src": "img/louvre-tix.pdf#page=2", "thumbnail": "img/louvre-tix-kelly-p1.png",  "caption": "Kelly Rogan - ticket ...435, 32 EUR (p.2)" },
  { "src": "img/louvre-tix.pdf#page=3", "thumbnail": "img/louvre-tix-steve-p1.png",  "caption": "Steve Gooder - ticket ...506, 32 EUR (p.3)" }
]
```

The app strips the fragment when labelling tiles and shows "· page N" in the viewer header. Precache the PDF once, plus each distinct thumbnail — not the file once per fragment.

Generate per-page thumbnails from the combined PDF (verify the page mapping by extracting each page's text before naming the files):

```sh
gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r40 -dFirstPage=N -dLastPage=N \
   -dTextAlphaBits=4 -dGraphicsAlphaBits=4 -sOutputFile=img/<name>-p<N>.png img/<file>.pdf
```

- The viewer offers "Open full screen" (native browser PDF viewer, best on iOS at a gate) and "Download".
- A segment with documents shows a 📄 icon on the timeline block.
- Documents are **not** precached by the service worker. The PDF is cached on first open, so open it once while online before you need it offline.
- Generate thumbnails with Ghostscript (`gs`):
  ```sh
  gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r60 -dFirstPage=1 -dLastPage=1 \
     -sOutputFile=img/<name>-p1.png img/<name>.pdf
  ```
- To read a PDF's text without a PDF library (no `pdftotext` needed):
  ```sh
  gs -q -dNOPAUSE -dBATCH -sDEVICE=txtwrite -sOutputFile=- file.pdf
  ```
- Large PDFs bloat the repo and the offline cache. `gs -sDEVICE=pdfwrite -dPDFSETTINGS=/prepress -dLinearize=true`
  typically shrinks a scan-quality ticket PDF by ~90% with text still selectable — worth doing before committing.
- If you add a new segment `type`, update `TYPE_ICONS`, `TRANSIT_TYPES` and `FIXED_PLACE_TYPES` in `app.js`, plus the type switches in the segment block, the detail modal, `getSegmentDateRange`, `getDefaultName`, `generateSegmentTypeFields`, and the submit-time validation. A type missing from `getSegmentDateRange` renders with no dates and silently disappears from the day view.

### Flight / Train / Bus / Drive fields

```json
{
  "type": "Flight",
  "name": "Flight to Porto",
  "vendor_name": "Lufthansa",
  "flight_number": "LH 1782",
  "origin": "Munich",
  "destination": "Porto",
  "departure_date": "2026-02-08",
  "departure_time": "10:55 AM",
  "arrival_date": "2026-02-08",
  "arrival_time": "12:50 PM",
  "note": ""
}
```

- `flight_number` — Flight only.
- `origin` — required for all non-Hotel types.
- `departure_date` / `arrival_date` — ISO `YYYY-MM-DD`. Arrival can be a later date (overnight flights).
- `departure_time` / `arrival_time` — either 24h `"14:00"` or 12h `"2:05 PM"`; both appear in the data. Match the style of the rest of the file where possible.
- `address` — optional for Train (station address).

### Hotel fields

```json
{
  "type": "Hotel",
  "name": "Hotel Molina Lario Malaga",
  "vendor_name": "Hotel Molina Lario",
  "address": "Molina Lario 22 29015 - Málaga",
  "destination": "Malaga",
  "check_in_date": "2025-09-21",
  "check_in_time": "3:00 PM",
  "check_out_date": "2025-09-26",
  "check_out_time": "11:00 AM",
  "note": "Telephone: +34 952 06 20 02"
}
```

- Hotels use `check_in_date`/`check_in_time`/`check_out_date`/`check_out_time` instead of departure/arrival.

### Event fields

Events are things you *do* at one place — museum visits, tours, meals, meetings. Like hotels they have no origin, but they use departure/arrival dates (a single date in practice).

```json
{
  "type": "Event",
  "name": "Louvre Museum",
  "vendor_name": "Musée du Louvre",
  "address": "Palais-Royal / Musée du Louvre Pyramides, Paris",
  "destination": "Paris",
  "departure_date": "2026-10-04",
  "departure_time": "11:30",
  "arrival_date": "2026-10-04",
  "note": "Order C262710011418. Bring photo ID.",
  "documents": [
    { "src": "img/louvre-tix.pdf#page=1", "thumbnail": "img/louvre-tix-simon-p1.png", "caption": "Simon Gooder - ticket ...350 (p.1)" },
    { "src": "img/louvre-tix.pdf#page=2", "thumbnail": "img/louvre-tix-kelly-p1.png", "caption": "Kelly Rogan - ticket ...435 (p.2)" }
  ]
}
```

- `departure_time` / `arrival_time` are both optional for events. The UI labels them Start/End and only shows an end time when it differs from the start.
- `arrival_date` should equal `departure_date`; set `arrival_date` to the same date so the segment occupies exactly one day.
- Events are treated as day-scoped for "current segment" detection, like hotels.
- Put booking refs, ticket numbers and entry instructions in `note`; attach the ticket itself under `documents`.
- No `origin` for hotels.

## Reading screenshots (default: macOS Vision OCR)

You **cannot view images directly** — the `read` tool fails on image files ("this model does not support image input"). Default to the macOS Vision OCR helper to pull data from any attached image (screenshots, photos of tickets, PDFs rendered to images):

```sh
# The helper lives next to this skill. If the binary is missing, build it once:
cd .opencode/skills/add-itinerary && swiftc -O -o ocr ocr.swift && cd ../../..

.opencode/skills/add-itinerary/ocr temp/flight-dep.png temp/hotel.jpeg   # 1+ images, each prefixed with "--- path ---"
```

- Vision is accurate but not perfect. Digits and small/stylized text get misread: `4:30` → `4.50`, `30m` → `30n`, `Jan` → `Jon`/`wan`. Cross-check extracted times against each other (see "Times and timezones") and re-OCR when a value looks off.
- If an image yields almost no text (dark theme, glare, wide banner photos), **crop the region you need and re-OCR the crop** instead of concluding the text is unreadable:
  ```sh
  magick temp/shot.png -gravity center -crop 50%x100%+0+0 +repage temp/crop-left.png
  .opencode/skills/add-itinerary/ocr temp/crop-left.png
  ```
- Photos of physical tickets/screens are the weakest input. When OCR is ambiguous on a critical field (dates, times, booking refs), ask the user rather than guessing.

## Screenshot input

The user may attach screenshots of bookings (flight confirmations, hotel reservations, train tickets, boarding passes). These typically go in `temp/` for importing. Extract the details with the Vision OCR helper above, then build the segments from what you read:

- **Flights:** airline, flight number, origin/destination airports, departure/arrival dates + times, duration, booking reference, seat numbers.
- **Hotels:** hotel name, address, check-in/check-out dates + times, confirmation number, contact info.
- **Trains/buses:** operator, origin/destination stations, departure/arrival times, duration, coach/seat numbers.

Put extracted details into the segment `note` field (e.g. `"Booking ref: A5N3RX"`, `"Seats: 02A, 02B"`) and the structured fields. If the user wants a specific image shown in the app (e.g. a QR code), copy it to `img/` and attach it via the `images` field. If a screenshot is unclear or a critical field is missing, ask the user rather than guessing.

## Times and timezones

- **Every time in `itinerary.json` is a local time at the place it happens.** Departure times are local to the origin; arrival times are local to the destination; hotel check-in/out and event times are local to the venue. Do not convert anything to the traveller's home zone (`profile.timezone`) or to the trip's `timezone` — the trip `timezone` is just the destination's zone for display.
- **Local arithmetic across time zones is wrong.** Real example: dep Jan 26 6:15 PM (Montreal) → arr 9:45 PM the same day looks like a 3h30m flight, but the booking says 5h30m. Both are correct: the destination is 2 hours behind (EST → MST). Never "fix" a time to make local subtraction work.
- **Verify OCR'd times with duration math.** If screenshots give a duration, check `departure + duration ± zone shift = arrival`. If they disagree, one value was probably misread by OCR — re-OCR the crops (with the crop-and-retry technique above) before trusting either. Keep the duration in `note` (e.g. `"5h 30m"`) as a cross-check for future edits.
- **Dates shift with zones.** Don't assume `arrival_date` equals `departure_date` or dep+1. Derive it from duration + zone shift: eastbound red-eyes arrive the next calendar day; date-line crossings can arrive a day later than the raw flight time suggests; westbound flights can land the same day despite a long duration.
- **Durations are timezone-independent.** A stated duration (5h30m) is wall-clock elapsed time in the air — use it as the invariant when reconciling times, not the local difference between dep and arr.
- Compute the trip `timeline` from the first and last segment dates as recorded (local dates).

## Workflow

1. **Gather details.** Ask the user for: trip name, dates, currency, timezone, and the segments (flights, trains, buses, drives, hotels) with their times. Also ask about travel groups and notes if relevant. If the user attached screenshots, read them with the Vision OCR helper (see "Reading screenshots") and extract the details from them instead of asking.
2. **Build the trip object.** Generate the `id` from the name, set `timeline` from the first/last segment dates, and list segments in chronological order.
3. **Attach images (if any).** If the user wants specific images shown in the app (QR codes, ticket screenshots), copy them to `img/` and add an `images` array to the relevant segment. Most screenshots in `temp/` are just for importing — only attach images the user explicitly wants displayed.
4. **Insert into `itinerary.json`.** Add the object to the `trips` array. Keep the file's existing key order and 2-space indentation.
5. **Validate** (see checklist below).
6. **Deploy.** Run `./update.sh` from the repo root to copy files to the production directory, bump the service worker cache version, and push to GitHub:
   ```sh
   ./update.sh
   ```
7. **Report.** Summarize what was added: trip name, id, date range, segment count. Confirm the deploy succeeded.

## Validation checklist

Run these checks before finishing:

1. **JSON is valid:**
   ```sh
   python3 -m json.tool itinerary.json > /dev/null && echo OK
   ```
2. **Trip id** is lowercase alphanumeric + hyphens only, and unique across all trips:
   ```sh
   python3 -c "import json; d=json.load(open('itinerary.json')); ids=[t['id'] for t in d['trips']]; assert len(ids)==len(set(ids)), 'duplicate ids'; print('ids OK')"
   ```
3. **Timeline** has exactly 2 dates, start ≤ end, and matches the first/last segment dates.
4. **Every segment** has the required fields for its type (see schema above). No `undefined`/missing keys.
5. **Dates** are `YYYY-MM-DD`; times are consistent 24h or 12h format.
6. **Times are local** to where they happen (origin/destination/venue) and each arrival time/date is consistent with departure + duration ± timezone shift. Never store a time converted to the home or trip timezone.
7. **`travellers`** ids on segments reference keys that exist in the trip's `travel_groups`.
8. **No stray commas / trailing commas** in the edited JSON (the app's `fetch().json()` will fail on them).
9. If any segment came from OCR'd screenshots, **re-OCR any time or date that failed the duration cross-check** and confirm the corrected value reads consistently across dep/arr/duration.

## Example

A minimal complete trip:

```json
{
  "id": "lisbon-weekend-2026",
  "name": "Lisbon Weekend 2026",
  "description": "A long weekend in Lisbon.",
  "currency": "EUR",
  "timeline": ["2026-05-01", "2026-05-04"],
  "timezone": "Europe/Lisbon",
  "notes": [],
  "segments": [
    {
      "type": "Flight",
      "name": "Flight to Lisbon",
      "vendor_name": "Air Canada",
      "flight_number": "AC 810",
      "origin": "Montreal",
      "destination": "Lisbon",
      "departure_date": "2026-05-01",
      "departure_time": "08:00",
      "arrival_date": "2026-05-01",
      "arrival_time": "19:30",
      "note": ""
    },
    {
      "type": "Hotel",
      "name": "Hotel in Lisbon",
      "vendor_name": "Hotel",
      "address": "Lisbon, Portugal",
      "destination": "Lisbon",
      "check_in_date": "2026-05-01",
      "check_in_time": "15:00",
      "check_out_date": "2026-05-04",
      "check_out_time": "11:00",
      "note": ""
    },
    {
      "type": "Flight",
      "name": "Return Flight",
      "vendor_name": "Air Canada",
      "flight_number": "AC 811",
      "origin": "Lisbon",
      "destination": "Montreal",
      "departure_date": "2026-05-04",
      "departure_time": "12:00",
      "arrival_date": "2026-05-04",
      "arrival_time": "14:30",
      "note": ""
    }
  ]
}
```