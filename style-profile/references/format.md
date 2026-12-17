# <Name> — Engineering Style Reference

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

## 3. Architecture

Layering, boundaries, shared kernels, what is not used on purpose, and the
evolution between generations of repos.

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
rejected.

## Summary table

| Axis | Observed default | Confidence |
|---|---|---|

## Footer

Dated lines: generated on, updated on, what each update changed.
