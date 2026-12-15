# Manhattan Public Space Finder

**Find a free place to sit or eat, indoors or out.**

A mobile-friendly web app that helps people find free places in Manhattan to sit or eat their own food, indoors or out, using the city's Privately Owned Public Spaces (POPS), plus an analytics dashboard comparing what these spaces are required to provide with what is actually there.

> **Status:** Planning complete. Development runs January 28 – May 27, 2027, as a CISC 4900 capstone project.

## The problem

Manhattan is one of the most crowded places in the country, and its most popular spots, like Chelsea Market, are almost always packed. There is often nowhere to sit down or eat food you brought or just bought, so people end up wandering around, looking for any free bench or seat.

Google Maps shows restaurants and cafés, but not free places where you can sit down or eat your own food without buying something. Tips on social media are scattered and often outdated.

Manhattan has **571 privately owned public spaces at 366 buildings**: plazas, arcades and indoor atriums that building owners must keep open to the public in exchange for extra floor space. Most people don't know they exist. Even when someone finds one, they can't tell:

- whether it's open right now (for about 100 buildings with restricted hours, the city's data doesn't say which hours),
- which door is the public entrance, or
- whether they're allowed to sit and eat there.

## What this project will produce

1. **A mobile-friendly web app.** A map and list of all Manhattan POPS, sorted by distance, with filters for Open Now, Indoor and Seating. Each space has a details page. Field-verified spaces show an entrance photo, directions for getting in, posted hours and posted food rules.
2. **Field-verified data.** In-person visits to at least 25 spaces, aiming to cover every indoor POPS that still exists, plus nearby outdoor plazas if time allows. Visits focus on indoor spaces in Midtown and the Financial District and record what is actually there. Indoor spaces come first because they are the hardest to check from the street: hidden entrances, unlisted hours and rules posted inside. Outdoor plazas are visible from the sidewalk.
3. **An analytics dashboard.** Where public seating exists across Manhattan, and how observed conditions compare with what each building is legally required to provide.
4. **A documented SQL data pipeline** that turns the raw city dataset into clean, analysis-ready tables.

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
| Map | `flutter_map` with free map tiles |
| Database | PostgreSQL on Supabase |
| Data cleaning | SQL, in layered staging and reporting tables |
| Dashboard | Power BI |
| Hosting | Static web hosting (Netlify or Firebase Hosting) |

The reasons for each choice are in [docs/architecture.md](docs/architecture.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/specification.md](docs/specification.md) | Goals, users, features, what's out of scope |
| [docs/architecture.md](docs/architecture.md) | System diagram and tech stack rationale |
| [docs/data-model.md](docs/data-model.md) | Database tables and how they relate |
| [docs/data-findings.md](docs/data-findings.md) | What the real city data contains, and what it's missing |

## Timeline

15 working weeks, January 28 to May 27 (not counting breaks).

| Weeks | Milestone |
|---|---|
| 1–2 | Repository set up, city data loaded and cleaned |
| 3–4 | Map of all Manhattan POPS online, first site visits |
| 5 | **Live presentation**: working map and first verified spaces |
| 6–8 | Filters, list view, 15+ verified spaces, report button (**midpoint milestone** and **progress video**) |
| 9–11 | 25+ verified spaces, analytics dashboard |
| 12–13 | Testing with 5+ real users, fixes, data accuracy check |
| 14–15 | Final report and **final video** |

## Data source

[Privately Owned Public Spaces (POPS)](https://data.cityofnewyork.us/d/rvih-nhyn), NYC Department of City Planning, via NYC Open Data.

## AI use

I used AI tools (Claude) to help draft the planning documents and will use them for coding help during development. I review and understand all AI-assisted work before committing it. The project idea, data analysis, site visits, and design decisions are my own.
