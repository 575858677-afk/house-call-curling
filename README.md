[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/575858677-afk/house-call-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/575858677-afk/house-call-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-curling-game-20261228-2125)'s "Make the best curling game" bounty.

# House Call — Curling

A complete, playable curling game in a single self-contained HTML file.
No dependencies, no build step, no network calls — open
[`game/index.html`](game/index.html) in any modern browser (desktop or
mobile) and play, fully offline.

![Sweeping a stone toward the house](screenshots/02-sweeping.jpg)

## How to play

- **Aim** — move the pointer / finger across the ice; a dotted line previews
  the stone's path, including curl. Arrow keys nudge the aim.
- **Curl** — pick Curl L / Straight / Curl R (keys `Q` / `W` / `E`) before
  delivering. Spin bends the stone late in its slide, as on real ice.
- **Power** — press and hold on the ice (or hold `Space`) to charge the
  power meter, release to deliver. The pale band on the meter is the weight
  that reaches the house. A quick tap cancels.
- **Sweep** — while your stone slides, hold the **Hold to Sweep** button,
  tap-and-hold the ice, or hold `S`. Sweeping cuts friction (the stone
  carries farther) and straightens the curl. Sweeping power is limited per
  stone, so spend it where it matters.
- **Match** — 4 ends, 4 stones each per end, alternating deliveries.
  Closest stone to the button scores; every stone of yours that beats the
  rival's best stone adds a point. Tied after 4 ends goes to an extra end.
  A delivered stone that stops short of the hog line untouched is removed.
- **Modes** — play against the rival AI (it draws, guards, and attempts
  takeouts, sharpening each end) or switch to local 2-player pass-and-play.
  Sound (slide noise, stone clicks) can be toggled; Restart resets the match.

## Screenshots

| Aim | Sweep | House | Result |
| --- | --- | --- | --- |
| ![Aiming the opening stone](screenshots/01-aim.jpg) | ![Sweeping mid-slide](screenshots/02-sweeping.jpg) | ![Stones crowded in the house](screenshots/03-house.jpg) | ![Match result banner](screenshots/04-result.jpg) |

## How to run

Open `game/index.html` directly in a browser — that's it. It also works
from any static file host. No server, install, or network access required.

## Technical notes

- **Rendering**: HTML5 Canvas at a 520×780 logical resolution, scaled with
  devicePixelRatio (capped at 2×) for crisp HiDPI output. All artwork is
  procedural — pebbled ice, scratches, sheen, granite-speckled stones with
  coloured handles, animated broom and ice spray. No image assets.
- **Physics** (3 substeps per frame):
  - Constant ice friction deceleration (96 px/s²); sweeping multiplies
    friction by 0.42.
  - Curl is a lateral acceleration from spin, growing as the stone slows.
  - Stone–stone collisions are equal-mass, near-elastic (restitution 0.94)
    with positional de-overlap, so takeouts and raises behave naturally.
  - Stones leaving the sheet are out of play; the hog-line rule is enforced.
- **AI**: evaluates the house each turn — draws to the button with
  skill-scaled error, guards its own shot stone, or attempts a takeout when
  losing the house; sweeps its own stones when they look light.
- **Input**: unified Pointer Events for mouse and touch; keyboard supported.
- **Audio**: tiny WebAudio synth (filtered noise for sliding, short
  triangle blips for stone contact), created only after first interaction.

## Self-test hooks

- `game/index.html?demo=1` — seeds an end in progress and auto-delivers a
  stone (used for screenshots).
- `game/index.html?test=1` — runs a synchronous logic test (delivery weight
  lands on the button, collision moves the target stone, scoring counts
  correctly, hog-line removal) and writes JSON into `#testResult`;
  `document.body.dataset.testPass` is `"1"` on success.
- `window.__CURLING__` exposes state and core functions for inspection.

## License

[MIT](LICENSE)
