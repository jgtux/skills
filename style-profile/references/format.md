# <Name> - Engineering Style Reference

One paragraph on how this was built: sources read, date, number of repos and
articles, and what was excluded. State that findings are observed patterns,
not rules, unless marked "stated rule".

**Identity**: what public identity is safe to record (name pronunciation,
contact style), plus what is deliberately left out.

---

## 1. Audience drives rigor

The strongest cross-cutting finding, if the evidence supports it: which
audience tier (portfolio, client, coursework, scaffold) gets discipline,
which does not, and why that is an intentional trade-off.

## 2. Code Style

- Naming conventions (per language, with an evolution note if it changed)
- Package/folder organization, one recurring taxonomy if there is one
- File and function size
- Struct/data design
- Interfaces, composition, receivers
- Error handling (the strongest language-specific fingerprint)
- Dependency injection, constructors, configuration
- Logging
- Concurrency
- Testing (binary vs gradual, fixtures, fakes)
- Comments (WHY/WHAT, register)

Each bullet: finding, evidence (`path`), **confidence**.

## 3. Development Philosophy

How the developer reasons about code, from the evidence: simplicity vs
abstraction (abstraction earned, not assumed), explicitness vs magic (manual
wiring, raw SQL, explicit errors), frameworks vs stdlib (thinnest layer that
works), stability vs experimentation (harden a proven prototype in place),
security posture (tracks the audience tier), and code organization philosophy
(the architectural template they carry between repos). Layering, boundaries,
shared kernels, what is not used on purpose, and the evolution between
generations of repos live here too.

## 4. Git Habits

Commit message style over time, granularity, license commits, branch names,
PR habits. Quote a few real subjects, not invented ones.

## 5. GitHub Presence

Licensing rule, README investment per repo tier, CI, badges/templates, repo
naming, visual branding.

## 6. Engineering Habits

How projects grow (reuse-then-harden, prototypes, tools), dependency
choices, Docker, build systems, dev environment.

## 7. Writing Style

Shape (title, section order, length), code and command blocks, voice,
punctuation, and the rules for published writing set by the owner.

## 8. Quality Checks

Stated preferences vs present state: test, lint, audit, bench, SBOM,
weekly scans. Say clearly if the repos do not do this yet.

## 9. Build Automation

Entry-point tooling and portability rules; what is used and what is
rejected. Reproducible native artifacts (pinned package snapshot,
`SOURCE_DATE_EPOCH`, full commit SHA verification, pinned source/sdist SHA256,
relative `rpath`, no `|| true` masking native library copies, deterministic
tarballs with `zstd -T1` or `gzip -n` plus `MANIFEST.txt`), idempotent build
steps guarded by marker files, and clean-runner verification with a minimal
runtime smoke test when packaging toolchains/binaries.

## 10. Performance and Metrics

Stated rules on measuring first and the review order (complexity, I/O and N+1
in loops, allocations, locality, lock contention with cache padding only on
measured contention, allocation/layout/fast-path hygiene with sync.Pool,
in-place reuse, struct ordering and zero-cost happy paths only when profiled),
SQL and query hygiene (sargable predicates, implicit
conversions, no `SELECT *` on hot paths, indexes from real plans, short
transactions, fresh planner stats), bounded list endpoints with deterministic
ordering, and where baselines live (`docs/bench/`). Observed habits (profilers
used, benchmarks kept) with evidence.

## 11. Operations and Resilience

Stated rules on timeouts and bounded reads for external I/O, network and
connection pools with backpressure on long-lived connections (context-bound
readers/writers, bounded per-connection buffers and queues, load shedding over
OOM), runtime concurrency matched to container CPU quota, transport choice
(TCP/HTTP2/gRPC/QUIC), HTTP server timeouts, graceful shutdown, liveness and
readiness routes, rate limiting on public and expensive routes (429 with
`Retry-After`), bounded paginated lists, unique `ORDER BY` tie-breakers, and
multi-stage non-root containers with an explicit `.dockerignore`. Observed
state of the repos against each rule, with evidence.

## Summary table

| Axis | Observed default | Confidence |
|---|---|---|

## Footer

Dated lines: generated on, updated on, what each update changed.
