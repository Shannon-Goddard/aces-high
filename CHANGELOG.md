# Changelog

## v1.0 — Foundation
- PLAN.md — full 12-layer system designed
- Repo structure initialized
- data/ — all JSON files initialized
- scripts/fetch_news.py — daily 32-team news scanner, keyword scoring, silence bonus
- .github/workflows/daily_news.yml — 6AM PST daily automation

## v1.1 — Layer 1 + 2 Ratings Engine
- scripts/update_ratings.py — pulls all nflverse datasets, builds Layer 1 (body) + Layer 2 (skill) scores for 3,216 active players
- Layer 1: age vs position peak curve, weight vs optimal, career longevity, snap trend
- Layer 2: EPA percentile ranked vs position peers (QB/RB/WR/TE/DEF/K)
- Draft profile with hunger_seed baseline baked in from round/pick
- Injury/practice status profile per player
- Combine athleticism profile per player
- Layer 3–5 placeholders preserved on merge — ratings update never overwrites mind/personality/relationship data
- requirements.txt — pandas + pyarrow added
- .github/workflows/weekly_ratings.yml — every Tuesday 8AM PST

## v1.2 — Paper Betting Ledger
- scripts/fetch_odds.py — The Odds API, twice weekly (Friday opening + Sunday closing), consensus line across DraftKings/FanDuel/BetMGM/Caesars, line movement delta calculated automatically
- scripts/record_outcome.py — closes bets, calculates flat + confidence-weighted P&L, modifier accuracy tracking, confidence calibration buckets, blog entry generation
- data/ledger.json — full paper betting ledger with dual tracking (flat $100 vs confidence weighted)
- data/odds.json — initialized
- .github/workflows/fetch_odds.yml — Friday 12PM + Sunday 8AM PST
- API key stored as GitHub secret ODDS_API_KEY — never in code
- Free tier strategy: 2 fetches/week = ~576 requests/season, under 500/month limit

## v1.3 — Frontend
- assets/style.css — full dark theme design system, all components
- components/nav.js — single file controls all pages, hamburger, active state
- index.html — predictions grid, season summary tiles
- pages/teams.html — 32-team logo grid, click to expand, accordion roster by position group, player drill-down with body/skill scores, flags, headlines
- pages/ledger.html — dual tracking table, confidence calibration bars, full history
- pages/methodology.html — 12-layer system explained, accordion
- pages/legal.html — full disclaimer

## v1.4 — Layer 3: Mind (Hunger + Distraction)
- Hunger index: draft seed as adversity proxy, UDFA flag, contract year modifier
- Distraction index: news scan keyword flags — injury, off-field, silence bonus
- Both modifiers integrated into predict.py scoring formula
- data/modifiers.json — modifier weights + hypothesis status tracking

## v1.5 — Layer 4: Personality (MBTI)
- scripts/infer_personality.py — MBTI inference for all 3,216 players + 96 coaches from career behavioral signals
  - I/E: career longevity + snap consistency
  - S/N: position archetype + college program type
  - T/F: draft slot vs performance delta
  - J/P: snap trend consistency
- scripts/fetch_coaches.py — 96 coaches (32 HC + OC/DC), PFR records, MBTI, playing career, market fit score
- scripts/build_coach_careers.py — builds coach_playing_careers.csv from PFR data
- data/coaches.json — 96 coaches with MBTI + market fit scores
- Compat scoring follows actual football communication chain (QB↔HC double-weighted)
- Role fit scoring: position demands vs player personality type
- Veteran drain multiplier: misfit compounds over career length, mastery compounds in reverse
- HC market fit multiplier: introvert HC in high-media market pays structural energy tax
- pages/coaches.html — 32-team grid, HC↔player compat web
- pages/players.html — player cards: L1+L2+L4+L6, compat panel, role fit

## v1.6 — Layer 5 + 6: Relationships + Unit Chemistry
- scripts/fetch_relationships.py — builds all pro + college teammate edges, unit cohesion scores
  - Pro edges: same team + overlapping seasons (3-year window) + same unit
  - College edges: same college + entry year within ±3 years
  - Same-draft-class dropped (structural noise, not signal)
  - Strength scoring: 40 base + 5/season together (max 25) + 10 same unit + 10 college bonus
- Sentiment overlay: team-level news scan flips edges positive/negative
- Unit cohesion scoring: OL, secondary, LB, WR, DL — base + seasons together + stability bonus
- Cohesion multiplier capped at ±5% pending outcome validation
- data/relationships.json — all pro + college teammate edges
- .github/workflows/weekly_ratings.yml — updated to run full pipeline sequence: update_ratings → infer_personality → fetch_coaches → fetch_relationships

## v1.7 — Prediction Engine
- scripts/predict.py — full modifier stack, picks, confidence scores
  - raw_team_score(): body + skill + momentum + hunger + silence + injury + distraction
  - Multiplicative personality stack: compat_mult × role_fit_mult × cohesion_mult × hc_market_mult
  - Divisional familiarity modifier
  - Spread-to-implied-edge → confidence score
  - pick_side(), apply_divisional_modifier(), get_divisional_flags() as importable functions
- scripts/fetch_weather.py — Open-Meteo, passing/kicker modifiers per game
- scripts/fetch_practice.py — Wed/Thu/Fri practice reports, trajectory scoring
- scripts/fetch_scores.py — game scores
- data/weather.json, practice.json, scores.json — initialized
- .github/workflows/practice_reports.yml — Wed/Thu/Fri in-season
- pages/predictions.html — accordion per game, clickable drill-down modals, filter by bet/all
- pages/edge-report.html — best bets / active bets / stay away / skip
- pages/findings.html — 22+ modifiers tracked, hypothesis vs validated status
- pages/stats.html — calibration dashboard, populates with outcomes
- pages/blog.html — auto-generated posts from closed predictions
- scripts/update_blog.py — generates blog posts from closed prediction + outcome pairs
- data/blog.json — initialized

## v1.8 — Backtest (2020–2024)
- scripts/backtest.py — imports predict.py scoring functions, runs full modifier stack against nflreadpy historical schedule data, closes every game against actual scores
  - Supports season args: `python scripts/backtest.py 2023 2024`
  - Neutral news index for all historical seasons
  - Writes data/backtest.json keyed as `{"seasons": {"2020": {...}, ..., "2024": {...}}}`
- data/backtest.json — 1,343 games across 2020–2024
  - 2020: 63.3% SU | 2021: 65.8% SU | 2022: 67.1% SU | 2023: 69.4% SU | 2024: 72.4% SU
  - High-confidence tier (70+): 88.2% spread accuracy in 2024
- pages/backtest.html — season tabs, week filter, confidence tier breakdown, game-by-game results
- components/nav.js — Backtest added between Stats and Findings

## v2.0 — Bug Fix: UnboundLocalError in update_ratings.py
- scripts/update_ratings.py: fixed `UnboundLocalError: cannot access local variable 'draft'` — draft profile build was placed after `build_layer2()` call that required it as a parameter; moved combine + draft profile blocks to before `build_layer2()` in the player loop

## v1.9 — Live Season + Bug Fixes
- record_outcome.py: fixed `f'{result}s'` pluralization bug (`pushs`, `losss`) — replaced with explicit dict `{'win':'wins','loss':'losses','push':'pushes'}[result]`
- predict.py: fixed `snap_pct` None comparison crash during backtest — `(p.get('layer1_body') or {}).get('snap_pct') or 0`
- predictions.html: added `?v=${Date.now()}` cache-bust to predictions.json + metadata.json fetches (was the only page missing it — root cause of "No predictions loaded")
- index.html: `renderSummary()` shows informational message when `total_bets === 0` instead of `0-0 / +0%` tiles; cache-bust added to all fetches
- index.html + stats.html + ledger.html: `which_outperforms` tile maps raw value to short label (`confidence_weighted` → `Weighted`, `flat` → `Flat`, `tied` → `Tied`)
- scripts/seed_ledger.py, patch_skill_scores.py, show_scores.py — utility scripts added during development
- .github/workflows/record_outcomes.yml — closes bets, writes outcomes, triggers blog generation
- Week 12 first closed results: 6W-9L-1P spread, weighted ROI outperforming flat (signal that confidence scoring is ranking bets correctly)
