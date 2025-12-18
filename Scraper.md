# Summary (What the Event Scraper is for)
The event_scraper is EPFL LIFE’s automated event ingestion pipeline. Its purpose is to keep the app’s Firestore database continuously populated with up-to-date events from EPFL student association websites (e.g., ESN, AGEPoly) without relying on manual data entry. On a schedule, it fetches event pages, extracts and normalizes event information into the app’s shared event model, deduplicates already-known events, and uploads only new events to Firestore—ensuring the mobile app can reliably display fresh events and association data to users.



Key points:
- Scraping is website-by-website using `ALL_WEBSITES` from `scrapers/website_config.py`.
- Deduplication is done using **event document IDs** already present in Firestore.
- Upload ensures the `Association` document exists, then writes the `Event` document.

---

## Quick Links
- [Core runtime modules](#core-runtime-modules)
  - [`main.py` (single-run orchestrator)](#mainpy-single-run-orchestrator)
  - [`scheduler.py` (repeated execution)](#schedulerpy-repeated-execution)
- [Configuration (`config.py`)](#configuration-configpy)
- [Website configs (`scrapers/website_config.py`)](#website-configs-scraperswebsite_configpy)
- [Universal web scraping engine (`scrapers/web_scraper.py`)](#universal-web-scraping-engine-scrapersweb_scraperpy)
- [Data model contract (`models/event_models.py`)](#data-model-contract-modelsevent_modelspy)
- [Firestore integration (`firestore/database.py`)](#firestore-integration-firestoredatabasepy)
- [Debug tooling (`inspect_event.py`)](#debug-tooling-inspect_eventpy)
- [How to run locally](#how-to-run-locally)
- [How to add a new website](#how-to-add-a-new-website)
- [Known limitations / behavior to be aware of](#known-limitations--behavior-to-be-aware-of)
- [Appendix: Files (quick reference)](#appendix-files-quick-reference)

---


### Core runtime modules

#### `main.py` (single-run orchestrator)
Responsibilities:
- Initialize Firestore via `FirebaseDatabase()`.
- Load existing event IDs via `db.get_existing_event_ids()`.
- Loop through each configured website:
  - `WebScraper(website_config).scrape()`
  - Collect events into `all_events`
- Filter duplicates:
  - `new_events = [e for e in all_events if e.id not in existing_ids]`
- Upload:
  - `db.upload_events_batch(new_events)`

Notes:
- Per-website failures are caught and logged; the run continues with other websites.
- It currently scrapes only a limited number of event elements per website (see `WebScraper.scrape()`).

---

#### `scheduler.py` (repeated execution)
`scheduler.py` is a simple “cron-like loop”:
- Prints the configured interval (`SCRAPING_INTERVAL_HOURS`)
- `while True`:
  - Imports `main.main` as `run_scraper` and executes it
  - Sleeps `SCRAPING_INTERVAL_HOURS * 60 * 60`

This is intentionally minimal and is meant for “run this continuously on a machine/server”.

---

### Configuration (`config.py`)
#### Firebase credentials
- `FIREBASE_CREDENTIALS` defaults to:
  - `event_scraper/serviceAccountKey.json`
- That file is **gitignored** in `event_scraper/.gitignore`.

If the file is missing, `FirebaseDatabase` raises a `FileNotFoundError` with instructions.

#### Firestore collections
`FIRESTORE_COLLECTIONS` defines the collection names and includes a strong warning:

- These names **must match the Android app**:
  - `events`
  - `associations`
  - `users` (not written by the scraper, but reserved for app consistency)

#### Requests
- Uses `requests.Session()` with shared headers (`REQUEST_HEADERS`)
- `REQUEST_TIMEOUT` exists in config, and the scraper sets `session.timeout`, but note:
  - `requests` typically expects the timeout to be passed per request (`session.get(url, timeout=...)`).
  - The current code sets an attribute, which is useful for tests/intent, but may not enforce a network timeout automatically.

#### Field limits / truncation
`MAX_FIELD_LENGTHS` is used by the scraper to truncate:
- `title`: 200
- `description`: 2000
- `location`: 100

This prevents unexpectedly large text from breaking downstream constraints.

#### Shared CSS selector constants
`config.py` also defines reusable selector strings used inside `website_config.py` to avoid duplication.

---

### Website configs (`scrapers/website_config.py`)
This file contains the “knowledge base” for each website.

#### `SelectorConfig`
A dataclass that stores lists of selectors for:
- list page parsing: `event_container`, `title`, `date`, `location`, `description`, `price`, `image`, `event_link`
- detailed page parsing: `detailed_title`, `detailed_date`, `detailed_description`, `detailed_location`, `detailed_price`, `detailed_image`

It provides:
- `get(key, detailed=False)` which returns:
  - detailed selectors if `detailed=True` and they exist
  - otherwise the normal selectors

#### `WebsiteConfig`
A dataclass that bundles:
- `name`
- `url` (event listing URL)
- `base_domain` (used to build absolute URLs from relative links/images)
- `selectors` (`SelectorConfig`)
- `association` (`Association` object that will be stored in Firestore)
- `coordinates` (defaults to EPFL campus)
- `default_location` (defaults to `"EPFL Campus"`)

#### Concrete configs
Currently included:
- `ESN_EPFL_CONFIG`
- `AGEPOLY_CONFIG`

`ALL_WEBSITES = [ESN_EPFL_CONFIG, AGEPOLY_CONFIG]` is what `main.py` iterates over.

---

### Universal web scraping engine (`scrapers/web_scraper.py`)
`WebScraper` is a “generic HTML scraper” driven by the selectors in `WebsiteConfig`.

#### Initialization
- Accepts either:
  - a `WebsiteConfig` object, or
  - a dict-like config, which is converted into a `WebsiteConfig`
- Creates a `requests.Session()`
- Applies global headers from `config.REQUEST_HEADERS`

#### `scrape()`
1. Fetch the listing page (`self.config.url`)
2. Parse HTML with BeautifulSoup
3. Find event “cards/containers” via `_find_event_elements()`:
   - uses configured selectors first
   - falls back to generic selectors if none match
4. For each found element (currently **only the first 10**):
   - Extract a link to a detailed page (if possible)
   - If link exists:
     - visit detailed page and parse it
     - if successful, keep it
   - Otherwise fallback:
     - parse directly from the listing element

#### Parsing strategy & fallbacks
`_parse_event_element(element, is_detailed_page)`:
- Extract **title** (required)
- Build event ID via `Event.generate_id(title, source_name)`
- Extract:
  - date string (stored as-is, no normalization to datetime in current implementation)
  - description (fallback: generic “visit event page for details” message)
  - location:
    - extracts name via selectors (or default)
    - uses `WebsiteConfig.coordinates` for latitude/longitude
  - price:
    - parses “Free”, “CHF 5”, “5.-”, etc. into cents
  - tags:
    - keyword-based heuristics (Sports/Social/Trip/Workshop/Cultural/Food)
  - image URL:
    - extracted via selectors and converted to absolute URL if needed
- Validates: must have a non-trivial title and a non-empty description

#### Why both “listing page” and “detailed page” parsing?
Many event sites show only partial info in their lists.
The scraper tries the detailed page first (when it can discover a link), then falls back to parsing the list view.

This allows:
- Higher-quality extraction when detailed pages exist
- Still getting something when sites don’t have detail pages, or link extraction fails

---

### Data model contract (`models/event_models.py`)
These models are designed to be Firestore-friendly and consistent with the Android app.

#### `EventCategory` (enum)
Values include:
- `CULTURE`, `SPORTS`, `TECH`, `SOCIAL`, `ACADEMIC`, `CAREER`, `OTHER`

Important:
- The comment explicitly states it **must match Android’s enum** to maintain compatibility.

#### `Price`
- Stored as an integer `cents` (rappens).
- Firestore stores it as a simple integer field.

#### `Location`
- `latitude`, `longitude`, `name`
- Converted to Firestore as a dict with those keys.

#### `Association`
- Required:
  - `id`, `name`, `description`, `event_category`
- Optional:
  - `picture_url`, `logo_url`, `about`, `social_links`

Firestore mapping:
- `eventCategory` is stored as the enum name (e.g. `"SOCIAL"`)
- `socialLinks` is **never null** (defaults to `{}`)

#### `Event`
Fields:
- Required:
  - `id`, `title`, `description`, `location`, `time`, `association`, `tags`, `price`
- Optional:
  - `picture_url`

Firestore mapping:
- `location` becomes a nested dict
- `price` becomes an integer (cents)
- `pictureUrl` uses camelCase naming (app-friendly)
- `association` is special:
  - When a Firestore DB handle is provided, the event stores an **association DocumentReference**
  - Otherwise (tests/no DB), it stores the association ID string

#### Deterministic deduplication: `Event.generate_id(title, source)`
Deduping depends on stable IDs:
- Builds a base string from `source + title`, normalized
- Hashes it with MD5
- Uses the first 20 hex chars

Effect:
- Re-scraping the same website will generate the same IDs for the same titles.
- If the title changes on the website, the ID changes (and it becomes a “new” event).

---

### Firestore integration (`firestore/database.py`)
`FirebaseDatabase` wraps the Firebase Admin SDK (`firebase_admin`) and provides consistent operations.

#### Initialization
- Looks for `serviceAccountKey.json` at `config.FIREBASE_CREDENTIALS`
- Initializes Firebase app once (checks `firebase_admin._apps`)
- Creates Firestore client:
  - `events_collection = db.collection("events")`
  - `associations_collection = db.collection("associations")`

#### Upload strategy
`upload_event(event)`:
1. Ensure association exists (`_ensure_association_exists`)
2. Convert event into Firestore dict (`_event_to_firestore_dict`)
3. Write:
   - `events/{event.id}` is set to the dict

`upload_events_batch(events)` simply loops and calls `upload_event()` per event (not a Firestore batch-write API, but logically a “batch upload”).

#### Extra metadata fields
When uploading events:
- `_uploadedAt = SERVER_TIMESTAMP`
- `_source = "python_scraper"`

When uploading associations:
- `_lastUpdated = SERVER_TIMESTAMP`
- `_source = "python_scraper"`

These help with debugging, auditing, and identifying data provenance.

#### Deduplication helper
`get_existing_event_ids()` streams all event documents and returns their document IDs (doc.id), which are the event IDs used by the scraper.

---

### Debug tooling (`inspect_event.py`)
`inspect_event.py` is a developer helper script to understand a website’s HTML structure.
It:
- Fetches a specific URL (currently Agepoly’s events page)
- Prints:
  - how many event containers match a selector
  - the structure of the first container (children, links, images)
  - potential date elements
  - parent/sibling structure (useful when date/location live outside the container)

This script is useful when:
- A website redesign breaks selectors
- You want to add a new website config and need to discover correct selectors

---

### How to run locally
#### 1) Install dependencies
From inside `event_scraper/`:

- Install from `requirements.txt` (includes `requests`, `beautifulsoup4`, `firebase-admin`, and `pytest` toolchain)

#### 2) Add Firebase credentials
- Download a Firebase service account JSON from Firebase Console.
- Place it at:
  - `event_scraper/serviceAccountKey.json`

This file is expected by `config.py` and is gitignored.

#### 3) Run once
- Run `main.py` to scrape and upload once.

#### 4) Run continuously
- Run `scheduler.py` to scrape every `SCRAPING_INTERVAL_HOURS`.

---

### How to add a new website
Most of the time you only need to edit `scrapers/website_config.py`.

Checklist:
- Create an `Association(...)` entry:
  - choose stable `id` (used as Firestore doc id)
  - set `event_category` consistent with Android enum
  - add optional fields like `logo_url`, `social_links` if available
- Create a new `WebsiteConfig(...)`:
  - `name`, `url`, `base_domain`
  - `selectors=SelectorConfig(...)`
    - start with `event_container`, `title`, `event_link`
    - optionally provide `detailed_*` selectors for better extraction
  - Use EPFL coordinates by default unless you have better location data
- Add it to `ALL_WEBSITES`

Recommended workflow:
1. Use `inspect_event.py` (or a similar quick script) to discover selectors
2. Add the config
3. Run `python main.py` and inspect logs / first events
4. Add/adjust detailed-page selectors if list-page data is sparse

---

### Known limitations / behavior to be aware of
- **Event limit per site**: `WebScraper.scrape()` currently iterates `event_elements[:10]`, so it only parses the first 10 elements found.
- **Time is a string**: the scraper does not parse dates into a normalized datetime; it stores whatever text it extracts.
- **Timeout handling**: `session.timeout` is set, but `requests` typically needs `timeout=` on each request to enforce timeouts.
- **Deduplication is title-based**: if a website changes an event title, the ID changes and it will be considered “new”.
- **Location precision**: latitude/longitude is currently a site-level default (often EPFL campus). The “name” field may be extracted from the page, but coordinates don’t change per event.


---

### Appendix: Files (quick reference)
- `main.py`: one-shot scrape → dedupe → upload
- `scheduler.py`: runs `main.py` periodically
- `config.py`: scraping + Firestore constants
- `scrapers/website_config.py`: per-site extraction rules + association metadata
- `scrapers/web_scraper.py`: universal parser + fallbacks
- `models/event_models.py`: data contract + ID generation
- `firestore/database.py`: Firestore write/read helpers
- `inspect_event.py`: selector/DOM debugging helper