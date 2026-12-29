# Neighborhood Festivals & Traditions Chronicler · ARA 6088

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6088/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6088/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Neighborhood Festivals & Traditions Chronicler logo">

**Diary of festivals and quermesses attended.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of festivals and quermesses attended. The demo is offline and deterministic: same input, same output, every time.

- Record who cooked, who played and what changed: people are the tradition, not just the date.
- Ask before photographing people, and credit the community that keeps each feast alive.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60880> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Festivals to record in the diary** = `40.0`
- **Already recorded** = `10.0`
- **Recorded per month** = `3.0`
- **Months of diary** = `8.0`

Outputs:

- **Still to record**: `30.0`
- **Needed per month**: `3.75`
- **Projected recorded**: `34.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara6088 demo
Neighborhood Festivals & Traditions Chronicler
{"agent": "ara6088", "name": "Neighborhood Festivals & Traditions Chronicler", "inputs": [40.0, 10.0, 3.0, 8.0], "result": [30.0, 3.75, 34.0, 25.0]}
$ ./bin/ara6088 calculate 40.0 10.0 3.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6088","port":60880}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Respect heritage sites, local rules and permits; in a crowd or any emergency, follow local authorities and call the emergency services. Ask before photographing people, and credit the community that keeps each feast alive.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
