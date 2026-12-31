# Cortex

Cortex is an unfinished "second brain" prototype. It has a FastAPI service that extracts a knowledge graph from text with Gemini, plus a React and Tauri desktop client scaffold.

## Status

This repository is archived and unfinished. The API and the desktop client are not connected, and there is no storage or retrieval flow yet.

## What works

- `GET /health` returns `{"status": "ok"}` once the app can start (it needs `GEMINI_API_KEY` set).
- `POST /extract` takes `{"text": "..."}` and asks Gemini 2.5 Flash, via Instructor, for nodes and typed edges matching the `KnowledgeGraph` schema.
- Two edge filters run on the result: edges below a confidence score of 0.85 are dropped, and edges pointing to missing node IDs are dropped. Verified with a mocked model response.
- `python mock_gen.py` writes a small example graph to `mock_kg.json`.
- In `cortex-client/`, `npm ci` and `npm run build` succeed, and `npm run dev` starts Vite on port 1420 with the default template app.

## What does not work

- With no `GEMINI_API_KEY` set, `cortex-ai/main.py` creates the Gemini client during import, so the API fails to start.
- Without a valid Gemini API key, `POST /extract` returns HTTP 500.
- There are no automated tests.
- `cortex-client/src/App.tsx` is still the default Tauri "Greet" demo. It never calls `/extract` and has no graph view.
- `cortex-client/src-tauri/src/lib.rs` only defines the template `greet` command.
- `pouchdb` is listed in `package.json` but is not used.
- There is no database, persistence, or question-answering flow.
- The Tauri desktop build was not tested here because Rust and `cargo` are not installed. The Dockerfile was not built because Docker is not available.

## How to run

```sh
git clone https://github.com/Anshieee/cortex.git
cd cortex
```

Backend (Python 3.12, and a Gemini API key):

```sh
cd cortex-ai
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
export GEMINI_API_KEY=<your key>
.venv/bin/uvicorn api:app --port 8000
curl http://127.0.0.1:8000/health
curl -X POST http://127.0.0.1:8000/extract -H 'Content-Type: application/json' \
  -d '{"text": "I have a Python test about FastAPI next Friday."}'
```

`/extract` has not been tested with a real key. With a wrong key it returns HTTP 500.

Desktop client (Node.js), from the repository root:

```sh
cd cortex-client
npm ci
npm run dev
```

This shows the stock Tauri template. The desktop build (`npm run tauri build`) and
`cortex-ai/Dockerfile` are untested. `cortex-ai/mock_kg.json` and `cortex-ai/schemas.py` show the
intended data shape without running anything.

## Unmerged work

The `bro` branch (a chat input bar) and the `groot` branch hold work that was never merged into `main`.

## Repository map

- `cortex-ai/api.py`: FastAPI app with `/extract` and `/health`.
- `cortex-ai/main.py`: Gemini extraction call and the confidence and orphan-edge filters.
- `cortex-ai/schemas.py`: `Node`, `Edge`, `EdgeType`, and `KnowledgeGraph` models.
- `cortex-ai/mock_gen.py`, `cortex-ai/mock_kg.json`: example graph generator and sample output.
- `cortex-ai/list_models.py`: prints model names available to the Gemini client.
- `cortex-ai/requirements.txt`, `cortex-ai/Dockerfile`: pinned Python packages and container definition.
- `cortex-client/src/App.tsx`: template React UI.
- `cortex-client/src-tauri/src/lib.rs`, `cortex-client/src-tauri/tauri.conf.json`: Tauri Rust entry point and config.
- `cortex-client/README.md`: Tauri template notes.

## If you pick it up

1. Move the Gemini client setup out of import time in `cortex-ai/main.py`, then add tests for `/health`, `/extract`, and both edge filters using a mocked model.
2. Add storage for extracted graphs and a way to query them so the API can do more than one-shot extraction.
3. Replace the "Greet" demo in `cortex-client/src/App.tsx` with a text input and graph view that calls `/extract`.
4. Build and check the Tauri app once the Rust toolchain is available, and verify `cortex-ai/Dockerfile`.

## Licence

No licence file or notice is included in this repository.
