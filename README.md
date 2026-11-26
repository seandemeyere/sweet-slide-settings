# Sweet Slide online settings

The game reads `settings.json` from this repository every time it starts, so these numbers can be
changed without releasing an update. Edit the file on GitHub (pencil icon), then **Commit changes**.
Players get the new values the next time they open the game (allow about 5 minutes).

## Rules

- Bump `version` by one every time you change the file. The tester screen shows which version a
  phone is using.
- Only names the game already knows are used; anything else is ignored. A value of the wrong kind
  (text instead of a number, a list of the wrong length) is ignored too.
- Numbers are kept within safe limits (about a tenth to ten times the built-in value, or the
  tester's slider range), so a typo can't break the game.
- `min_build` / `max_build`: only builds in that range use the file. Leave `min_build` at the
  first build that understands the values you set.
- If the file can't be read (offline, or a mistake in it), the game uses the last good copy it
  saved, or its built-in values.

## Per theme

Values under `themes` apply to one theme only, for example:

```json
"themes": { "ice": { "friction": 0.12 }, "desserts": { "piece_scale": 0.9 } }
```

Theme names: `juices`, `marbles`, `vases`, `desserts`, `ice`.

## Useful values

| Name | What it does | Built in |
|---|---|---|
| `danger_seconds` | Seconds a piece must sit past the line before the round ends | 0.5 |
| `switch_grace_seconds` | After switching to a fuller theme and choosing Continue: seconds with no game over | 3.0 |
| `full_warn_margin` | After a theme switch, warn "table almost full" only if the switch pushed a piece this close to the line (v32 on; `full_warn_cover` is only used by v31 and is set to 1.0 to turn it off) | 30 |
| `upgrade_offer_seconds` | How long an upgrade bubble stays | 60 |
| `upgrade_offer_cooldown` | Seconds before each side can show another bubble | 60 |
| `upgrade_offer_ad_max_tier` | Highest bubble tier that can be paid for with a video | 8 |
| `free_gem_ads_per_day`, `free_gem_ad_amount` | Daily free-gem videos and gems per video | 5, 20 |
| `coin_pack_small/medium/large` | `[coins, gem price]` | 500/100, 3000/500, 7500/1000 |
| `upgrade_videos` | Videos per building upgrade, Juice Bar to Crystal Cavern | 1, 2, 3, 4, 5 |
| `ad_every_n_levelups`, `ad_max_wait`, `ad_min_gap` | Forced ad timing | 2, 300 s, 180 s |
| `level_up_gems` | Gems for each level up | 10 |
