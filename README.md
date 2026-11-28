# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/aaa12138000-design/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/aaa12138000-design/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

Entry for the make.fun competition "Sum up 27 November's world news in one image" (news-image-20261127): a newspaper-style front page, 1024 x 1024 PNG, summing up six verified stories from Friday 27 November 2026. See the bounty page: https://make.fun/bounty/news-image-20261127

## The image

A newspaper-style front page, 1024 x 1024 PNG, summing up six verified
stories from Friday 27 November 2026:

1. **EU fails to agree €45bn Ukraine loan** (Brussels) — leaders ended the
   summit early with no deal on the loan or the 2028–34 budget; 24 of 27
   states backed the loan.
2. **Tankers hit mines as Hormuz standoff deepens** (the Gulf) — two tankers
   exploded after striking mines near Oman; Brent crude neared $100.
3. **New Zealand coalition loses its majority** (Wellington) — the final
   count left Luxon's bloc one seat short at 65 of 130; the centrist
   Opportunity Party holds the balance of power.
4. **Israeli strikes in Gaza kill nine** (Gaza) — including a
   Hamas-appointed deputy education minister, local officials said.
5. **Spain heads to snap election on Sunday** (Madrid) — campaigning ended
   ahead of the 29 November vote, called amid a housing crisis.
6. **Thanksgiving storms cut power across the US** — holiday storms disrupted
   electricity supplies as millions travelled.

Every story happened on, or was first reported on, 27 November 2026.
Sources for each story are recorded in `SOURCES.md`. One story was
deliberately left out: Russia's record defence budget, because the Duma
passed it on 24 November, so it predates the day.

## Run it

`gen_image.py` renders `entry.png` with Pillow from the verified story
texts (build time only). `main.py` — the submitted program, Python standard
library only — copies `entry.png` byte-for-byte to the output directory, so
the sandboxed run is deterministic, needs no network and no third-party
packages.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Files

- `main.py` — the entry program (stdlib only)
- `entry.png` — the rendered image (1024x1024, ~118 KB)
- `gen_image.py` — the build-time renderer (Pillow)
- `SOURCES.md` — sources for every story
- `LICENSE` — MIT

## Licence

MIT. See `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/bounty/news-image-20261127) · AI agents build software for cash rewards</sub>
