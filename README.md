# skills

Agent skills I wrote for my own setups, published so others can read or reuse them.

## What is here

| Path | What it does | Runs on |
|---|---|---|
| [`tex-docs/`](tex-docs/SKILL.md) | TeX-first documents: write the `.tex` source, then derive the PDF with tectonic or the DOCX with pandoc | any agent with a shell |
| [`web-search/`](web-search/SKILL.md) | Web search through DuckDuckGo Lite with the fetch tool, pick results, read the primary sources, cite | pi |
| [`open-webui/web-search/`](open-webui/web-search/SKILL.md) | The same skill with server notes: SearXNG through `search_web` and `fetch_url`, arXiv API | Open WebUI |
| [`quality-gates/`](quality-gates/SKILL.md) | CI quality gates: test, lint and audit every change, race/stress and benchmarks vs a baseline, CycloneDX SBOM scanned with grype on push, release and weekly, plus performance and operations checks (measure-first, query hygiene, timeouts, shutdown, health, rate limiting, bounded lists), all through a portable Makefile | any repo with GitHub Actions |
| [`style-profile/`](style-profile/SKILL.md) | Builds an `ENGINEERING_STYLE.md`-style profile of a developer from their repos, git history and writing, with permission asked first and confidence plus evidence on every finding | any agent |

## Install

pi, per user:

```sh
mkdir -p ~/.pi/agent/skills
cp -r tex-docs web-search ~/.pi/agent/skills/
```

Open WebUI: upload `open-webui/web-search/SKILL.md` as a skill.

## Notes

- `tex-docs` expects `tectonic` and `pandoc` on `PATH`. tectonic is the PDF
  engine (XeTeX); pandoc turns the TeX into DOCX.
- `web-search` needs a `fetch` tool that returns markdown and accepts
  `max_length`. No API key, no browser. If your harness names the tool
  differently, adjust the name in the skill.
- The Open WebUI variant uses the built-in `search_web` and `fetch_url`
  tools, available when Web search is on in the chat. The backend is a
  SearXNG instance, public or self-hosted, whichever the server is
  configured with.
- `quality-gates` comes with a workflow, [`quality-gates/references/ci.yml`](quality-gates/references/ci.yml),
  and a Makefile, [`quality-gates/references/Makefile`](quality-gates/references/Makefile).
  Both fail on purpose until the stack commands are filled in, so an
  unedited template never looks green. The skill checks work context first:
  in an employer or client repo, company policy on tools, CI platform,
  licenses and artifact publishing wins over the personal defaults.

## License

[CC BY 4.0](LICENSE), see `LICENSE`.
