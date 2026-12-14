# Data Findings (Pre-Proposal Exploration)

Before proposing this project, I downloaded the official dataset to check that it can support the app.

**Source:** [Privately Owned Public Spaces (POPS)](https://data.cityofnewyork.us/d/rvih-nhyn), NYC Department of City Planning, via NYC Open Data. Current version 26v1, last refreshed November 5, 2026 (the city updates it every 6 months). Built from the city's POPS database, first compiled in 2018 with Jerold S. Kayden and the Municipal Art Society. Checked December 2026.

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

Using space types (covered pedestrian space, galleria, public lobby, enclosed space, etc.) and the "Climate Control" amenity, only **33 buildings** have an indoor public space. 19 of them are in Midtown (CD 5) and 8 in the Financial District (CD 1). **27 of the 33 are required to provide seating.** This is a first count and will be refined during data cleaning.

As a backup, **181 more buildings** have outdoor spaces with required seating, 53 of them in Midtown.

**What this means for the project:** visiting at least 25 sites in person can cover most of Manhattan's indoor POPS, not just a small sample of them. The data records legal requirements, and many buildings are decades old, so some indoor spaces may have been renovated or changed. Any gaps will be filled with nearby outdoor spaces with seating.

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

**What this means for the project:** the city data can say a space is required to be open 24 hours, but for the roughly 96 buildings with restricted hours it never says *which* hours. The "Open Now" feature must combine:
1. "24 Hours" from city data (open, according to city records),
2. posted hours I record during site visits (POPS are legally required to post a sign with their hours), and
3. "Hours unknown" for everything else.

This makes field visits more valuable: for many indoor spaces, they will be the only current, checked source of opening times. The Municipal Art Society's [APOPS](https://apops.mas.org/) site lists required hours for many spaces, but its pages are dated March 2023 and it offers no downloadable data, so I will use it only as a cross-check, with credit.

## Amenities

The `Amenities_Required` field uses a fixed list of 22 values, so it is easy to clean. Manhattan buildings required to provide:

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
- **The data describes legal requirements, not current conditions.** The dataset is refreshed twice a year, but it lists what each building was legally required to provide, not whether it is actually provided today. The newest building in it was completed in 2019. Comparing required amenities with what I observe on site is a core part of the analysis.
