# RimRunnerMaine

Unofficial Maine HS boys basketball ratings. Not affiliated with the MPA, its conferences or MaxPreps.
Status: **HELD (waiting on hosting)**. Preview: https://joshua-kpg.github.io/RimRunnerMaine/ (GitHub Pages). No Firebase project yet
(the Google accounts are at their project quota) and Cloudflare Pages is at its project limit, so accounts, picks and follows save only in the
visitor's browser until the site's own Firebase project exists.

## Files
- `index.html` — the whole app (data embedded). `logos/` — small WebP school logos (from MaxPreps school profiles), served with the site.
- `data/results.json` — 2026-27 finals ledger written by the nightly updater.
- `firebase/` — Firestore rules and auth config for the site's future Firebase project (accounts, picks, follows).

## Teams
129 teams: the MPA (Maine Principals' Association) 2026-27 boys basketball classification (2026-2027 MPA Basketball Bulletin) that have a MaxPreps
boys varsity team: Class A 28, Class B 28, Class C 28, Class D 27, Class S 18, each with North and South regions. (The MPA dropped Class AA in
2025-26 and added Class S for schools under 100 students.) Not on the site: Penobscot Christian (no MaxPreps games in 2025-26 or 2026-27); North Haven
is listed girls-only. No Other (non-MPA) programs met the 8-game rule.
Conferences (each conference's own member list): KVAC Class A (12), KVAC Class B (15), SMAA (17), Western Maine Conference (15),
Mountain Valley Conference (13), PVC Class B (6), PVC Class C (11), PVC Class D (14), Aroostook County Conference (14), East/West Conference (10).
KVAC and PVC are shown split by class because that is how they run basketball. Temple Academy and Pine Tree Academy are independents.

## Season rule
MPA 2026-27: first countable game Thu Dec 3, 2026 for Classes A-D and Fri Nov 27, 2026 for Class S; last countable game Feb 4 (S Feb 2);
regional tournaments Feb 9-20; state finals Feb 26 (Class A) and Feb 27, 2027 (B, C, D, S). Games involving an MPA team before its class's first
countable game are left out (schedule build and nightly updater); games between two non-MPA schools are kept. Back-to-back games between the same
two teams on consecutive days both count when both are finals with different scores (small-school and island trips); duplicate next-day listings
of one scheduled game are removed.

## Nightly scores
`.github/workflows/nightly-scores.yml` runs `scripts/update_scores.py` at 06:30 and 14:00 UTC (1:30 am / 9:00 am Eastern standard time) and
on manual dispatch. Before `SEASON_START` in index.html (the first game on the MaxPreps schedules, Wed Dec 2, 2026, a Class S game) the script makes
no requests. From then on it reads boys basketball finals for the last 3 days from the MaxPreps Maine scores-by-date page (team-page fallback),
matches them to the schedule by MaxPreps team id + date, records them in `data/results.json` and bakes scores and W-L records into `index.html`.
The page recomputes Elo from those finals. It commits only when data changed; GitHub Pages updates from the commit.
