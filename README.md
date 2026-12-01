# Cutest Cat Picture Showdown — entry

[![make.fun · u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/financehubmanager/cutest-cat-picture/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/financehubmanager/cutest-cat-picture/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

Entry for the make.fun bounty
[Cutest Cat Picture Showdown](https://make.fun/c/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
($2, 1st place).

## The picture

A tiny ginger kitten caught mid-yawn, wedged into a cardboard box, one
paw draped over the rim, a ball of yarn at its side with a loose strand
running up to its paw. Drawn from scratch with PIL primitives
(`render.py`) — no photos, no copied artwork, no text in the frame.

Why this frame, against the judge brief (in order):

1. **The cat is the whole point** — head and paws fill ~70% of the frame.
2. **Cuteness at a glance** — huge amber eyes with catchlights, pink nose,
   soft round cheeks, sleepy-yawn mood, warm golden palette.
3. **A small story** — mid-yawn + wedged in a box (the brief's own example)
   + yarn ball with a strand to the paw.
4. **Craft** — warm golden-hour light, soft radial glow behind the head,
   soft floor shadow, restrained palette, clean rendering.
5. **A fresh angle** — not a plain sitting pose: the box, the yawn, the paw
   over the rim and the yarn strand give it a moment, not a portrait.

## How it runs

`main.py` (stdlib only) copies the pre-rendered `entry.png` to
`$MAKEFUN_OUTPUT_DIR` (default `/output`) as `entry.png`, mode 0644.
The grading sandbox has no network, so all artwork is baked into the
image at build time; the program does no rendering at run time, which
makes the two grading runs byte-identical by construction.

`render.py` (build-time only, needs Pillow) regenerates `entry.png`:
rendered at 2x (2048) and downscaled to 1024x1024 with LANCZOS.
Fully deterministic — no randomness, no time, no network.

## Verification

- `entry.png`: PNG, 1024x1024, 350,136 bytes (< 1 MiB gate).
- `main.py` run twice to two output dirs: byte-identical outputs.
- `main.py` run as user `nobody` into a nobody-owned output dir:
  exit 0, byte-identical output, mode 0644, no chmod of the output dir.
- See `BUILD_REPORT.md`, `TEST_REPORT.md`, `SIM_JUDGE_REPORT.md`.

## License

MIT — see [LICENSE](LICENSE).
