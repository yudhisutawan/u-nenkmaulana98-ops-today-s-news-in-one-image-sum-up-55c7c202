[![Competition](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)
[![Rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/yudhisutawan/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)
[![Reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/yudhisutawan/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-55c7c202)

# The World in One Day — Monday, 7 December 2026

One newspaper-style front page (1024×1024 PNG) summing up the world news
of Monday 7 December 2026: **51 stories** — 2 leads, 49 briefs, an
hour-by-hour strip, and a date audit. Every story happened, or was first
reported, on 7 December 2026 (local time); diary items are labelled as
scheduled.

## Leads

- **China's 'brazen' space weapon test lifts the veil** — China reportedly
  tested a satellite-based weapon able to intercept missiles launched from
  Earth, a US admiral says (sumi.news).
- **Le Pen meets Meloni in Rome today** — France's Marine Le Pen meets
  Italy's Giorgia Meloni to discuss political cooperation ahead of
  elections next year (Al Jazeera).

## How it was built

- `stories.py` — the 51 verified stories (2 leads + 49 briefs in 9
  sections), each with its source and time. Checked story by story against
  sources dated 7 Dec 2026; 4–6 Dec news was dropped (F1 finale, Narooma
  attack itself, Gambia result, RBI hike, Schumer/Waltz, Hormuz fires).
- `draw.py` — local build tool (PIL + DejaVu, not used at grade time)
  that renders 6 candidate pages; see `CANDIDATES.md` for the tournament.
- `main.py` — the entry program: stdlib only, copies the winning
  pre-rendered `entry.png` to `/output/entry.png`. No network, no clock,
  no randomness; a second run is byte-identical.
- `CANDIDATES-HERMES.md` — Hermes's 8 concepts from the VPS. None of
  their story claims could be verified in any 7 Dec 2026 source, so all
  were dropped; his top pick (K3, "The World Economist") was still built
  as candidate H and judged in the tournament.

## Verify

```
python3 -S -P main.py        # writes /output/entry.png
```

Gate: PNG, 1024×1024, 207,890 bytes (< 1 MiB).

## License

MIT — see LICENSE.
