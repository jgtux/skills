---
name: quality-gates
description: Set up and run a repo's quality gates: test, lint and audit (vulnerability scan) on every change, race/stress checks and benchmarks compared to a committed baseline, a CycloneDX SBOM scanned with grype on every push, release and weekly, plus performance and operations checks (measure-first rule, query hygiene, timeouts and bounded reads, graceful shutdown, liveness/readiness, rate limiting, bounded lists). Also the portable Makefile every gate goes through. Use when adding CI, a Makefile, an SBOM, vulnerability scanning, benchmarks, a performance or operations audit, or when a change must pass test/lint/audit before it is done.
source: original (ENGINEERING_STYLE.md sections 8, 9, 10 and 11, plus the project template CI and Makefile)
---

# Quality gates

A change is not done until `make check` (test + lint + audit) passes.
Performance work also needs `make bench` within the threshold against the
baseline in `docs/bench/`. The repo ships a CycloneDX SBOM that is scanned
for CVEs on every push, every release, and weekly. All of it goes through
`make`, so a human, an agent and CI run the same commands and cannot drift.

## Work context first

Before touching a repo that belongs to an employer or a client, ask about
company policy, and default to it over anything below:

- **Tools**: use the ones the org already runs and approves. Do not install
  new scanners, actions or binaries on a work machine or CI without asking.
- **CI platform**: the gates (test, lint, audit, bench, SBOM) transfer, the
  YAML does not. The GitHub Actions workflow below is a template; in
  GitLab CI, Jenkins, Azure Pipelines or Bitbucket the same steps call the
  same `make` targets.
- **Licenses**: do not add a LICENSE to work code. That is the org's call.
  Ignore the personal defaults section at the end in any work repo.
- **Artifacts**: SBOMs, scan reports and benchmark numbers can expose
  internal dependency names, versions and infrastructure. Keep them as
  internal CI artifacts unless the org allows publishing.
- **Commits and branches**: follow the team's convention over the personal
  prefixes below.
- **Secrets and CVEs**: never paste secrets or unpatched vulnerability
  details into a ticket, MR description or chat; report through the team's
  channel.

If there is no CI access, run the same `make` targets locally and say so.
Do not create a personal remote or fork for work code.

## The Makefile is the entry point

One thin Makefile over the language tool (`go`, `mix`, `cargo`, `npm`,
`uv`). It only gives every repo the same target names. `help` comes first,
so a bare `make` lists the targets.

| Target | Does |
|---|---|
| `help` | lists the targets (default) |
| `build` | compile / bundle |
| `test` | run the test suite (race detector where the stack has one) |
| `lint` | static checks and formatting |
| `audit` | dependency + code vulnerability scan |
| `bench` | benchmarks vs `docs/bench/`, only where performance matters |
| `sbom` | write a CycloneDX SBOM to `sbom.cdx.json` (needs `syft`) |
| `check` | `test lint audit`, what every change must pass |
| `clean` | remove generated files |

Template: [`references/Makefile`](references/Makefile).

Portable make only: it must run with GNU make on Linux and the base make
on OpenBSD and FreeBSD. Use plain targets, `.POSIX:`, `.PHONY` and simple
`VAR = value` macros. No `ifeq`/`ifdef`, `$(shell ...)`, `$(wildcard ...)`,
`$(patsubst ...)`, `%` pattern rules or `define`. Logic that needs
conditionals or loops goes into a POSIX `sh` script under `scripts/`, called
from the target. Check with `bmake` (or a BSD box) before relying on a new
Makefile. Do not add `just`, `Task` or `mise` for this: they add a binary
that is not in any BSD base system. Nix and Bazel are heavier than these
projects need.

CI calls the targets, never the raw commands. The only things that belong
in the workflow itself are toolchain installs and service containers.
A work repo may already have its own build entry point (a Gradle wrapper,
`mvn`, `just`, an org Makefile): use it and map its commands to the same
targets rather than replacing it.

## Reproducible artifacts, idempotent builds and clean runners

When a project packages toolchains or binaries for distribution (sections 9
and 11 of `ENGINEERING_STYLE.md`):

- **Pin the inputs.** Base package snapshot (`UBUNTU_SNAPSHOT_ID` or the
  distro equivalent), `SOURCE_DATE_EPOCH`, git sources by full commit SHA
  (never a tag alone), and source/sdist SHA256 digests in the build config
  instead of fetching them from registry APIs at build time.
- **Relocatable native artifacts.** Normalize `rpath` to relative paths (for
  example `$ORIGIN/../lib` on Linux) so the artifact never falls back to host
  libraries, and fail loudly instead of masking a missing native library copy
  with `|| true`.
- **Deterministic tarballs.** Sorted entries, fixed mtimes, numeric
  `root:root` ownership, compressed with `zstd -T1` at a pinned level or
  `gzip -n` when zstd is unavailable (no timestamp in the header), next to a
  `MANIFEST.txt` with inputs and versions.
- **Idempotent build scripts.** Every build step is guarded by a marker file
  so a rerun skips completed work.
- **Clean-runner verification.** Where artifacts are distributed, CI builds
  from a clean runner (no pre-warmed caches), packages, extracts into an
  isolated path and runs a minimal runtime smoke test.

## Checks per stack

| Stack | test | lint + audit | bench |
|---|---|---|---|
| Go | `go test -race ./...` | `go vet ./... && govulncheck ./...` | `go test -bench=. -benchmem -count=10 ./...` |
| Rust | `cargo test` | `cargo clippy -- -D warnings && cargo audit` | `cargo bench` |
| Elixir | `mix test` | `mix deps.audit && mix sobelow` | Benchee script |
| Python | `pytest` | `pip-audit && bandit -r <pkg>` | `pytest --benchmark-only` |
| JS/TS | test runner | `npm audit --audit-level=high` | `vitest bench` |
| C | tests under sanitizers | `-fsanitize=address,undefined` build + run | `hyperfine` on the binary |
| Java | `mvn test` / `./gradlew test` (jcstress for concurrency) | `mvn verify` (Checkstyle, SpotBugs, Spotless) + `osv-scanner` or OWASP dependency-check | JMH |

Notes for work stacks:

- Use the build tool the project already has (`mvn` or the Gradle wrapper);
  do not introduce the other one.
- `mvn verify` only runs Checkstyle, SpotBugs or Spotless if the POM declares
  them. If the project has none, check what the org uses before adding them.
- OWASP dependency-check downloads NVD data (needs an API key in CI, is
  rate-limited and slow) and may be blocked on a corporate network.
  `osv-scanner` is a separate binary. Both are network calls: prefer the
  org's existing dependency scanner if there is one.
- Java benchmarks are not part of normal builds; add JMH only when
  performance is a real criterion, and keep the harness out of `src/main`.

Stress and concurrency are part of the gate, not a separate party trick:
run race detectors (`-race`, TSan), Java concurrency tests (jcstress), run C
under ASan/UBSan, and repeat timing-sensitive work (`-count=10`) when
measuring. An audit is two scans, dependencies and code, both run on every
change.

## Benchmarks

- Keep the baseline in `docs/bench/`: raw output plus machine, OS and date.
- Compare against it. Update the baseline only in a commit that says why.
- Report only numbers from runs that happened. No estimates.
- A regression beyond the task's threshold is a failure.
- `bench` exists only where performance matters; do not invent a benchmark
  for a repo that has no performance criteria.

## Performance and operations checks (sections 10 and 11)

Quality gates also mean the rules in `ENGINEERING_STYLE.md` sections 10 and 11.
Run these as an audit, never as opinion:

- **Measure first.** Profiler before any change: `go test -bench` +
  `pprof`, `cProfile`/`py-spy`, `EXPLAIN ANALYZE` + `pg_stat_statements`,
  Lighthouse or a browser trace. Baselines in `docs/bench/` with machine, OS
  and date; before/after numbers only from real runs.
- **Review order**: asymptotic complexity, I/O and N+1 inside loops (batch
  them; single-flight or stale-while-error on hot caches), excessive
  allocations, memory locality, then lock contention (cache padding such as
  `cpu.CacheLinePad` only with measured contention).
- **Allocation, layout and fast-path hygiene (only when profiled)**: reuse
  buffers/objects via pools (e.g. `sync.Pool`) only where a profile shows
  allocation pressure; reset slices in place (`s = s[:0]`) or sort in place
  instead of reallocating; order struct fields to avoid alignment padding;
  keep heavy error construction off the happy path; avoid interface
  indirection that causes heap escapes on hot paths. Each needs a benchmark
  before/after; drop it when there is no observable impact.
- **SQL hygiene**: sargable predicates (no function wrapping an indexed
  column), no implicit type conversion in `WHERE`/`JOIN`, no `SELECT *` on hot
  paths, indexes from real plans rather than guesses, short transactions, and
  fresh planner statistics after bulk loads.
- **External I/O**: explicit HTTP client timeouts (never a bare default
  client), bounded reads (`max + 1`, fail past the cap instead of truncating
  silently), the same for key/config files.
- **Network, pools and backpressure**: reuse HTTP/DB/RPC clients and pools
  across requests (never create one per call); always drain and close response
  bodies so connections return to the pool; size pool limits for expected
  concurrency (`MaxIdleConnsPerHost`, `reqwest`/`httpx`/Finch pools). On
  long-lived connections (SSE, WebSocket, gRPC, raw TCP/UDP) tie every
  reader/writer task to the root/request context, avoid unbounded
  per-connection buffers, and bound internal queues so overload triggers fast
  failure or load shedding instead of OOM. In CPU-limited containers verify
  runtime concurrency matches the quota (`GOMAXPROCS`, gunicorn/BEAM worker
  count). Pick the transport for the problem: raw TCP for custom framing,
  HTTP/2 for multiplexed APIs, gRPC for typed service-to-service streams,
  QUIC/HTTP/3 only when UDP and head-of-line blocking justify the trade-off.
- **HTTP server**: `ReadHeaderTimeout`, `ReadTimeout`, `IdleTimeout`; omit
  `WriteTimeout` only for long-lived streams and comment why.
- **Graceful shutdown**: capture `SIGINT`/`SIGTERM`, cancel the root context,
  drain in-flight requests with a bounded shutdown context, close pools and
  queue connections.
- **Health**: `/healthz` (liveness, no dependencies) and `/readyz` (readiness,
  checks DB/broker, 503 when down), both unauthenticated.
- **Rate limiting**: per-IP token bucket on everything reachable without auth
  and on expensive authenticated routes, keyed after trusted-proxy handling;
  429 with `Retry-After`; idle-entry eviction; shared state when running more
  than one instance.
- **Lists**: filter and paginate in the database, validate `limit` bounds
  (400 when invalid or documented clamp), unique `ORDER BY` tie-breaker.
- **Containers**: multi-stage Dockerfile, non-root user, explicit
  `.dockerignore` excluding secrets.
- **Audit output**: separate objective fixes from changes that need a
  benchmark/profiler first, say what to measure, never invent numbers, and
  report only real build/vet/lint/test output.

## SBOM and vulnerability scan

- Generate one: CycloneDX JSON, `syft dir:. -o cyclonedx-json=sbom.cdx.json`.
- Scan it with `grype`, failing on high or critical, lower severities as
  warnings only.
- Run it on every push, attach it to every release, and re-scan it weekly.
- The weekly run is the point: new CVEs are published against dependencies
  nobody touched, so last month's green build says nothing about today. It
  scans the SBOM, not the source, so the job needs no toolchain.
- An SBOM lists dependencies and versions only, so it is safe to publish
  in a personal repo. In a work repo, treat it as internal unless the org
  says otherwise. Never commit secrets.
- Every scanner here queries external vulnerability data. On a restricted
  network or with no outbound access, say the scan could not run instead
  of reporting green.

## CI workflow

A single GitHub Actions workflow, no deploy pipeline. For a work repo on
GitHub this is the shape, but confirm the org allows third-party actions:
`anchore/sbom-action` and `anchore/scan-action` are not org-verified; only
use them where approved, pin actions to a commit SHA if the org requires
it, otherwise translate the same steps to the team's CI:

- triggers: `push` on main, `pull_request`, `release: published`,
  `schedule` (weekly) and `workflow_dispatch`;
- `permissions: contents: read` at the top; only the SBOM job gets
  `contents: write`, and only to attach the SBOM on release events;
- `test` job (guard `if: github.event_name == 'push' ||
  github.event_name == 'pull_request'`) runs `make test`, then `make lint`,
  then `make audit` as separate steps so the log shows which stage failed;
- `sbom` job runs on every event: `anchore/sbom-action` (cyclonedx-json,
  artifact upload, release asset) then `anchore/scan-action` with
  `severity-cutoff: high` and `fail-build: true`;
- the YAML gets the same dense WHY comments as source code, e.g. explaining
  the weekly schedule above.

Template: [`references/ci.yml`](references/ci.yml).

## Where a change is done

1. `make check` passes.
2. If the task has performance criteria, `make bench` is within threshold.
3. No secrets in the diff, `sbom.cdx.json` not committed (CI uploads it as
   an artifact).

## Defaults I use (personal repos only, not for work)

- Commits: lowercase prefix (`impl:`, `fix:`, `chore:`, `docs:`, `perf:`,
  `style:`, `copy:`), imperative subject, descriptive body. No co-author
  or AI attribution lines.
- License: only AGPL-3.0 (shown apps and services), CC BY 4.0 (content,
  notebooks, scripts, demos) or BSD-3-Clause (BSD-tradition systems
  software). Private/client work carries no license. Added as its own
  isolated commit, `chore: add LICENSE`.
- No badges, no issue/PR templates, no CODEOWNERS.
- Trunk-based, short-lived branches. Bigger solo work uses
  `development`/`testing` branches.
