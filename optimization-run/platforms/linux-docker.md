# Linux and Docker service guide

Always read **Host** first, then read only the section matching your assigned lane. Repo `AGENTS.md` and Compose policy scripts take precedence.

## Host

- **Never optimize inside a live deployment checkout.** If Compose reads the repo directory or running containers bind-mount files from it, clone or `git worktree add` outside the deploy directory and work only there. Never switch branches or edit files in the live deploy path.
- Keep host inspection strictly read-only. Never restart, stop, recreate, or mutate running production services during a repo optimization run.
- Run zero host-wide Docker prune commands (`docker system`, `image`, `builder`, `container`, `volume`, or `network prune`) on shared hosts; many hosts rely on custom retention garbage collectors and keep stopped containers or rollback images intentionally.
- Flag production database adjacency up front. Treat mutating HTTP probes, migrations, and write benchmarks against live services as destructive writes requiring explicit approval.
- Cap parallel builds at 2 concurrent jobs maximum on shared hosts. Apply `nice -n 10` (and `ionice -c2 -n7`, noting it only takes effect on BFQ I/O schedulers) to native host builds/tests; for Docker workloads, cap resources with `--cpus`, `--memory`, and `--blkio-weight` / `--device-write-bps` (since `nice` on the CLI does not throttle `dockerd`/BuildKit).
- Keep fuzzing, load tests, and smoke checks in a dedicated test Compose file or override under `-p optrun-<id>` with: no `container_name`, loopback-only ephemeral ports (`127.0.0.1::<port>`), no `external: true` or explicitly `name:`d volumes/networks, bind mounts strictly under a `mktemp -d` directory, no live `.env` loading, and images tagged `optrun-<id>/<svc>`. Validate with `docker compose -p optrun-<id> -f <test-file> config --no-interpolate` before `up`, and register `trap '... down --volumes --remove-orphans --rmi local' EXIT` only after confirming every declared resource belongs to `optrun-<id>`.
- Never read, print, edit, or commit `.env` files or secret directories. Validate production Compose files with `docker compose config --quiet` (never bare `config`, which prints interpolated secrets).
- On multi-service repositories (10 or more services), cap each run to the Top 10 ranked findings or explicitly named services.
- Treat shared broker ACLs (MQTT, Redis, databases), authentication chains, and firewall rules as off-limits for automatic edits (static worktrees cannot live-verify physical or LAN clients); defer findings there to **Needs your input** with the list of dependent clients to verify.

## Resources

- **SSD write amplification:** inspect SQLite WAL/synchronous settings, unbuffered access/debug logging, per-request disk writes, container log drivers/rotation (`max-size`, `max-file`), and tight flush loops. Measure writes across a stated window (for example `/proc/<pid>/io` delta or `iostat -dxy 1 5`, never the first since-boot sample), and remember `json-file` log writes attribute to `dockerd`.
- **RAM and leaks:** check unbounded in-memory caches, missing HTTP/DB pool caps, unclosed streams/file descriptors, oversized worker counts, and missing container memory limits. Distinguish cold swapped pages (`si`/`so` = 0 after sample 1) from active thrashing.
- **CPU and idle churn:** check busy-wait loops, aggressive healthcheck intervals, tight retry loops without backoff/jitter, and redundant subprocess forks or full-table scans on timers.
- **Container footprint:** prefer pinned slim/distroless base images, multi-stage builds, clean `.dockerignore`, and keep required runtime tools (such as healthcheck binaries). Changing an existing stateful container to non-root requires volume ownership migration; flag it under **Needs your input** rather than applying silently.
- **Invariant check:** pair every resource reduction with a test proving durability, error handling, healthcheck behavior, and graceful shutdown (`SIGTERM`) still work.

## Fuzz

- Target pure parsers, request/schema validators, CLI argument parsers, webhook/signature verifiers, path joins, SQL query builders, and serialization boundaries in unit tests using deterministic seeded generators or bounded ecosystem fuzzers (for example `go test -fuzz=... -fuzztime=10s`, Hypothesis, or fast-check).
- Never fuzz a live container or external endpoint. Use the isolated test Compose stack rules in **Host** when HTTP integration fuzzing is needed.
- Commit deterministic regression tests for every crash, panic, unhandled exception, DoS-sized allocation, or path traversal found; keep large fuzz corpora out of Git.

## Dead code

- Static analyzers miss dynamic callers in services. Before deleting any route, handler, script, worker, or env flag, check:
  - reverse-proxy configs, OpenAPI/MCP tool definitions, and sibling service configs;
  - cron jobs, systemd units, container entrypoints, and healthchecks;
  - feature flags, environment variables, and dynamic imports/reflection.
- Delete only code proven unreachable across the repo and known callers. Flag externally reachable or questionable endpoints for human confirmation instead of removing them.

## Flakes

- Eliminate blind `sleep` waits, fixed host ports (bind ephemeral port `0` or isolated test networks), shared databases/temp dirs, and wall-clock assertions.
- Run tests under strict isolation (`tmp_path`, per-test DB schemas or transactions, fake clocks) and verify repeated runs plus race detectors (`go test -race` when supported) alongside the final gate's 2 back-to-back full runs.

## CI and verification

- Measure 3-run median and spread before/after for lint, test, Compose validation, and image build steps under matching cache state.
- Optimize Docker layer caching (copy lockfiles before source), cache package manager downloads properly, batch per-file shell loops into single Python/Go/Node passes, and parallelize independent CI jobs only within host/runner limits.
- Preserve security scans, policy checks, and test coverage. Flag paid CI runner or tier changes instead of modifying them.

## Deps

- Update runtime, dev, and pinned container base images via the repo's package manager and lockfiles (or documented update scripts), keeping Renovate/Dependabot rules intact.
- Audit dependencies without `--force` (`uvx pip-audit` or `pip-audit`, `npm audit`, `govulncheck`, `cargo audit`, or container scanner scripts) and report unpatched high/critical CVEs with package, version, advisory, and fix.
- Defer major version bumps, breaking image upgrades, and host OS package upgrades (`apt upgrade`) for human approval.
