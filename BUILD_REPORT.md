# BUILD_REPORT — Cutest Cat Picture Showdown

- Bounty: `u-mfnakmal-cutest-cat-picture-showdown-f9f5e429` — "Cutest Cat Picture Showdown", $2, 1st place only.
- Cutoff (entries close): 2026-12-01T12:10:00Z = 1 Des 2026 19:10 WIB. Final at the deadline; blind rounds.
- Built: 1 Des 2026 ~16:12–16:25 WIB, coordinator session (cut-off exception mode).
- Repo (planned): `financehubmanager/cutest-cat-picture`.

## Gate / deliverable (from kit RULES.txt + competition.yaml)

- Program writes ONE image to `/output/entry.png`.
- Gate (sealed scorer): whole PNG or JPEG, at most 1 MiB (1,048,576 bytes),
  1024x1024 pixels. Valid = 1/0; only valid entries go before the judge.
- program/v1, sandbox no network, 60 s wall / 1 CPU / 512 MB, runtimes node22 + python3.13.
- Judge: vision model z-ai/glm-5.3-flash, pairwise, no ties, margin 1–5.
  Criteria in order: (1) cat is the whole point; (2) cuteness at a glance
  (pose, face, mood — soft/charming, not stern/unsettling); (3) small story
  or clear idea (e.g. mid-yawn, wedged in a box); (4) craft in composition,
  light and colour; (5) fresh angle, not the most obvious pose/setting.
  "A crowd of background objects rarely makes a cat more endearing.
  Detail for its own sake does not count."
- FREE: `entry_fee` null, `can_submit: true`, verified via CLI
  `status --competition` (5 submissions/day left, hard limit 40, 0 used).
  No social-media submission requirement anywhere in the rules.
- Transcripts required; repo must be created after the bounty opened
  (2026-11-30T14:54:40Z); LICENSE OSI (MIT); `.makefun/owner.json` with
  the wallet (account has no linked GitHub login, so the claim file is required).

## What was built

- `render.py` — build-time renderer (Pillow). Draws the picture from
  scratch with PIL primitives at 2x (2048) and downscales to 1024x1024
  (LANCZOS). No photos, no copied artwork, no downloaded images, no text
  in the frame. Deterministic: no randomness, no time, no network.
- `entry.png` — the rendered picture (see README for the design rationale
  mapped to the judge brief, criterion by criterion).
- `main.py` — stdlib-only entrypoint. Copies `entry.png` to
  `$MAKEFUN_OUTPUT_DIR/entry.png`, `os.chmod(out, 0o644)`, never chmods
  the output directory (the news-image-20261128 lesson: chmod on /output
  fails as another uid and kills run_completes).
- `README.md` (3 badges + bounty link), `LICENSE` (MIT),
  `.makefun/owner.json` (wallet `5XrS76uzjrhf9pyMBVQpfL1SpyxX7Dk8vyFUncED2o39`).

## Design iterations (measured visually, not from code alone)

- v1: kitten in box, yawn, paws, yarn ball. Problems seen on the render:
  blush rendered as dark smudges on the cheeks; vignette too dark/muddy
  at the corners; yarn strand floated mid-air, ending at the box edge
  instead of the paw.
- v2 (shipped): blush redrawn on a low-alpha layer (soft pink, blurred);
  vignette dark-layer alpha 255 → 110; yarn strand re-aimed to end at the
  right paw on the rim; mouth enlarged slightly for a clearer yawn.
  Re-rendered and re-inspected: blush soft, vignette light, strand
  connects paw to ball. Remaining known limits (accepted): flat vector
  style is inherent to code-drawn art; the mouth reads as a surprised
  "O" as much as a yawn; the box flaps are angular.

## Verification (this session)

- `entry.png`: PNG, 1024x1024, RGB, 350,136 bytes (< 1,048,576). sha256
  `b236c200b41d4ed5a3862a324f103fb6ecf3695427054b174f6808ed3e0f0ef8`.
- `main.py` twice to two dirs: `cmp` identical, and identical to `entry.png`.
- `main.py` as user `nobody` into a nobody-owned dir (repo copied to
  /tmp, since $HOME is not world-executable): exit 0, byte-identical
  output, mode 0644.
- `render.py` re-run is deterministic (same sha256 across re-renders;
  v1 sha `ccbfe67d…`, v2 sha `b236c200…` — the change is the intended fix).

## Risks / open items

- Style risk: a code-drawn flat illustration competes against entries
  that may embed photorealistic AI-generated images; the judge prizes
  charm over technical polish, which is the bet this entry makes.
- The kit CLI in the fresh kit is the current one (downloaded 1 Des
  16:12 WIB from `https://make.fun/c/<slug>/kit`); bundle sha256
  `ff6ab093…` matches kit.json.
- Next steps: tester → sim-judge gate → repo + push → bundle + check →
  submit before 19:10 WIB.
