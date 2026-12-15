# Architecture and Tech Stack

## System diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"lineColor": "#8b949e", "primaryTextColor": "#1f2328", "edgeLabelBackground": "#ffffff", "clusterBkg": "#ffffff", "clusterBorder": "#d0d7de", "titleColor": "#1f2328"}}}%%
flowchart TB
    subgraph SRC["Data sources"]
        A["NYC Open Data<br/>POPS dataset (26v1)"]
        B["My site visits<br/>visit CSVs, photos"]
    end

    subgraph DB["Supabase database (PostgreSQL)"]
        R[("Raw tables<br/>city CSV + visit CSVs")]
        C[("Clean tables")]
        VB[("Dashboard views<br/>bi schema")]
        VA[("App views<br/>api schema")]
    end

    subgraph DBW["Supabase database (app writes)"]
        S[("Status reports<br/>insert only")]
    end

    subgraph EXT["Third-party services"]
        H["Hosting (Firebase)<br/>app + entrance photos"]
        T["Map tiles<br/>OpenStreetMap"]
    end

    subgraph OUT["What people use"]
        D["Dashboard<br/>Power BI"]
        W["Web app<br/>Flutter"]
    end

    A --> R
    B --> R
    R -->|SQL cleaning| C
    C --> VB
    C --> VA
    VB --> D
    VA --> W
    B --> H
    H --> W
    T --> W
    W -.-> S

    classDef source fill:#ddf4ff,stroke:#0969da,color:#0a3069
    classDef store fill:#dafbe1,stroke:#1a7f37,color:#0f3d1f
    classDef external fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef output fill:#fff8c5,stroke:#9a6700,color:#4d2d00
    class A,B source
    class R,C,VA,VB,S store
    class H,T external
    class W,D output
```

## How data flows

1. **Load:** load the city's POPS CSV unchanged into a raw table. The file is committed to the repository and pinned by version (26v1) and SHA-256 checksum in `data/README.md`. Nothing is edited by hand at this stage, so cleaning can always be re-run from the original.
2. **Clean:** SQL scripts turn raw data into clean tables. They:
   - split combined fields (one building with several space types);
   - group 100+ space-type spellings into a few categories;
   - turn the amenity list into one row per amenity;
   - parse the hours category into 24 hours / restricted / mixed / unknown, plus an events flag.
3. **Enrich:** after each visit day, site-visit results are added to `data/site_visits.csv`, `data/observed_amenities.csv` and `data/posted_hours.csv`, committed, and loaded through the same raw → clean scripts.
   - Only reviewed, public fields are committed. Free-text field notes stay in a private file outside the repository.
   - Photos are resized to about 200 KB, with location data removed and faces or other identifying details blurred **before the first commit**. The originals are kept privately.
   - The reviewed photos go in the app's `web/photos/` folder and are served by Firebase Hosting with the app. Each is named by building and visit date (for example `M050022-2027-03-03.jpg`), so a replaced photo gets a new name and phones never show an old cached copy.
4. **Report:** SQL views answer specific questions: Is this space open now? Which required amenities were actually found? How many buildings with required seating are in each community district? The app reads views in the `api` schema and the dashboard reads views in `bi`, built on the same clean tables, so the logic lives in one place.
5. **Collect:** app users can tap "Still Open / Blocked". This can only add a new row, and a database throttle limits how many reports are accepted. Users cannot read, change or delete any data.

### Rebuilding the database

The free Supabase plan has no backups, so everything needed to rebuild is in the repository:

1. Create a new Supabase project.
2. Remove `public` from the exposed schemas, and expose `api` only.
3. Run the SQL scripts in order: schemas and roles, then raw tables, loads, clean tables, views and grants.
4. Load the pinned city CSV and the visit CSVs.
5. Run the access tests and the "Open Now" tests (see [data-model.md](data-model.md)).

Status reports are not restored; they are disposable.

## Tech stack rationale

| Choice | Why | Alternatives considered |
|---|---|---|
| **Web app instead of native app** | Works on any phone through a link. No app store review or fees; easy to share with testers and demo over Zoom. | Native iOS/Android app: store approval, $99/year Apple fee, two platforms to test |
| **Flutter (Dart)** | I used Flutter in a previous group project, so I can focus on the new parts (database, data cleaning) instead of learning a new framework. The same code can later become a native app. | React/Next.js: better suited to the web, but a new framework to learn on a tight schedule |
| **`flutter_map` + OpenStreetMap tiles** | Handles a few hundred markers easily. OpenStreetMap's standard tiles need no key and are used under the [OSMF tile usage policy](https://operations.osmfoundation.org/policies/tiles/): visible attribution, the browser's normal Referer header and caching, no prefetching or offline tile downloads. The tile URL, attribution and any key live in configuration. A fallback provider with a free non-commercial tier (MapTiler or Stadia Maps) is set up in Week 3. It uses that provider's browser authentication (Stadia's domain authentication, or a MapTiler key restricted to the app's address) and is tested, with its attribution, on the deployed site. | Google Maps: needs a billing account with a credit card |
| **PostgreSQL (Supabase)** | A real SQL database: data cleaning, joins and views are all done in SQL, which matches my career goal in data analytics. Supabase adds hosting and access rules, so there's no separate server to build. Power BI can connect to it directly. | Firebase (Firestore): excellent Flutter support, but no SQL and hard to connect to BI tools |
| **SQL for data cleaning** | Every cleaning step is a script in the repository that can be re-run and reviewed. Shows data-engineering practice (raw, clean and reporting layers). | Cleaning in Excel or Python: harder to repeat and less relevant to BI roles |
| **Power BI** | One of the most common BI tools in data analyst job postings. Connects directly to PostgreSQL. Uses Import mode. Delivered as a Power BI Desktop file (`.pbix`) and a PDF export. | Tableau Public: cannot connect live to PostgreSQL. Looker Studio: free and shareable, but less used in industry |
| **Firebase Hosting** | Free; provides HTTPS (required for location access in the browser); I've used Firebase before. Deploys a local `flutter build web` with one command. Preview channels give temporary HTTPS links for testing on a phone. | Netlify: works too, but its build servers don't include Flutter. Running my own server: more work, no benefit here |

## Privacy and security

- **No accounts and no personal data.** The app doesn't ask who you are.
- **Location is used only on your phone** to sort results by distance. It is never sent to or stored in the project database. Map images come from OpenStreetMap's tile servers, which, like any website, receive your IP address and the map area shown. The hosting provider and Supabase keep standard request logs (1 day on Supabase's free plan).
- **Database access:**
  - Only the `api` schema is exposed to the app. The public key can read the app views and add status reports, nothing else.
  - Raw and clean tables are in schemas the app can't reach, and Row Level Security is on for every table.
  - Status reports store only the building, the status and the time, and are throttled. Details are in [data-model.md](data-model.md#access-design).
- **Photos** show entrances, are taken from public areas, and are reviewed before publishing: resized, location data removed, faces blurred.
- **Field notes and user-testing records** stay private, outside the repository.

## Known risks

| Risk | Plan |
|---|---|
| Supabase free projects pause after a week without enough activity | Before every demo, restore the project if it's paused and run a 5-minute check: the map loads, a details page opens, one filter works |
| The free Supabase plan has no backups | The database can be rebuilt in a new project from the repository (see [Rebuilding the database](#rebuilding-the-database)). Status reports are disposable |
| Power BI can't reach Supabase's direct database address (IPv6 only on the free plan) | Connect through Supabase's shared **session pooler** (IPv4, port 5432, host copied from the Connect dialog) as `bi_reader.<project_ref>`, a read-only login that can only read the `bi` views. Test the connection, including SSL certificate checks (the Supabase certificate may need to be installed in Windows), in **Week 3**. Fallback: import CSV exports of the same views |
| Power BI sharing needs a school account and a Pro license; CUNY may disable "Publish to web", which also makes the data public | The baseline deliverable is the `.pbix` file and a PDF export. A public link is optional, and only for a reviewed public dataset |
| OpenStreetMap's tile servers are donation-funded with no guarantee | Switching to the fallback provider is a configuration change. The list and details pages still work if tiles fail |
| Flutter web downloads several MB on first load | Measure in Week 3 (target: usable within 5 seconds on simulated 4G); show a lightweight loading screen |
| Spam or fake status reports | Database throttle; only two status values are allowed; reports never override verified data |
| Few real users will submit status reports during the semester | The analysis relies mainly on my site-visit data. Status reports are a bonus |
| City data records legal requirements for whole buildings, which may not match what's on site today | Show "per city records" vs. "verified [date]" clearly in the app, and never treat a building-level record as proof about one space |
