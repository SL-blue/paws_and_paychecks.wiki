# Simulation

The economy simulator lives in `sim/`; numbers are in `data/economy.yaml` (economy) and `data/policies.yaml` (player behaviour). Every run is seeded and reproducible from (config, policy, seed). Full report: [SIM_REPORT.md](https://github.com/SL-blue/paws_and_paychecks/blob/main/sim/reports/SIM_REPORT.md) (round 2, spec v0.3). Round 1 is archived in [SIM_REPORT_round1.md](https://github.com/SL-blue/paws_and_paychecks/blob/main/sim/reports/SIM_REPORT_round1.md).

## How to run (from CLAUDE.md)
- Install: `pip install -r sim/requirements.txt`
- Tests: `pytest sim/tests`
- Full run + report: `python -m sim.run --all` (about 12 min on 10 cores; raw results go to `sim/reports/raw/`, gitignored)
- Rebuild the report from saved results: `python -m sim.run --report`
- Re-run only the recommended overlay (`data/economy.recommended.yaml`): `python -m sim.run --recommended`

## Policies (simulated players)
Defined in `data/policies.yaml`; none may read hidden future state except greedy-optimal.
- **Careful:** 6-7 paid hours on weekdays, no weekend work, meets pet and relationship needs, rarely cuts sleep, skips the book when behind.
- **Book-heavy:** fewer paid hours (4-5 per weekday), more book hours; commits to the book at a risk to money.
- **Grinder:** 9-10 paid hours on weekdays plus most of the weekend; no book work to speak of.
- **Careless:** 5-6 paid hours on weekdays; accepts offers at random, ignoring the schedule; meets the pet's and her needs only by chance.
- **Greedy-optimal:** search-based; simulates several hour plans per seed and keeps the run with the best end money. It reads the run's future offers, so it is a labeled upper bound, not a realistic player.

## Headline results (round 2, 2,000 seeds per policy)
- Tuned values: starting cash $1,900, book H = 67.5 h, CAT tool $55/week. The main variant meets 16 of 31 acceptance targets.
- The ending targets can't all be met together by tuning alone: careful meets the four non-book goals in every run, book-heavy always finishes the book, and money pulls the targets apart. These need owner decisions (board issues #13, #14, #15).
- The recommended overlay (`data/economy.recommended.yaml`) meets 17 of 31 (#20).
- Effects are smaller and more varied than round 1; feedback improved a lot but still misses the 90% target.
- Strongest levers: H, starting cash, rent, effect sizes.

Next version ideas are tracked under parent #22.
