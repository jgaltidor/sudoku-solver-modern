# Development

Full reference for this repo: directory layout, the full day-to-day dev loop (devcontainer, Docker
Compose, and plain local), testing, linting, the CLI, and how this repo compares to the old one. The
**Quick start** just below is the whole run/test loop in one place; the sections after it go deep.

## Quick start (devcontainer)

Every command here runs **inside the devcontainer** -- nothing on the host. New to dev containers?
VS Code's [Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers)
guide covers the concept; you need [VS Code](https://code.visualstudio.com/), its
[Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers),
and Docker Desktop/Engine running.

1. **Open it.** Clone the repo, open the folder in VS Code, then run **"Dev Containers: Reopen in
   Container"** (or click the prompt). The first open takes a few minutes -- it builds the image and
   runs `uv sync` + `npm install` for you.

2. **Run the app** -- backend + frontend as live-reloading native processes:

   ```bash
   scripts/run.sh
   ```

   Backend: <http://localhost:8000> (`GET /health`, `POST /solve`). Frontend:
   <http://localhost:3000>. Edits under `src/` and `frontend/` take effect on save. `Ctrl+C` stops both.

3. **Test:**

   ```bash
   uv run pytest tests/                # backend + solver
   npm run test --prefix frontend      # frontend (vitest)
   ```

4. **Lint / format:**

   ```bash
   uv run ruff check . && uv run ruff format --check .
   npm run lint --prefix frontend && npm run format:check --prefix frontend
   ```

5. **Solve a board from the CLI** (no server needed):

   ```bash
   scripts/solver.sh example_inputs/solve_input_example.json
   ```

These are the same checks CI runs (`.github/workflows/ci.yml`). No `docker compose up` anywhere --
`scripts/run.sh` is its devcontainer-native equivalent (see [Running it](#running-it) for why, and
for the Docker Compose path when you specifically need to exercise the container/Compose wiring).

## Layout

```
src/sudoku_solver/
  board.py     # board representation, JSON (de)serialization
  solver.py    # OR-Tools CP-SAT solver
  api.py       # FastAPI app: POST /solve, GET /health, plus a static-file mount for
               # Dockerfile.combined's bundled frontend (no-op unless that build populated it)
frontend/      # React + Vite UI (copied from the old repo, re-wired to this backend)
  eslint.config.js, .prettierrc.json  # lint/format rules (added on top of the copied code)
  src/index.test.jsx  # drives the mounted app through its own UI, fetch mocked (vitest)
scripts/
  run.sh            # launch backend + frontend as native processes (devcontainer dev loop)
  dev-run.sh        # restart the Docker Compose containers without rebuilding (host terminal only)
  solver.py         # CLI: solve one board from a JSON file, without the HTTP API
  solver.sh         # convenience wrapper: `uv run scripts/solver.py`, args forwarded as-is
  example_solve.py  # worked example invocation of scripts/solver.py
  publish.sh        # push the backend/frontend images and the combined image to Docker Hub
  deploy.sh         # deploy / stop / start / destroy the AWS EC2 environment (see deploy/)
example_inputs/
  solve_input_example.json  # sample board used by scripts/example_solve.py
deploy/            # AWS EC2 deployment (not needed for local dev) -- see deploy/README.md
  bootstrap/       # one-time: creates the S3 bucket that holds terraform/'s state
  terraform/       # provisions one EC2 instance; user_data installs Docker + runs the image on :80
  packer/          # OPTIONAL: bake a Docker-preinstalled AMI
  iam-policy.json  # least-privilege policy for the deploy IAM user
tests/
  cases/       # input boards (also used as POST bodies directly)
  expected/    # expected has_solution / solved_board per case
  test_solver.py  # solver-level tests
  test_api.py      # same cases, through FastAPI's TestClient
uv.lock                # pinned dependency versions (uv)
CHANGELOG.md            # notable changes per release
Dockerfile             # backend image
docker-compose.yml      # backend + frontend together
Dockerfile.combined              # single-image build: bundled frontend + backend, one port
Dockerfile.combined.dockerignore # per-Dockerfile ignore override (root .dockerignore excludes frontend/)
.devcontainer/          # VS Code Dev Container -- Python 3.12 + Node + the full deploy toolchain
                        # (Terraform/AWS CLI/tflint via features; Packer/session-manager-plugin/
                        # shellcheck via .devcontainer/Dockerfile)
```

## Running it

**Almost everything runs from the devcontainer** -- the dev loop, tests, linters, the CLI, and the
whole `deploy/` toolchain (Terraform, Packer, `aws`, `aws ssm start-session`). The **one** exception
is `docker compose up` (and `scripts/dev-run.sh`, which wraps it), which has to run from a host
terminal -- the [Docker Compose (host machine)](#docker-compose-host-machine) section explains why
and what to use instead. [Local, no Docker](#local-no-docker) is the same dev loop with no container
at all, for a plain host shell.

### Devcontainer

Open this repo in VS Code and reopen in the container (`.devcontainer/devcontainer.json`) for a full-stack
dev environment: Python (package + dev deps installed via `uv`), Node (via the `node` feature, so
`frontend/`'s npm deps are installed too), the Docker CLI (via `docker-outside-of-docker`, wired up
against the host's own Docker daemon), and the `deploy/` toolchain (`terraform`, `packer`, `aws`,
`tflint`, `session-manager-plugin`). (Unlike the old repo's devcontainer, no manual
static-binary/glibc-shim workarounds were needed for any of this -- this image's Debian 13 base has none
of xenial's compatibility constraints.)

**Run:**

```bash
scripts/run.sh
```

runs the backend (`uv run uvicorn sudoku_solver.api:app --reload`) and frontend (`npm start --prefix
frontend`) as native processes side by side, forwarded the same way as [Getting
started](README.md#vs-code-devcontainer-for-editing): http://localhost:3000 / http://localhost:8000/health.
Ctrl+C stops both.

> [!IMPORTANT]
> `docker compose up`/`scripts/dev-run.sh` do *not* work from inside the devcontainer's own terminal --
> see [Docker Compose (host machine)](#docker-compose-host-machine) below for why, and use `scripts/run.sh`
> above instead. `docker compose build` alone is fine here (see **Build** below); it's specifically `up`
> that fails.

**Edit:** source under `src/` and `frontend/` is the same checkout VS Code has open -- no bind mount or
rebuild step, changes take effect on save (`uvicorn --reload`, Vite HMR).

**Build:** `docker compose build` works fine from the devcontainer -- unlike `up`, `build` never touches
a bind mount, so the host-daemon path mismatch described below doesn't apply to it. `npm run build
--prefix frontend` produces just the frontend's static production bundle without touching Docker at all.

**Test / lint:** see [Testing](#testing) and [Linting and formatting](#linting-and-formatting) below --
both run identically in the devcontainer, no Docker involved.

**Deploy:** `scripts/deploy.sh` and everything under `deploy/` run from here too -- the devcontainer
carries `terraform`, `packer`, `aws`, `tflint`, `session-manager-plugin`, and Docker with `buildx`.
Needs `aws configure` + `docker login` done once first; see [Deploying](#deploying) below.

Its `.venv` lives at `/home/vscode/.venv` (`UV_PROJECT_ENVIRONMENT`), not the default `./.venv` --
that default would land inside this bind-mounted workspace and collide with a host checkout's own
(differently-platformed) `.venv` at the same path. `uv run`/`uv sync` find it automatically either way.

The `claude` CLI is also available in the container (via the `claude-code` feature -- your host's own
`claude` binary won't run here, it's a macOS build). Its config/memory lives in a container-local named
volume, not your host's `~/.claude`, so the first run needs its own login: either sign in interactively,
or set `CLAUDE_CODE_OAUTH_TOKEN`/`ANTHROPIC_API_KEY` in your host shell before reopening the container
(run `claude setup-token` on the host to mint one) so it's picked up automatically instead. Those two
are passed as `remoteEnv`, so they reach VS Code's terminals and the Claude Code extension but are never
written into the container image; a plain `docker exec` shell doesn't get them.

Its in-container autoupdater is off (`DISABLE_AUTOUPDATER` in `devcontainer.json`) -- the `claude-code`
feature owns the version, so rebuild the container to pick up a newer `claude`.

### Docker Compose (host machine)

> [!IMPORTANT]
> Run every command in this section from a regular host terminal -- never the devcontainer's own
> terminal. Its `docker-outside-of-docker` feature sends Compose's bind mounts (`./src:/app/src`) to the
> *host's* Docker daemon, which resolves them against the devcontainer's own filesystem path
> (`/workspaces/...`), not a real path on the host, and refuses with a "mounts denied"/file-sharing
> error. (`docker compose build` alone is the one exception -- it never touches a bind mount, so it
> works fine from either place; see [Devcontainer](#devcontainer) above.)

```bash
docker compose up --build
```

- Backend: http://localhost:8000 (`GET /health`, `POST /solve`)
- Frontend: http://localhost:3000

The backend image has a `HEALTHCHECK` (`curl`-ing `/health`) baked in, so `docker ps`/`docker compose ps`
show its actual up/down state, not just "container is running." `frontend` waits on that healthcheck
(`depends_on: backend: condition: service_healthy`), not just on the container having started, since
Vite's dev server proxies `/solve`/`/health` straight to it.

Both services bind-mount their own source (`src/`, `frontend/`) for a live-reload dev loop --
`uvicorn --reload` picks up backend changes immediately; Vite's dev server does the same for the
frontend. No rebuild needed for source edits; rebuild (`docker compose build`) only for dependency
changes (`pyproject.toml`, `frontend/package.json`).

After that first `--build`, `scripts/dev-run.sh` (`docker compose up -d`, no rebuild) is a faster way to
restart both containers -- source edits don't need it either, since they already reload live; use
`docker compose build` (or `docker compose up --build` again) by hand first for a dependency/Dockerfile
change, since this script deliberately doesn't rebuild on its own.

`docker-compose.yml` tags both images (`jgaltidor/sudoku-solver-modern-backend`/`-frontend`) for Docker
Hub. After `docker login` and a `docker compose build`, `scripts/publish.sh` pushes them -- mirrors the
old repo's `docker/publish.sh`, just relocated next to this repo's other CLI scripts.

### Dockerfile.combined (standalone image)

`Dockerfile.combined` is a separate, third image: the frontend's `vite build` output bundled into the
backend image, served from one process/port (`docker run -p 8000:8000
jgaltidor/sudoku-solver-modern:latest`) -- no `docker-compose.yml`, no bind mounts, no `--reload`/Vite
dev server. Build it with `docker build -f Dockerfile.combined -t jgaltidor/sudoku-solver-modern:latest
.`; unlike `docker compose up --build`, this works fine from the devcontainer's own terminal too, since
it's a plain image build rather than a bind-mounted compose service, so the host-daemon path mismatch
above doesn't apply. `scripts/publish.sh` pushes this image alongside the two `docker-compose.yml` ones.

### Local, no Docker

Works in either the devcontainer or a plain host shell, wherever [uv](https://docs.astral.sh/uv/) is
available (`curl -LsSf https://astral.sh/uv/install.sh | sh` on the host; already installed in the
devcontainer) -- it manages `.venv`/`uv.lock` itself, no separate `python -m venv`/`pip install` step,
and `uv run` finds the venv without needing it activated. This is what `scripts/run.sh` runs under the
hood in the devcontainer, split into its two halves here:

```bash
uv sync --extra dev
uv run uvicorn sudoku_solver.api:app --reload
```

```bash
cd frontend && npm install && npm start
```

## Deploying

Local dev never touches this, but it all runs from the devcontainer (or any machine
with the toolchain + AWS credentials). To run the combined production image on an
AWS EC2 instance, see **[deploy/README.md](deploy/README.md)** for the full
walkthrough (IAM user, `aws configure`, one-time S3 state bucket, image push,
deploy, verify, stop/start, teardown). `scripts/deploy.sh` wraps the lifecycle:
`scripts/deploy.sh` (deploy), `stop`, `start`, `destroy`.

Terraform state lives in an **S3 bucket** (`deploy/terraform/backend.tf`), created
once per account by `deploy/bootstrap/`. So `terraform` runs from any machine with
AWS credentials, and every state write is versioned. Run `terraform output` from
`deploy/terraform/` for the current instance ID / public IP — both change (IP on
every stop/start, instance ID on replacement), so don't hardcode them anywhere.

Shell access to the instance is **SSM Session Manager**, not SSH:
`aws ssm start-session --target "$(terraform output -raw instance_id)"` (the
`session-manager-plugin` is in the devcontainer). No key pair, no open port 22.

## Testing

```bash
uv run pytest tests/
```

`tests/cases/`/`tests/expected/` are the same fixtures the old repo's `tests/solver/` uses (including
`box_duplicate.json`, the regression case for a real bug in the old solver: it used to only constrain
rows/columns, not 3x3 boxes). `test_solver.py` exercises the OR-Tools solver directly; `test_api.py` runs
the same cases through the FastAPI layer, plus a couple of request-validation checks.

```bash
cd frontend
npm run test
```

`src/index.test.jsx` drives the actual mounted app through its own UI (Solve/Clear buttons, cell
inputs) with `fetch` mocked, rather than testing an exported component in isolation -- `index.jsx`
doesn't export one, it just mounts itself into `#root` as an import-time side effect.

## Linting and formatting

```bash
uv run ruff check .           # lint
uv run ruff format --check .  # format check; drop --check to auto-fix
```

```bash
cd frontend
npm run lint           # eslint
npm run format:check   # prettier --check; npm run format to auto-fix
```

`.github/workflows/ci.yml` runs all of these (plus `pytest`, `npm run test`, `npm run build`, and
`docker compose build`/`docker build -f Dockerfile.combined` to catch a broken `Dockerfile`/
`docker-compose.yml`/`Dockerfile.combined`) on every push/PR.

### Automatic formatting

Three layers keep formatting from ever reaching CI as a failure:

- **`.editorconfig`** — baseline whitespace rules (LF, final newline, indent width, trailing
  whitespace) that every editor honors, so those never depend on anyone's local settings.
- **Format on save** in the devcontainer — `.devcontainer/devcontainer.json`'s VS Code settings run
  ruff on `*.py` and Prettier on `frontend/` on every save (scoped to exactly what CI checks;
  `prettier.requireConfig` keeps Prettier off repo-root files no CI job governs).
- **`.githooks/pre-commit`** — the editor-agnostic backstop. On `git commit` it runs
  `ruff check --fix` + `ruff format` on staged `*.py` and `prettier --write` on staged `frontend/`
  files, re-stages them, and continues. A missing toolchain is a warning, not a failure; bypass the
  whole hook with `git commit --no-verify`.

The devcontainer activates the hook automatically (`postCreateCommand` runs
`git config core.hooksPath .githooks`). **In a host clone, enable it once:**

```bash
git config core.hooksPath .githooks
```

## CLI

Solve a board from the command line, without the HTTP API:

```bash
scripts/solver.sh example_inputs/solve_input_example.json
```

which prints `{"input_board": [...], "has_solution": true, "solved_board": [...]}` to stdout, or
pass a second argument to write the result to a file instead:

```bash
scripts/solver.sh example_inputs/solve_input_example.json solved.json
```

`example_inputs/solve_input_example.json` is a worked example of the input format (also see
`tests/cases/` -- any of those files work as input too). To run that same example directly:

```bash
uv run scripts/example_solve.py
```

`scripts/solver.sh` is just `uv run scripts/solver.py "$@"` -- a typing-convenience wrapper, not a
toolchain necessity: unlike the old repo's `scripts/solve.sh`, this doesn't need a toolchain on `PATH`
or a temp-dir/config-file trick to invoke the solver, since `solve()` is a pure in-process function
here. Calling `uv run scripts/solver.py` directly instead works identically.

## Comparison with the old repo

A modern rewrite of [`sudoku_solver_service_inez`](https://github.com/jgaltidor/sudoku_solver_service_inez): same idea (a
Sudoku-solving web service with a React frontend), rebuilt on a much simpler stack. This repo is
completely independent of the old one -- no shared code, build system, or git history.

| | Old repo | This repo |
|---|---|---|
| Solver | OCaml, hand-written SMT/ILP constraints via [Inez](https://github.com/vasilisp/inez)/SCIP | Python, [OR-Tools](https://developers.google.com/optimization) CP-SAT, one `add_all_different` call per row/column/box |
| Backend | Java, NanoHTTPD, shells out to a solver subprocess per request | Python, [FastAPI](https://fastapi.tiangolo.com/), calls the solver in-process |
| Base image | `ubuntu:16.04` (camlp4-era OCaml/SCIP toolchain) | `python:3.12-slim` / `mcr.microsoft.com/devcontainers/python:3.12` |
| Frontend | React + Vite | Same (copied, not shared) |
