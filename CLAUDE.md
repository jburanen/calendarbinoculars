# CalendarBinoculars

A single-page web app that shows a long-range, multi-month view of the **all-day events**
from several public Google Calendars.

## Architecture

All app files live at the repo root. There is no `src/` folder.

- **`index.html`**: the entire application, with HTML, CSS and JS in one file. It has no
  external libraries or CDNs, no build step and no server-side code.
- **`favicon.ico`**: the site icon (binary).
- **`config.yaml`** (optional, gitignored): the title plus read-only accounts (API keys and
  calendars), fetched at startup. Its template is `config.yaml.example`. The release image
  never includes it; mount it into the container instead.
- **`Dockerfile`**: the release image. It's `nginx:stable-alpine` with `index.html` and
  `favicon.ico` copied in, and nothing else. nginx is reconfigured to listen on **8080**
  (from 2.0.1 on; 2.0.0 listened on 80), so the compose files map `8080:8080`.
- **`docker-compose.yml.example`**: local dev. Copy it to `docker-compose.yml`, which is
  gitignored. It mounts `index.html` and `favicon.ico` individually into nginx, and a
  commented line mounts `config.yaml`. Never mount the repo root, because that would serve
  `.git`. The deployment compose file (release image, no `config.yaml` needed) lives in the
  README quick start.
- **README** is deliberately short. Keep it that way: it's a simple tool with few knobs.
- **`VERSION`**: the app version (`X.Y.Z`), mirrored in `index.html` as `const APP_VERSION`
  and shown in the Settings footer.
- **`.githooks/`**: tracked git hooks, enabled per clone with
  `git config core.hooksPath .githooks`.
  - `pre-commit` bumps the patch version on every commit, unless `VERSION` was changed in
    the staged commit, and syncs `APP_VERSION`. Set `CALBIN_NO_BUMP=1` to skip it.
  - `prepare-commit-msg` adds the Claude co-author trailer.
- **`.github/workflows/release.yml`**: runs on every push to `main`. If no `vX.Y.Z` tag
  exists yet for `VERSION`, it builds the multi-arch image, pushes it to GHCR, and creates
  the tag and a GitHub Release with a zip of the static files.

## Running it

```bash
cp docker-compose.yml.example docker-compose.yml   # once
docker compose up -d                              # http://localhost:8082
```

## How the app works

- **Settings live in the browser's `localStorage`** (`adc.*` keys). `adc.settings.v3` holds
  `{accounts:[{name,key,cals:[{url,color,hidden}]}], title, wkst, weDays, weMark, pto, ptoColor, hol, holColor, hlText, hlColor}`. Each account's
  calendars load with that account's API key. The older `adc.settings.v2` format
  (`{key,cals}`) is migrated into a single account. Theme, text size and month count have
  their own keys. Settings are saved only once some account has an API key and there is at
  least one calendar.
- **config.yaml:** `loadConfigFile()` reads it into `fileCfg`. A 404, a network failure
  (e.g. opened as a local file) or an HTML fallback page means there's no config, which is not
  an error. Any other HTTP error (e.g. a 403 from a firewall) is shown as a `config.yaml:` error. The file is parsed by a built-in YAML-subset
  parser (`parseYAML`) to stay dependency-free. Config accounts are flagged `managed`: they
  render read-only (`configBox`) and are never written to `adc.settings.v3`. Their
  hidden/shown state lives in `adc.hidden.config` (a list of URLs). `allAccounts()` is the
  config accounts plus browser accounts. `cfg.title` overrides `fileCfg.title`, which
  overrides the default title.
- **Fetching:** with an API key, Google calendars load through the Calendar API v3, with
  `singleEvents=true` and all-day events only. Without a key, or for non-Google feeds, the
  app fetches the `.ics` file directly and then falls back to the CORS relays in `PROXIES`.
  The app has its own ICS parser and RRULE expander.
- **PTO days:** an all-day event whose title exactly equals `cfg.pto` (trimmed, case-sensitive)
  is not drawn as a bubble; `buildDayMap()` adds its days to a `pto` set instead, and those
  `.day` cells get `.pto` shading: `cfg.ptoColor` blended into the day background (`ptoTint()`,
  set as `--pto` on every render). This scans every loaded calendar, hidden ones too.
- **Holidays** work the same way: `cfg.hol` / `cfg.holColor` → a `hol` set, `.day.hol`, `--hol`.
  If an event matches both titles, PTO wins; if a day has both, its PTO shading wins.
- Each run of PTO (or holiday) days in a week row gets a 2px outline (`--ptoLine` / `--holLine`,
  a stronger `ptoTint(color, true)`) around its outer edge, drawn by a `.day.ol::after` overlay.
  Only left/right neighbors join up (`weekRow()`); every row keeps its own top and bottom edge.
- **Weekend:** `cfg.weDays` (weekday numbers, 0 = Sunday; default `[0,6]`) decides which days get
  `.day.we`, the subtle weekend background. `cfg.weMark` adds `body.wemark`, which also hatches
  those days (`--hatch`), on mobile too. `renderWeekend()` draws the day toggles in week order.
- **Highlight:** an all-day event whose title contains `cfg.hlText` (case-sensitive; `*` and `?` are
  wildcards, see `hlMatcher()`) is drawn in `cfg.hlColor`, whatever its calendar. PTO wins over
  it, and hidden calendars stay hidden. `colorPicker(cur, pick)` is shared with calendar colors.
- **Dates** are day numbers (`DN`, days since the epoch in UTC), which avoids timezone and
  DST bugs.
- **Desktop:** month cards. `fitLayout()` picks the columns × rows that fill the window
  (`body.fit`, or `.tight` for smaller screens). Events that overflow are hidden, and the
  day gets a `+N` badge (`markHidden()`).
- **Mobile** (≤768px): one continuous stream of weeks, with alternating month shading.
- **Version in the header:** `#appverNum` shows next to the date range, but only when it
  fits on the same line (`fitVersion()`, which runs on every render) and never on mobile.
  `checkForUpdate()` asks the GitHub API for the latest release, caches the answer in
  `adc.latest` for 6 hours (failures too) and shows a "New version" link when that release
  is newer than `APP_VERSION`. This needs the repo to be public; otherwise the API returns
  404 and nothing shows.
- The first month shown is remembered in `adc.start`. Any navigation (‹ ›, This Month, or
  the Start month field) updates it. `?start=YYYY-MM` in the URL overrides it.

## Conventions & gotchas

- Keep it a single, dependency-free file. Don't add CDN libraries.
- When you add a shipped file, add it in four places: the `COPY` line in the `Dockerfile`,
  `.dockerignore`, the zip step in `release.yml`, and a volume line in
  `docker-compose.yml.example`.
- Never hand-edit `APP_VERSION`, and don't create release tags by hand: the hook and the
  workflow own them. To pick a minor or major bump, edit `VERSION` and stage it. Pushing to
  `main` publishes a release, so it is outward-facing.
- Form fields must be at least 16px on phones/touch screens (a media query sets this), or mobile
  browsers zoom in on focus and stay zoomed. Don't use `100vw` for widths (it includes the scrollbar).
- There's no test suite or linter. To verify a change, load the page, add a calendar and
  check that events render, on both desktop and mobile widths.
