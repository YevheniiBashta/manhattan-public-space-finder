# Data Findings (Pre-Proposal Exploration)

Before proposing this project, I downloaded the official dataset to check that it can support the app.

**Source:** [Privately Owned Public Spaces (POPS)](https://data.cityofnewyork.us/d/rvih-nhyn), NYC Department of City Planning, via NYC Open Data. Current version 26v1, last refreshed November 5, 2026 (the city updates it every 6 months). Built from the city's 2018 POPS database, created with Jerold S. Kayden and the Municipal Art Society. Checked December 2026.

## Size

| | Count |
|---|---|
| POPS buildings citywide | 392 |
| **POPS buildings in Manhattan** | **366** (93% of the city's total) |
| **Individual public spaces in Manhattan** | **571** (one building can have several, e.g. a plaza and an arcade) |

Every Manhattan record has latitude and longitude, so all 366 buildings can go on the map.

## Where they are

Most Manhattan POPS are in a few community districts:

| Community District | Area | Buildings |
|---|---|---|
| 5 | Midtown | 106 |
| 6 | East Midtown / Murray Hill | 80 |
| 8 | Upper East Side | 75 |
| 1 | Financial District / Lower Manhattan | 57 |
| All others | | 48 |

## Indoor spaces are rare

**Rule used:** a building counts as an **indoor candidate** if any of its space types contains *covered pedestrian*, *galleria*, *lobby*, *enclosed* or *interior*, or if Climate Control is one of its required amenities.

By this rule, only **33 buildings** are indoor candidates: 19 in Midtown (CD 5) and 8 in the Financial District (CD 1). **27 of the 33 are required to provide seating** (a building-level requirement). Other reasonable rules give between 25 and 39, so this is a first count that site visits will confirm. One of the 33 (M040014) has no hours or construction status in the data.

**29 of the 33 include "Restricted Hours"**: 15 mixed with "24 Hours" and 14 restricted only. Many are in office buildings, so some visits need to be on weekdays to find them open.

As a backup, **181 other buildings** have required seating (mostly outdoor plazas and arcades), 53 of them in Midtown.

**What this means for the project:** visiting at least 25 buildings in person, including at least 17 of the 33 indoor candidates, covers most of Manhattan's indoor POPS, not just a small sample of them. The data records legal requirements, and many buildings are decades old, so some indoor spaces may have been renovated or changed. Any gaps will be filled with nearby outdoor spaces with seating.

## Hours: only categories, no times

The `Hour_Of_Access_Required` field has only 6 distinct values, not actual opening times:

| Value | Buildings |
|---|---|
| 24 Hours | 250 |
| Restricted Hours | 54 |
| 24 Hours; Restricted Hours | 34 |
| (blank) | 20 |
| 24 Hours; Closing for Events; Restricted Hours | 5 |
| Closing for Events; Restricted Hours | 3 |

The value applies to the whole building. **39 buildings combine "24 Hours" with "Restricted Hours"** (34 plain, 5 also closing for events), and the data doesn't say which space each category applies to. So these buildings are never shown as open 24 hours. This affects 15 of the 33 indoor candidates.

**What this means for the project:** the city data can say a building is required to be open 24 hours, but for the 96 buildings with restricted hours it never says *which* hours. The "Open Now" feature must combine:
1. "24 Hours" from city data (open, according to city records), only when that is the building's sole hours value and the building is completed;
2. posted hours I record during site visits; and
3. "Hours unknown" or "Hours vary by area" for everything else.

The full ordered rules are in [data-model.md](data-model.md#open-now-logic).

Plaque/Sign is listed as required for 210 of the 366 Manhattan buildings in the dataset, including 85 of the 96 with restricted hours. Site visits record whether hours are actually posted.

This makes field visits more valuable: for many indoor spaces, they will be the only current, checked source of opening times. The Municipal Art Society's [APOPS](https://apops.mas.org/) site lists required hours for many spaces, but its pages are dated March 2023 and it offers no downloadable data, so I will use it only as a cross-check, with credit.

## Amenities

The `Amenities_Required` field uses a fixed list of 22 values (21 amenities plus "None"), so it is easy to clean. Manhattan buildings required to provide:

| Amenity | Buildings |
|---|---|
| Seating | 208 |
| Tables | 93 |
| Drinking Fountain | 103 |
| Food Service (café or kiosk) | 25 |
| Climate Control | 20 |
| **Restrooms** | **14** |
| None | 141 |

**What this means for the project:** restrooms are rare (14 buildings), so the app should not be promoted as a restroom finder. Seating and tables are common, which supports the main use case: a free place to sit and eat.

There is **no field about whether visitors may eat their own food.** That will be recorded only during site visits (based on posted rules).

## Data gaps to handle

- **Neighborhood field is empty** for all Manhattan records. Use community district (always filled in), or assign neighborhoods by location using the city's neighborhood boundary map.
- **Space types are inconsistent** (over 100 variations, e.g. "Plaza (in C5-3)", "'Public Plaza'"). They need to be grouped into a few categories: plaza, arcade, indoor space, passage, other.
- **Hours and amenities are building-level only.** The data never says which space in a building is 24-hour, restricted, or has the required seating.
- **19 buildings aren't marked completed** (4 "Under Construction", 15 blank), including one indoor candidate (M040014). They are shown with the label "Status unknown" and are excluded from the Open Now and Indoor filters.
- **Amenity field quirks:** 17 buildings have a blank amenity field, and 33 list "None" together with real amenities. "None" and blanks are not stored as amenities.
- **Year Completed** is blank for 23 buildings and 0 for one. Both are stored as unknown.
- **Sizes don't line up with space types** in 22 buildings, so space sizes are left out of the core data model.
- **No seat counts.** The data says whether seating is required, not how many seats there are.
- **The data describes legal requirements, not current conditions.** The dataset is refreshed twice a year, but it lists what each building was legally required to provide, not whether it is actually provided today. The newest building in it was completed in 2019. Comparing required amenities with what I observe on site is a core part of the analysis.
