# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Loomis** is a local-first voice lifelogger (Python, pre-1.0). It auto-backs-up
recordings from any **source** (USB recorder, watched phone-sync folder),
transcribes them with speaker labels, identifies speakers across recordings
(and suggests their names from the conversation), and uses an LLM to produce a
daily **diary** plus standalone **meeting** records.

> **Current state: M1–M4 implemented** (safe ingest → local intelligence → web UI
> → universal ingest + named speakers); M5 (Release 1.0: cloud sync, packaging)
> is next. The docs below are the contract — read them before changing behavior.
> Sequencing: [docs/08-roadmap-and-milestones.md](docs/08-roadmap-and-milestones.md).

## Read these first (the design is the spec)

Docs use stable numbered ids (`LM-NN`); start at the
[docs index](docs/README.md). Feature specs are in [docs/features/](docs/features/).

- [docs/01-vision-and-scope.md](docs/01-vision-and-scope.md) — goals, non-goals, principles.
- [docs/03-requirements-specification.md](docs/03-requirements-specification.md) — functional reqs with
  stable IDs (`FR-x.y`); reference these IDs in code/tests/PRs.
- [docs/04-system-architecture.md](docs/04-system-architecture.md) — components, the processing
  pipeline, concurrency/durability, the data-integrity "safety spine."
- [docs/05-data-model-and-storage.md](docs/05-data-model-and-storage.md) — SQLite schema, the on-device
  `device.json` contract, on-disk layout.
- [docs/11-api-specification.md](docs/11-api-specification.md) — REST/WebSocket contract between
  `backend/` and `web/`.
- [docs/features/](docs/features/) — per-capability specs (01 backup … 06 cloud sync).
- [docs/adr/](docs/adr/README.md) — **why** each technology was chosen (and alternatives).
  Don't reverse an accepted ADR silently; supersede it with a new one.

## Non-negotiable invariants

These come straight from the design; violating them is a bug regardless of tests:

1. **Local-first.** Default config makes **no** network calls. Cloud sync and
   cloud LLM are opt-in and must be surfaced in the UI (FR-7.8). See
   [docs/09-security-and-privacy-model.md](docs/09-security-and-privacy-model.md).
2. **Never lose source audio.** Deleting a file from the device happens **only
   after** a SHA-256-verified backup (and validated transcode, if enabled). This
   ordering is the integrity spine in
   [04 §8](docs/04-system-architecture.md#8-data-integrity-the-safety-spine).
3. **Pipeline is idempotent & resumable.** Heavy work is durable SQLite job
   steps; a crash/disconnect must never corrupt the library or DB.
4. **Pluggable backends.** STT, LLM, and cloud sit behind interfaces; never
   hardwire a vendor into the pipeline.

## Repository layout

Monorepo, backend/frontend split ([04 §12](docs/04-system-architecture.md#12-repository-layout)):

- **`backend/`** — Python, packaged by architecture role under `src/loomis/`:
  `core/` (config, db, models, repository), `ingest/` (sources + safety spine),
  `pipeline/` (job runner + steps), `api/` (FastAPI REST/WebSocket), plus
  top-level `cli.py` / `daemon.py` / `launcher.py`. Owns `pyproject.toml`
  (uv/ruff/mypy/pytest). Only writer to SQLite + library.
- **`web/`** — **Vue 3 + Vuetify** SPA (Vite, Pinia). Pure client; talks to the
  backend only over the API. Owns `package.json`.
- **`docs/`** — design docs (this folder's parent).

## Architecture in one paragraph

A **backend** (Python, `backend/`) runs a headless **daemon** (device watcher +
durable job runner + scheduler) and a **FastAPI** REST/WebSocket server, both over
**SQLite + the file library**; a **Vue + Vuetify SPA** (`web/`) is a thin client
that talks to the backend only over the API. Per recording, the pipeline runs
`import → transcode? → stt → diarize → speaker_id → classify →
{diary_aggregate | meeting_extract} → link`.

## Tech stack & key decisions

| Concern | Choice | ADR |
|---------|--------|-----|
| Backend tooling | Python 3.12+, uv, ruff, mypy(strict), pytest, pydantic | [0010](docs/adr/0010-python-tooling.md) |
| Frontend + API | Vue 3 + Vuetify SPA over FastAPI REST/WS | [0003](docs/adr/0003-frontend-vue-spa.md) |
| STT | WhisperX (Mandarin+multilingual, word timestamps) | [0002](docs/adr/0002-stt-engine-whisperx.md) |
| Diarization / voiceprints | pyannote 3.1 (via WhisperX) | [0007](docs/adr/0007-speaker-diarization-pyannote.md) |
| LLM | Ollama default, pluggable cloud (opt-in) | [0005](docs/adr/0005-llm-provider-abstraction.md) |
| Database | SQLite (WAL) + filesystem for bulk content | [0006](docs/adr/0006-database-sqlite.md) |
| Audio compression | Opus via ffmpeg (default-on, 32k) | [0008](docs/adr/0008-audio-compression-opus.md), [0013](docs/adr/0013-transcode-by-default.md) |
| Cloud sync | rclone wrapper (opt-in) | [0004](docs/adr/0004-cloud-backup-rclone.md) |
| USB detection | psutil poll + native events (WMI/pyudev) | [0011](docs/adr/0011-usb-device-detection.md) |

## Commands

**One-click dev** — the backend launches both services ([launcher.py](backend/src/loomis/launcher.py)):

```bash
cd web && pnpm install      # one-time: install frontend deps
cd backend
uv sync                     # create venv + install from lockfile
uv run loomis               # = `loomis up`: backend + Vite, one terminal, Ctrl-C stops both
uv run loomis up --prod     # build the SPA and serve it from the backend (no Vite)
uv run loomis check         # report prerequisite tools
```

`loomis up` spawns uvicorn + the Vite dev server, multiplexes their logs, health-waits,
opens a browser, and on shutdown tears down only its own children (never Ollama etc.).

**Backend** (`backend/`, uv-based — [ADR-0010](docs/adr/0010-python-tooling.md)):

```bash
cd backend
uv run loomis serve                 # run only the FastAPI API at http://127.0.0.1:8080
uv run loomis backup E:\            # import audio from a recorder (M1 safety-spine)
uv run loomis backup --watch        # poll for recorders, import on connect
uv run loomis worker --once         # drain the pipeline queue once (transcode/stt), then exit
uv run loomis worker                # run the job runner continuously (M1)
uv run ruff format . && uv run ruff check . && uv run mypy .
uv run pytest                       # all tests
uv run pytest path::test_name       # a single test
```

**Frontend** (`web/`, Node + Vite) — `loomis up` runs this for you; use directly when needed:

```bash
cd web
pnpm install            # or npm install
pnpm dev                # Vite dev server (port 3000), proxies /api to the backend
pnpm build              # build static SPA into web/dist (backend serves it in --prod)
pnpm lint
```

External tools expected on `PATH`: **ffmpeg** (transcode), **rclone** (cloud
sync), a running **Ollama** (LLM), and **Node** (frontend build).

Backend tool/lint/test settings live in `backend/pyproject.toml`; user runtime
config is described in [docs/06-configuration.md](docs/06-configuration.md) with a
template at [config.example.toml](config.example.toml). API contract:
[docs/11-api-specification.md](docs/11-api-specification.md).

## Conventions

- Reference requirement IDs (`FR-x.y`) in commits/PRs/tests.
- Validate all external input (config, `device.json`) with pydantic.
- Significant design changes → add/supersede an [ADR](docs/adr/README.md).
- Conventional Commits for messages.
