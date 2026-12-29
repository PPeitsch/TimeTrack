# Changelog for TimeTrack

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

## [2.2.0] - 2026-12-29

### Security
- soupsieve 4.1.3, pinned although the app does not import it (it comes with beautifulsoup4, which only parses and does not use CSS selectors here): 2.10 has CVE-2026-126190, CVE-2026-126191 and CVE-2026-126193. It requires Python 3.11.5.
- certifi 2026.10.19, pinned although the app does not import it (it comes with requests).
- Pillow 13.0.0: 37 known vulnerabilities in 12.3.0, published on Oct 22 and 23. It requires Python 3.11, which CI and the Docker image already use.
- Dependencies with known vulnerabilities: Flask 3.1.3, Werkzeug 3.1.9, requests 2.34.2, python-dotenv 1.2.4 and pdfplumber 0.11.10 (pdfminer.six 20260107, which no longer loads pickled CMaps from a crafted PDF). Pillow, cryptography, urllib3, idna, soupsieve and Mako are pinned to fixed versions although the app does not import them.

### Added
- Docker image published with each release: `ghcr.io/ppeitsch/timetrack`, for amd64 and arm64. `docker-compose.yml` uses it, so the app starts from that file alone, without cloning; `TIMETRACK_VERSION` picks a version.
- The image runs on its own with SQLite, in the `/data` volume, when `DATABASE_URL` is not set.
- `/health` for a monitor: public, answers `ok` and the running commit, or 503 when the database does not answer.
- `/ops/metrics`: counts for a monitor (days logged in the last week, worked and absences, days logged in total, users), with `Authorization: Bearer <OPS_METRICS_TOKEN>`. Without `OPS_METRICS_TOKEN` it answers 404. Never hours, dates or notes.

### Changed
- Python 3.11.5 is the minimum version (Pillow 13 and soupsieve 4.1.3 require it).
- README: installation from the published image, and who the app is for. The project structure and translations moved to `CONTRIBUTING.md`.

## [2.1.0] - 2026-10-04

### Added
- Shifts that cross midnight: a time range whose exit is earlier than its entry ends the next day (22:00 - 06:00 is 8 hours) and counts for the day it started. Only the range that starts last can end after midnight. The day panel says so and its preview counts those hours.

### Changed
- `init_db.py` speaks English, like the rest of the app, and no longer installs packages with pip: if a dependency is missing it says so and exits. A new `.env` gets a random `SECRET_KEY` and `HOLIDAY_COUNTRY`, and the script asks for the holiday country.
- A time range with the same entry and exit is rejected ("Exit time must be different from entry time"). Before, any exit earlier than the entry was an error.

### Fixed
- `POST /entry` saves the day's `observation` (it was silently dropped) and `GET /entry/<date>` returns it. A request without the field keeps the note already saved.

## [2.0.1] - 2026-10-03

### Changed
- Excel import reads `.xlsx` files with `openpyxl` directly; `pandas` is no longer a dependency (smaller install and Docker image).

### Removed
- `.xls` upload. Those files could never be read (the `xlrd` engine was not installed); save them as `.xlsx`.

### Fixed
- Excel import matches column headers by whole word, like the PDF import (a header such as "Login method" was taken as the entry column).

## [2.0.0] - 2026-10-03

First release prepared for self-hosting by others: login, a simpler interface, English and Spanish, holidays for any country and Docker.

**Upgrading from 1.x:** every page now requires a login and the app refuses to start without `SECRET_KEY`. After updating, run `flask db upgrade` (two new migrations), set `SECRET_KEY` and create the login with `flask user set-password <username>`.

### Added
- **Simpler navigation:** four screens instead of seven. *Today* (day, week and month balance), *Calendar* (month grid with a side panel to edit a day's type, times and observation, and multi-day editing by dragging or Shift+click), *Reports* (month table with totals and CSV export) and *Settings* (absence codes and file import).
- `GET /api/days/<year>/<month>` and `PUT /api/days/<date>` for the calendar.
- Toast notifications instead of browser `alert()` dialogs.
- **Dark mode**, following the OS preference, with a light/dark toggle in the navbar (remembered per browser).
- Design tokens: every color is defined once in `static/css/style.css` (`--tt-*`) and Bootstrap's variables are mapped onto them.
- **English / Spanish interface** with Flask-Babel: EN / ES switch in the navbar and on the login page (stored in the session), falling back to the browser's language. Dates, weekday names and server messages follow the language; JavaScript texts come from `js_messages()`.
- Own SVG icon set (`static/img/icons.svg`, `_icons.html` macro) that takes the theme color, replacing the Bootstrap Icons font.
- **Login:** single-user authentication with Flask-Login (`/login`, `/logout`); every page and API requires a session (APIs answer `401` JSON).
- CSRF protection with Flask-WTF on forms and on every state-changing `fetch` (token sent as `X-CSRFToken`).
- `flask user set-password <username>` command; `init_db.py` asks for the login on first setup.
- Demo mode (`DEMO_MODE`, `DEMO_USERNAME`, `DEMO_PASSWORD`) that shows the demo credentials on the login page.
- Basic login rate limiting (10 failed attempts per IP every 15 minutes) and hardened session cookies (`SESSION_COOKIE_SECURE`).
- Migration `a1c4e2f9b7d3` adding `username` and `password_hash` to `employees`.
- `app/services/calendar_service.py`: one place that decides each day's type, worked and required hours; used by the calendar, the summary and the time log.
- Holidays load automatically the first time a year is viewed (`HOLIDAY_AUTO_FETCH`, tracked in the new `holiday_years` table, migration `b7e3d1a2c4f6`) and can be reloaded with `flask holidays refresh [YEAR ...]`.
- Import preview lets you choose between replacing the times of existing days or skipping them.
- `WORKING_HOURS_PER_DAY` can be set from the environment.
- **Docker:** `Dockerfile` (gunicorn, non-root user) and `docker-compose.yml` with PostgreSQL. `docker compose up --build` applies the migrations, loads the defaults and, with `SEED_DEMO=true` (the compose default), the demo data. Without `SECRET_KEY`, one is generated on first start and kept in a volume (`SECRET_KEY_FILE`). CI builds the image and smoke-tests the stack.
- `flask seed defaults` (default user and absence codes) and `flask seed demo [--months N]` (sample days for the last months, with a vacation week in the last full month, and, if the user has no password yet, the `DEMO_USERNAME` / `DEMO_PASSWORD` login). Both are safe to run again.
- **Holidays for any country:** new `NAGER_DATE` provider ([Nager.Date](https://date.nager.at), 100+ countries, nationwide holidays only) selected with `HOLIDAY_COUNTRY` (ISO code). If `HOLIDAY_PROVIDER` is not set, Argentina keeps using ArgentinaDatos and every other country uses Nager.Date.

### Changed
- README rewritten for self-hosting: Docker quick start, manual installation, configuration and command reference, and screenshots (`docs/screenshots/`).
- Contributing guide, pull request and issue templates ask for a checkbox instead of an emoji in the title; commit guidelines follow Conventional Commits. `SECURITY.md` points to GitHub private vulnerability reporting and lists the app's actual protections. `AGENTS.md` and `WORKFLOW.md` are OS-neutral.
- Helper scripts no longer print emojis.
- `beautifulsoup4` pinned to the stable 4.13.4 instead of a beta; unused imports removed from the import routes; `app.routes` exports every blueprint.
- `init_db.py` builds the schema with the migrations (`flask db upgrade`) instead of `db.create_all()`, so there is a single path for the schema; it can also load demo data and no longer prints emojis.
- Old URLs (`/monthly-log/`, `/entry`, `/summary/`, `/logs/`, `/settings/absences`, `/import/`) redirect to the new screens.
- The calendar starts weeks on Monday and no longer shifts days in UTC+ timezones.
- Bootstrap 5.3, served from `static/vendor/` instead of a CDN (no external requests; works offline and self-hosted).
- Hours logged on weekends and holidays now count in the summary as overtime (previously the calendar showed them but the summary ignored them).
- Removed the unused `calculate_weekly_hours` and `calculate_monthly_hours`.
- Routes use the logged-in employee instead of a hardcoded id; `/entry` ignores any `employee_id` sent by the client.
- Flash messages are shown on every page (e.g. the import result after redirecting to the calendar).

### Security
- Fixed stored XSS: absence codes and error messages are now escaped in the calendar, summary and time log views (shared `escapeHTML` in `static/js/utils.js`).
- `run.py` no longer hardcodes `debug=True`; debug follows `FLASK_DEBUG`.
- `SECRET_KEY` is required outside debug/testing; the app refuses to start without it.
- Import upload ids must be exact UUIDs (no prefix matching), uploads are capped by `MAX_UPLOAD_MB` (default 10) and stale uploads are cleaned up after 24 h.
- API errors no longer leak exception details to the client; they are logged instead.

### Fixed
- PDF import matches column headers by whole word: a header such as "Login method" or "Checkout notes" was taken as the entry or exit column because it contains "in" / "out".
- Renaming an absence code also renames it on the days that use it (they used to keep the old, orphaned code).
- Importing a record without times no longer wipes the hours already logged for that day; records with a single time or with exit before entry are flagged as invalid in the preview.
- Reverting days to default in the calendar keeps logged hours and observations; only the override is removed.
- `/entry` rejects unknown absence codes.
- `/monthly-log/api/update-days` returns 400 on malformed dates or unknown day types instead of a 500 or storing arbitrary strings.
- `.env` is loaded by `python run.py` and `init_db.py`, not only by `flask run`.
- Default `HOLIDAY_PROVIDER` in `Config` is now `ARGENTINA_API`, matching `.env.example`.

## [1.5.2] - 2026-01-14

### Changed
- Updated default configuration in `init_db.py` and `.env.example` to use `ARGENTINA_API` as the default holiday provider.
- Updated documentation (`README.md`) to clarify holiday provider configuration.

## [1.5.1] - 2026-01-14

### Fixed
- Fixed holiday fetching availability for 2026/2027 by updating the official source URL.
- Added `ArgentinaApiProvider` as a fallback holiday provider using the ArgentinaDatos API.

## [1.5.0] - 2025-12-15

### Added
- **Comprehensive Test Coverage:** Increased test coverage from 75% to 98% (Issue #29).
  - Added `test_init_db.py`: 15 tests for environment parsing and database info extraction.
  - Added `test_init_data.py`: 8 tests for data seeding functions.
  - Added `test_import_log.py`: 18 tests for import routes.
  - Added `test_pdf_importer.py`: 19 tests for PDF parsing.
  - Expanded Excel importer tests with 15 edge cases.
  - Expanded route tests with 7 time summary edge cases.
- Added `.coveragerc` configuration to exclude interactive scripts from coverage.
- Integrated Codecov test results action for improved CI reporting.
- Dynamic Codecov coverage badge in README.

### Changed
- Improved CI workflow with `junitxml` output for better test reporting.


## [1.4.0] - 2025-12-14

### Added
- **File Import System**: Implemented automatic time data import from PDF and Excel files (Issue #78).
  - New `/import` route for uploading and parsing time reports.
  - Added `PDFImporter` using `pdfplumber` and `ExcelImporter` using `pandas`.
  - Factory pattern for selecting appropriate importer based on file type.
  - Preview page to validate parsed data before import.
- Added `observation` column to `ScheduleEntry` model.
- Added Flask-Migrate support for database migrations.


## [1.3.2] - 2025-12-12

### Added
- Added `AGENTS.md` and `WORKFLOW.md` to provide guidelines and workflows for AI agents.


## [1.3.1] - 2025-08-23

### Changed
- Updated the `README.md` file to accurately reflect the current state of the application. The update includes a revised feature list, a corrected project structure diagram, and improved quick start and usage instructions.


## [1.3.0] - 2025-08-23

### Changed
- **Standardized Default Absence Codes:** Replaced the initial Spanish absence codes (e.g., "LICENCIA MÉDICA") with a set of universal, English-language defaults (e.g., "Sick Leave", "Vacation"). This provides a more consistent out-of-the-box experience for new users.
- Refactored the data initialization script (`init_data.py`) by extracting the default codes into a constant, improving readability and maintainability.

### Removed
- Removed the unused `ABSENCE_CODES` list from the `config.py` file. This eliminates redundancy and establishes the database as the single source of truth for absence codes.


## [1.2.3] - 2025-08-22

### Added
- Increased test coverage for the `time_log.py` module from 88% to 100%.


## [1.2.2] - 2025-08-22

### Added
- Increased test coverage for the `manual_entry.py` module from 72% to 98%.


## [1.2.1] - 2025-08-22

### Fixed
- Corrected and updated the release comparison links in `CHANGELOG.md`.


## [1.2.0] - 2025-08-07

### Added
- **CRUD Management for Absence Codes:**
  - Implemented a new "Settings" page at `/settings/absences` for full CRUD (Create, Read, Update, Delete) management of absence codes.
  - Created a set of RESTful API endpoints under `/settings/api/absence-codes` to support the new management interface.
  - Added a comprehensive test suite (`tests/test_settings.py`) with 100% code coverage for the new backend routes and logic.

### Changed
- The "Manual Entry" dropdown is now dynamically populated with the user-managed absence codes from the database, replacing the previous hardcoded list.
- The "Calendar Log" view now fetches absence codes from the new centralized API endpoint, ensuring consistency across the application.

### Fixed
- Prevented the deletion of absence codes that are currently in use in any `ScheduleEntry`, ensuring data integrity.


## [1.1.1] - 2025-08-07

### Changed
- **Calendar Interaction Logic:**
  - Users can now select and modify weekends and holidays in the "Monthly Log" calendar to log work hours on non-standard workdays.
  - The day editing modal now includes a "(Revert to Default)" option, allowing users to remove an override and restore a day to its original state (e.g., Holiday or Weekend).
  - The backend API was updated to handle explicit "Work Day" overrides and the new "Revert to Default" action, ensuring predictable and intuitive behavior.


## [1.1.0] - 2025-08-07

### Fixed
- Resolved a CSS bug in the "Monthly Log" calendar where day types with multiple words (e.g., "LICENCIA MÉDICA") were unreadable due to poor color contrast.


## [1.0.9] - 2025-08-07

### Fixed
- Resolved a bug in the "Monthly Log" calendar where the "Edit Day Type" modal was not being populated with absence codes. This was caused by an error in the database initialization script that failed to seed the `absence_codes` table.
- Corrected an asynchronous flow issue in the frontend JavaScript to ensure the modal's dropdown is populated only after the absence codes have been successfully fetched from the API.


## [1.0.8] - 2025-08-07

### Fixed
- The automatic release workflow no longer adds a redundant "TimeTrack" prefix to the GitHub release title, which now consists only of the version tag.


## [1.0.7] - 2025-08-06

### Added
- **Monthly Calendar View:** Implemented a new primary interface at `/monthly-log` for managing daily log types. It displays a full month calendar with color-coded day types (Work Day, Weekend, Holiday, Absences).
- **Interactive Day Type Management:** Users can now click on a single day or click-and-drag to select multiple days to open an editing modal.
- **Bulk Updates:** The new modal allows changing the type for single or multiple days at once (e.g., assigning a week of vacation).
- New API endpoints (`/api/monthly-log/<year>/<month>` and `/api/update-days`) to support the new calendar view's data fetching and update operations.
- New API endpoint (`/api/absence-codes`) to dynamically populate the editing modal.

### Changed
- The primary navigation now includes a "Calendar Log" link to the new view, making it a central feature of the application.


## [1.0.6] - 2025-08-06

### Changed
- Refactored the holiday import system into a modular, provider-based architecture, decoupling the application from a single data source.
- The application now uses a `HOLIDAY_PROVIDER` setting in the configuration for future extensibility.
- Improved the database initialization script (`init_db.py`) with better user experience and more robust error handling.

### Added
- A `HolidayProvider` interface and a concrete `ArgentinaWebsiteProvider` implementation.
- A factory service (`get_holiday_provider`) to instantiate the correct provider based on configuration.
- A comprehensive suite of unit tests (`tests/test_services.py`) for the new holiday provider services, achieving 100% code coverage on the new modules.

### Fixed
- The holiday scraper, which was failing silently, is now fixed. It correctly parses data from an embedded JSON object on the source website, making it significantly more reliable.
- Corrected a recurring dependency check error for `beautifulsoup4` in the init script.
- Resolved multiple `mypy` type-checking errors that appeared in CI/CD environments.


## [1.0.5] - 2025-07-31

### Added
- Created a dedicated GitHub issue template (`docs.yaml`) for documentation-related reports to standardize submissions and improve clarity.


## [1.0.4] - 2025-07-31

### Fixed
- Corrected a UI bug in the "Manual Entry" form where time input fields remained visible for non-work day types (e.g., absences), causing user confusion. The fields are now dynamically shown or hidden based on the selected entry type.


## [1.0.3] - 2025-07-31

### Added
- Implemented a GitHub Actions workflow to automate the creation of releases.
- Added a Python script (`scripts/extract_release_notes.py`) to parse release notes for a specific version from `CHANGELOG.md`.

### Changed
- The new release workflow automatically populates the body of a GitHub Release using the content from the changelog when a new version tag (e.g., `v1.0.3`) is pushed.


## [1.0.2] - 2025-07-31

### Fixed
- Corrected off-by-one date display error in the daily summary view caused by timezone misinterpretation in the frontend.
- Fixed a bug where holidays were not being recognized or displayed in the time summary, leading to incorrect required hours calculations.
- Centralized day type logic (Work Day, Weekend, Holiday, Absence) in the backend to ensure data consistency.


## [1.0.1] - 2025-07-23

### Fixed
- Resolved WSGI server deployment issue caused by entry-point name conflict (`run.py`).
- Updated project documentation (`README.md`) to reflect the new entry-point file.
- Adjusted environment configuration (`.env.example`) to use the new `run.py` script.


## [1.0.0] - 2025-03-16

### Added
- Manual time entry with multiple entries per day.
- Time summary with monthly statistics.
- Absence management.
- Argentina holidays integration.
- Flexible database configuration (SQLite/PostgreSQL).



[Unreleased]: https://github.com/PPeitsch/TimeTrack/compare/v2.2.0...HEAD
[2.2.0]: https://github.com/PPeitsch/TimeTrack/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/PPeitsch/TimeTrack/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/PPeitsch/TimeTrack/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/PPeitsch/TimeTrack/compare/v1.5.2...v2.0.0
[1.5.2]: https://github.com/PPeitsch/TimeTrack/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/PPeitsch/TimeTrack/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/PPeitsch/TimeTrack/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/PPeitsch/TimeTrack/compare/v1.3.2...v1.4.0
[1.3.2]: https://github.com/PPeitsch/TimeTrack/compare/v1.3.1...v1.3.2

[1.3.1]: https://github.com/PPeitsch/TimeTrack/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/PPeitsch/TimeTrack/compare/v1.2.3...v1.3.0
[1.2.3]: https://github.com/PPeitsch/TimeTrack/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/PPeitsch/TimeTrack/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/PPeitsch/TimeTrack/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/PPeitsch/TimeTrack/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/PPeitsch/TimeTrack/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.9...v1.1.0
[1.0.9]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/PPeitsch/TimeTrack/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/PPeitsch/TimeTrack/releases/tag/v1.0.0
