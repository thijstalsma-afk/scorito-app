# Scorito Subleague Assistant: Plan

Goal: move from **4th to 1st** in the Scorito Eredivisie subleague. The app does the
routine work (reminders, news, stats, data loading) so that decisions such as lineups,
transfers and the winter window are based on data.

Squad: **18 players** (11 starters, 4 substitutes, 3 reserves).

> Scorito's exact rules (scoring per event, budget, club limits, captain, transfer
> windows, "Gouden Wissels") change per season. Every rule lives in one config file
> (`config/rules.yaml`) and is **never hardcoded**. Fill it in from the official
> Scorito rules page before building the optimiser.

---

## 1. Architecture

Start small: one Python service, one database, push notifications to your phone. No
native mobile app is needed because the phone only has to *receive* alerts and open a
simple dashboard.

```
                ┌─────────────────────────────────────────────────┐
                │            Scheduler (APScheduler/cron)          │
                │  hourly: news   │ daily: stats │ per-round: reminders │
                └───────┬─────────┴──────┬───────┴──────┬──────────┘
                        ▼                ▼              ▼
   RSS / Google News  ─► news_ingest   stats_ingest ◄─ API-Football / football-data.org
   API-Football injuries     │              │
                             ▼              ▼
                     ┌──────────────── SQLite → Postgres ────────────────┐
                     │ players, clubs, fixtures, match_stats, news,       │
                     │ my_team, rival_teams, scorito_points, prices       │
                     └───────────────┬───────────────────────────────────┘
                                     ▼
                 analysis (form score, expected points, optimiser)
                                     │
                ┌────────────────────┴──────────────────┐
                ▼                                       ▼
       Notifier (Telegram bot / ntfy)        Dashboard (Streamlit or FastAPI + HTMX)
```

**Stack**

| Concern | Choice | Why |
|---|---|---|
| Language | Python 3.12 | Best ecosystem for data and scraping |
| Storage | SQLite first (Postgres later if hosted) | No setup needed |
| Scheduling | APScheduler in-process, **or** GitHub Actions cron | GitHub Actions is free and needs no server to stay up |
| Notifications | **Telegram bot** (free, two-way, so `/team` and `/news` commands work) or **ntfy.sh** (simplest push) | Both reach your phone without building an app |
| Dashboard | Streamlit | Fastest path to tables and charts |
| Optimiser | PuLP (integer linear programming) | Picks the best squad under budget and position rules |
| LLM (optional) | Claude Haiku via API | Classifies Dutch news ("is this an injury? how serious?") |
| Hosting | Small VPS, Fly.io or Railway, or GitHub Actions only | Hourly jobs need something that is always on |

---

## 2. Feature: Notification reminders

**Purpose:** never miss a deadline again.

- Store the Eredivisie fixture list (from the stats API) and compute each round's
  **deadline** (usually the first kickoff of the round; confirm in Scorito).
- Send reminders at **T-48h, T-24h, T-3h and T-1h** before each deadline.
- **Smart reminders**, sent only when something is wrong:
  - A starter is injured, suspended or doubtful (from feature 3).
  - A starter's club has no match this round, for example a postponed match.
  - The transfer window or winter window opens or is about to close.
- Optional: you confirm "team set ✅" via a Telegram button and the remaining reminders
  stop. If the Scorito data import works (feature 6), this check can be automatic.

---

## 3. Feature: Hourly news and injury tracking

**Sources (in order of reliability)**

1. **API-Football `/injuries` and `/sidelined`**: structured injury and suspension data per
   player.
2. **RSS feeds**: NOS Sport, Voetbalzone, VI, ESPN NL, Voetbal International club pages,
   and the clubs' own sites.
3. **Google News RSS per player**: `https://news.google.com/rss/search?q="<player>"+<club>&hl=nl`.
4. **Official lineups** about 1 hour before kickoff (API-Football `/fixtures/lineups`).
   This is the most valuable last-minute signal.
5. *(Optional)* X/Twitter accounts of club reporters. The API is expensive, so leave
   this out of the MVP.

**Pipeline (every hour)**

1. Fetch all sources, normalise them to `{title, url, published, body}`, and drop items
   already seen (hash of the URL and normalised title).
2. **Entity matching**: match player names and nicknames to the players in your squad
   (and your watchlist). Use fuzzy matching (`rapidfuzz`) with the club name as context
   to avoid false hits, for example two players called "de Jong".
3. **Classification**
   - Rule-based Dutch keywords: `blessure, geblesseerd, uitgevallen, twijfelgeval,
     hamstring, enkel, knie, geschorst, rode kaart, vijfde gele kaart, ziek, rust,
     bank, basis, transfer, vertrek, huurdeal`.
   - Optional LLM pass that returns `{type: injury|suspension|transfer|lineup|other,
     severity: 0-3, expected_return}`.
4. **Alert** if the item concerns a player in your squad and severity is 2 or higher.
   Watchlist players and lower-severity items go into a daily digest.

**Also track:** yellow-card accumulation. Warn when a player is one card away from a
suspension.

---

## 4. Feature: Stats API and form algorithm

### 4.1 Data sources

| API | Eredivisie coverage | Free tier | Verdict |
|---|---|---|---|
| **API-Football (api-sports.io)** | Eredivisie = league `88`: fixtures, per-match player stats (goals, assists, minutes, shots, key passes, rating, cards), lineups, injuries | ~100 requests/day | **Primary source.** A ~€20/month plan removes the limits if needed. |
| **football-data.org** | Competition code `DED`: fixtures, standings, `/competitions/DED/scorers` | 10 requests/min; check that DED is on your tier | Good free backup for goals and assists |
| **Sportmonks** | Full Eredivisie including xG | Eredivisie is a paid plan | Upgrade path if you want xG |
| **FotMob (unofficial JSON)** | Ratings, xG, xA per match | Free but unofficial | Useful for xG; may break; respect its terms of service |

With 100 requests/day: one request per finished fixture gives the stats for all players
in that match, and an Eredivisie round has 9 fixtures. Daily stats updates fit easily
within the limit.

### 4.2 Form algorithm

The goal is to predict **Scorito points in the next matches**, not just count goals.

**Step 1: per-match "proxy points".** Apply Scorito's scoring rules from
`rules.yaml` to each match's stats (goals by position, assists, clean sheet, minutes
played, cards, and so on). Call this `P_m`. The model now optimises for the same thing
Scorito rewards.

**Step 2: underlying performance.** Luck evens out, so also compute an
**expected** version `xP_m` that replaces goals and assists with xG and xA (or shots and
key passes if xG is unavailable):

```
xP_m = P_m − pts_goal·goals − pts_assist·assists + pts_goal·xG + pts_assist·xA
```

**Step 3: recency weighting.** Use an exponentially weighted average over the last N
matches (half-life of about 3 matches):

```
w_k   = 0.5 ^ (k / 3)               # k = 0 for the most recent match
Form  = Σ w_k · (0.6·P_k + 0.4·xP_k) / Σ w_k
```

**Step 4: adjustments**

- **Minutes security:** `p_start` = share of the last 5 matches started. Multiply
  expected points by `p_start`, and also by `p_available` taken from the news (feature 3).
- **Opponent strength:** fixture difficulty from opponent goals conceded per match
  (attackers) or goals scored (defenders), scaled to 0.8–1.2.
- **Home/away:** a small multiplier, about ±5%.

**Step 5: output**

```
ExpectedPoints(next match) = Form × p_start × p_available × FDR_mult × home_mult
FormIndex                  = z-score of Form within the player's position group
```

Labels: 🔥 **hot** (z > +1), ✅ **good** (0 to +1), ➖ **average**, 🧊 **cold** (z < −1).
Also flag **"due"** players: xP well above P, meaning they get chances but are not scoring
yet. These are often good buys before the points arrive.

**Validation:** backtest the first half of the season. Did a higher `ExpectedPoints`
predict higher actual Scorito points the next round? Tune the half-life and the 0.6/0.4
blend on this data. This part is cheap and important.

---

## 5. Feature: Winter window analysis plan

The winter window is the single biggest chance to gain on the top three. Plan it in
four phases.

### Phase A: before the window (2–3 weeks before)

1. **Freeze the data**: all first-half stats, the current Scorito prices, and the
   remaining fixture list per club.
2. **Score every player** on:
   - `EP_rest` = expected points per match × remaining matches × minutes security
   - `Value` = EP_rest / price
   - Fixture run: average difficulty of the first 4–6 matches after the break
   - Risk flags: injury history, African Cup of Nations / Asian Cup absence, **winter
     transfer risk** (a player leaving the Eredivisie in January is worth zero),
     European fixture congestion, cards close to a suspension
3. **Watch transfer news** for incoming players: new signings often start straight away
   and may be cheap in Scorito.

### Phase B: rival analysis (your edge as 4th)

- Load the squads of the players above you (if visible in Scorito; see feature 6).
- Compute **effective ownership** within your subleague. Players everyone owns do not
  change the ranking. You only gain through **differentials**.
- Decide your risk profile from the points gap:
  - Small gap: copy the template of the leaders and add 2–3 differentials.
  - Large gap: you need more differentials and higher variance.
- Optional: run a **Monte Carlo simulation** of the rest of the season (1,000 runs) to
  estimate your chance of finishing 1st under each squad option.

### Phase C: optimisation

Run an integer linear programme:

```
maximise   Σ EP_rest[i]·x[i]  (+ λ · differential_bonus[i])
subject to Σ price[i]·x[i] ≤ budget
           position counts (GK/DEF/MID/FWD) as per rules
           max players per club (if applicable)
           Σ |x − current_team| ≤ allowed transfers
           x[i] ∈ {0,1}
```

Output 3–5 candidate squads: "max points", "balanced" and "high differential", each
with the transfers it requires and its expected gain.

### Phase D: execute and review

- Shortlist one squad and re-check news 24 hours before the deadline.
- After 4 matches, compare actual and expected results to learn for next season.

---

## 6. Feature: Loading Scorito data

**Findings:**
- Scorito has **no public API**, and no maintained open-source wrapper exists.
- The Scorito website and app are single-page apps that load data from JSON
  endpoints. With your *own* login, the data you can see (player list and prices,
  your team, subleague standings and possibly rival teams) can be read the same way
  the browser does.

**Approach (in order of preference):**

1. **Discovery (one-off, manual):** log in on scorito.com with your browser DevTools
   open on the Network tab, filtered by XHR/fetch. Write down the endpoints for
   players and prices, your team, subleague standings and rival squads, plus the
   authentication method (cookie or bearer token).
2. **Read-only client:** a small `scorito_client.py` that uses your session token.
   Keep it **low-frequency** (a few calls per day), **read-only**, and only for data your
   account can already see. Check Scorito's terms of use first.
3. **Fallback, if the endpoints are not usable:**
   - Playwright browser automation of your own logged-in session, or
   - **Manual import**: paste or upload a CSV of your team and the standings. This takes
     5 minutes per round and is still very useful.

Data to load: player prices, your squad, Scorito points per player per round (the
best ground truth for backtesting the form model), subleague standings, and rival
squads.

---

## 7. Other features that help win

Highest impact first:

1. **Differential tracker**: points you gain or lose on each rival per round, per
   player. Shows exactly where the 1st-place player earns their lead.
2. **Lineup optimiser per round**: which 11 to start from your 15 based on
   `ExpectedPoints` (and the captain choice if Scorito has one).
3. **Predicted lineups**: an alert when a starter of yours is benched in the official
   lineup about 1 hour before kickoff, while you can perhaps still swap.
4. **Fixture planner**: a heatmap of difficulty per club over the next 5 rounds, to
   time transfers.
5. **Penalty and set-piece takers list**: these players earn extra points.
6. **Rotation risk**: clubs in Europe (Conference/Europa/Champions League) rotate
   more, especially in the matches before or after European nights.
7. **Card-suspension radar**: players one yellow card away from a ban.
8. **Price/value watch**: if Scorito prices change, track risers and fallers.
9. **Weekly report** (Telegram, Monday): your points vs. the subleague, best and worst
   picks, the form table and suggested changes.
10. **Post-season learning**: log every decision with its expected and actual outcome.

---

## 8. Build roadmap

| Phase | Scope | Effort |
|---|---|---|
| **0. Setup** | Repo, `rules.yaml`, SQLite schema, API-Football key, Telegram bot | ½ day |
| **1. Reminders** | Fixture import, deadline computation, Telegram reminders | 1 day |
| **2. News watcher** | RSS + injuries API, entity matching, hourly job, alerts | 2–3 days |
| **3. Stats and form** | Per-match stats ingest, proxy points, form index, dashboard table | 2–3 days |
| **4. Scorito import** | DevTools discovery, read-only client or CSV fallback | 1–2 days |
| **5. Winter tool** | Player scoring, rival ownership, PuLP optimiser, scenarios | 3–4 days |
| **6. Extras** | Differential tracker, lineup alerts, weekly report, Monte Carlo | ongoing |

**Priority given the calendar:** today is 9 Dec 2026 and the Eredivisie winter break is
close. Build **Phase 0–1** now (deadlines matter every round), then go straight to
**Phase 3 + 5** so the winter analysis is ready in time. Build the news watcher after
that.

### Proposed repo layout

```
scorito-app/
├── config/rules.yaml          # Scorito scoring & squad rules
├── config/sources.yaml        # RSS feeds, API keys via env vars
├── app/
│   ├── ingest/stats.py        # API-Football / football-data.org
│   ├── ingest/news.py         # RSS, Google News, injuries
│   ├── ingest/scorito.py      # Scorito client / CSV import
│   ├── analysis/form.py       # form & expected points
│   ├── analysis/optimizer.py  # PuLP squad optimiser
│   ├── analysis/rivals.py     # ownership & differentials
│   ├── notify/telegram.py
│   ├── scheduler.py
│   └── dashboard.py           # Streamlit
├── tests/
└── .github/workflows/hourly.yml  # optional: cron instead of a server
```

---

## 9. Open questions for you

1. Which Scorito game exactly is it (Eredivisie Manager / TopCoach / other), and what
   are this season's scoring rules?
2. Can you see your rivals' squads in Scorito?
3. Which notification channel do you prefer: Telegram, ntfy, or email?
4. Hosting: is a small paid server (~€5/month) acceptable, or should everything run on
   free GitHub Actions?
5. Budget for data: are free tiers enough, or is ~€20/month for API-Football or xG data
   acceptable?
