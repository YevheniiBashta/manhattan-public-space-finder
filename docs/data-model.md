# Data Model

The database has three layers, each in its own PostgreSQL schema:

- **Raw** (`raw`): the city CSV and my site-visit CSVs, exactly as written. Never edited by hand.
- **Clean** (`clean`): organized tables built from the raw data by SQL scripts.
- **Reporting**: SQL views. The web app reads views in `api`, the only schema the app can reach. The dashboard reads views in `bi`.

One more schema, `logic`, holds the "Open Now" function and the report throttle. Only `api` is exposed through Supabase's Data API; `raw`, `clean`, `logic` and `bi` are not. See [Access design](#access-design).

This is the planned design. Column details may change once development starts.

## Buildings, spaces and what a result means

- The map shows **one marker per building** (`pops_number`).
- **City data is building-level only.** The hours category and the required amenities apply to the whole building. The city data can't say which of a building's spaces is indoor, open or has seats.
- The indoor rule in [data-findings.md](data-findings.md#indoor-spaces-are-rare) marks a building as an **indoor candidate**. It does not prove that an indoor space exists today.
- For launch, each building has **one designated audited space** (`buildings.audited_space_key`), chosen at the first visit: the indoor space, if there is one.
- **Evidence per field.** For the designated space:
  - **"Last visited"** and the visit history use the latest visit.
  - **Each piece of evidence** comes from the latest visit that recorded that field:
    - setting: the latest value that isn't `unknown`;
    - hours: the latest visit with any hours evidence (at least one posted interval or at least one fully recorded day);
    - each amenity: its latest observation;
    - food rule: the latest recorded value.
  - A partial revisit (for example, a locked door with nothing new recorded) keeps the earlier evidence. The only exception is a visit with the outcome `access_lost_confirmed`, which overrides all older evidence.

## Entity-relationship diagram (clean layer)

```mermaid
erDiagram
    BUILDINGS ||--|{ SPACES : "has"
    BUILDINGS ||--o{ REQUIRED_AMENITIES : "must provide"
    AMENITY_TYPES ||--o{ REQUIRED_AMENITIES : "lists"
    BUILDINGS ||--o{ SITE_VISITS : "visited in"
    SPACES |o--o{ SITE_VISITS : "audited in"
    SITE_VISITS ||--o{ OBSERVED_AMENITIES : "records"
    AMENITY_TYPES ||--o{ OBSERVED_AMENITIES : "lists"
    SITE_VISITS ||--o{ POSTED_HOURS : "records"
    BUILDINGS ||--o{ STATUS_REPORTS : "receives"

    BUILDINGS {
        text pops_number PK "city ID, e.g. M050022"
        text building_name
        text address
        numeric latitude
        numeric longitude
        int community_district
        text zip_code
        int year_completed "NULL if blank or 0"
        text construction_status "completed, under_construction, unknown"
        text hours_raw "as written by the city"
        text hours_category "24h, restricted, mixed, unknown"
        boolean closes_for_events
        text accessibility "Full/Partial, etc."
        text audited_space_key FK "designated audited space"
    }

    SPACES {
        text space_key PK "pops_number-position, e.g. M050022-1"
        text pops_number FK
        text space_type_raw "as written by the city"
        text space_category "plaza, arcade, indoor, passage, other"
    }

    AMENITY_TYPES {
        text amenity PK "21 values, e.g. Seating, Restrooms"
    }

    REQUIRED_AMENITIES {
        text pops_number PK, FK
        text amenity PK, FK
    }

    SITE_VISITS {
        int visit_id PK
        text pops_number FK
        text space_key FK "NULL only if space_not_located"
        timestamptz visited_at
        text outcome "audited, audited_access_denied, space_not_located, access_lost_confirmed"
        text observed_setting "indoor, outdoor, unknown"
        boolean was_open
        boolean entrance_found
        text access_instructions "one line on how to get in"
        text entrance_photo_path "e.g. photos/M050022-2027-03-03.jpg"
        text food_rule "posted_allowed, posted_not_allowed, no_posted_rule"
        int[] hours_recorded_days "days whose full schedule was recorded"
    }

    OBSERVED_AMENITIES {
        int visit_id PK, FK
        text amenity PK, FK
        boolean present
    }

    POSTED_HOURS {
        int visit_id PK, FK
        int day_of_week PK "0 = Sunday"
        time open_time PK
        time close_time "may be 24:00"
    }

    STATUS_REPORTS {
        bigint report_id PK
        text pops_number FK
        text status "still_open or blocked"
        timestamptz reported_at "set by the database"
    }
```

### Keys and rules
- `pops_number` (the city's ID) is the natural key for buildings. `space_key` is built from it plus the space's position in the city's `Public_Space_Type` list. It stays the same every time the database is rebuilt from the same city CSV, which is pinned by version and checksum.
- `SPACES` has `UNIQUE (pops_number, space_key)`. `SITE_VISITS (pops_number, space_key)` and `BUILDINGS (pops_number, audited_space_key)` reference that pair, so a visit's space always belongs to the right building.
- Fixed lists (`outcome`, `observed_setting`, `food_rule`, `status`, `space_category`, `hours_category`, `construction_status`) are enforced with `CHECK` constraints.
- `REQUIRED_AMENITIES` never stores "None" or blanks. `AMENITY_TYPES` holds the city's 21 real values.
- `OBSERVED_AMENITIES`: an amenity with no row for a visit means **not checked**, not absent. Each visit checks at least Seating, Tables, Restrooms, Drinking Fountain, Climate Control and Plaque/Sign.
- `POSTED_HOURS`:
  - `CHECK (open_time < close_time)`; `close_time` may be `24:00`.
  - A day can have several time ranges.
  - Hours that run past midnight are split into two rows: `[open, 24:00)` on one day and `[00:00, close)` on the next.
- `hours_recorded_days` separates "closed" from "no data": a day in the list with no `POSTED_HOURS` rows was **explicitly closed**, and a day not in the list has **no data**.
- Free-text visit notes are not stored in the database. They stay in a private file outside the repository.

## Tables explained

| Table | Source | Rows (estimate) | Purpose |
|---|---|---|---|
| `raw.pops` | City CSV | 392 | Original data, never edited |
| `raw.site_visits`, `raw.observed_amenities`, `raw.posted_hours` | My visit CSVs in the repository | Same as below | Visit data as recorded |
| `buildings` | Cleaned from raw | 366 | One row per Manhattan POPS building, shown as a map marker |
| `spaces` | Cleaned from raw | 571 | One row per individual public space (a building can have several) |
| `amenity_types` | Cleaned from raw | 21 | The city's fixed amenity list |
| `required_amenities` | Cleaned from raw | ~2,030 | One row per building and required amenity |
| `site_visits` | My field visits | 25+ buildings (at least 17 of the 33 indoor candidates, plus some outdoor) | One row per visit, with its outcome |
| `observed_amenities` | My field visits | ~150–250 | One row per visit and amenity checked |
| `posted_hours` | My field visits | ~150–250 | Opening times from posted signs, one row per time range |
| `status_reports` | App users | tens to low hundreds | Anonymous "Still Open / Blocked" reports. No user location, identity or IP address is stored |

## Access design

| Schema | Holds | Exposed to the app? |
|---|---|---|
| `raw`, `clean` | Tables and internal views | No |
| `logic` | `open_status()`, `throttle_report()` | No |
| `bi` | Dashboard views | No |
| `api` | App views and `status_reports` | **Yes, the only one** (`public` is removed from the exposed list) |

| Role | Gets |
|---|---|
| `api_owner` (no login, read-only) | Owns the `api` and `bi` views and the `logic` functions. Has `USAGE` on `clean` and `api`, column-level `SELECT` on the columns its views need, **and** a matching RLS policy `FOR SELECT TO api_owner USING (true)` on each of those tables. With RLS on, grants alone return no rows. |
| `anon` (the public key in the app) | `USAGE` on `api`; `SELECT` on `api.v_app_spaces` and `api.v_open_now` only; `INSERT (pops_number, status)` on `api.status_reports`; `USAGE` on `logic` and `EXECUTE` on `logic.open_status(timestamptz)` only. Nothing on `raw`, `clean` or `bi`. |
| `bi_reader` (login with its own password) | `USAGE` on `bi` and `SELECT` on its views. Nothing else. |

- **RLS is turned on for every table**, including tables created by SQL scripts. Supabase does not turn it on automatically for those.
- **App views are owner-rights views** owned by `api_owner`. They list their columns explicitly (never `SELECT *`) and contain only public information.
- **Function permissions:**
  - PostgreSQL lets everyone run a new function by default. So every function is created in the same transaction as `REVOKE EXECUTE ON FUNCTION … FROM PUBLIC`, and access is then granted back only where needed.
  - PostgreSQL checks permission to run a function against the user calling the view, so `anon` needs `EXECUTE` on `logic.open_status`. Because `logic` isn't exposed, the function can't be called directly through the API.
  - Both functions are `SECURITY DEFINER` with `SET search_path = ''` and fully qualified names.
- **Keys:** the secret `service_role` key is never put in the app or the repository.
- **Testing (Weeks 1–2):** with the real public key and the real `bi_reader` login, check that the allowed views return rows and that every other table, view and function is refused.

## Protecting status reports

The "Still Open" / "Blocked" buttons write to **`api.status_reports`**, the only table in the exposed schema. A report is about a **building** (`pops_number`).

- **Columns:**
  - `pops_number` is `NOT NULL`, with a foreign key to `buildings`;
  - `status` is `NOT NULL` and limited to `still_open` or `blocked`;
  - `reported_at` defaults to `now()`. The app cannot set it, because `anon` can insert only `pops_number` and `status`.
- **No read-back:** `anon` has an RLS `INSERT` policy and no `SELECT`. The app inserts without asking for the row back (`Prefer: return=minimal`).
- **Throttle:** a `BEFORE INSERT` trigger, `logic.throttle_report()`, runs as `api_owner`.
  - It takes a transaction-level advisory lock, so simultaneous reports are checked one at a time.
  - It rejects a report if the same building already has **3 or more** reports in the last 10 minutes, or the table has **200 or more** in the last hour.
- **Accepted risk:** no IP address or identity is stored. So the throttle limits how many reports are accepted, but one person could still use up the shared limit.
- **Reports never change the Open Now status.**
- **Retention:** reports are deleted after 90 days. They are not backed up, since losing them does no harm.
- **Courtesy limit:** the app also limits each device to one report per space per hour (`localStorage`). This is a courtesy, not protection.
- **Tests:** simultaneous inserts; a multi-row insert; an invalid status; a client-supplied `reported_at` (must be rejected).

## Reporting views

| View | Used by | Answers |
|---|---|---|
| `clean.v_latest_visit` | Other views | The latest visit to each building's designated space (for "Last visited"). Ties are broken by `visited_at`, then `visit_id` |
| `clean.v_space_evidence` | Other views | One row per designated space. Each field comes from the latest visit that recorded it; `access_lost_confirmed` overrides everything |
| `clean.v_amenity_evidence` | Other views | One row per designated space and amenity: the latest observation and its date |
| `api.v_app_spaces` | Web app | Everything the app shows for each building: location, category, city hours, verified evidence and dates, photo |
| `api.v_open_now` | Web app | `pops_number, status, status_source, verified_on, may_close_for_events` from `logic.open_status(now())`. See below |
| `bi.v_required_vs_observed` | Dashboard | For each audited building: each required amenity is **found**, **not observed in the audited space**, or **not checked**. The number of audited buildings is shown as the denominator |
| `bi.v_seating_by_district` | Dashboard | Buildings with required seating, required tables, and indoor candidates per community district |

A one-space audit can't prove a building-wide violation. That's why the dashboard says "not observed in the audited space", not "missing".

Should-have views (not built in the core): `api.v_report_recent` (the latest report per building, for a "Reported blocked 2 hours ago" hint) and `bi.v_report_summary` (reports by building and week).

### "Open Now" logic

City data has no opening times for restricted-hours spaces, and its hours category is for the whole building. So the status is decided by these rules, in order; the first one that matches wins:

| # | Condition (for the building's designated space, using the evidence rules above) | Status shown |
|---|---|---|
| 1 | The latest visit's outcome is `access_lost_confirmed` (space removed or converted) | **Not accessible** (verified on [date]) |
| 2 | Now is inside a posted time range `[open, close)` | **Open now** (hours verified [date]) |
| 3 | Today's full schedule was recorded (no ranges means closed that day), and now is outside every range | **Closed now** (hours verified [date]) |
| 4 | Some posted hours were recorded, but not today's full schedule | **Hours unknown today** |
| 5 | No posted hours; city hours are exactly "24 Hours"; the building is completed | **Open 24 hours** (per city records, for the building) |
| 6 | City hours mix "24 Hours" and "Restricted Hours" | **Hours vary by area** (per city records) |
| 7 | The building is under construction, or its status is unknown | **Status unknown** (per city records) |
| 8 | Anything else | **Hours unknown** |

- A locked door seen on one visit is recorded (`was_open = false`), but it isn't a loss of access and doesn't change the status by itself.
- Field evidence (rules 1–4) replaces city records (rules 5–8) for that building.
- If the city lists "Closing for Events", every status adds "May close for events".
- **Dates come from the evidence used.** "Hours verified" is the date of the visit that supplied the hours, and each amenity shows the date of its own observation. The details page also shows "Last visited". For example, hours recorded on March 3 and a locked-door revisit on March 10 show "Hours verified March 3 · Last visited March 10".
- **Time zone:** the rules are one SQL function, `logic.open_status(at timestamptz)`, and `api.v_open_now` calls it with `now()`. It converts the time with `at AT TIME ZONE 'America/New_York'` and takes the day from `EXTRACT(DOW …)` (0 = Sunday). The phone's time zone is never used, and the database itself runs on UTC.

### Tests for the "Open Now" logic

Each case calls `logic.open_status()` with a fixed timestamp:

- the exact opening and closing minute (closing time is exclusive);
- hours that run past midnight (split into two rows);
- **March 14, 2027** (clocks go forward) and **November 7, 2027** (clocks go back);
- a day recorded as closed vs. a day with no data;
- a partial schedule: **Open now** inside the recorded range, **Hours unknown today** outside it;
- both mixed-hours values ("24 Hours; Restricted Hours", and the version with "Closing for Events");
- an Under Construction building;
- confirmed loss of access vs. a one-time locked door;
- a visit to a space that isn't the designated one, which must not change the status;
- a locked-door revisit with nothing new recorded. It must keep the earlier schedule and seating, show "Hours verified [earlier date] · Last visited [revisit date]", and keep seating as **found** in `bi.v_required_vs_observed`;
- a later `access_lost_confirmed` visit, which must override earlier evidence that the space was open.

## Example question the data can answer

> Of the indoor spaces I audited at buildings required to provide seating, how many had seating, and how many posted rules against eating?

```sql
SELECT
    COUNT(*)                                              AS audited_indoor_required_seating,
    COUNT(*) FILTER (WHERE am.present IS TRUE)            AS seating_found,
    COUNT(*) FILTER (WHERE am.present IS FALSE)           AS seating_not_observed,
    COUNT(*) FILTER (WHERE am.present IS NULL)            AS seating_not_checked,
    COUNT(*) FILTER (WHERE e.food_rule = 'posted_not_allowed') AS no_eating_posted
FROM clean.v_space_evidence e
JOIN clean.required_amenities r
  ON r.pops_number = e.pops_number
 AND r.amenity = 'Seating'
LEFT JOIN clean.v_amenity_evidence am
  ON am.space_key = e.space_key
 AND am.amenity = 'Seating'
WHERE e.observed_setting = 'indoor'
  AND NOT e.access_lost;
```

Because it reads the evidence views, a later revisit that recorded nothing new doesn't erase an earlier seating observation.
