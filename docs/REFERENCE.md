# DecisionnX reference

Configuration, API and troubleshooting. For an introduction and setup, see the [README](../README.md).

## API Reference

The backend runs on port `8001`. Both evaluation endpoints accept `multipart/form-data`:

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| `idea` | string | required | up to 4,000 characters |
| `context` | string | `""` | up to 12,000 characters |
| `num_personas` | int | `5` | 1–30 |
| `files` | file[] | none | up to 8 files: PDF, DOCX, XLSX, CSV, TXT |

### `GET /api/health`

Returns `status`, the configured `providers`, `max_panel_size` and failure `counters`.

### `POST /api/evaluate`

Blocking. It returns the full evaluation as one JSON object.

```bash
curl -X POST http://127.0.0.1:8001/api/evaluate \
  -F "idea=A subscription app that matches home cooks with office workers for lunch" \
  -F "num_personas=5"
```

### `POST /api/evaluate/stream`

Streams the evaluation as NDJSON (`application/x-ndjson`), one event per line. The frontend uses this endpoint.

| Event `type` | When |
| --- | --- |
| `attachments` | uploaded files were parsed (sent again after condensation) |
| `stage` | `reading` → `assembling` → `synthesizing` |
| `panel` | the Panel Architect has chosen the experts |
| `persona` | one expert has finished (arrives as each one completes) |
| `done` | final result, including the boardroom synthesis |
| `error` | the run failed; `message` includes the request id |

Every response carries an `X-Request-ID` header that matches the server log lines. If `DECISIONX_API_TOKEN` is set, send it as an `X-DecisionnX-Token` header. **The web frontend does not send this header**, so setting the token blocks evaluations from the browser. Use it only when you call the API directly.

## Models and providers

All three providers use OpenAI-compatible endpoints through the `openai` Python SDK. Each stage of the pipeline uses its own model:

| Stage | Provider | Model |
| --- | --- | --- |
| Panel Architect (classification + panel design) | Groq | `llama-3.3-70b-versatile` |
| Expert personas | Groq | `llama-3.1-8b-instant` |
| Document condensation | Groq | `llama-3.1-8b-instant` |
| Boardroom synthesis | Groq → NVIDIA → OpenRouter | `llama-3.3-70b-versatile` → `meta/llama-3.3-70b-instruct` → `nvidia/nemotron-3-ultra-550b-a55b:free` |

So **Groq is required**. NVIDIA and OpenRouter only take over synthesis when Groq fails or times out:

```text
Synthesis request
   │
   ▼
Groq (25 s) ──fail──► NVIDIA (25 s) ──fail──► OpenRouter (35 s)
```

Synthesis has a hard deadline of 55 seconds in total, and a provider without keys is skipped. Within a provider, requests rotate across all keys in its key file, and a key that returns 401/403 is disabled for the rest of the process. Model names are defined in `backend/agents/llm_client.py` and `backend/agents/synthesizer.py`.

## Configuration

The backend reads `DECISIONX_*` variables from the environment, or from `backend/.env` (a real environment variable wins). Provider keys are **not** read from `.env`; they live in the key files above. See `backend/.env.example` for the annotated list.

| Variable | Default | Meaning |
| --- | --- | --- |
| `DECISIONX_HOST` | `127.0.0.1` | Bind address (`python main.py`, `start_dev.*`) |
| `DECISIONX_PORT` | `8001` | Port for `python main.py` |
| `DECISIONX_ALLOWED_ORIGINS` | `http://localhost:3000,http://127.0.0.1:3000` | `/api/evaluate*` returns 403 when an `Origin` header is present and not listed |
| `DECISIONX_API_TOKEN` | unset | If set, `/api/evaluate*` requires header `X-DecisionnX-Token` (401 otherwise). The web UI doesn't send it, so this is for direct API use only |
| `DECISIONX_MAX_CONCURRENT_AGENTS` | `12` | Persona LLM calls in flight across all evaluations |
| `DECISIONX_RUN_TIMEOUT` | `120` | Seconds per evaluation; slow experts are reported as timed out |
| `DECISIONX_CONTEXT_BUDGET_CHARS` | `6000` | Characters each expert sees (synthesizer ½, architect ¼). Typed context is never cut for experts or synthesis; documents share the rest (at least ¼ of the budget), split fairly per file |
| `DECISIONX_CONDENSE` | `true` | Condense documents that do not fit their share with one shared LLM pass per run, instead of cutting them off |
| `DECISIONX_PARSE_TIMEOUT` | `20` | Seconds per uploaded file |
| `DECISIONX_PARSER_ISOLATION` | `subprocess` | `subprocess` (killable, memory-capped) or `thread` |
| `DECISIONX_PARSE_MEMORY_MB` | `1024` | Memory cap for the parse worker (POSIX) |
| `DECISIONX_LOG_LEVEL` | `INFO` | Logging level |

Request limits: idea ≤ 4,000 characters, typed context ≤ 12,000, `num_personas` 1–30, ≤ 8 files of ≤ 10 MB each and 40 MB in total. Uploads accept PDF, DOCX, XLSX, CSV and plain text; legacy `.xls`/`.doc` are rejected with a message. Uploaded text is passed to the experts inside delimiters marked as untrusted reference material, and each attachment in the result reports `included`, `truncated`, `condensed`, `coverage`, `chars_extracted` and `chars_included`.

**Long documents.** When a document does not fit its share of the budget, the run starts with an optional `reading` stage: one condensation pass, shared by every expert, turns it into a dense digest of facts, numbers, claims, risks and constraints. Documents over 12,000 characters are condensed in chunks concurrently; beyond 8 chunks, evenly spaced sections are sampled and the digest says so (`coverage` is the fraction actually read; with condensation on, up to 400,000 characters are extracted per file). The pass uses at most a quarter of the remaining run time (≤ 25 s); a document whose condensation fails or runs out of time is cut at its share as before (`condensed: false`, `truncated: true`). The stream then re-sends the `attachments` event so the UI shows the condensed state. Typed context is only condensed for the Panel Architect, and only when the architect is going to run.

If you bind beyond loopback (`DECISIONX_HOST=0.0.0.0`), anyone who can reach the port can spend your LLM quota. `DECISIONX_API_TOKEN` protects the API, but the web frontend can't send the token yet, so the browser UI stops working while it's set. To use the UI from other machines, keep the backend on loopback and put it behind a reverse proxy or VPN that handles access instead.

`GET /api/health` reports configured providers and process-local failure counters (rejected requests, persona failures/timeouts, LLM failure reasons, upload errors). Every evaluation gets a request id, returned as `X-Request-ID` and attached to its log lines; API keys are never logged, only their index in the key file.

## Backend tests

```bash
cd backend
pip install -r requirements-dev.txt
python -m pytest            # LLM calls are stubbed; no network
DECISIONX_LIVE_TESTS=1 python -m pytest tests/integration   # real provider call
```

## Omarchy / Hyprland launcher

`start_omarchy.sh` wraps `start_dev.sh` for desktop use: it starts both servers in the background, waits until they answer, and opens the UI as a web-app window (`omarchy-launch-webapp`, falling back to `xdg-open`). Errors show as desktop notifications.

```bash
./start_omarchy.sh install   # adds `decisionx` to ~/.local/bin and a "DecisionnX" app-launcher entry
decisionx                    # start if needed, then open the window
decisionx stop | restart | status | logs
decisionx uninstall
```

Server output goes to `~/.local/state/decisionx/server.log`. Right-click the launcher entry for Stop and Restart.

## Troubleshooting

### Backend does not start

Check that Python is installed and available in your PATH.

```bash
python --version
```

You can also verify the backend dependencies are installed.

### Frontend does not start

Verify Node.js and npm are installed.

```bash
node --version
npm --version
```

Then reinstall dependencies if necessary.

### No AI response

`backend/groqapi` must contain at least one valid Groq key. The experts and the Panel Architect only run on Groq, and the other providers are used only for synthesis. The file should contain only the key, one per line.

Check that the backend can see your keys:

```bash
curl http://127.0.0.1:8001/api/health
```

If `providers` is empty or doesn't include `groq`, the key file is empty or in the wrong place. If a key was rejected, the `counters` show LLM failure reasons, and the backend log names the key by its line index (never the key itself). Restart the backend after you edit a key file, because keys are read once at startup.

### Port already in use

The development scripts check ports `3000` and `8001` before starting. If either is taken, they print which process holds it and exit rather than killing it — stop that process (often a previous dev server) and run the script again.

The scripts also reinstall backend requirements automatically whenever `backend/requirements.txt` changes.

## Roadmap

Ideas for later, in no particular order:

- User authentication
- Cloud-based evaluation history
- Side-by-side idea comparison
- Custom persona editor
- More LLM providers
- Advanced scoring frameworks
- Team collaboration
- Evaluation benchmarking
- Custom industry-specific panels
- Persistent project workspaces
- Human reviewer scoring
- Automated follow-up evaluations
- Cost and token tracking
- More advanced analytics
