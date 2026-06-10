# World Cup Watch Companion

A single, self-contained **`index.html`** for following the World Cup while you watch. Star your favorite teams to get a personalized **My Matches** view, a live **countdown** to your next starred match, **today's fixtures**, and **group standings** computed live from results. Favorites and theme persist in your browser via `localStorage`.

No build step, no dependencies, no backend — it's one HTML file with inline CSS and vanilla JavaScript.

## Features

- **Star favorite teams** — tap the ⭐ on any team in a fixture card or standings row to toggle it as a favorite.
- **My Matches view** — filter the fixture list down to just the matches involving your starred teams.
- **All / Today / My Matches** filter bar for the fixture list.
- **Countdown** in the header to your next upcoming starred match. It switches to a live indicator when that match is in progress.
- **Group standings** (A–H) computed live from finished matches: Played, W/D/L, Goal Difference, and Points (3 for a win, 1 for a draw). Top two in each group are highlighted as qualifying.
- **Team detail modal** — click a team for fun facts and a roster grouped by position (GK / DEF / MID / FWD).
- **Light / dark theme** toggle (defaults to your OS preference on first visit).
- Favorited teams are visually highlighted with a gold accent bar across the app.

## How to run

It's a static file, so either option works:

### Option 1 — open the file directly

Double-click `index.html`, or open it from the command line:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 2 — serve it locally

Serving over HTTP avoids any browser quirks with `file://` URLs:

```bash
cd world-cup-companion
python3 -m http.server 8000
```

Then visit **http://localhost:8000/index.html**.

## Editing the data

All editable data lives in one clearly-commented block near the top of the `<script>` in `index.html`: the `TEAMS` object and the `FIXTURES` array.

### Fixtures

Each entry in `FIXTURES` is one match:

```js
const FIXTURES = [
  { id: 3, group: "C", dateTime: "2026-06-09T19:30", home: "BRA", away: "ARG", status: "live", minute: 67, hs: 1, as: 1 },
  { id: 5, group: "D", dateTime: "2026-06-10T15:00", home: "DEN", away: "TUN", status: "scheduled" },
  { id: 1, group: "C", dateTime: "2026-06-09T12:00", home: "BRA", away: "SRB", hs: 2, as: 0, status: "ft" },
];
```

| Field       | Required      | Notes |
|-------------|---------------|-------|
| `id`        | yes           | Unique number identifying the match. |
| `group`     | yes           | Group letter (`"A"`–`"H"`); should match the teams' group. |
| `dateTime`  | yes           | Naive local ISO string `YYYY-MM-DDTHH:mm` (no timezone). See the timezone note below. |
| `home`      | yes           | Home team ID — a key in `TEAMS` (e.g. `"BRA"`). |
| `away`      | yes           | Away team ID — a key in `TEAMS` (e.g. `"ARG"`). |
| `hs` / `as` | for live / ft | Home score / away score. Omit for scheduled matches. |
| `status`    | yes           | `"scheduled"`, `"live"`, or `"ft"` (full time). |
| `minute`    | optional      | For `"live"` matches only — the current match minute (e.g. `67`). |

#### Adding a fixture

Copy an existing entry, give it a fresh `id`, and set the teams, time, and status. For example, adding a scheduled Group D match between France and Tunisia:

```js
const FIXTURES = [
  // ...existing fixtures...
  { id: 25, group: "D", dateTime: "2026-06-18T18:00", home: "FRA", away: "TUN", status: "scheduled" },
];
```

Standings recompute automatically from any match with `status: "ft"`, so no other changes are needed.

### Teams

Each key in `TEAMS` is a team ID referenced by fixtures (via `home` / `away`):

```js
const TEAMS = {
  BRA: {
    name: "Brazil", flag: "🇧🇷", group: "C",
    funFacts: [ "Record 5-time World Cup champions.", /* ... */ ],
    roster: [
      { n: 1, name: "Alisson", pos: "GK" },
      { n: 10, name: "Neymar", pos: "FWD" },
      // pos is one of: GK, DEF, MID, FWD
    ],
  },
};
```

`name`, `flag`, and `group` drive the fixture cards and standings; `funFacts` and `roster` populate the team detail modal. To add a new team, add a key here, then reference that ID from `FIXTURES`.

### A note on kickoff times

`dateTime` values are **naive local ISO** (`YYYY-MM-DDTHH:mm`) with no timezone offset, so they are interpreted in **each viewer's local timezone**. That's fine for a single-timezone audience, but the same match will show a different wall-clock time (and countdown) for users in other zones. To make kickoffs consistent worldwide, add an explicit offset (e.g. `"2026-06-09T19:30:00-04:00"`) and format with a fixed `timeZone`.

## How favorites work

- Click a ⭐ to favorite/unfavorite a team. Favorites are kept in a `Set` in memory and immediately written to `localStorage` under the key **`wcc.favorites`** (a JSON array of team IDs).
- On page load, that key is read back so your stars are restored.
- Favorites drive several parts of the UI:
  - Fixture cards for your teams are highlighted with a **gold accent bar**.
  - Those matches surface in the **My Matches** filter.
  - The header **countdown** tracks the next upcoming (or live) starred match.
  - Favorited teams get a ⭐ next to their name in the standings.
- The theme choice persists separately under **`wcc.theme`** (`"light"` or `"dark"`); on first visit it follows your OS preference.

To reset, clear the site's local storage in your browser (or run `localStorage.removeItem('wcc.favorites')` in the console).

## Data provider

The app ships with all teams and fixtures **embedded** in `index.html`, so it works fully offline with no API key. This is controlled by a flag near the data-provider block:

```js
const USE_API = false;   // embedded data (default)
const API_KEY = "";      // football-data.org token, when enabling the API
```

A stubbed `ApiProvider` (targeting [football-data.org](https://www.football-data.org/)) is included for wiring up live data later. To enable it, set `USE_API = true` and provide an `API_KEY`. Responses are mapped into the app's `{ teams, fixtures }` shape by `normalizeApiPayload`. Note that calling the API directly from the browser may require a CORS proxy.

## Roadmap ideas

- Live scores via the real data API (polling).
- Score predictions and a knockout bracket predictor.
- Calendar (`.ics`) export for starred teams.
- Timezone-aware kickoff times.
