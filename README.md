# NFL Big Data Bowl 2027 — Combine to NFL performance

[![CI](https://github.com/ptkguedes/NFL-BigDataBowl2027/actions/workflows/ci.yml/badge.svg)](https://github.com/ptkguedes/NFL-BigDataBowl2027/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.12-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

> Documentação completa em português: [README.pt-BR.md](README.pt-BR.md).

A reproducible, tested Python analysis for the [NFL Big Data Bowl 2027](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027) (theme: *Combine to NFL Performance*). It asks whether a number taken from 10 Hz Combine tracking carries over to regular-season results, and it checks whether that number repeats for the same player before any correlation with it is trusted.

The draft write-up is [docs/WRITEUP_DRAFT.md](docs/WRITEUP_DRAFT.md) (Part A rewritten on 2026-11-27). Longer method notes are in [docs/METHODS.md](docs/METHODS.md).

## Key findings

The figures below are the rounded values in Part A of the write-up. Part B of that file keeps more decimal places from the same scan. The aggregate scan tables are in `notebooks/aggregates/` (`reliability.csv`, `game_metric_reliability.csv`, `forty_split_reliability.csv`, and `candidates.csv`). They have no player rows. The command-line tool does not recompute them. The submission notebook, `notebooks/bdb2027_combine_to_nfl.ipynb`, draws Figure 1, the reliability map, from the first three. The tool still runs the earlier six-test family in [docs/METHODS.md](docs/METHODS.md).

- **Combine tracking repeats top speed, not the first step.** After the draft-class average is removed, attempt-to-attempt agreement is 0.99 for 40-yard-dash top speed and 0.98 for the flying 10-to-20 split (375 players with two usable reps). Across drills with two attempts, median agreement is 0.27 for peak acceleration in the first second, 0.17 for distance covered in that second, and 0.14 for time to reach 3 yards per second.
- **A striking defensive-back correlation does not survive its own ruler.** Speed kept through the 45-degree backpedal break lines up with EPA allowed at about -0.60 (interval -0.81 to -0.25, 26 backs). Inside this sample it is not one player's fluke: partial correlations stay about -0.57 to -0.60 after draft slot and after 40 time, and dropping any one player leaves the correlation between -0.71 and -0.52. The measure itself does not repeat. Two valid attempts agree at 0.17 (10 pairs, interval -0.56 to 0.75). Of 241 attempts, 171 (71%) never show a break inside the search window, so they have no retention number. A measure that agrees with itself at 0.17 cannot support a correlation stronger than about 0.41 even if the outcome were perfect, and -0.60 sits above that ceiling. On Sundays it also fails to show up: separation allowed is -0.03 (26 backs), and closing speed at the throw is +0.17 (20 corners), the wrong direction. The write-up treats -0.60 as chance, not as a trait to draft on.
- **No Combine-tracking candidate survives a multiple-testing correction.** Seven drill-to-season candidates were tested with a Holm correction. None passes. The closest miss is pass-rush-drill top speed versus pressure rate (correlation +0.31, 69 players, Holm probability 0.067). The retention result above is an eighth look from an earlier pass and is not in that seven.
- **The link that holds is in-game, and the stopwatch already has it.** A quicker defensive-line get-off goes with a higher pressure rate (correlation -0.45, interval -0.62 to -0.23, 69 linemen) after weight and how often the player aligns on the edge. Get-off itself repeats at 0.97. Next Gen Stats already publishes it. On 54 of those linemen, with the same controls, the official electronic 10-yard split goes with more pressures (-0.36, interval -0.58 to -0.10) and with a quicker get-off (+0.32, interval +0.05 to +0.55). Tracking versions of the start add nothing once that official split is in the model.

## Why it is built this way

The package answers two pre-registered questions. For tight ends: do Combine explosiveness and braking (10-yard split, 3-cone, and the tight-end position drill) line up with route separation and target outcomes? For defensive backs: does the backpedal-to-break transition (`BACK_PEDAL_AND_TRANSITION_45_DEGREE_REACTION`) line up with separation allowed, completions allowed, and EPA allowed?

Dated amendments A1-A6 (2026-11-15) are recorded in `src/bdb2027/preregistration.py`. Comparisons are within draft class, with a Fisher interval and one Bonferroni threshold for the six-test family (`0.05 / 6`). A row with fewer than 20 players is marked `small_n`.

The 2026-11-27 reliability scan is a later pass. It is not another flag on the command line. The submission notebook draws Figure 1 from the aggregate tables in `notebooks/aggregates/`. It does not draw the older per-player retention scatter as a submission figure. Plotting needs `matplotlib`, which is in `requirements-dev.txt`.

## Stack

CI runs on Python 3.12. The package requires Python 3.11+. Runtime dependencies are NumPy and pandas. Development tools are pytest, ruff, and matplotlib (figures only). GitHub Actions runs ruff and pytest on every push and pull request.

## Quickstart

The competition data is not included. Accept the Kaggle rules, download the nine CSVs, and place them in `data/` (gitignored). Do not commit them and do not redistribute them.

```bash
python3 -m venv .venv
.venv/bin/pip install -e . -r requirements-dev.txt
.venv/bin/python -m bdb2027 --data-dir data --output outputs/effects.csv
```

The command writes `outputs/effects.csv` and `outputs/effects_sensitivity.csv` (the defensive-back tests without the 2024 class). It does not write a prediction submission. If `data/` is missing files, it exits with status 1 and names the missing files.

Optional passes write more aggregate tables. `--robustness` and `--scenarios` are extra checks on the speed-retention metric the write-up no longer treats as a finding. `--cb-exploratory` runs the cornerback man/zone tables and the threat model. `--cb-bootstrap-draws` sets that model's cluster bootstrap (default 200).

```bash
.venv/bin/python -m bdb2027 --data-dir data --output outputs/effects.csv --robustness --scenarios
.venv/bin/python -m bdb2027 --data-dir data --output outputs/effects.csv --cb-exploratory
```

What those passes compute is in [docs/METHODS.md](docs/METHODS.md). The Kaggle notebook skeleton is `notebooks/bdb2027_combine_to_nfl.ipynb`.

An external rating file is off unless you pass `--enable-external-benchmark`. Madden ratings were not verified against the competition's external-data rule. The comparison does not download, scrape, or write ratings. Do not commit a ratings file. See [docs/METHODS.md](docs/METHODS.md).

### Tests

```bash
.venv/bin/ruff check .
.venv/bin/pytest
```

45 test functions. They do not read competition data. One checks that Figure 1 marks 40 top speed and get-off on the published aggregate tables. `tests/test_writeup.py` also checks that the submission text stays at or under 2,000 words and under 10 tables and figures.

## Repository layout

```text
src/bdb2027/      loaders, drill features, outcomes, linkage, robustness, exploratory CB analyses
notebooks/        Kaggle notebook
tests/            unit tests on synthetic fixtures
docs/             write-up draft, rules checklist, methods
```

## Limitations

- Samples are small. The retention check uses 26 defensive backs, and its attempt-to-attempt agreement uses 10 pairs.
- A "break" is not an official Combine event. The code defines it as a 45-degree heading change after the athlete is moving.
- Tracking covers the 2023-2025 draft classes only. In-game tracking covers the 510 draftees in the competition files.
- The tests do not recompute the reliability scan. They check the pipeline on synthetic fixtures and the write-up's length limits.

## Data and license

Competition data is licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). It is not in this repository, and it must not be redistributed. The rules also forbid giving the files to anyone who has not agreed to the competition rules. The nine filenames:

- `players.csv`
- `combine_results.csv`
- `combine_tracking.csv`
- `player_play.csv`
- `games.csv`
- `player_career_successes.csv`
- `game_tracking_2023.csv`
- `game_tracking_2024.csv`
- `game_tracking_2025.csv`

Place them in `data/` locally, or let a Kaggle notebook read `/kaggle/input/nfl-big-data-bowl-2027/`. What was checked against the rules is in [docs/RULES_CHECKLIST.md](docs/RULES_CHECKLIST.md).

Code and documentation in this repository are under the [MIT License](LICENSE), copyright 2026 Patrick Guedes de Melo. The MIT license does not cover the competition data.
