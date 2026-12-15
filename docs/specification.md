# Project Specification

## Goal

Help people in Manhattan find a free place to sit or eat their own food, indoors or out, and make it clear which spaces are actually open, how to get in, and what's really there.

The app covers all Manhattan POPS. Indoor spaces are the highlight: they matter most when it's too cold, too hot or crowded, and they are the hardest to find and check from the street, so site visits focus on them.

## Success criteria (end of semester)

- The web app is online at a public link and shows all 366 Manhattan POPS buildings. Buildings the city doesn't list as completed are labeled.
- At least 25 buildings are field-verified, including at least 17 of the 33 indoor-POPS candidates.
- At least 5 people who match the main user profile have tested the app, and the results are documented.
- The dashboard answers at least three questions about seating availability and required vs. observed amenities.
- All code, SQL scripts, site-visit data and documentation are in the GitHub repository.

## Users

| User | Situation | What they need |
|---|---|---|
| **Visitor** (tourist, student) | Walking around Midtown, tired, wants to sit and eat a sandwich they brought | The closest free indoor seating that's open now, and whether eating is allowed |
| **Commuter** | 30 minutes early for a train, cold outside | Somewhere warm nearby to wait |
| **Older adult** | Needs to rest regularly while walking | Reliable information that seating actually exists before walking there |
| **Analyst / advocate** | Studying public space in Manhattan | Where public seating is, and whether buildings provide what they're required to |

## User stories

**Finding a space**
1. As a visitor, I want to see public spaces near me on a map, so I can walk to the closest one.
2. As a visitor, I want to filter for indoor spaces with seating that are open now, so I don't walk to a closed or outdoor space.
3. As a visitor, I want to see the spaces as a list sorted by distance, so I can compare them quickly.
4. As a visitor who doesn't share my location, I want to browse the map myself, so the app still works.

**Getting in**
5. As a visitor, I want to see a photo of the entrance and one line of directions, so I can find the right door.
6. As a visitor, I want to know whether eating is allowed according to posted rules, so I don't get asked to leave.
7. As a visitor, I want to see when information was last verified, so I know how much to trust it.

**Reporting**
8. As a visitor, I want to tap "Still Open" or "Blocked" for a space, so other people get current information. No account needed.

**Analysis**
9. As an analyst, I want to see POPS counts, seating and indoor candidates by community district.
10. As an analyst, I want to see which required amenities were not observed at audited spaces.

## Features

### Must have (core project)

| Feature | Details |
|---|---|
| Map | All Manhattan POPS buildings as markers. Verified buildings look different from unverified ones |
| Near me | Asks for location only when the user taps "Find spaces near me". Sorts by distance on the phone; location is never sent to the database |
| List view | Same buildings as the map, sorted by distance |
| Details page | Name, address, space type, required amenities and hours status, each with its source. If verified: photo, directions, posted hours, food rule, observed amenities, "Hours verified [date]" and "Last visited [date]" |
| Filters | Open Now, Indoor, Seating. **Same-space rule:** when two or more filters are on, a building matches only if every selected condition is true of the **same audited space**: observed indoor; posted hours put it open now; seating observed. Conditions that aren't selected aren't checked; for example, Indoor + Seating matches even when hours are unknown. With a single filter, unverified buildings can match on city data, labeled "Indoor candidate", "Seating required" or "Open 24 hours" (all "per city records"). They never match a combination of filters. Open Now includes only *Open now* and *Open 24 hours (per city records)* |
| Open Now status | Open now / Closed now / Hours unknown today / Open 24 hours (per city records) / Hours vary by area / Status unknown / Hours unknown / Not accessible, plus "May close for events" where the city lists it. Rules and their order are in [data-model.md](data-model.md#open-now-logic) |
| Status report | "Still Open" / "Blocked" buttons on each details page. Insert-only and throttled. Stores only the building, the status and the time. Never changes the Open Now status |
| Site-visit data | 25+ verified buildings, one audited space each, with entrance photo, directions, posted hours, observed amenities and food rule |
| Dashboard | Buildings by community district, indoor candidates, seating and restrooms, required vs. observed. Delivered as a Power BI Desktop file (`.pbix`) and a PDF export; a public link only if CUNY allows it |

### Visit outcomes

Every visit records exactly one outcome:

| Outcome | Meaning | Counts toward the 25? | Effect in the app |
|---|---|---|---|
| `audited` | The space was found and observed | Yes | Its evidence is used |
| `audited_access_denied` | The space was found, but entry was refused or the door was locked | Yes; amenities that couldn't be checked stay **not checked** | Recorded as "found closed" only |
| `space_not_located` | No public space could be found on site | No; it is an attempt to revisit | None |
| `access_lost_confirmed` | The space was clearly removed, converted or permanently closed (signage, staff or construction) | Yes | **Not accessible** |

A missing hours sign, or a photo that couldn't be taken, is recorded as a missing field on an `audited` visit; it doesn't change the outcome. Food rules are recorded on every visit from the first one.

### Should have (if time allows)

- Filters for Tables and Restrooms
- "Most recent report" shown on the details page (for example, "Reported blocked 2 hours ago"), through the `api.v_report_recent` view
- Status reports by building and week in the dashboard (`bi.v_report_summary`)
- Neighborhood names (from the city's neighborhood boundaries) instead of community district numbers
- Verified visits to every remaining indoor candidate, plus nearby outdoor plazas

### Out of scope

These are deliberately left out to keep the project achievable in one semester:

- User accounts or sign-in
- User-submitted photos or reviews
- Walking directions (users can open the address in their own maps app)
- Native iOS / Android apps or app store publishing
- Boroughs other than Manhattan (they have only 26 POPS combined)
- Real-time crowd levels
- Offline maps (the map tile policy doesn't allow downloading tiles for offline use)

### Week 3 proof

By the end of Week 3, two things must work end to end:
1. The deployed map, opened on a phone over HTTPS.
2. The SQL → Power BI Desktop connection, with the CSV-export fallback tested.

### If time runs short

Cut in this order:
1. Neighborhood names
2. Report summaries and "most recent report"
3. Anonymous status reports (the first core feature cut if the project is behind at the Week 8 midpoint; the final report would explain why)
4. Extra outdoor visits
5. Home-screen (PWA) polish

**Never cut:** map and list, details page, the conservative Open Now and Indoor filters, 25 verified buildings, reproducible SQL, the Power BI Desktop report, and 5 user tests.

## Non-functional requirements

| Area | Requirement |
|---|---|
| Devices | Works in current mobile Safari and Chrome. Usable on a phone screen first, desktop second |
| Accessibility | Screen-reader support turned on in Flutter web. Readable at 200% text size. Sufficient color contrast |
| Performance | First load usable within 5 seconds on simulated 4G (Lighthouse), measured from Week 3. If map tiles fail to load, the list and details pages still work |
| Freshness | Statuses refresh when the app returns to the foreground and every 5 minutes. If the last successful refresh is more than 10 minutes old, the Open Now filter returns no results and shows "Can't confirm open status right now (last updated hh:mm)" |
| Privacy | No accounts. Location is used only on the device and is never sent to the project database. Status reports store only the building, the status and the time |
| Security | Only the `api` schema is exposed. The public app can only read the app views and add status reports (enforced by database grants and Row Level Security, and checked with access tests) |
| Accuracy | Every piece of information shows its source: "per city records", or "verified [date]" with "Last visited [date]" |
| Hosting | Firebase Hosting over HTTPS (required for location access). Phone testing uses deployed preview links |
| Reproducibility | The whole database can be rebuilt in a new Supabase project from the pinned city CSV and the committed site-visit CSVs by running the SQL scripts in order |

## User testing plan (Week 12)

Five or more people who match the main user profile each get two tasks:

1. "Find the closest indoor place where you can sit, and tell me if it's open."
2. "Using the app, find the entrance to [a verified building's space] and get inside." (done on site at nearby verified buildings, where possible)

For each person I'll record: whether they completed each task, how long it took, and what confused them. Results and resulting changes go into the final report.

**Ethics and logistics:**
- In Week 8, before recruiting, I'll ask the instructor whether Brooklyn College / CUNY human-subjects (HRPP) review applies.
- Each participant gets a short verbal consent script.
- I won't record names, and won't make audio or video recordings without permission. Participant records stay out of the repository.
- Recruiting happens in Weeks 9–11.
