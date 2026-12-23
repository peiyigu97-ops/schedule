# Schedule · Weekly Timetable

A lightweight Chinese-language university timetable with a browser interface and a WeChat Mini Program. Built to make irregular teaching weeks, multi-period classes and odd/even-week schedules easy to scan.

![Weekly timetable rendered using the existing web UI with fictional course data](docs/media/schedule-demo.png)

*Demonstration: actual web interface rendered against synthetic course data. Course names, rooms and sample date are illustrative, not the author's timetable.*

## What it does

- Displays a 16-week semester and loads the current or selected week.
- Uses a Monday-to-Sunday, 13-period visual grid, colour-coded classes, sticky row/column headers and a whole-week banner for practice modules.
- Handles classes spanning multiple periods, explicit teaching weeks and odd/even-week recurrence.
- Provides a locally rendered WeChat Mini Program in addition to the Flask web app.
- Includes a Vercel Python entry point; the public project does not establish a live hosted deployment.

## How it works

```text
courses.json                 miniprogram/data/courses.js
     |                              |
 Flask week/time filtering      on-device filtering
     |                              |
 JSON endpoints             WeChat Mini Program grid
     |
 Browser timetable
```

The server calculates the semester week from the configured first Monday and converts period ranges into display times. The web UI requests JSON and maps each course to its grid row and day column. The Mini Program retains its own dataset and rendering logic; update both when changing semesters.

## Run locally

Use a clean checkout in a dedicated project directory (not inside a folder with unrelated coursework).

```bash
git clone https://github.com/peiyigu97-ops/schedule.git
cd schedule
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000/. This is a development server, not a production-hosting recommendation.

Before using the app for your own classes, change `SEMESTER_START`, `TOTAL_WEEKS`, period times and `courses.json` as needed. The current example is configured for a 16-week semester beginning in March 2026. Replace all personal timetable data before a public deployment.

For the WeChat Mini Program, import the `miniprogram/` directory into WeChat Developer Tools, use your own test project/AppID, and edit its own data/semester settings. Mini Program code is provided; this revision does not claim a published WeChat release.

## API

| Route | Response |
| --- | --- |
| `GET /` | Timetable interface |
| `GET /api/current` | Current date, week, week start, total weeks and course list |
| `GET /api/week/<n>` | Selected week, week start, total weeks and course list |

A week outside 1–16 returns HTTP 400 in the current configuration. A course record includes `name`, `day`, `day_num`, `periods`, `weeks`, `weeks_raw`, `classroom`, `teacher` and `parity` (optional odd/even). Use synthetic sample data for shared demos.

## Verification and status

The Flask test client was exercised against a synthetic fixture: home and API routes returned 200, odd/even filtering returned different course counts, period-to-time conversion matched the configured grid, invalid weeks returned HTTP 400. The screenshot was generated from the repository's existing front-end markup with synthetic API responses. No live WeChat or Vercel deployment was validated.

This is a personal utility prototype rather than an authenticated multi-user timetable service. The development server exposes static files under the project root; keep unrelated documents, secrets and personal course files out of that directory. No production security or accessibility audit is claimed.

## Project structure

- `app.py` — Flask server, parsing and week filtering
- `courses.json` — timetable data (replace with your own)
- `index.html` — browser interface
- `miniprogram/` — WeChat Mini Program
- `api/index.py`, `vercel.json` — Vercel integration
- `requirements.txt` — Python dependency
