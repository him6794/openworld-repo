# openworld-repo — Ashfall Frontier

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/him6794/openworld-repo/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/him6794/openworld-repo/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Ashfall Frontier is a seeded 6000×6000 open-world canvas game. Cross the world on foot (with stamina and running) or by hand cart (fast on roads, slow off them). Three relics are hidden in forest, water, rock and desert; recover all three, return them to the Beacon Tower, then survive the hound pack for 20 seconds to win. Shrines and landmarks heal, hounds hunt you down, and a minimap tracks landmarks and rumoured relic sightings. The world is generated from a seed, so every run is the same map for the same seed.

## Play it

```sh
node serve.ts
# open http://localhost:8080
```

## Hand it in (what main.ts does)

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

This copies `game/` and `screenshots/` to `/tmp/out` and writes `/tmp/out/dossier.json` with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
