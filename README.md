# Lantern Coast Dawn Patrol

[![make.fun competition](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/c/best-flight-game-20261219-1200)
[![make.fun rank](https://make.fun/badge/best-flight-game-20261219-1200/ningchangrun-arch/makefun-flight-game-20261219/rank.svg)](https://make.fun/c/best-flight-game-20261219-1200)
[![make.fun reward](https://make.fun/badge/best-flight-game-20261219-1200/ningchangrun-arch/makefun-flight-game-20261219/reward.svg)](https://make.fun/c/best-flight-game-20261219-1200)

![Lantern Coast Dawn Patrol — chase view at dawn, ring 5 ahead](screenshots/1-play.jpg)

First light over the coast. You are flying a little cream-and-red propeller
plane on the dawn patrol: thread **nine glowing lantern rings** strung along
the shoreline — past the striped lighthouse, the moored boats and a village
whose windows are just lighting up — then slow down, line up with the coast
strip and land her gently before the fuel runs out.

## How to play

Open `game/index.html` in a desktop browser (or serve the folder with
`node serve.ts` and visit the local address it prints). No build step, no
network, no external assets — the whole game is one self-contained file.

- Fly through each gold ring in order. Clean passes through the middle score
  more; a missed ring costs points but never ends the flight.
- Watch altitude, speed and heading on the lit HUD, the compass tape, the
  ring tracker, throttle and fuel gauges.
- After the last ring, follow the marker to the runway. Touch down on the
  strip **under 104 kt** with a gentle descent to win. Too fast, too steep,
  the sea or the hillside all end the patrol early.
- Overshoot the strip at altitude and you get a go-around: another runway
  waits further up the coast.
- Your grade (S "Lantern Keeper" down to C "Home Safe") blends rings hit,
  fuel remaining and flight time.

## Controls

| Input | Action |
| --- | --- |
| `←` `→` or `A` / `D` | roll (bank left / right) |
| `↑` `↓` or `W` / `S` | pitch (climb / descend) |
| Mouse move | gentle steering alternative |
| `Shift` / `Ctrl` (or `+` / `−`) | throttle up / down |
| `Space` | boost (burns extra fuel) |
| `C` | toggle cockpit view (working gauges, attitude indicator, yoke) |
| `P` or `Esc` | pause |
| `M` | mute |
| `R` | restart |
| `Enter` / click | take off / fly again |

Slow right down and she will stall: the nose drops until you add throttle
and let the speed build again. Engine hum, ring chimes and landing/crash
sounds are synthesized with WebAudio and start on your first input.

## What's inside

- `game/index.html` — the entire game: pseudo-3D canvas rendering of a dawn
  coastline (sea with sun glitter, beach, patchwork fields, hedgerows, a
  coast road with lamps, lighthouse with sweeping beam, village, boats,
  mountains, birds), a detailed banking aeroplane sprite, cockpit view,
  HUD instruments, title / pause / win / crash screens, and deterministic
  screenshot states via `?shot=play|title|cockpit|win`.
- `screenshots/` — four real renders of the game (cover chase view, title,
  cockpit final approach, landed win screen); `shots.json` lists the query
  behind each one.
- `main.ts` / `serve.ts` / `vendor/` — the make.fun game kit entry point:
  copies `game/` and `screenshots/` to the output directory and writes the
  dossier the judge reads.

## License

MIT — see `LICENSE`. All artwork, names and code in the game are original.
