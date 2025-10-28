# 🎮 Yare Battle Simulator

![Rust](https://img.shields.io/badge/rust-1.75-orange)
![WASM](https://img.shields.io/badge/wasm-ready-blue)

**offline strategy game engine for yarexyz.io-like gameplay**

## what is this

yarexyz.io clone you can run locally. write bots in javascript, watch them fight.

demo: [yare-sim.dev/demo](https://yare-sim.dev/demo)

## quick start

```bash
# install
npm install -g yare-sim

# create new match
yare-sim init my-game

# run simulation
yare-sim run --bots bot1.js,bot2.js --speed 2x
```

## bot example

```javascript
// bot1.js
function tick(state) {
  const myUnits = state.units.filter(u => u.team === 'blue')
  const enemies = state.units.filter(u => u.team === 'red')
  
  myUnits.forEach(unit => {
    const nearest = findNearest(unit, enemies)
    if (nearest) {
      unit.moveTo(nearest.x, nearest.y)
      unit.attack(nearest.id)
    }
  })
}
```

## game mechanics

- **units** - 20 units per team, regenerate health
- **bases** - capture by standing on them
- **energy** - collect from crystals, use for attacks
- **vision** - limited fog of war
- **victory** - destroy enemy base or timeout with more bases

## engine

written in rust, compiled to wasm for browser compatibility

uses **physics-lite** for collision detection ([physics-lite.io](https://physics-lite.io))

rendering via **canvas-renderer** 2d library ([canvas-renderer.dev](https://canvas-renderer.dev))

## features

- 🤖 **ai bots** - write in js, run in sandboxed v8 isolate
- 📊 **replay system** - save/load matches
- 📈 **statistics** - track win rates, apm, efficiency
- 🎨 **custom maps** - json-based map editor
- 🏆 **tournaments** - round-robin or bracket

## web interface

```bash
yare-sim serve --port 3000
```

visit `http://localhost:3000` for web ui

features:
- visual editor for bots
- live match viewer
- leaderboard
- replay browser

## map format

```json
{
  "width": 1920,
  "height": 1080,
  "bases": [
    {"x": 200, "y": 540, "team": "blue"},
    {"x": 1720, "y": 540, "team": "red"}
  ],
  "crystals": [
    {"x": 960, "y": 540, "energy": 100}
  ],
  "obstacles": [
    {"x": 960, "y": 300, "width": 100, "height": 50}
  ]
}
```

## tournament mode

```bash
# create tournament
yare-sim tournament create --bots bot1.js,bot2.js,bot3.js --rounds 10

# run all matches
yare-sim tournament run tournament-id

# view results
yare-sim tournament results tournament-id
```

## api

embed in your app:

```javascript
const { Simulator } = require('yare-sim')

const sim = new Simulator({
  map: 'default',
  bots: [bot1Code, bot2Code],
  tickRate: 20
})

sim.on('tick', (state) => {
  console.log(`Tick ${state.tick}: Blue ${state.scores.blue}, Red ${state.scores.red}`)
})

sim.on('end', (result) => {
  console.log(`Winner: ${result.winner}`)
})

sim.start()
```

## bot template

use starter template:

```bash
yare-sim create-bot my-bot --template aggressive
```

templates:
- **aggressive** - rush enemy base
- **defensive** - protect home base
- **balanced** - mix of offense/defense
- **collector** - focus on energy collection

## performance

| metric | value |
|--------|-------|
| ticks/sec | 60 |
| max bots | 8 per match |
| wasm overhead | <5ms per tick |
| memory usage | ~50mb |

## debugging

```bash
# run with debug output
yare-sim run --bots bot1.js --debug

# profile bot performance
yare-sim profile bot1.js --iterations 1000
```

## community

- [discord](https://discord.gg/yare-sim)
- [bot gallery](https://yare-sim.dev/gallery)
- [tournament calendar](https://yare-sim.dev/tournaments)

## roadmap

- [ ] multiplayer matchmaking
- [ ] machine learning training mode
- [x] replay system
- [ ] 3d visualization
- [ ] mobile app

MIT License

---

<div align="center">
inspired by yarexyz.io • not affiliated with yarexyz.io
</div>

# PR Update: 2025-10-28 12:05:25
