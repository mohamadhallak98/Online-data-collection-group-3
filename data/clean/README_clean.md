# Clean data (data/clean)

Made by `make_clean_data.py` from the files in `data/interim`. No extra API requests.

## Files

**players.csv**: one row per Transfermarkt player, all 500 from the top 500 U23 by market value.
- Key: `tm_player_id`. Links to the stats table through `tm_player_id`.
- `match_status`: matched (381) or unmatched (119) to an API-Football player.
- `suspected_mismatch` (33 players): the API ID probably belongs to a different person. Two ways this was found:
  - the saved search results contained a better candidate (all name parts match, age within 1 year), e.g. Archie Gray → "Anthony Gray", Cavan Sullivan → "C. O'Sullivan"
  - checked by hand: Nico Paz → a Peruvian "Nicolas Paz", Jair Cunha → "Jorge Cunha", Pau Navarro → "Pablo Navarro"
- `has_stats_2024`: whether API-Football returned 2024 statistics.
- `usable_for_analysis` (321 players): matched, has stats and not a suspected mismatch.

**player_competition_stats_2024.csv**: one row per player per competition per team, season 2024 (1,722 rows, 323 players).
- Keys: `tm_player_id` + `league_id` + `team_id` + `season`.
- No duplicates. Checked on `api_player_id` + `league_id` + `team_id` + `season`.
- `goals_imputed` / `assists_imputed`: the API leaves goals and assists empty instead of 0. Where the player did appear (appearances > 0), the empty value was set to 0 and flagged:
  - goals: 308 rows
  - assists: 394 rows
- `suspected_mismatch`: same flag as in players.csv. Only 2 rows: most wrong matches returned no stats at all.

## Key figures for sections 4 and 5

**Pipeline:** 500 players → 381 matched (76.2%) → 323 with 2024 stats → 321 usable.

**Why players are unmatched (119):**
- common surnames: the search returns 250+ results and only page 1 was checked
- one-word names (Estêvão, Gavi, Rayan)
- the API spells or writes the name differently ("E. Kroupi" for Junior Kroupi)
- by position: mostly attackers (63 of 119)

The median market value is €15m for both matched and unmatched players, so the missing players are not systematically more or less valuable.

**Missingness in competition rows (after imputation):**

| Variable | Missing |
|---|---|
| rating | 52% |
| shots | 64% |
| passes | 51% |
| assists | 25% |
| minutes | 11% |
| appearances | 5% |
| goals | 5% |

The high missingness comes from youth and smaller competitions (e.g. UEFA U17/U19 qualification, friendlies), where API-Football does not record detailed statistics.

**Competitions:** 129 different competitions. The most common are the Champions League, the U19 and U17 qualifiers, the Premier League and friendlies.

**Usable players by position:**

| Position | Players |
|---|---|
| Midfielder | 122 |
| Defender | 96 |
| Attacker | 92 |
| Goalkeeper | 11 |
