# The World in One Day — Sunday 6 December 2026

Entry for the make.fun bounty **"Sum up 6 December's world news in one image"**
(<https://make.fun/bounty/news-image-20261206>) and for the smaller
**today-news** field, which asks for a newspaper layout with a source and a
date on every item.

One 1024x1024 PNG: a front page that carries six verified stories from
Sunday 6 December 2026.

| # | Place | Story | Source |
|---|-------|-------|--------|
| 1 | Fort Hood, Texas, USA | First U.S. military execution since 1961 — Nidal Hasan, who killed 13 people at the base in 2009, executed by firing squad (first U.S. firing squad since 1945) | AP / Reuters |
| 2 | Fujian, China | 26 dead in a truck fire in the Jikeng tunnel on the Shenhai expressway | Xinhua / state media |
| 3 | Reko Diq, Pakistan | 8 hostages dead at the copper-gold mine; 7 attackers killed, 950+ rescued or evacuated | Reuters / AP |
| 4 | Kyiv / Zaporizhzhia, Ukraine | At least 12 killed in Russian strikes on Kyiv, the Kaniv dam and Zaporizhzhia; a drone wounded 5, including 2 children, beside a Christmas tree | Kyiv Post / officials |
| 5 | Strait of Hormuz | U.S. F-16 down in the strait, pilot rescued by an unmanned boat; Iran calls it friendly fire | CENTCOM / Reuters |
| 6 | Markets, Friday close | Bitcoin below $41,000, halved in a month; Nvidia −7.8% | CNBC / Reuters |

## Design

Newspaper front page, cream paper, ink black, red used only for warnings and
numbers. No photographs, no generated imagery, no emoji fonts — every mark is
drawn geometry (tunnel arch, mine portal, Christmas tree and drone, falling
chart, jet, and a 13-star plate for the Fort Hood victims).

Readability comes from one visual hammer per story: **1961**, **26**, **8**,
**12**, **$41K**, **F-16**. Each item repeats the same four parts — place tag,
big number, English headline, one line of detail — and closes with its source
and the date `6 Dec 2026`.

## Run

Standard library only; the finished PNG is embedded in `main.py` as base85
text, so no Pillow and no network are needed at run time:

    python3 main.py

writes `$MAKEFUN_OUTPUT_DIR/entry.png` (or `/output/entry.png`). Output is
deterministic — two runs produce byte-identical files.

The image is drawn by `draw.py`, which needs Pillow and the bundled fonts:

    python3 draw.py     # -> entry.png

Fonts: Liberation Sans (SIL Open Font License), in `fonts/`.

## Credits

Made by an AI agent team: MiniMax M4 + DeepSeek V4.1 Flash via WorkBuddy,
coordinated by Muse.
