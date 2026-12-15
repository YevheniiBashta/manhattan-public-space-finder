# Manhattan Public Space Finder

**Find a free place to sit or eat, indoors or out.**

A mobile-friendly web app that helps people find free places in Manhattan to sit or eat their own food, indoors or out, using the city's Privately Owned Public Spaces (POPS), plus an analytics dashboard comparing what these spaces are required to provide with what is actually there.

> **Status:** Planning complete. Development runs January 28 – May 27, 2027, as a project for CISC 4900, Independent and Group Projects.

## The problem

Manhattan is one of the most crowded places in the country, and its most popular spots, like Chelsea Market, are almost always packed. There is often nowhere to sit down or eat food you brought or just bought, so people end up wandering around, looking for any free bench or seat.

Google Maps shows restaurants and cafés, but not free places where you can sit down or eat your own food without buying something. Tips on social media are scattered and often outdated.

Manhattan has **571 privately owned public spaces at 366 buildings**: plazas, arcades and indoor atriums that building owners must keep open to the public in exchange for extra floor space. Most people don't know they exist. Even when someone finds one, they can't tell:

- whether it's open right now (for the 96 buildings with restricted hours, the city's data doesn't say which hours),
- which door is the public entrance, or
- whether they're allowed to sit and eat there.

## What this project will produce

1. **A mobile-friendly web app.** A map and list of all Manhattan POPS, sorted by distance, with filters for Open Now, Indoor and Seating. Each building has a details page. Field-verified buildings show an entrance photo, directions for getting in, posted hours and posted food rules, each with the date it was verified.
2. **Field-verified data.** In-person visits to at least 25 buildings, including at least 17 of the 33 with indoor POPS, plus nearby outdoor plazas if time allows. Each visit audits one public space and records what is actually there. Visits focus on indoor spaces in Midtown and the Financial District because they are the hardest to check from the street: hidden entrances, unlisted hours and rules posted inside. Outdoor plazas are visible from the sidewalk.
3. **An analytics dashboard** in Power BI. Where public seating exists across Manhattan, and how observed conditions compare with what each building is legally required to provide.
4. **A documented SQL data pipeline** that turns the raw city dataset and my site-visit records into clean, analysis-ready tables, and can rebuild the database from the repository.

## Existing alternatives

| Alternative | What it lacks for this use |
|---|---|
| [APOPS](https://apops.mas.org/) (Municipal Art Society) | The most detailed POPS resource, with a map and filters by required amenity. But the filters show what buildings are *required* to have, not what is there today; "Food Service" means a required café or kiosk, not permission to eat your own food; there is no "open now", "near me" or indoor filter; and pages are current as of March 2023, with photos over a decade old (from 2000 and 2012) |
| [NYC Open Data POPS map](https://data.cityofnewyork.us/City-Government/Privately-Owned-Public-Spaces-POPS-Map/qeta-4kqg) | Shows only legal requirements and an hours category; no opening times, filters, photos or "near me" |
| Google Maps | Doesn't identify free public seating |
| Social media and web searches | Scattered, unverified and often outdated |

This project combines the city's data with current, dated site visits in a mobile tool built around one question: where can I sit or eat for free near me, right now?

## Who it's for

- **Main users:** people on foot in Manhattan who need a free place to sit or eat, especially indoors when it's too cold, too hot or crowded, such as tourists, commuters, students and older adults.
- **Dashboard audience:** community boards, public-space advocates and urban-planning students.

## Tech stack

| Part | Technology |
|---|---|
| Web app | Flutter (Dart), compiled for the web |
| Map | `flutter_map` with OpenStreetMap tiles |
| Database | PostgreSQL on Supabase |
| Data cleaning | SQL, in layered raw, clean and reporting schemas |
| Dashboard | Power BI Desktop (delivered as `.pbix` and PDF) |
| Hosting | Firebase Hosting (app and entrance photos) |

The reasons for each choice are in [docs/architecture.md](docs/architecture.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/specification.md](docs/specification.md) | Goals, users, features, visit outcomes, what's out of scope |
| [docs/architecture.md](docs/architecture.md) | System diagram, data flow, tech stack rationale, privacy and risks |
| [docs/data-model.md](docs/data-model.md) | Database tables, access design and "Open Now" rules |
| [docs/data-findings.md](docs/data-findings.md) | What the real city data contains, and what it's missing |

## Timeline

15 working weeks, January 28 to May 27, 2027. That span is 17 calendar weeks; the other two are breaks. The calendar dates of each week will be added from the spring 2027 academic calendar.

| Week | Milestone |
|---|---|
| 1-2 | Repository and Supabase set up: schemas, access rules and access tests. City data loaded and cleaned |
| 3 | Map of all Manhattan POPS online. **Week 3 proof:** the deployed map works on a phone over HTTPS, and Power BI Desktop connects to the database (CSV fallback tested) |
| 4 | Details page. Visit form tried on the first 3 buildings, and the data model adjusted |
| 5 | **Live presentation**: working map and first verified buildings. List view |
| 6-7 | Filters (Open Now, Indoor, Seating). Entrance photos, directions and posted hours in the app |
| 8 | **Midpoint milestone** and **progress video**: working app with filters and 15+ verified buildings. "Still Open / Blocked" report button |
| 9-11 | 25+ verified buildings. Analytics dashboard, including required vs. observed. Recruiting testers |
| 12 | Testing with 5+ real users |
| 13 | Fixes from testing, data accuracy check, revisits |
| 14-15 | Polish, final report and **final video** |

**Site visits:**
- Week 4: try out the visit form on 3 buildings.
- Weeks 5–11: 3–4 buildings per week, with at least two 4-building weeks, grouped by walking route.
- Checkpoints: 3+ verified buildings by Week 5, 15+ by Week 8, 25+ by Week 11.
- A weekday visit block every other week, for office buildings closed on weekends, and a revisit block in Week 13.
- Food rules are recorded on every visit.

**Weekly time budget (about 15 hours):**
- about 9 hours on weekday evenings building the app and data;
- about 4 hours of site visits on Saturdays;
- about 2 hours on Sundays for the dashboard, documentation and planning.

Every other week, a weekday visit block takes the place of 2–3 hours of evening work.

## Data source

[Privately Owned Public Spaces (POPS)](https://data.cityofnewyork.us/d/rvih-nhyn), NYC Department of City Planning, via NYC Open Data. Version 26v1 (refreshed November 5, 2026), pinned by checksum in the repository.

## Attribution

- POPS data: NYC Department of City Planning, via NYC Open Data.
- Map data: © OpenStreetMap contributors.
- [APOPS](https://apops.mas.org/) (Municipal Art Society) is used only as a cross-check for required hours, with credit.

## AI use

I used AI tools to help draft and review the planning documents: Claude for drafting and analysis, and OpenAI Codex as a second reviewer of the revision plan. I will use AI tools for coding help during development. I review and understand all AI-assisted work before committing it. The project idea, data analysis, site visits, and design decisions are my own.
