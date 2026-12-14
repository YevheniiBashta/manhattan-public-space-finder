# Data Model

The database has three layers:

- **Raw:** the city CSV exactly as downloaded.
- **Clean:** organized tables built from the raw data by SQL scripts, plus tables for my site visits and user reports.
- **Reporting:** SQL views the app and dashboard read from.

This is the planned design. Column details may change once development starts.

## Entity-relationship diagram (clean layer)

```mermaid
erDiagram
    BUILDINGS ||--|{ SPACES : "has"
    BUILDINGS ||--o{ REQUIRED_AMENITIES : "must provide"
    BUILDINGS ||--o{ SITE_VISITS : "verified by"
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
        int year_completed
        boolean hours_24
        boolean hours_restricted
        boolean closes_for_events
        text accessibility "Full/Partial, etc."
        boolean is_indoor "derived from space types and climate control"
    }

    SPACES {
        int space_id PK
        text pops_number FK
        text space_type_raw "as written by the city"
        text space_category "plaza, arcade, indoor, passage, other"
        numeric size_sqft
    }

    REQUIRED_AMENITIES {
        text pops_number FK
        text amenity "one of 22 values, e.g. Seating, Restrooms"
    }

    SITE_VISITS {
        int visit_id PK
        text pops_number FK
        timestamptz visited_at
        boolean was_open
        boolean entrance_found
        text access_instructions "one line on how to get in"
        text entrance_photo_path
        boolean seating_observed
        boolean tables_observed
        boolean restroom_observed
        boolean climate_controlled_observed
        text food_rule "posted_allowed, posted_not_allowed, no_posted_rule"
        text notes
    }

    POSTED_HOURS {
        int visit_id FK
        int day_of_week "0 = Sunday"
        time open_time
        time close_time
    }

    STATUS_REPORTS {
        int report_id PK
        text pops_number FK
        text status "still_open or blocked"
        timestamptz reported_at
    }
```

## Tables explained

| Table | Source | Rows (estimate) | Purpose |
|---|---|---|---|
| `raw_pops` | City CSV | 392 | Original data, never edited |
| `buildings` | Cleaned from raw | 366 | One row per Manhattan POPS building, shown as a map marker |
| `spaces` | Cleaned from raw | 571 | One row per individual public space (a building can have several) |
| `required_amenities` | Cleaned from raw | ~2,000 | One row per building and required amenity |
| `site_visits` | My field visits | 25+ (all remaining indoor spaces, plus some outdoor) | What I observed in person |
| `posted_hours` | My field visits | ~150–250 | Opening times from posted signs, one row per day |
| `status_reports` | App users | tens to low hundreds | Anonymous "Still Open / Blocked" reports. No user location or identity is stored |

## Reporting views

| View | Used by | Answers |
|---|---|---|
| `v_app_spaces` | Web app | Everything the app shows for each building: location, category, flags, latest verified visit, photo |
| `v_open_now` | Web app | Is this space open right now? See logic below |
| `v_required_vs_observed` | Dashboard | For each visited building: which required amenities were actually found |
| `v_seating_by_district` | Dashboard | Buildings with required seating, tables and indoor space per community district |
| `v_report_summary` | Dashboard | Status reports by building and week |

### "Open Now" logic

City data has no actual opening times for restricted-hours spaces, so the status has three levels of confidence:

| Situation | Status shown |
|---|---|
| Posted hours recorded on a site visit, and the current New York time is within them | **Open now** (verified hours) |
| Posted hours recorded, current time outside them | **Closed now** |
| No posted hours, but city data says 24 hours | **Open 24 hours** (per city records) |
| Anything else | **Hours unknown** |

The current time is always calculated in New York time (`America/New_York`). The database itself runs on UTC.

## Example question the data can answer

> Of the indoor spaces I visited that are required to provide seating, how many actually had seating, and how many posted rules against eating?

```sql
SELECT
    COUNT(*)                                              AS visited_indoor_with_required_seating,
    COUNT(*) FILTER (WHERE v.seating_observed)            AS seating_found,
    COUNT(*) FILTER (WHERE v.food_rule = 'posted_not_allowed') AS no_eating_posted
FROM buildings b
JOIN site_visits v        ON v.pops_number = b.pops_number
JOIN required_amenities a ON a.pops_number = b.pops_number
WHERE b.is_indoor
  AND a.amenity = 'Seating';
```

(If a building was visited more than once, the final version will use only the latest visit.)
