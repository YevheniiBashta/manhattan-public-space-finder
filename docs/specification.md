# Project Specification

## Goal

Help people in Manhattan find a free place to sit or eat their own food, indoors or out, and make it clear which spaces are actually open, how to get in, and what's really there.

The app covers all Manhattan POPS. Indoor spaces are the highlight: they matter most when it's too cold, too hot or crowded, and they are the hardest to find and check from the street, so site visits focus on them.

## Success criteria (end of semester)

- The web app is online at a public link and shows all 366 Manhattan POPS buildings.
- At least 25 spaces are field-verified, covering most of Manhattan's indoor POPS.
- At least 5 people who match the main user profile have tested the app, and the results are documented.
- The dashboard answers at least three questions about seating availability and required vs. observed amenities.
- All code, SQL scripts and documentation are in the GitHub repository.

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
9. As an analyst, I want to see POPS counts, seating and indoor spaces by community district.
10. As an analyst, I want to see which required amenities were missing at visited spaces.

## Features

### Must have (core project)

| Feature | Details |
|---|---|
| Map | All Manhattan POPS buildings as markers. Verified spaces look different from unverified ones |
| Near me | Asks for location only when the user taps "Find spaces near me." Sorts by distance |
| List view | Same spaces as the map, sorted by distance |
| Details page | Name, address, space type, required amenities, hours status, and (if verified) photo, directions, posted hours, food rule and verification date |
| Filters | Open Now, Indoor, Seating |
| Open Now status | Open now / Closed now / Open 24 hours (per city records) / Hours unknown. See [data-model.md](data-model.md) |
| Status report | "Still Open" / "Blocked" buttons on each details page. Stores only the space and time |
| Site-visit data | 25+ verified spaces with photo, directions, posted hours, observed amenities and food rule |
| Dashboard | Spaces by community district, indoor vs. outdoor, seating and restrooms, required vs. observed |

### Should have (if time allows)

- Filters for Tables and Restrooms
- "Most recent report" shown on the details page (for example, "Reported open 2 days ago")
- Neighborhood names (from the city's neighborhood boundaries) instead of community district numbers
- Verified visits to every remaining indoor POPS, plus nearby outdoor plazas

### Out of scope

These are deliberately left out to keep the project achievable in one semester:

- User accounts or sign-in
- User-submitted photos or reviews
- Walking directions (users can open the address in their own maps app)
- Native iOS / Android apps or app store publishing
- Boroughs other than Manhattan (they have only 26 POPS combined)
- Real-time crowd levels

## Non-functional requirements

| Area | Requirement |
|---|---|
| Devices | Works in current mobile Safari and Chrome. Usable on a phone screen first, desktop second |
| Privacy | No accounts. User location is never saved. Status reports are anonymous |
| Security | The public app can only read reporting views and add status reports (enforced by database access rules) |
| Accuracy | Every piece of information shows its source: "per city records" or "verified on [date]" |
| Hosting | Served over HTTPS (required for location access) |
| Reproducibility | The clean database can be rebuilt from the raw CSV by running the SQL scripts in order |

## User testing plan (Week 13)

Five or more people who match the main user profile each get two tasks:

1. "Find the closest indoor place where you can sit, and tell me if it's open."
2. "Using the app, find the entrance to [a verified space] and get inside." (done on site, where possible)

For each person I'll record: whether they completed each task, how long it took, and what confused them. Results and resulting changes go into the final report.
