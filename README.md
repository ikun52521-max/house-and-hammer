# house-and-hammer

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/ikun52521-max/house-and-hammer/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/ikun52521-max/house-and-hammer/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

House & Hammer is a complete curling game that plays offline in a
desktop browser from its own static files, entered on make.fun.
You (amber) face the House AI (teal) over 3 ends, 4 stones each,
hammer throws last and passes to the team that did not score.
Aim with the mouse along a live predicted curl line, set the turn
with Q/E, hold to charge the weight on a draw-to-take-out meter,
release to deliver, then sweep with SPACE and a scrubbing mouse:
sweeping cuts friction, straightens the line and leaves a brush
trail on the ice. Stones curl harder as they slow, collide with
elastic take-out physics, and only the team holding shot stone
counts, exactly as on a real sheet. The AI reads the house and
chooses draws, guards and take-outs. Sound is synthesized with
WebAudio; there are no assets and no network requests.

## Play it

Open `game/index.html` in desktop Chrome, or serve the folder:

```sh
python3 -m http.server -d game 8080
```

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=hyfder3x&utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
