# Smart Commute Dubai

A Python and SQLite prototype that estimates commute distance, time and monthly transport cost from sample Dubai residential areas to an office location. It exports the estimated options to Excel.

## How the estimate works

[analyzer.py](analyzer.py) calculates straight-line Haversine distance, divides by an assumed mode speed and checks whether the estimated arrival time meets the example shift. It keeps the first compatible mode returned for each area. Monthly transport cost assumes two one-way trips per day for 22 days. The report sorts by distance, then average rent.

## Run the included example

From the repository root, use a fresh local database so the sample rows are loaded once.

```sh
python -m pip install -r requirements.txt
python -c "import sqlite3; from pathlib import Path; db = sqlite3.connect('smart_commute.db'); db.executescript(Path('smart_commute.sql').read_text(encoding='utf-8')); db.close()"
python analyzer.py
```

The script uses the bundled office coordinates and a 09:00 start, then writes `SmartCommute_Affordability_Analyzer.xlsx`. [smart_commute.sql](smart_commute.sql) defines and populates the areas and transport tables. The script has no CLI flags.

**Prototype limits.** Distance and travel time are estimates from coordinates and fixed speeds. The report does not use transport routes, live schedules or actual fare rules. Its departure column records the mode's configured start time rather than calculating the latest feasible departure.
