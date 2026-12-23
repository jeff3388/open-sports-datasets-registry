# Open Sports Datasets Registry

A curated index of openly accessible sports datasets for research, analytics, and tool development. Covers football/soccer, running, cycling, strength sports, nutrition science, veterinary health, and multi-sport tracking data.

Each entry includes: access URL, format, license, update frequency, and notes on coverage and quality.

This is a stable reference index — not a real-time feed. Entries are verified against availability quarterly.

---

## Contents

1. [Football / Soccer](#football--soccer)
   - [Event Data](#event-data)
   - [Match Results and Odds](#match-results-and-odds)
   - [Player and Transfer Data](#player-and-transfer-data)
   - [Tracking Data](#tracking-data)
2. [Running and Endurance](#running-and-endurance)
3. [Cycling](#cycling)
4. [Strength Sports](#strength-sports)
5. [Multi-Sport and General Athletics](#multi-sport-and-general-athletics)
6. [Nutrition and Body Composition](#nutrition-and-body-composition)
7. [Veterinary and Pet Health](#veterinary-and-pet-health)
8. [Population Health and Exercise Science](#population-health-and-exercise-science)
9. [Betting Markets and Odds](#betting-markets-and-odds)
10. [Data Access Tools](#data-access-tools)

---

## Football / Soccer

### Event Data

Detailed, action-level event data for individual matches (passes, shots, dribbles, set pieces).

---

**StatsBomb Open Data**
- **URL:** https://github.com/statsbomb/open-data
- **Format:** JSON
- **License:** StatsBomb Open Data License (free for non-commercial use)
- **Coverage:** Select competitions including UEFA Champions League finals (2003/04–2018/19), La Liga (2004/05–2019/20), FA Women's Super League (2018/19–2020/21), NWSL, Messi/Ronaldo career data
- **Features:** 360° freeze-frame data available for some competitions (player locations at every event); 3,600+ games
- **Notes:** Highest-quality publicly available event data. Python client: `statsbombpy`

---

**Wyscout Match Event Dataset**
- **URL:** https://figshare.com/collections/Soccer_match_event_dataset/4415000/2
- **Format:** JSON, CSV
- **License:** CC BY 4.0
- **Coverage:** 1,941 matches across 5 major European leagues (2017/18 season), plus World Cup 2018 and Euro 2016
- **Features:** Event sequences, player positions, outcome labels
- **Source:** Pappalardo L et al. (2019). *A public data set of spatio-temporal match events in soccer competitions.* Scientific Data, 6, 236. [DOI](https://doi.org/10.1038/s41597-019-0247-7)

---

**Understat**
- **URL:** https://understat.com/
- **Format:** Web (scrapeable); JSON via API client
- **License:** Scraped — no explicit license; use for personal/research purposes
- **Coverage:** EPL, La Liga, Bundesliga, Serie A, Ligue 1, RFPL — 2014/15 to present
- **Features:** xG per shot, shot coordinates, player/team xG aggregates
- **Notes:** Python client: `understatapi`

---

**FBref (StatsBomb-powered)**
- **URL:** https://fbref.com/
- **Format:** Web (HTML tables, scrapeable)
- **License:** Scraped — research use
- **Coverage:** Major global leagues, 5+ seasons of advanced stats
- **Features:** xG, xA, progressive passes, pressure stats, goalkeeper metrics
- **Notes:** Best free source for aggregated advanced metrics. Python scraper: `soccerdata`

---

**football-data.co.uk**
- **URL:** https://www.football-data.co.uk/data.php
- **Format:** CSV
- **License:** Free for personal/research use
- **Coverage:** 25+ leagues, 25+ seasons; UK, European, and some overseas leagues
- **Features:** Match results, bookmaker opening and closing odds from 25+ bookmakers, half-time scores
- **Notes:** The standard dataset for betting market research. Updated throughout the season.

---

### Match Results and Odds

---

**OpenFootball**
- **URL:** https://github.com/openfootball/football.json
- **Format:** JSON
- **License:** Public Domain (The Unlicense)
- **Coverage:** Major leagues back to 2011/12; World Cup from 1930
- **Features:** Scores, goal scorers, team lineups
- **Notes:** Machine-readable, minimal schema; good for fixture automation

---

**European Football Draws and Home Advantage, 2020–24**
- **URL:** https://doi.org/10.5281/zenodo.24287364
- **Format:** CSV files in a ZIP archive
- **License:** [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- **Coverage:** 7,230 regular-season matches in the Premier League, Bundesliga, La Liga, Ligue 1, and Serie A, 2020/21–2023/24
- **Features:** Full-time scores and outcomes, plus match counts and home-win, draw, and away-win rates for 20 league-seasons
- **Notes:** Public download without registration. Derived from a pinned OpenFootball revision. Draws are included when calculating each outcome rate.

---

**API-Football (RapidAPI)**
- **URL:** https://www.api-football.com/
- **Format:** REST API / JSON
- **License:** Commercial (free tier available: 100 requests/day)
- **Coverage:** 1,000+ leagues/cups, live scores, standings, lineups, statistics
- **Notes:** Free tier sufficient for light research use; paid tiers for production

---

### Player and Transfer Data

---

**Transfermarkt Datasets**
- **URL:** https://github.com/dcaribou/transfermarkt-datasets
- **Format:** CSV, Parquet
- **License:** CC BY-NC-SA 4.0 (non-commercial)
- **Coverage:** 25+ years of transfer history, valuations, player biographical data
- **Features:** Market values, transfer fees, clubs, contract dates, injury history
- **Notes:** Community-maintained scraper; updated regularly

---

**FIFA Video Game Player Ratings (SoFIFA)**
- **URL:** https://www.kaggle.com/datasets/stefanoleone992/fifa-22-complete-player-dataset
- **Format:** CSV
- **License:** CC BY-SA 4.0
- **Coverage:** FIFA 15–22; 17,000+ players per edition
- **Features:** 100+ attributes per player (pace, shooting, physicality, wage, etc.)
- **Notes:** Popular for positional analysis and player clustering; not ground-truth scout data

---

### Tracking Data

---

**SkillCorner Open Data**
- **URL:** https://github.com/SkillCorner/opendata
- **Format:** JSON
- **License:** CC BY-NC-SA 4.0
- **Coverage:** 9 anonymised elite matches with broadcast tracking data
- **Features:** 25Hz player positions, ball tracking, tactical formations
- **Notes:** Rare publicly available broadcast-quality tracking data

---

**Metrica Sports Sample Data**
- **URL:** https://github.com/metrica-sports/sample-data
- **Format:** CSV
- **License:** CC BY-SA 4.0
- **Coverage:** 3 anonymised professional matches
- **Features:** Full tracking (25 fps) + event data, completely synchronised
- **Notes:** Gold standard for tracking + event research; used in academic literature

---

**Last Row Tracking Data (Friends of Tracking)**
- **URL:** https://github.com/Friends-of-Tracking-Data-FoTDA/Last-Row
- **Format:** CSV
- **License:** CC BY-NC-SA
- **Coverage:** 2 professional matches
- **Features:** Simulated / extracted tracking positions; used in EPV tutorials

---

## Running and Endurance

---

**Strava Metro (Aggregate Data)**
- **URL:** https://metro.strava.com/
- **Format:** Aggregate/API (requires partnership)
- **License:** Proprietary aggregate
- **Coverage:** Global activity data, route popularity, segment timing trends
- **Notes:** Not raw data; aggregate insights only available to city planners and researchers via formal request

---

**Runkeeper / Garmin Connect Export**
- **Format:** GPX, FIT (personal export)
- **Coverage:** Individual athlete activity history
- **Notes:** Personal export only — not shareable at scale without consent

---

**Orienteering Splits Data (splitsbrowser)**
- **URL:** https://github.com/LukeWarnut/StravaSegmentAnalytics
- **Format:** CSV
- **License:** Open
- **Coverage:** Competition timing splits from open orienteering events

---

**OpenStreetMap Elevation Data**
- **URL:** https://www.openstreetmap.org/ / https://srtm.csi.cgiar.org/
- **Format:** OSM / SRTM GeoTIFF
- **License:** ODbL (OSM) / Free for research (SRTM)
- **Notes:** Required for accurate elevation-based running/cycling performance models

---

**World Athletics Results Database**
- **URL:** https://worldathletics.org/records
- **Format:** Web (scrapeable)
- **Coverage:** World records, area records, annual lists for track and field
- **Notes:** Official IAAF database; useful for performance progression analysis

---

## Cycling

---

**GoldenCheetah OpenData**
- **URL:** https://github.com/GoldenCheetah/OpenData
- **Format:** JSON (FIT-derived)
- **License:** CC0
- **Coverage:** 18,000+ anonymised athlete training files (power, HR, speed, cadence)
- **Features:** Full ride files; useful for FTP distribution, zone analysis
- **Notes:** Largest publicly available individual cycling power dataset

---

**ProCyclingStats**
- **URL:** https://www.procyclingstats.com/
- **Format:** Web (scrapeable)
- **Coverage:** Professional road cycling race results, rider profiles, team data back to 1980s
- **Notes:** Community scrapers available on GitHub

---

**Veloviewer / Strava Segment Leaderboards**
- **URL:** https://www.veloviewer.com/
- **Format:** Web (personal account analysis)
- **Coverage:** Segment performance history from Strava integration

---

**Power Profiling Data (Coggan categories)**
- **URL:** https://www.cyclinganalytics.com/blog/2018/06/how-does-your-cycling-power-output-compare
- **Format:** Reference tables (published)
- **Coverage:** 5-second, 1-min, 5-min, FTP categories for male/female riders

---

## Strength Sports

---

**Open Powerlifting Database**
- **URL:** https://www.openpowerlifting.org/data
- **Format:** CSV (updated daily)
- **License:** CC0 (Public Domain)
- **Coverage:** 3+ million competition entries across 700+ federations worldwide
- **Features:** Squat, bench, deadlift — raw, equipped, all-time; body weight, age, equipment
- **Notes:** The definitive public powerlifting dataset. Includes Wilks, Dots, IPF GL points. Python tools available.

---

**Weightlifting (IWF) Results**
- **URL:** https://iwf.sport/results/
- **Format:** Web / PDF (partially scrapeable)
- **Coverage:** Olympic weightlifting competition results, world records

---

**Crossfit Open Dataset**
- **URL:** https://github.com/speakl/crossfit-data
- **Format:** CSV
- **License:** Open (scraped from CrossFit public leaderboard)
- **Coverage:** CrossFit Open scores 2011–present; 200,000+ athletes per year
- **Features:** Performance scores by workout type, athlete demographics

---

## Multi-Sport and General Athletics

---

**Sports Reference (Baseball, Basketball, Football, Hockey)**
- **URL:** https://www.sports-reference.com/
- **Format:** Web (scrapeable) — `sportsreference` Python library
- **License:** Scraped; personal/research use
- **Coverage:** NBA, NFL, MLB, NHL, college sports — historical through present
- **Features:** Per-game stats, advanced metrics (PER, WS, BPM for NBA; QBR, EPA for NFL)

---

**Basketball Reference Advanced Stats**
- **URL:** https://www.basketball-reference.com/
- **Format:** Web (scrapeable)
- **Coverage:** NBA 1946–present; complete box scores, play-by-play, shooting splits

---

**NFL Big Data Bowl (Kaggle)**
- **URL:** https://www.kaggle.com/competitions/nfl-big-data-bowl-2024
- **Format:** CSV
- **License:** Competition license (non-commercial)
- **Coverage:** NFL tracking data from Next Gen Stats; varies by competition year
- **Notes:** Annual competition with different positional focus each year

---

**Cricket: Cricsheet**
- **URL:** https://cricsheet.org/
- **Format:** YAML, CSV
- **License:** CC BY-SA 4.0
- **Coverage:** Ball-by-ball data for Tests, ODIs, T20Is, IPL, county cricket
- **Notes:** Best available open cricket data source

---

**Tennis: Jeff Sackmann's ATP/WTA Data**
- **URL:** https://github.com/JeffSackmann/tennis_atp and https://github.com/JeffSackmann/tennis_wta
- **Format:** CSV
- **License:** CC BY-NC-SA 4.0
- **Coverage:** ATP 1968–present; WTA 1968–present; match results, surface, betting odds
- **Notes:** Gold standard for tennis analytics research

---

## Nutrition and Body Composition

---

**USDA FoodData Central**
- **URL:** https://fdc.nal.usda.gov/download-foods.html
- **Format:** CSV, JSON, XLSX
- **License:** Public Domain (US Government)
- **Coverage:** 600,000+ foods; nutrients per 100g across multiple databases (SR Legacy, FNDDS, branded foods)
- **Notes:** Authoritative US food composition database. Updated regularly.

---

**Open Food Facts**
- **URL:** https://world.openfoodfacts.org/data
- **Format:** CSV, JSON, MongoDB dump (10+ GB)
- **License:** ODbL (data) + CC BY-SA (images)
- **Coverage:** 3.3+ million packaged food products globally; crowd-sourced
- **Features:** Barcode, ingredients, nutritional info, Nutri-Score, NOVA processing score
- **Notes:** Best freely available packaged food database. Messy but comprehensive.

---

**EFSA Comprehensive European Food Consumption Database**
- **URL:** https://www.efsa.europa.eu/en/data-factsheets/fcdb
- **Format:** XLSX
- **License:** Free for research
- **Coverage:** European food composition data; intake estimates across EU populations

---

**NHANES (National Health and Nutrition Examination Survey)**
- **URL:** https://www.cdc.gov/nchs/nhanes/index.htm
- **Format:** SAS, CSV
- **License:** Public Domain
- **Coverage:** US population dietary intake, physical measurements, lab results; 1960–present, biennial
- **Features:** 24-hour dietary recall, body composition (DEXA from 1999), physical activity
- **Notes:** Gold standard for US population nutrition epidemiology

---

**UK Biobank Nutritional Data**
- **URL:** https://www.ukbiobank.ac.uk/
- **Format:** Application required
- **License:** Approved researcher access (free for academic research)
- **Coverage:** 500,000 UK participants; diet, physical activity, genetics, health outcomes

---

## Veterinary and Pet Health

---

**WSAVA Global Nutrition Guidelines**
- **URL:** https://wsava.org/global-guidelines/global-nutrition-guidelines/
- **Format:** PDF
- **License:** Free for practitioners
- **Coverage:** Dog and cat nutritional assessment guidelines, BCS scoring protocols

---

**AAFCO Official Publication (Nutrient Profiles)**
- **URL:** https://www.aafco.org/
- **Format:** PDF (annual publication; purchasable)
- **License:** Commercial (AAFCO members and affiliates)
- **Coverage:** Dog and cat minimum nutrient standards; ingredient definitions

---

**Pet Nutrition Alliance Calculator Data**
- **URL:** https://petnutritionalliance.org/
- **Format:** Web tool
- **Coverage:** RER/DER estimates, caloric density calculations using published DER multipliers

---

**VetCompass (RVC)**
- **URL:** https://www.rvc.ac.uk/vetcompass
- **Format:** Application required
- **License:** Academic research access
- **Coverage:** UK primary-care veterinary records: 10+ million animal episodes

---

## Population Health and Exercise Science

---

**WHO Global Health Observatory**
- **URL:** https://www.who.int/data/gho
- **Format:** CSV, API
- **License:** CC BY-NC-SA 3.0 IGO
- **Coverage:** Global health indicators including physical activity, obesity, BMI distributions

---

**UK Active Lives Survey (Sport England)**
- **URL:** https://www.sportengland.org/research-and-data/data/active-lives
- **Format:** SPSS, CSV
- **License:** Open Government Licence
- **Coverage:** Annual physical activity survey; 200,000+ respondents/year

---

**Exercise is Medicine Global Research Database**
- **URL:** https://www.exerciseismedicine.org/
- **Format:** Reference index
- **Coverage:** Research summaries on exercise prescription for common health conditions

---

## Betting Markets and Odds

---

**football-data.co.uk**
- **URL:** https://www.football-data.co.uk/data.php
- **Format:** CSV
- **License:** Free (personal/research)
- **Coverage:** 25+ leagues; 25+ seasons; closing odds from 25+ bookmakers
- **Notes:** Standard reference dataset for market efficiency research

---

**Betfair Historical Data**
- **URL:** https://historicdata.betfair.com/
- **Format:** CSV (BSP, tick data)
- **License:** Betfair API licence required; some free samples available
- **Coverage:** Betfair exchange historical prices; horse racing, football, tennis, cricket

---

**Pinnacle Historical Odds (via Oddsportal)**
- **URL:** https://www.oddsportal.com/
- **Format:** Web (scrapeable)
- **Coverage:** Historical odds across sports and bookmakers; back to ~2005 for some markets

---

**Sportradar (Commercial)**
- **URL:** https://sportradar.com/
- **Format:** REST API
- **License:** Commercial; trial access available
- **Coverage:** Comprehensive sports data including live odds, event data, statistics

---

## Data Access Tools

### Python Libraries

| Library | Purpose | URL |
|---|---|---|
| `statsbombpy` | StatsBomb event data | https://github.com/statsbomb/statsbombpy |
| `soccerdata` | Multi-source football scraper (FBref, WhoScored, etc.) | https://github.com/probberechts/soccerdata |
| `worldfootballR` (R) | FBref, Transfermarkt, Fotmob | https://github.com/JaseZiv/worldfootballR |
| `socceraction` | VAEP / SPADL framework | https://github.com/ML-KULeuven/socceraction |
| `sweat` | FIT/GPX/TCX activity file processing | https://github.com/AartGoossens/sweat |
| `fitparse` | Garmin FIT file parser | https://github.com/dtcooper/python-fitparse |
| `openpowerlifting` | Open Powerlifting data loader | https://www.openpowerlifting.org/api |
| `trackeR` (R) | GPS and power activity analysis | https://cran.r-project.org/package=trackeR |

### Sports Analytics Calculators and Tools

- [winsport.uk](https://winsport.uk/tools) — Interactive calculators for TDEE, FTP, xG, Kelly Criterion, body composition
- [GoldenCheetah](https://www.goldencheetah.org/) — Open-source cycling performance analysis
- [mplsoccer](https://mplsoccer.readthedocs.io/) — Python football pitch visualisation
- [Friends of Tracking (YouTube)](https://www.youtube.com/@FriendsofTracking) — Video tutorials on football analytics methodology

---

## Research Methodology References

The following PubMed-indexed studies provide the scientific validation for key data collection methods referenced throughout this registry. Understanding measurement error and reliability is essential for selecting appropriate datasets for each research question.

- [Chambers R et al. (2015). *The Use of Wearable Microsensors to Quantify Sport-Specific Movements.* Sports Medicine, 45(7), 1065–1081.](https://pubmed.ncbi.nlm.nih.gov/25256808/) — Validation framework for GPS and IMU tracking datasets; defines acceptable error thresholds by device class.
- [Coutts AJ & Duffield R (2010). *Validity and reliability of GPS devices for measuring movement demands of team sports.* Journal of Science and Medicine in Sport, 13(1), 133–135.](https://pubmed.ncbi.nlm.nih.gov/19851167/) — GPS reliability benchmarks (CV ~5% for high-speed running); informs confidence ratings for tracking datasets.
- [Foster C et al. (2001). *A new approach to monitoring exercise training.* Journal of Strength and Conditioning Research, 15(1), 109–115.](https://pubmed.ncbi.nlm.nih.gov/11581543/) — Session RPE load methodology; foundation for training load datasets across endurance and team sports.
- [Gabbett TJ (2016). *The training—injury prevention paradox: should athletes be training smarter and harder?* British Journal of Sports Medicine, 50(5), 273–280.](https://pubmed.ncbi.nlm.nih.gov/26758927/) — ACWR framework for injury risk quantification; provides the conceptual basis for training-load and injury registry datasets.
- [Laflamme DP (1997). *Development and validation of a body condition score system for dogs.* Canine Practice, 22, 10–15.](https://pubmed.ncbi.nlm.nih.gov/9657648/) — BCS 9-point scale validation; underpins standardisation in veterinary and pet health datasets.
- [Gillinov SM et al. (2017). *Variable accuracy of wearable heart rate monitors during aerobic exercise.* Medicine & Science in Sports & Exercise, 49(8), 1697–1703.](https://pubmed.ncbi.nlm.nih.gov/28709155/) — Optical HR sensor accuracy benchmarks; critical context for wearable and biometric datasets.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add or update a dataset entry.

---

*Last updated: 2026-03-31*
