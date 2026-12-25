# Sichuan City Football League Database

This repository contains structured match project data for Group C (`C组`) of the Sichuan City Football League. It preserves the `E:\cc_data` folder layout and includes only each match folder's `data` directory.

## Overview

- **42 match folders** from rounds 1–14, named `第<round>轮-<team1>-<team2>`.
- **42 `data/config.json` files** — one per match folder.
- **7 `data/project.sqlite` files** — included for match folders that have a project database.
- Only the `data` folder is published for each match. Videos, detection outputs, reports, events CSV files, and the non-match `广元` folder are not included.

## Folder Structure

```text
SichuanCityFootballLeagueDatabase/
└── C组/
    ├── 第1轮-广元-遂宁/
    │   └── data/
    │       ├── config.json
    │       └── project.sqlite
    ├── 第1轮-德阳-凉山/
    │   └── data/
    │       └── config.json
    ├── 第2轮-遂宁-雅安/
    │   └── data/
    │       ├── config.json
    │       └── project.sqlite
    └── ... (other match folders follow the same structure)
```

Each match folder is named `第<round>轮-<team1>-<team2>` and contains a `data/` directory. A `data/` directory contains `config.json`, plus `project.sqlite` when the match has an existing project database.

## Data Files

### `config.json`

Match and team configuration, including:

- `team_names` — team names keyed by team ID
- `formation` — starting lineups and player roles
- `report` — report metadata such as match time
- `language`, `passing_network`, `shot_clips`, and `xthreat` — analysis and output settings

### `project.sqlite`

The match project's SQLite database. Tables include:

- `projects`
- `events`
- `event_history`
- `templates`
- `videos`
- `app_state`
- `schema_migrations`

The SQLite databases in this repository are standalone copies created with a consistent SQLite backup; `project.sqlite-wal` and `project.sqlite-shm` files are not included.

Match folders currently containing `project.sqlite`:

- `第1轮-广元-遂宁`
- `第2轮-遂宁-雅安`
- `第3轮-德阳-宜宾`
- `第3轮-遂宁-凉山`
- `第3轮-雅安-阿坝`
- `第4轮-广元-雅安`
- `第4轮-阿坝-凉山`
