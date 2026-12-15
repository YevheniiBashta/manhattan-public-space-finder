# Architecture and Tech Stack

## System diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "15px", "lineColor": "#8b949e", "primaryTextColor": "#1f2328", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f6f8fa", "clusterBorder": "#d0d7de", "titleColor": "#1f2328"}}}%%
flowchart TB
    subgraph SRC["1 · Data sources"]
        A["NYC Open Data<br/>POPS dataset"]
        B["My site visits<br/>hours, photos, amenities"]
    end

    subgraph DB["2 · Supabase (PostgreSQL)"]
        R[("Raw tables<br/>as downloaded")]
        C[("Clean tables<br/>buildings, spaces, visits")]
        P[("Photo storage")]
        V[("Reporting views<br/>open now, required vs. found")]
        S[("Status reports")]
    end

    subgraph OUT["3 · What people use"]
        W["Web app<br/>Flutter, in the phone browser"]
        D["Dashboard<br/>Power BI"]
    end

    A -->|load CSV| R
    R -->|SQL cleaning| C
    B -->|visit form| C
    B -->|photos| P
    C --> V
    V --> W
    V --> D
    P --> W
    W -.->|Still Open / Blocked| S
    S -.-> V

    classDef source fill:#ddf4ff,stroke:#0969da,color:#0a3069
    classDef store fill:#dafbe1,stroke:#1a7f37,color:#0f3d1f
    classDef output fill:#fff8c5,stroke:#9a6700,color:#4d2d00
    class A,B source
    class R,C,P,V,S store
    class W,D output
```

## How data flows

1. **Load:** download the city's POPS CSV and load it unchanged into a raw table. Nothing is edited by hand at this stage, so cleaning can always be re-run from the original.
2. **Clean:** SQL scripts turn raw data into clean tables. They split combined fields (one building with several space types), group 100+ space-type spellings into a few categories, turn the amenity list into one row per amenity, and turn hours categories into flags.
3. **Enrich:** results from my site visits (posted hours, photos, observed amenities, food rules) go into their own tables, linked to each building.
4. **Report:** SQL views answer specific questions: is this space open now? Which required amenities were actually found? How many seats are there per neighborhood? The app and the dashboard both read from these views, so the logic lives in one place.
5. **Collect:** app users can tap "Still Open / Blocked." This can only add a new row. Users cannot read, change or delete other data.

## Tech stack rationale

| Choice | Why | Alternatives considered |
|---|---|---|
| **Web app instead of native app** | Works on any phone through a link. No app store review or fees, easy to share with testers and demo over Zoom. | Native iOS/Android app: store approval, $99/year Apple fee, two platforms to test |
| **Flutter (Dart)** | I used Flutter in a previous group project, so I can focus on the new parts (database, data cleaning) instead of learning a new framework. The same code can later become a native app. | React/Next.js: better suited to the web, but a new framework to learn on a tight schedule |
| **`flutter_map` + free map tiles** | Handles a few hundred markers easily. No API key or billing account needed. | Google Maps: needs a billing account and API key, and its Flutter web support is weaker |
| **PostgreSQL (Supabase)** | A real SQL database: data cleaning, joins, views and location queries are all done in SQL, which matches my career goal in data analytics. Supabase adds hosting, photo storage and access rules, so there's no separate server to build. Power BI can connect to it directly. | Firebase (Firestore): excellent Flutter support, but no SQL and hard to connect to BI tools |
| **SQL for data cleaning** | Every cleaning step is a script in the repository that can be re-run and reviewed. Shows data-engineering practice (raw, clean and reporting layers). | Cleaning in Excel or Python: harder to repeat and less relevant to BI roles |
| **Power BI** | One of the most common BI tools in data analyst job postings. Connects directly to PostgreSQL. | Tableau Public: cannot connect live to PostgreSQL. Looker Studio: free and shareable, but less used in industry |
| **Static hosting (Netlify or Firebase Hosting)** | Free, provides HTTPS (required for location access in the browser), deploys from GitHub. | Running my own server: more work, no benefit here |

## Privacy and security

- **No accounts and no personal data.** The app doesn't ask who you are.
- **Location stays on the phone.** It's used only to sort spaces by distance and is never saved. Status reports store only the space and the time.
- **Database access rules (Row Level Security):** the public app can read the reporting views and add status reports, nothing else.
- **Photos** are taken from the sidewalk and show entrances, not identifiable people.

## Known risks

| Risk | Plan |
|---|---|
| Supabase free projects pause after about a week without activity | Check before every demo. If needed, set up a small scheduled request to keep it active |
| Many tools can't reach Supabase's direct database address (IPv6 only) | Connect Power BI through Supabase's connection pooler address |
| Few real users will submit status reports during the semester | The analysis relies mainly on my site-visit data. Status reports are a bonus |
| City data records legal requirements, which may not match what's on site today | Show "per city records" vs. "verified on [date]" clearly in the app |
