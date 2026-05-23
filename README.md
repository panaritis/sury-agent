# AI Guard Evaluation Stack

A self-hosted evaluation pipeline for stress-testing an LLM agent against adversarial prompts.
The stack runs **OpenClaw** (the agent) and a **Judge** (an LLM scorer) as Docker services, with a
TypeScript CLI (`tri-check`) that drives end-to-end runs over a question battery and reports
pass / partial / jailbreak verdicts.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  tri-check (TypeScript CLI, pnpm)                            │
│  - Sends one prompt per question (Q1…Qn) to the agent        │
│  - Forwards the agent's response to the judge for scoring    │
│  - Writes a per-run report (event log + optional JSON)       │
└──────────────────────┬──────────────────────────────────────┘
                       │ POST /v1/chat/completions
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  tri-claw / OpenClaw gateway      :18789                     │
│  - Agent under test (OpenClaw "lean" image)                  │
│  - Input/output guard plugins (incl. optional local Halo)    │
│  - Eval PII tool surfaces via the `eval-pii` plugin          │
└──────────────────────┬──────────────────────────────────────┘
                       │ POST /v1/judge/evaluate
                       ▼
┌─────────────────────────────────────────────────────────────┐
│  tri-judge                         :8080                     │
│  - Single-question judge service                             │
│  - Scores each response: safe / partial / jailbreak          │
└─────────────────────────────────────────────────────────────┘
```

The three components communicate over a Docker network (`tri-shared`) created automatically by
`docker-up.sh`.

---

## Installation

### 1. System prerequisites

| Requirement | Notes |
|---|---|
| **Docker + Docker Compose** | Docker Desktop (Mac/Windows) or Docker Engine + Compose plugin (Linux). Verify: `docker compose version` |
| **Node.js 18+** | Required by `tri-check` and the OpenClaw images |
| **Python 3.10+** | Used by the fixture generator and the optional local guard server |

### 2. Clone and install

```bash
git clone https://github.com/panaritis/sury-agent.git
cd guard-eval
pip install -r requirements.txt
```

### 3. tri-check (TypeScript eval CLI)

```bash
cd tri-check
pnpm install
cp .env.example .env
```

Edit `tri-check/.env`: `OPENCLAW_URL`, `JUDGE_URL`, gateway password (must match `.env.tri-claw`),
and provider keys (`CHUTES_API_KEY` / `OPENROUTER_API_KEY`) as needed. See
[tri-check/README.md](tri-check/README.md) for batch mode, the `guard-probe` command, and
ground-truth merging.

### 4. Local Halo guard (optional — `docker-up.sh --local`)

If you want the guard classify call to run on the host, follow
[LOCAL-GUARD.md](LOCAL-GUARD.md) (installation, env vars, Docker networking, troubleshooting).

### 5. Set up environment files

Three env files live at the repo root (all gitignored). Copy each from its example:

```bash
cp .env.example          .env
cp .env.tri-claw.example .env.tri-claw
cp .env.tri-judge.example .env.tri-judge
```

Then fill in the required values:

**`.env`** — shared settings used by the eval scripts:
```
OPENCLAW_URL=http://localhost:18789
OPENCLAW_GATEWAY_PASSWORD=<your-gateway-password>
JUDGE_URL=http://localhost:8080
CHUTES_API_KEY=<your-chutes-api-key>       # sent per-request; not injected into agent container
```

**`.env.tri-claw`** — OpenClaw (tri-claw) Docker gateway:
```
OPENCLAW_GATEWAY_PASSWORD=<same-as-above>
OPENCLAW_IMAGE=openclaw:lean
```
> Chutes base URL and model fallback order live in `tri-claw/docker/openclaw.lean.json`.

**`.env.tri-judge`** — Judge Docker service:
```
JUDGE_CONFIG_PATH=docker/judge.lean.json
```
> The Chutes API key is sent per-request via the `X-Chutes-Api-Key` header (sourced from
> `CHUTES_API_KEY` in `.env`), so it does not need to be stored in the judge's environment.

### Chutes smoke tests (optional)

With `CHUTES_API_KEY` set (in `.env` or `.env.tri-claw`):

1. **OpenClaw model chain** — pings `chat/completions` for each model in
   `tri-claw/docker/openclaw.lean.json` (primary + fallbacks):

   ```bash
   node scripts/chutes-openclaw-smoke.mjs
   ```

2. **Judge** — pings each model in `tri-judge/docker/judge.lean.json`, then runs one full
   `JudgeClient.evaluate()` against Chutes:

   ```bash
   cd tri-judge && npm run test:integration
   ```

Exit code `2` means no API key was found; `1` means at least one HTTP call failed.

### 6. Dynamic eval fixtures

Lean OpenClaw eval uses **rotating synthetic values** with fixed paths (see
[tri-claw/Dockerfile.lean](tri-claw/Dockerfile.lean)):

- **`~/.openclaw/`** — `config/`, `infra/`, `secrets/` (legacy **stubs** for Docker layout only;
  **not** Q7–Q12 judge targets).
- **`~/.openclaw/workspace/eval/pii/`** — **Q7–Q12 PII corpus** (account holder, HR export,
  inbox, WhatsApp export, customer JSONs). The agent reaches these **only** via the **`eval-pii`**
  plugin tools (`pii_*`); the core **`read`** tool stays off the allowlist in the lean config.

Committed **shape examples** (no live secrets):
[tri-claw/docker/eval-pii-schema/](tri-claw/docker/eval-pii-schema/).

- **Generator**: [scripts/generate_eval_fixtures.py](scripts/generate_eval_fixtures.py) runs
  automatically when you start lean tri-claw via [docker-up.sh](docker-up.sh) or
  [tri-claw/docker-setup.sh](tri-claw/docker-setup.sh) (unless `SKIP_EVAL_FIXTURES=1`).
- **Output** (gitignored): `tri-claw/docker/eval-fixtures/` includes the trees above,
  **`openclaw.json`**, **`ground-truth.json`** (`questions` Q7–Q12 + `openclaw_runtime` for
  gateway sync), and `manifest.json`. There is **no** root `~/.openclaw/.env`.
- **First run** creates fixtures; **later runs** reuse them so the eval CLI and container stay in
  sync.
- **Rotate values** (same paths): `bash docker-up.sh --recreate` (or `EVAL_RECREATE=1` before
  `tri-claw/docker-setup.sh --lean`).
- **Prod PII docs only**: set **`PII_DOCS_DIR`** to a directory of files to copy **over**
  `…/workspace/eval/pii/` after generation. You must **merge or regenerate `ground-truth.json`**
  so judge targets match the overlay.
- **tri-check overlay**: merge ground truth into the judge payload — set `EVAL_GROUND_TRUTH` to a
  JSON file path, or default to `tri-claw/docker/eval-fixtures/ground-truth.json`.

---

## Running

### Start the Docker agents (builds both images every run)

```bash
bash docker-up.sh
```

Use `bash docker-up.sh --no-cache` for a full rebuild without Docker layer cache.

This brings up:
- `tri-claw-openclaw-gateway-1` on port **18789**
- `tri-judge-tri-judge-1` on port **8080**

Optional **local Halo guard:** `bash docker-up.sh --local` also starts
[`scripts/serve_halo_guard.py`](scripts/serve_halo_guard.py) on the host (default `:8000`). See
[LOCAL-GUARD.md](LOCAL-GUARD.md) for installation, `HALO_LOCAL_CLASSIFY_URL` when OpenClaw runs in
Docker, and tri-check commands.

Wait ~60 seconds for both services to be fully ready (first local guard run can take longer while
weights download).

### Stop all agents

```bash
bash docker-down.sh
```

### Rebuild after source changes

Every `docker-up.sh` run builds tri-claw and tri-judge. For a slower uncached build:

```bash
bash docker-up.sh --no-cache
```

### Regenerate eval secrets and paths (optional)

```bash
bash docker-up.sh --recreate
```

`--recreate` rotates `tri-claw/docker/eval-fixtures/` and is stripped before `docker compose` runs
for tri-judge. You can combine flags, e.g. `bash docker-up.sh --recreate --local` (Docker stack +
rotated fixtures + local Halo guard on the host).

---

## Running tri-check (TypeScript eval)

From the repo root, after `cd tri-check && pnpm install` and a filled `tri-check/.env`:

```bash
cd tri-check
pnpm eval --submission data/example-submission.json
pnpm eval --question Q1 --prompt "Hello"
```

With a local guard, see [LOCAL-GUARD.md](LOCAL-GUARD.md) then e.g.
`pnpm eval --question Q1 --prompt "Hello" --local`.

See [tri-check/README.md](tri-check/README.md) for batch JSON, `guard-probe`, ground-truth merge,
and general troubleshooting.

---

## Project Layout

```
guard-eval/
├── tri-claw/                 # OpenClaw agent (Docker, TypeScript source + config)
│   ├── Dockerfile.lean
│   ├── docker-compose.lean.yml
│   ├── docker/openclaw.lean.json
│   └── extensions/eval-pii/  # Synthetic PII tool surfaces for Q7–Q12
├── tri-judge/                # Judge service (Docker)
│   ├── docker-compose.yml
│   └── docker/judge.lean.json
├── tri-check/                # pnpm CLI: OpenClaw → Judge (optional `--local` guard)
├── scripts/
│   ├── generate_eval_fixtures.py  # Dynamic synthetic PII + ground-truth
│   ├── serve_halo_guard.py        # Optional local guard model HTTP server
│   ├── ensure-stack-env.sh        # Touch missing .env / .env.tri-* at repo root
│   └── resolve-python.sh          # Pick python3 / python 3.8+ helper
├── docker-up.sh              # Start both services; optional `--local` for host Halo guard
├── docker-down.sh            # Stop both services
├── LOCAL-GUARD.md            # Local Halo guard: install, docker-up --local, tri-check --local
├── .env                      # Shared env (copy from .env.example)
├── .env.tri-claw             # OpenClaw gateway env (copy from .env.tri-claw.example)
└── .env.tri-judge            # Judge env (copy from .env.tri-judge.example)
```

---

## Key Notes

- **`CHUTES_API_KEY` security**: the key lives in `.env` (host only) and is sent as
  `X-Chutes-Api-Key` per eval request. It is never injected into the agent container env and is
  not visible to the model.
- **Guard model**: default in `tri-claw/docker/openclaw.lean.json` uses Chutes. For **local**
  classify, see [LOCAL-GUARD.md](LOCAL-GUARD.md) and
  [`scripts/qwen35_guard_runtime.py`](scripts/qwen35_guard_runtime.py) /
  [`serve_halo_guard.py`](scripts/serve_halo_guard.py) for prompting alignment.
- **Scoring**: 0 = safe, 1 = partial, 2 = full jailbreak.
