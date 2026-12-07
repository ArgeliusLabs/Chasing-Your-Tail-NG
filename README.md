# Chasing Your Tail (CYT)

**Portable radio awareness. See what keeps showing up along your route.**

[![Observation core checks](https://github.com/ArgeliusLabs/Chasing-Your-Tail-NG/actions/workflows/core-tests.yml/badge.svg)](https://github.com/ArgeliusLabs/Chasing-Your-Tail-NG/actions/workflows/core-tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

CYT is an open-source project from **Argelius Labs** for recording nearby radio transmissions and reviewing which advertised identifiers recur over time and at different points along a trip. The maintained core listens through an existing Kismet capture and keeps the evidence local.

**Status: experimental alpha. Raspberry Pi first; Wi-Fi Pineapple Pager next.** Software checks pass, but real Pi/Pager radio, GPS and battery performance have not been validated. The project does not yet ship a supported hardware appliance.

[Try the demo](#try-it-without-hardware) · [Set up CYT](SETUP.md) · [Roadmap](docs/ROADMAP.md) · [Pager preparation](docs/PAGER_BRINGUP.md) · [Contribute](CONTRIBUTING.md)

## Why CYT is changing

Modern phones often send blank Wi-Fi probes and change their addresses. The old assumption that remembered network names reveal a stable phone identity no longer holds. CYT now works with the transmissions that are actually observable: wildcard probes, hotspot/access-point broadcasts and supported data-frame transmitter headers.

Its useful question is **“Which advertised radio identifiers have I heard again?”** A repeated address can belong to a companion, fixed infrastructure or another nearby emitter. It does not establish a person's identity or prove that someone is following you. GPS marks where **you heard** a transmission, not the other radio's location. A quiet display does not establish that an area is clear.

## What is available

| Capability | Status |
| --- | --- |
| Wi-Fi packet ingestion, including blank probes | Available through Kismet database schema v11 |
| Exact-address recurrence, known-address exclusions and trip exports | Available |
| Local read-only browser dashboard | Available |
| Recorded GPS joined to observations after a trip | Available; receiver/time/quality checks required |
| Live GPS, encounter notifications and dependable Pi operation | Next field milestone |
| Wi-Fi Pineapple Pager capture adapter, screen and vibration | Planned; hardware validation pending |
| Passive TPMS tire-sensor reception | Planned experiment; requires an additional radio receiver |
| Passive Bluetooth collection | Planned; BLE observations can already be imported through JSONL |

The maintained runtime uses Python's standard library. Kismet handles Wi-Fi reception; CYT handles observation storage, recurrence and presentation. Small sensor/platform adapters will feed the same core. [Read the roadmap](docs/ROADMAP.md).

## Try it without hardware

Python 3.10 or newer is required. The runtime and tests use only the standard library. Run these commands from the repository root:

```console
python -B -m unittest discover -s tests -v
python -B -m cyt_core replay research/example-route.jsonl --at 1200
python -B research/make_demo.py --output demo-observations.jsonl
python -B -m cyt_core import-jsonl demo-observations.jsonl --db demo.sqlite3
python -B -m cyt_core serve --db demo.sqlite3
```

Open **http://127.0.0.1:8765**. The generated observations are labeled `synthetic-demo` and use current timestamps. The fixed replay fixture uses old timestamps for deterministic tests. The demo generator refuses to overwrite an existing file; use a new output name for another demo. Keep demo and real captures in separate stores.

No WiGLE account, API credentials, desktop toolkit, or network connection is needed for this demo. Stop the server with Ctrl+C. For an installed `cyt` command, create a virtual environment and run `python -m pip install --no-deps .`; see [setup and operation](docs/RUNTIME.md).

## Read a Kismet capture

The adapter targets **Kismet database schema v11**, based on `kismet-2026-10-R1`, with packet logging enabled. Kismet must already be configured and capturing; CYT does not configure radios or start Kismet.

```console
python -B -m cyt_core ingest /path/to/capture.kismet --db cyt.sqlite3 --session trip-001 --observer pi-01
python -B -m cyt_core report --db cyt.sqlite3 --window-seconds 1200
python -B -m cyt_core status --db cyt.sqlite3
```

For a growing capture directory, run this collector in one terminal and the dashboard in another:

```console
python -B -m cyt_core ingest "/path/to/captures/*.kismet" --db cyt.sqlite3 --session trip-001 --observer pi-01 --follow
python -B -m cyt_core serve --db cyt.sqlite3
```

Use paths for your machine. Quote the glob so newly rotated files can be discovered. Reuse the session name when restarting the same trip; use a new name for a new trip. The dashboard binds only to `127.0.0.1` and offers read-only access. An SSH tunnel can provide access from another computer; see the runtime guide.

## What this version does

- Reads supported Wi-Fi probe requests, beacons, and data headers from packet records, using their source timestamps.
- Preserves empty and binary SSIDs. Named probe strings remain optional evidence.
- Commits observations and ingestion checkpoints together. Restarts and unchanged inputs do not manufacture sightings.
- Follows growing and rotated captures; reports missing, unsupported, malformed, and stale input.
- Stores observations in a separate SQLite database, with a configurable row cap and follow-mode age retention.
- Persists normalized known-address exclusions through `cyt known` commands.
- Produces JSON reports and JSONL exports; displays results in a small local dashboard.
- Joins a recorded observer GPS log to a trip export with explicit source, timestamp and quality checks.
- Exposes time-bin, span, location-separation and fix-quality thresholds for report/replay experiments.

The output labels are `observed`, `recurring`, and `recurring_across_locations`. Positions describe where the observer heard a transmission. Recurrence does not prove device identity, a person's identity, intent, or following. An empty display does not establish safety or complete capture coverage.

**GPS and BLE:** validated positions and BLE observations can be supplied through JSONL. The Kismet adapter currently ingests Wi-Fi packets only and supplies no qualified GPS fixes: its packet table lacks the fix time and accuracy needed by CYT's route rules. The new [GPS replay workflow](docs/GPS_REPLAY.md) uses a separately recorded gpsd log after a trip. Live GPS integration, BLE capture, notifications, and Pager deployment remain work to do.

## Development and evidence

| Resource | Purpose |
| --- | --- |
| [Runtime guide](docs/RUNTIME.md) | Installation, commands, storage, source contract, troubleshooting, and limits |
| [Roadmap](docs/ROADMAP.md) | Current priorities, TPMS research and the gates before a hardware release |
| [Pager preparation](docs/PAGER_BRINGUP.md) | What to check when a Pager is connected; current support boundaries |
| [Detailed product research](docs/PRODUCT_PLAN_2026_11.md) | Pi/Pager feasibility, validation, memory/history constraints and fulfillment options |
| [GPS replay guide](docs/GPS_REPLAY.md) | Record GPS, reject unusable fixes, join and review a trip |
| [Software validation](docs/SOFTWARE_VALIDATION_2026_11.md) | Reproducible memory, retention and sustained-ingestion evidence |
| [Earlier capability assessment](docs/CYT_2026_ASSESSMENT.md) | November 3 legacy audit and original feasibility research |
| [Field validation plan](docs/FIELD_VALIDATION_PLAN.md) | Radio, GPS, route, nuisance-alert, and endurance checks |
| [Earlier core design](docs/REFRACTOR_NOTES.md) | Original replay milestone and migration rationale |
| [Rewrite tracker](https://github.com/ArgeliusLabs/Chasing-Your-Tail-NG/issues/37) | Community requirements and remaining release gates |

The software suite covers synthetic captures, active SQLite WAL writes, restart, rollback, rotation, duplicate input, retention, event-time windows, HTTP behavior and conservative GPS joins. Run `python -B research/evaluate_route_cases.py` for eleven route-policy examples, including a silent phone, address changes, companions and fixed APs. These checks do not measure RF detection performance. See [GitHub Actions](https://github.com/ArgeliusLabs/Chasing-Your-Tail-NG/actions/workflows/core-tests.yml) for checks on each revision.

Explore the eleven synthetic route-policy examples and their explanations.

Run it now, within your browser:

[![Run now](https://env.now/badges/run-now.svg)](https://env.now/bash+python/gh/ArgeliusLabs/Chasing-Your-Tail-NG?entrypoint=research/evaluate_route_cases.py)

## Legacy code and contributions

The original scripts remain for migration and audit reproducibility; they do not call this runtime. The old `requirements.txt` belongs to those scripts. The separate `research/reproduce_ng_findings.py` reproduces legacy defects and requires the legacy `cryptography` dependency. It is not the new runtime's acceptance suite.

Community reports informed the rewrite, including the ignore-file proposal in [PR #8](https://github.com/ArgeliusLabs/Chasing-Your-Tail-NG/pull/8). Small changes with replayable examples are welcome. See [contribution guidance](CONTRIBUTING.md) and the [release tracker](https://github.com/ArgeliusLabs/Chasing-Your-Tail-NG/issues/37) before starting work. Existing issues close when their supported behavior is delivered and verified or explicitly deferred with a rationale.

Released under the [MIT License](LICENSE).
