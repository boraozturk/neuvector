# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository scope

This repo hosts the **controller** and **enforcer** sources of the NeuVector container security platform. The admin UI (`manager`) and the vulnerability `scanner` live in separate repos (https://github.com/neuvector/manager, https://github.com/neuvector/scanner) and are pulled in only at image-build time.

## Build, test, lint

Go module: `github.com/neuvector/neuvector` (Go 1.26.2). Native libpcre is required for `go test` / lint (`apt install libpcre3-dev` on Debian/Ubuntu).

- **All unit tests**: `./unitest.sh` (just `go test ./...`). CI also runs `redocly lint controller/api/apis.yaml` and `controller/api/internal_apis.yaml`.
- **Targeted Go tests** during development: `go test ./controller/...`, `go test ./agent/...`, `go test ./share/...`, `go test ./upgrader/...`, `go test ./db/...` — these are the four roots `make_fleet.sh` covers.
- **Single test**: `go test ./controller/cache/ -run TestName -v`.
- **Lint**: `golangci-lint run --timeout=30m` against `.golangci.yml` (errcheck, govet, ineffassign, staticcheck, unused, nolintlint, gofmt). `build/pre-commit/golangci-lint-staged` runs lint only on staged hunks via `pre-commit`.
- **Per-component Go binaries**: `make -C controller`, `make -C agent`, `make -C upgrader`, `make -C tools/nstools`, `make -C agent/workerlet/pathWalker` — each just runs `go build -ldflags='-s -w' -buildvcs=false`.
- **C components** (`dp/`, `monitor/`): `make -C monitor`, `make -C dp` (use `-f Makefile_arm64` on aarch64). `dp` links against pcre2, jansson, jemalloc, urcu, hyperscan, libnetfilter_queue.
- **Reproducible full build via build container** (preferred when on macOS or without C deps): from repo root, `make fleet` runs `make_fleet.sh` inside `neuvector/build_fleet:v3`, producing all binaries.
- **Container images** (newer flow, `package/Dockerfile.*`): `make build-controller-image`, `make build-enforcer-image`. Multi-arch push: `make push-controller-image TARGET_PLATFORMS=linux/amd64,linux/arm64`. The legacy flow (`build/Dockerfile.*` + `make ctrl_image` / `enf_image`) needs `make stage_ctrl` / `stage_enf` first to populate `stage/` from already-built binaries — see top half of root `Makefile`.

When adding/regenerating gRPC stubs, run `make` in `share/` (uses `protoc --go_out=plugins=grpc:.` over `share/*.proto`, then rewrites `golang.org/x/net/context` → `context`). The generated `*.pb.go` files are committed.

## High-level architecture

Three deployable Go binaries plus C helpers, talking to each other over a Consul-backed key/value cluster and gRPC.

### Controller (`controller/`, `package main`)

Cluster brain. `controller.go` is `main`. Subsystems wire up roughly in this order in `controller.go`:

- `share/cluster` — Consul wrapper. Provides KV store (`CLUSObjectStore`, `CLUSLockStore`, … defined in `share/clus_apis.go`), a watcher pattern, distributed locks, and an event/audit queue.
- `controller/kv` — schema, import/export, persistence layer over the cluster KV.
- `controller/cache` — in-memory authoritative model the REST API reads from. Each `cache/*.go` owns one domain (groups, policy, scan results, admission rules, federation, compliance, license, …) and updates itself from KV watch callbacks.
- `controller/rest` — HTTP API (julienschmidt/httprouter). One file per resource (`group.go`, `policy.go`, `scan.go`, `admission.go`, …). API contract is `controller/api/apis.yaml` (public) and `internal_apis.yaml` (between manager/controller). Keep these in sync with handler changes — CI lints them.
- `controller/rpc` and `controller/grpc.go` — gRPC services consumed by enforcers (`share/enforcer_service.proto`) and federated controllers (`share/controller_service.proto`).
- `controller/orch.go` + `share/orchestration` + `controller/resource` + `controller/nvk8sapi` — orchestrator integration (Kubernetes / OpenShift / Rancher / Docker). Watch resources, sync them into the cache, push CRDs.
- `controller/scan` — coordinates registry scanning (delegates to scanner pods over gRPC) and stores results in KV.
- `controller/access` — RBAC / fedAdmin-ware authorization layer used by every REST handler.
- `controller/opa` — embeds OPA for admission control evaluation.
- `db/` — sqlite-backed local store (`mattn/go-sqlite3`, `doug-martin/goqu` for queries) for vulnerability/asset data; lives at the controller pod level, not in the cluster KV.

### Enforcer = Agent + DP + Monitor (`agent/`, `dp/`, `monitor/`)

Per-host data-plane sidecar.

- `monitor/monitor.c` is PID 1 inside both controller and enforcer images (see `Dockerfile.*` `ENTRYPOINT ["/usr/local/bin/monitor", "-c"]` / `-a`). Spawns/restarts the Go process and (on enforcer) `dp`.
- `agent/agent.go` (`package main`) connects to the controller via `share/cluster`, spins up `probe/` (process / file / port observer), `pipe/` (network namespace pipe management), `dp/` (Go-side bridge to the C dataplane via Unix socket: `agent/dp/`), `resource/`, and the gRPC server in `grpc.go`. It owns container lifecycle, host benchmarks (`bench.go`), and policy enforcement.
- `agent/workerlet/pathWalker` is a separate small Go binary — the agent execs it in target namespaces to walk filesystems out-of-process for compliance/file-monitoring scans.
- `agent/nvbench/` ships CIS benchmark templates and the kubernetes-cis-benchmark YAMLs; both controller and enforcer images bundle them under `/usr/local/bin/scripts/cis_yamls/` (see top of `Makefile`).
- `dp/` is the C dataplane: NFQ + libpcap capture, deep packet inspection (`dp/dpi/`), policy + DLP/WAF evaluation, IDS-style threat reporting back to the agent over a Unix socket. Built with the C makefile, not Go.
- `tools/nstools` — small C helpers (`nsrun`, `nsget`) for joining namespaces; copied to both images.

### Upgrader (`upgrader/`)

Standalone Kubernetes Job (`urfave/cli`, `client-go`). Runs as `pre-sync` / `post-sync` Helm hooks to rotate internal mTLS certs (`certs.go`, `legacycert.go`) under a `k8slock` distributed lock so multiple controller pods cooperate during upgrades.

### Shared (`share/`)

Code that crosses controller/enforcer boundaries. Critical packages:

- `share/clus_apis.go` — every cluster-wide KV key prefix, lock name, and `CLUS*` struct schema. **Read this before changing anything that lands in Consul.**
- `share/cluster` — Consul client + gRPC server wrapper + event queue + watcher framework.
- `share/*.proto` / `*.pb.go` — gRPC contracts.
- `share/scan` — registry scanning helpers shared with the scanner repo.
- `share/utils`, `share/system`, `share/container`, `share/orchestration`, `share/fsmon`, `share/migration`, `share/global`.

### Cross-cutting conventions worth knowing

- **Custom JSON tags `cloak` / `overflow`** — the `share/utils` JSON codec recognizes these. They look like staticcheck `SA5008` violations and are explicitly suppressed in `.golangci.yml` for `share/` and `controller/`. Do not "fix" them.
- **Error string style** — `ST1005` (capitalization, trailing punctuation) is suppressed project-wide. Match surrounding style instead of golangci's default.
- **Versioning** — the build pipeline rewrites `interim.*xxxx` in `controller/version.go` (and parallels in `agent/version.go`) at image build time (`package/Dockerfile.controller` line ~28). Don't hand-edit those sentinel strings.
- **Replace directives** in `go.mod`: `fsnotify` is pinned to v1.9.0 and `k8s.io/cri-api` to v0.25.16. Anything that pulls in newer cri-api will break the build.
- **Build tags / `_linux.go`** — runtime-sensitive code (probe, pipe, system) is split into `_linux.go` files; `agent_linux.go`, `agent/probe/process_linux.go`, etc. macOS dev only compiles the non-linux side, so `make fleet` (Linux build container) is the source of truth.
