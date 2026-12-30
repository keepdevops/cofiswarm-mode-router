# cofiswarm-mode-router

HTTP mode plugin that runs Cofiswarm’s **router** mode: a classifier agent picks other agents, then those agents answer the prompt.

Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/). Author: Bret Kuhne, Coficube LLC.

## What it does

`cofiswarm-mode-router` is a small Go process around [`cofiswarm-mode-sdk`](https://github.com/keepdevops/cofiswarm-mode-sdk). It loads a YAML config, serves an HTTP API that `cofiswarm-dispatch` is expected to call, and executes **router** mode against agent inference servers listed in a swarm roster (`swarm-config.json`).

On each execute request the SDK:

1. Loads the agent roster (default `~/.config/cofiswarm/config/swarm-config.json`).
2. Calls a **classifier** agent (default name `foreman`) with the user prompt plus instructions to end with `SELECTED: <comma-separated role names>`.
3. Parses up to `max_select` names (default `2`).
4. Calls each selected agent (skipping the classifier itself) and returns an envelope of per-agent outputs. `final` is always `null` on success.

Optional observer presence can be announced over NATS or a ZMQ bridge; that is separate from the HTTP execute path.

## How it fits in Cofiswarm

Cofiswarm Go repos are self-supporting modules of a larger Go application. This module is the **mode-router** service:

| Neighbour | Role relative to this binary |
| --- | --- |
| **dispatch** (`dispatch_url`) | Expected HTTP caller of `/v1/execute`. Required in config and echoed in responses; this process does not call dispatch. |
| **slot manager** (`slot_manager_url`) | Required in config. Sync execute probes `GET {slot_manager_url}/healthz` and ignores the result. |
| **agent inference servers** | Actual work: HTTP `/v1/models` and `/v1/chat/completions` on roster ports at `infer_host` (default `127.0.0.1`). |
| **observer / zmq-bridge** | Optional presence when `COFISWARM_NATS_URL` or `COFISWARM_BRIDGE_URL` is set. |
| **kvpool / agent registry** | Accepted in YAML/env; not read after load in the current Go router path. |

Shared libraries: `cofiswarm-mode-sdk` (HTTP server + mode execution) and `cofiswarm-observer-sdk` (optional bus presence).

## Requirements

- Go **1.25** (see `go.mod`)
- A mode YAML with non-empty `dispatch_url` and `slot_manager_url`
- For real inference (not stub envelopes): a readable swarm roster and reachable classifier/agent HTTP ports

## Install / build

```bash
git clone https://github.com/keepdevops/cofiswarm-mode-router.git
cd cofiswarm-mode-router
make build
```

Produces `bin/cofiswarm-mode-router`.

Unit and layout checks:

```bash
go test ./...
make test
```

`make test` rebuilds the binary, asserts the standalone XDG-shaped layout under `test/standalone/`, and greps the test YAML for `dispatch_url` / `slot_manager_url`. It does not start the server or run live inference.

A multi-stage `Dockerfile` builds a static binary on `golang:1.25-alpine` and runs it as user `app` on Alpine 3.20 (`EXPOSE 8024`). Docker was not available in the environment used to write this README, so the image build was not executed here.

## Usage

Flags:

```text
-config string   mode yaml path
-listen string   listen address override
```

Config path resolution (first match wins): `-config`, else `COFISWARM_MODE_CONFIG`, else `$XDG_CONFIG_HOME/cofiswarm/mode-router/mode-router.yaml` (or `~/.config/cofiswarm/mode-router/mode-router.yaml`).

Run with the checked-in test config (listen `:8024`):

```bash
make build
./bin/cofiswarm-mode-router -config test/standalone/config/cofiswarm/mode-router/mode-router.yaml
```

Override listen if needed:

```bash
./bin/cofiswarm-mode-router \
  -config test/standalone/config/cofiswarm/mode-router/mode-router.yaml \
  -listen :8024
```

### HTTP endpoints

All routes come from `cofiswarm-mode-sdk`’s `mode.Server.Handler()`.

| Method | Path | Behavior |
| --- | --- | --- |
| any | `/healthz` | `200` body `ok` |
| any | `/v1/info` | JSON `{mode, dispatch_url, slot_manager_url}` |
| `POST` | `/v1/execute` | Sync execute; body `{"prompt":"...","mode_config":{...}}` |
| `POST` | `/v1/execute/stream` | SSE execute; with shipped `mode: mode-router`, uses the router stream path (SDK also implements `flat` / `pipeline` / `cascade` if `mode` is changed) |

Verified against a running binary:

```bash
curl -sS http://127.0.0.1:8024/healthz
# ok

curl -sS http://127.0.0.1:8024/v1/info
# {"dispatch_url":"http://127.0.0.1:8010","mode":"mode-router","slot_manager_url":"http://127.0.0.1:8013"}

curl -sS -X POST http://127.0.0.1:8024/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"hello router"}'
# Without a swarm roster: HTTP 200 stub envelope with meta.stub=true and infer_error
# pointing at the missing swarm-config.json path.

curl -sS -X POST http://127.0.0.1:8024/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"prompt":""}'
# {"error":"empty prompt"}  (HTTP 400)

curl -sS -X GET http://127.0.0.1:8024/v1/execute
# POST only  (HTTP 405)
```

With a roster via `COFISWARM_SWARM_CONFIG` but no agents listening, sync execute returns a stub with `infer_error` such as `agent "foreman" port … not healthy`. Stream execute emits SSE `session` then `error` (`classifier not healthy`).

Per-request `mode_config` keys used by router mode: `classifier` (default `foreman`), `max_select` (default `2`), `max_tokens`, and optional `rag` (`block` / `agents`) for selected agents.

### Optional observer bus

If `COFISWARM_NATS_URL` is set, the process connects and serves:

- `swarm.observer.mode.router.info` → `{schema_version, ok, mode}`
- `swarm.observer.mode.router.health` → `{schema_version, ok, status}`

Connect/start failures are logged; HTTP still runs. `COFISWARM_BRIDGE_URL` (and optionally `COFISWARM_ZMQ_PUBLISH_ADDR`) enable carrier presence without NATS. Neither path was exercised live while writing this README (no broker in the test environment).

## Configuration

Example (same shape as `configs/mode-router.yaml.example` and the test YAML):

```yaml
mode: mode-router
listen: ":8024"
dispatch_url: http://127.0.0.1:8010
slot_manager_url: http://127.0.0.1:8013
kvpool_url: http://127.0.0.1:8014
agent_registry_url: http://127.0.0.1:8012
```

| Field | Required | Notes |
| --- | --- | --- |
| `mode` | no | Defaults to `mode-router` from `NewServer`; normalized to `router` for execute |
| `listen` | no | Shipped YAML uses `:8024`; SDK default if omitted is `:8020` |
| `dispatch_url` | **yes** | Env override: `COFISWARM_DISPATCH_URL` |
| `slot_manager_url` | **yes** | Env override: `COFISWARM_SLOT_MANAGER_URL` |
| `kvpool_url` | no | Env: `COFISWARM_KVPOOL_URL` — loaded only |
| `agent_registry_url` | no | Env: `COFISWARM_AGENT_REGISTRY_URL` — loaded only |
| `swarm_config_path` | no | Else `COFISWARM_SWARM_CONFIG` or XDG `config/swarm-config.json` |
| `infer_host` | no | Else `COFISWARM_AGENT_HOST` or `127.0.0.1` |
| `default_max_tokens` | no | Else per-request `max_tokens`, else `256` |

Other env: `COFISWARM_MODE_CONFIG`, `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME` (this binary only resolves config via XDG), `COFISWARM_NATS_URL`, `COFISWARM_BRIDGE_URL`, `COFISWARM_ZMQ_PUBLISH_ADDR`.

Former FHS roots (`COFISWARM_ETC` / `COFISWARM_VAR_LIB` / `COFISWARM_VAR_LOG`) are not used.

## Status / limitations

- Behavior lives almost entirely in `cofiswarm-mode-sdk`; this repo wires the binary, XDG paths, optional bus routes, and packaging.
- Missing roster or unhealthy classifier yields an HTTP **200** stub envelope (`meta.stub`, `infer_error`), not 5xx.
- Sync execute’s slot-manager `/healthz` probe is fire-and-forget (no timeout, result ignored). Stream path skips it.
- `kvpool_url` and `agent_registry_url` are unused after load. NATS health always reports `ok`.
- Go router is a simplified rewrite of `legacy/cpp/` (not built here). Missing relative to that C++ path: reachability pre-filter, quality-pass, `SET_TOKENS`, KV affinity, load/budget hints, `choices`/`fallback`, early dispatch while the classifier streams, and related policy knobs.
- Docker image ships no config file; without `-config` / env it expects XDG paths under the `app` user’s home.
- `make test` does not run `go test`; run `go test ./...` separately.
- No authentication on HTTP endpoints.
- No committed secrets were found in this repository.

## License

Apache License 2.0. See [LICENSE](LICENSE). Copyright 2026 Bret Kuhne, Coficube LLC.
