# 一壶入魂 (One Stone, All Heart) — a Northeast curling duel

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/meishaonuyuzhouwudi219-lang/makefun-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/meishaonuyuzhouwudi219-lang/makefun-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete, original curling game in one self-contained file, `game/index.html`
(inline CSS and JS, hand-drawn Canvas 2D art, WebAudio-synthesized sound, no
network requests, no external fonts, scripts, images or libraries). You play
red against a yellow AI opponent — one of eight Northeast-China rink regulars
（屯口王大爷， 雪地赵大叔， 冰面老李头， 拐弯孙大娘， 鹅场刘大爷， 滑梯周老哥，
冰场老炮儿， 东北壶王·老张） who talk back while they throw. The sheet is seen
from above: house with red button and scoring rings at the top, launch stone
at the bottom, and the end （关）, hammer （锤权·末壶） and live score
（红 X : Y 黄） always on screen.

## How a match works

- **Red vs yellow, alternating throws, 3 stones per side** (6 stones an end).
  Real curling scoring: only the side whose stone is closest to the button
  scores, one point for each of its in-house stones closer than the
  opponent's closest. The HUD shows the live score, stones thrown/remaining,
  whose turn it is, and which side holds the hammer (throws the last stone).
  A tied end goes to a sudden-death stone.
- **Throw**: press the red stone, drag down to charge (angle follows the
  drag), release to launch. A trajectory guide is free for the first matches.
- **Sweep （扫冰）**: hold while your stone slides — friction drops, the stone
  runs farther and curls less, and the two brooms scrub a visible brush
  trail into the ice. Sweep energy is limited.
- **Brake （刹车）**: double-tap while sliding for one hard brake per stone.
- **Spin （旋向）**: from level 4, set left/right/no spin before throwing; spin
  curls the stone sideways as it slows, and sweeping straightens it out.
- **Takeouts**: stones collide with momentum transfer — knock the opponent's
  counting stone out of the house, or guard your own.
- **8 levels + endless**: each level adds a Northeast ice-rink object and a
  stronger AI (tighter power/angle error, more takeout bias, better sweeping):
  - 雪堆 snow drifts (level 2) — heavy extra friction unless you sweep through;
  - 冰窟窿 ice holes (level 3) — a stone whose centre slides in sinks and is out;
  - 冻梨 frozen pears (level 4) — collect for +1 point; 冰糖葫芦 tanghulu —
    collect for an extra stone;
  - 大鹅 the goose (level 5) — patrols mid-sheet and blocks the line; hit it
    once and it flies off for the rest of the end;
  - 冰滑梯 ice slides (level 6) — ride the ramp for a boost and a deflected line;
  - levels 7–8 combine everything; level 9+ is an endless random mix.
- Settlement card with rank （冰面学徒 … 冰壶之神）, special titles
  （清台狂魔 / 扫冰之王 / 决胜绝杀 …), match stats and a copyable result text.
  Progress (highest level, matches played) persists in `localStorage`.

## Screenshots

1. `screenshots/1-cover.png` — the clean demo end (`?demo=clean`): top-down
   sheet and house, red and yellow stones in play, the curved brush trail
   into the house, and the enlarged end / hammer / score HUD
   （第5关 · 已投4/6壶， 黄方锤权·末壶， 红 2 : 0 黄）.
2. `screenshots/2-demo.png` — the full demo end (`?demo=1`): same position
   with the complete HUD (level, turn, opponent 鹅场刘大爷）, the patrolling
   goose, a frozen pear, lanterns and the spin/guide controls.
3. `screenshots/3-first-screen.png` — the game's first screen on boot:
   title, play / demo buttons, house and launch stone, 0:0 scoreboard with
   hammer indicator.

All three are renders of the game's own Canvas drawing code (the demo ends
are built into the game, see below), scaled to 720×1280.

## Run it

Serve `game/` with any static HTTP server and open it in a desktop browser —
no build step, works offline:

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

Mouse or touch both work (pointer events). URL parameters:

- `?demo=clean` — the clean demo end: a frozen mid-end position (level 5,
  4 of 6 stones thrown, red leading 2:0, yellow holding the hammer) on a
  plain perspective rink with an enlarged, thumbnail-readable HUD.
- `?demo=1` — the same demo position with the full game HUD and field
  objects (goose, frozen pear, lanterns).

The first screen also has 演示局面 / 极简演示 buttons that enter the same two
demo positions. Throwing a stone leaves demo mode and starts real play.

To hand the entry in, run the kit program (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

It copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored `vendor/makefun-game.ts` library.

## Source outline (`game/index.html`, one file, ~5,460 lines)

The whole game is a single IIFE in one inline `<script>`, in numbered
sections:

1. **Constants & opponents** — logical 450×800 (9:16) coordinate system:
   lane, house centre/radii, launch point, stone radius, friction, sweep /
   brake / curl tuning, power-to-distance anchors; the eight opponents with
   their hats, scarves and dialogue lines.
2. **Safe storage** — `localStorage` load/save wrapped in try/catch.
3. **`Physics` — pure physics, match scoring & AI** (no DOM): power↔distance
   mapping, launch velocity, zone/match scoring (`computeMatchScore`: closest
   stone's side scores per stone inside the opponent's best), ranks and
   special titles, AI difficulty per level, level configs (objects per
   level, endless generator), `chooseAiShot` (simulates candidate draws and
   takeouts), `stepPhysics` (friction, curl, sweep/brake modifiers, snow /
   hole / slide / goose / pickup interactions, stone–stone collisions, walls,
   out-of-play rules) and `simulateTrajectory` for the aiming guide.
4. **`AudioEngine`** — all sound synthesized with WebAudio oscillators and
   filtered noise (grab, charge, slide, sweep, brake, stone/wall hits,
   splash, goose honk, pickup, boost, win/lose); no audio files.
5. **Effects** — particles, floating texts, snowflakes, ice scratches,
   sweep polish marks (the brush trail).
6. **Game state & match controller** — state machine (ready / aiming /
   sliding / AI turn / settled / result card), `startLevel`, hammer
   calculation (`getHammerTeam`: who throws the last stone), the two demo
   positions (`enterDemoMode` / `enterDemoCleanMode`, which place the four
   demo stones and the preset curved sweep trail), `launchStone`, AI turns,
   physics-event handling (knockouts, sinkings, pickups, goose flights),
   end settlement, sudden death, share-text copy.
7. **Input** — pointer/mouse/touch unified: drag-to-charge aiming, hold to
   sweep, double-tap to brake, spin selector, canvas buttons; canvas
   resizing with device-pixel-ratio scaling.
8. **Update loop** — fixed-step physics substeps, AI throw animation,
   goose patrol, timers, slow-motion on collisions.
9. **Hand-drawn sticker Canvas renderer** (no emoji, no images): rink and
   house (plus the clean-demo perspective rink), field objects （雪堆 snow
   drift, 冰窟窿 ice hole, 冰滑梯 ice slide, 冻梨 frozen pear, 冰糖葫芦
   tanghulu, 大鹅 goose), stones with closest/scoring highlights, brooms,
   aiming overlay, opponent avatar, first-screen overlay, HUD (level, turn,
   红/黄 scoreboard with remaining-stone dots and lead banner, stones
   thrown/remaining, hammer badge, sweep-energy bar, spin and guide
   controls; enlarged clean-demo HUD variant), settlement panel and result
   card.
10. **Bootstrap** — resize, start at the highest unlocked level, honour
    `?demo=clean` / `?demo=1`, then the `requestAnimationFrame` main loop.

`main.ts` and `vendor/makefun-game.ts` are the make.fun kit's hand-in
program and dossier library, copied unchanged.

## License

MIT, see `LICENSE`.
