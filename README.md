# TimeTrack

[![Tests](https://github.com/PPeitsch/TimeTrack/actions/workflows/test.yaml/badge.svg)](https://github.com/PPeitsch/TimeTrack/actions/workflows/test.yaml)
[![codecov](https://codecov.io/gh/PPeitsch/TimeTrack/graph/badge.svg)](https://codecov.io/gh/PPeitsch/TimeTrack)
[![Release](https://img.shields.io/github/v/release/PPeitsch/TimeTrack)](https://github.com/PPeitsch/TimeTrack/releases/latest)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-3.1-green.svg)](https://flask.palletsprojects.com/)
[![Code style: black](https://img.shields.io/badge/Code%20Style-Black-black.svg)](https://github.com/psf/black)
[![License: MIT](https://img.shields.io/github/license/PPeitsch/TimeTrack.svg)](LICENSE)

A self-hosted web app for one person to log their working hours and know the balance: how much
you worked against what you were supposed to, by day, week and month. Weekends and the public
holidays of your country are already taken into account, and an absence is one click away.

![Calendar](docs/screenshots/calendar.png)

Try it with sample data (Docker, no clone needed):

```bash
mkdir timetrack && cd timetrack
curl -O https://raw.githubusercontent.com/PPeitsch/TimeTrack/main/docker-compose.yml
docker compose up -d
```

Open <http://localhost:8000> and log in with `demo` / `demo`.

## Who it is for

For whoever has a set number of hours to work and wants their own record of them: overtime, days
off, and whether they are ahead or behind. There are no projects, clients, invoices or teams. If
you need those, look at [Kimai](https://www.kimai.org) or [solidtime](https://www.solidtime.io).

## Features

- **Today, Calendar, Reports and Settings**: four screens, nothing else to learn.
- **Calendar editing**: click a day to log one or more time ranges, an absence or an
  observation; drag across days (or Shift+click) to change several at once.
- **Balances**: worked, required and balance for the day, the week and the month. Hours on
  weekends and holidays count as overtime.
- **Public holidays for 100+ countries**, loaded automatically the first time a year is viewed
  ([Nager.Date](https://date.nager.at); for Argentina, [ArgentinaDatos](https://argentinadatos.com)).
- **Reports** per month with CSV export.
- **Import** hours from PDF or Excel reports, with a preview before saving.
- **English and Spanish** interface (it follows the browser, with a switch), **light and dark** themes.
- **Login** with CSRF protection and rate limiting; optional demo mode.
- PostgreSQL or SQLite. No external requests from the browser (assets are served locally).

| Today | Day editor | Reports |
|---|---|---|
| ![Today](docs/screenshots/today.png) | ![Day editor](docs/screenshots/day-panel.png) | ![Reports](docs/screenshots/reports.png) |

<details>
<summary>Dark theme</summary>

![Calendar, dark theme](docs/screenshots/calendar-dark.png)

</details>

## Installation (Docker)

The image is `ghcr.io/ppeitsch/timetrack`, for amd64 and arm64 (a Raspberry Pi works). The
`docker-compose.yml` above runs it with PostgreSQL and, by default, as a demo with three months
of sample data. To use it for real, create a `.env` file next to it:

```bash
DEMO_MODE=false
SEED_DEMO=false
HOLIDAY_COUNTRY=ES
POSTGRES_PASSWORD=change-me
```

`HOLIDAY_COUNTRY` is your country's ISO 3166-1 alpha-2 code. If you already started the demo, run
`docker compose down --volumes` first: it deletes the sample database. Then start it and set your
login:

```bash
docker compose up -d
docker compose exec web flask user set-password <username>
```

Behind HTTPS, also set `SESSION_COOKIE_SECURE=true`. To upgrade, run `docker compose pull` and
`docker compose up -d`; the database schema is updated on start. `TIMETRACK_VERSION=2.2.0` in
`.env` stays on one version.

### A single container, with SQLite

```bash
docker run -d --name timetrack -p 8000:8000 -v timetrack-data:/data \
  -e HOLIDAY_COUNTRY=ES ghcr.io/ppeitsch/timetrack
docker exec -it timetrack flask user set-password <username>
```

The database and the secret key live in the `timetrack-data` volume.

## Manual installation

Requires Python 3.11.5 or newer. PostgreSQL is optional: SQLite works out of the box.

```bash
git clone https://github.com/PPeitsch/TimeTrack.git
cd TimeTrack
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # Windows: copy .env.example .env
```

Edit `.env` (at least `DATABASE_URL`, `SECRET_KEY` and `HOLIDAY_COUNTRY`), then:

```bash
flask db upgrade                 # create or update the database schema
flask seed defaults              # default user and absence codes
flask user set-password <username>
flask run
```

The app is at <http://localhost:5000>. `python init_db.py` does the same setup interactively
(database, secret key, login and optional sample data).

For production, run it with gunicorn (included in `requirements.txt`):

```bash
gunicorn --bind 0.0.0.0:8000 --workers 2 run:app
```

## Configuration

Settings are read from the environment or from `.env`. The most relevant ones:

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql://user:pass@localhost:5432/timetrack` | Any SQLAlchemy URL, e.g. `sqlite:///timetrack.db`. |
| `SECRET_KEY` | (none) | Required outside debug mode. Generate one with `python -c 'import secrets; print(secrets.token_hex(32))'`. |
| `SECRET_KEY_FILE` | (none) | File that holds the secret key, as an alternative to `SECRET_KEY`. |
| `HOLIDAY_COUNTRY` | `AR` | Country whose public holidays are loaded (ISO 3166-1 alpha-2). |
| `HOLIDAY_PROVIDER` | automatic | `NAGER_DATE`, `ARGENTINA_API` or `ARGENTINA_WEBSITE`. When empty: `ARGENTINA_API` for `AR`, `NAGER_DATE` otherwise. |
| `HOLIDAY_AUTO_FETCH` | `true` | Load a year's holidays the first time it is viewed. |
| `WORKING_HOURS_PER_DAY` | `8` | Required hours on a regular working day. |
| `SESSION_COOKIE_SECURE` | `false` | Send session cookies only over HTTPS. |
| `DEMO_MODE` | `false` | Show the demo credentials on the login page. |
| `DEMO_USERNAME` / `DEMO_PASSWORD` | `demo` / `demo` | Demo credentials (also used by `flask seed demo`). |
| `MAX_UPLOAD_MB` | `10` | Maximum size of imported files. |
| `OPS_METRICS_TOKEN` | unset | Bearer token for `/ops/metrics` (days logged in the week and in total, users: counts only). Unset, the endpoint answers 404. `/health` is always public. |

The Docker image also reads `SEED_DEMO` (load sample data on start) and `GUNICORN_WORKERS`.
See [`.env.example`](.env.example) for the full list.

## Commands

| Command | What it does |
|---|---|
| `flask db upgrade` | Create or update the database schema. |
| `flask seed defaults` | Create the default user and absence codes (safe to run again). |
| `flask seed demo [--months N]` | Load sample days for the last N months and, if there is no password yet, the demo login. |
| `flask user set-password <username>` | Set the username and password of the single user. |
| `flask holidays refresh [YEAR ...]` | Reload the public holidays of the given years (default: this year and the next). |

## Usage

- **Today**: hours logged today and your balance for the week and the month so far.
- **Calendar**: the month at a glance, Monday first, with holidays, weekends, absences and hours
  per day. Click a day to mark it as work (one or more time ranges), as an absence, or back to
  the default of the base calendar, and to add an observation. Drag across days, or Shift+click,
  to change several days at once.
- **Reports**: a month table with times, worked, required and balance per day, with totals and
  CSV export.
- **Settings**: absence codes (renaming a code also renames it on the days that use it) and
  import from PDF or Excel, with a preview where you choose whether to replace or skip days that
  already have data.

TimeTrack is single-user: there is one account. To publish a demo anyone can try, set
`DEMO_MODE=true` and run `flask seed demo`; the login page then shows the credentials.

## Development

```bash
pip install -r requirements-dev.txt
pre-commit install

black app tests && isort app tests   # format
mypy app                             # type check
pytest tests/                        # tests
```

Contributions are welcome. [CONTRIBUTING.md](.github/CONTRIBUTING.md) covers the setup, the project
structure and translations, and [WORKFLOW.md](WORKFLOW.md) the development cycle. To report a
security issue, see [SECURITY.md](.github/SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).

## Acknowledgements

- [Flask](https://flask.palletsprojects.com/), [SQLAlchemy](https://www.sqlalchemy.org/) and
  [Bootstrap](https://getbootstrap.com/).
- [Nager.Date](https://date.nager.at) and [ArgentinaDatos](https://argentinadatos.com) for
  public holiday data.
