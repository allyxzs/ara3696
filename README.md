# Place Memory & Travel Journals Scale & Distance Calculator · ARA 3696

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Converts map measurements for journal places: real distance and area from the scale you type in.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Converts map measurements for journal places: real distance and area from the scale you type in. The demo is offline and deterministic: same input, same output, every time.

- Scale is a ratio: 1:50000 means 1 cm on paper is 500 m on the ground.
- Area scales with the square: double the denominator, quadruple the real area per cm2.
- Measure along the route with string or a curvimeter; straight ruler cuts corners.
- Printed maps can shrink or stretch: check the printed scale bar before measuring.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:36960> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Map distance (cm)** = `8.0`
- **Scale denominator (1:x, enter x)** = `50000.0`
- **Map area (cm2)** = `40.0`
- **Sheets** = `1.0`

Outputs:

- **Real distance (km)**: `4.0`
- **Meters per map cm**: `500.0`
- **Real area (km2)**: `10.0`
- **Total area, all sheets (km2)**: `10.0`

```console
$ ./bin/ara3696 demo
Place Memory & Travel Journals Scale & Distance Calculator
{"agent": "ara3696", "name": "Place Memory & Travel Journals Scale & Distance Calculator", "inputs": [8.0, 50000.0, 40.0, 1.0], "result": [4.0, 500.0, 10.0, 10.0]}
$ ./bin/ara3696 calculate 8.0 50000.0 40.0 1.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3696","port":36960}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not navigation: this agent has no external map, no GPS and no live data - every distance, scale, offset and declination is a number you type from your own map or plan. Route, bearing and effort math is exact for the stated model (flat local offsets, Naismith-style effort), but real terrain, weather, closures and your condition decide the day. Always carry a real map and compass and check official sources before going.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
