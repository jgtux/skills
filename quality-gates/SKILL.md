---
name: quality-gates
description: Set up and run a repo's quality gates: test, lint and audit (vulnerability scan) on every change, race/stress checks and benchmarks compared to a committed baseline, and a CycloneDX SBOM scanned with grype on every push, release and weekly. Also the portable Makefile every gate goes through. Use when adding CI, a Makefile, an SBOM, vulnerability scanning, benchmarks, or when a change must pass test/lint/audit before it is done.
source: original (ENGINEERING_STYLE.md sections 8 and 9, plus the project template CI and Makefile)
---

# Quality gates

A change is not done until `make check` (test + lint + audit) passes.
Performance work also needs `make bench` within the threshold against the
baseline in `docs/bench/`. The repo ships a CycloneDX SBOM that is scanned
for CVEs on every push, every release, and weekly. All of it goes through
`make`, so a human, an agent and CI run the same commands and cannot drift.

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

## SBOM and vulnerability scan

- Generate one: CycloneDX JSON, `syft dir:. -o cyclonedx-json=sbom.cdx.json`.
- Scan it with `grype`, failing on high or critical, lower severities as
  warnings only.
- Run it on every push, attach it to every release, and re-scan it weekly.
- The weekly run is the point: new CVEs are published against dependencies
  nobody touched, so last month's green build says nothing about today. It
  scans the SBOM, not the source, so the job needs no toolchain.
- An SBOM lists dependencies and versions only, so it is safe to publish
  with the repo. Never commit secrets.

## CI workflow

A single GitHub Actions workflow, no deploy pipeline:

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

## Defaults I use (optional house rules)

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
