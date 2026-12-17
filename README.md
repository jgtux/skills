# skills

Agent skills I wrote for my own setups, published so others can read or reuse them.

## What is here

| Path | What it does | Runs on |
|---|---|---|
| [`tex-docs/`](tex-docs/SKILL.md) | TeX-first documents: write the `.tex` source, then derive the PDF with tectonic or the DOCX with pandoc | any agent with a shell |
| [`web-search/`](web-search/SKILL.md) | Web search through DuckDuckGo Lite with the fetch tool, pick results, read the primary sources, cite | pi |
| [`open-webui/web-search/`](open-webui/web-search/SKILL.md) | The same skill with server notes: SearXNG through `search_web` and `fetch_url`, arXiv API | Open WebUI |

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

## License

[CC BY 4.0](LICENSE), see `LICENSE`.
