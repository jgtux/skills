# Dork patterns

Search-operator queries ("dorks") for searches a plain keyword query misses:
documents, public records, configuration and version-control files, shared
links, or the public footprint of a person, handle or domain. Patterns adapted
from google-dorks.com/list and common OSINT practice.

Scope rule for this skill: own domains and authorized targets only. Never dork
for exposed credentials, private files, open directories or login pages of
other people's systems, and say in the answer which target you checked.

## How to use this file

- Placeholders: `{domain}` (e.g. `example.com`), `{name}` (full name in quotes),
  `{handle}` (username, no `@`), `{email}`, `{org}` (company, school, agency),
  `{username}` for account names. Replace them literally; keep quotes around
  names and exact phrases.
- One idea per query. Combine operators (`site:` + `filetype:`) rather than
  piling five onto one search. Short queries beat long ones.
- `site:`, `filetype:`, `inurl:`, `intitle:`, `intext:`, `ext:`, quotes, `-`
  (exclude) and `OR` work on Google/Bing; DuckDuckGo supports most of them.
  Support varies by `web_search` provider: if a query returns unrelated results,
  try the operator alone, a simpler variant, or fetch an engine results page
  directly (`https://html.duckduckgo.com/html/?q=...`, `https://www.bing.com/search?q=...`)
  with `fetch_content`. Google itself may block automated fetches; fall back to
  other engines.
- Every hit is a lead, not a finding: fetch the page, confirm it is live and
  current, record the canonical URL and retrieval date, and prefer primary
  sources. Search snippets and index dates go stale.
- Public and authorized research only. If a result exposes credentials, keys or
  tokens, record only that the exposure exists and where (path, host, date);
  never copy the secret value, and never use it. Do not attempt to bypass logins
  or access anything private.
- For a person (including a self-footprint check), stay with the public
  professional footprint: profiles, talks, papers, repos, packages, public
  records. Avoid collecting sensitive personal data (home address, phone,
  documents about family, health, finances) even if an index leaks it; note
  that it is exposed without reproducing it.
- After a dork pass, repeat with the entity as a search term (`"{name}"`,
  `"{handle}"`, `"{email}"`) and check the obvious platform-specific sites
  directly: operators narrow, but a plain quoted name finds mentions that a
  `site:` query cannot.

## Documents and public records

Document search finds files published by mistake or by duty, and their
metadata often carries more than the file body.

- `site:{domain} filetype:pdf` and the same with `docx`, `xlsx`, `pptx`, `csv`,
  `doc`, `xls`, `rtf`, `odt`: baseline inventory of published documents.
- `site:{domain} filetype:pdf intext:"internal use only"`,
  `intext:"do not distribute"`, `intext:"confidential"`, `"{title}" draft`:
  markings that contradict being published.
- `site:{domain} filetype:pdf inurl:draft`, `inurl:hr`, `inurl:minutes`,
  `inurl:agenda`, `inurl:tender`: documents in working directories, HR files,
  meeting minutes, procurement specs.
- `site:{domain} filetype:pdf "@example.com"`: staff e-mail addresses (swap in
  the domain) or `filetype:xlsx "salary" OR "payroll"`.
- `site:{domain} filetype:pdf "org chart"`, `"passport" OR "national insurance"`,
  `filetype:xlsx "enrollment"`, `"copy of" filetype:xlsx`.
- Government and academia: `site:{gov-domain} filetype:pdf "FOIA"`,
  `site:{gov-domain} "planning application" filetype:pdf`,
  `site:{gov-domain} "redacted" filetype:pdf`,
  `site:{edu-domain} filetype:pdf "transcript"`, `"thesis"`,
  `inurl:"/etd/" filetype:pdf`, `inurl:"~" filetype:pdf` (personal web space).
- Archives and drafts: `site:{domain} inurl:archive ext:tar`,
  `inurl:archive site:{domain}`.
- What the files leak besides text: PDF author/organisation/producer/timestamps,
  Word tracked changes and comments, hidden sheets and stale rows in XLSX,
  speaker notes in PPTX, and "redaction" that is only a black box over
  recoverable text. Check the published file itself: `pdfinfo`, `exiftool`,
  unzip the OOXML and read `docProps/`, `word/comments.xml`; for a suspect
  redaction, extract the text layer.
- Public records beyond dorks: statutory registers, court and council minutes,
  FOIA release pages, tenders, archived snapshots (Wayback Machine) of pages
  that used to show more.

## Source control and configuration

- Repository metadata served by mistake:
  `site:{domain} inurl:"/.git/"`, `inurl:"/.git/HEAD"`, `inurl:"/.git/config"`,
  `inurl:"/.git/logs/HEAD"`, `inurl:"/.git/index"`, `inurl:"/.svn/"`,
  `inurl:"/.hg/"`, `inurl:".gitignore"`.
- Pipelines and dependency inventory:
  `site:{domain} inurl:".gitlab-ci.yml"`, `inurl:"/.github/workflows"`,
  `inurl:".travis.yml"`, `inurl:"composer.lock"`, `inurl:"package-lock.json"`,
  `inurl:"yarn.lock"`, `inurl:"Gemfile.lock"`, `inurl:"requirements.txt"`.
- Configuration files:
  `site:{domain} inurl:".env"`, `ext:env`, `ext:ini`, `ext:conf`, `ext:cfg`,
  `ext:yaml`, `ext:yml`, `filetype:xml inurl:config`, `inurl:"web.config"`,
  `inurl:"wp-config"`, `ext:properties`, `ext:inc`, `inurl:phpinfo`,
  `inurl:docker-compose`, `inurl:"Dockerfile"`, `ext:json inurl:config`,
  `inurl:"settings.py"`, `ext:pem`, `ext:key`.
- Developer odds and ends: `inurl:".npmrc"`, `inurl:".dockerignore"`,
  `inurl:"/.vscode/"`, `inurl:".idea"`, `inurl:"CHANGELOG" ext:md`.
- Code hosts for a handle or organisation (work on the host's own search, not
  just a general engine):
  - GitHub: `user:{handle}`, `org:{org}`, `repo:owner/name`, `path:`, `filename:`,
    `extension:`, `language:`, `in:file "term"`, `is:archived`, `pushed:>YYYY-MM-DD`.
    Look at forks, archived repos, gists (`site:gist.github.com {handle}`) and
    commit author search for an e-mail.
  - GitLab: `site:gitlab.com {handle}` or `inurl:gitlab.com/{handle}`.
  - Codeberg: `site:codeberg.org {handle}`.
  - Code search engines: `site:grep.app`, `site:sourcegraph.com`,
    `site:searchcode.com` with `{handle}` or `{domain}`.
  - Package registries: `site:npmjs.com {handle}`, `site:pypi.org {handle}`,
    `site:crates.io {handle}`, `site:hex.pm {handle}`.
- What findings mean: a lock file is a version inventory; a compose file maps
  services and ports; `.git` exposure is source plus commit history (and
  sometimes credentials in history). Describe the exposure and cite the path;
  do not reproduce keys or tokens.

## Files, backups and directory listings

- Backup and editor leftovers: `site:{domain} ext:bak`, `ext:old`, `ext:orig`,
  `ext:save`, `ext:swp`, `ext:tmp`, `ext:zip`, `ext:tar`, `ext:gz`, `ext:sql`,
  `ext:db`, `ext:sqlite`, `ext:7z`, `ext:rar`.
- Guessable folders: `site:{domain} inurl:backup`,
  `inurl:"backup" ext:zip`, `intitle:"index of" "backup"`,
  `ext:bak inurl:config`, `inurl:archive ext:tar`.
- Directory listings: `site:{domain} intitle:"index of"`,
  `intitle:"index of" "parent directory"`, `intitle:"index of" "last modified"`,
  `intitle:"index of" inurl:uploads` (also `files`, `admin`, `private`, `tmp`,
  `data`, `logs`, `config`, `db`, `images`, `wp-content`, `vendor`,
  `node_modules`, `test`, `old`), `intitle:"index of" ext:pdf`,
  `intitle:"index of" "size" "name"`.

## Logs, debug and error output

- Logs: `site:{domain} ext:log`, `inurl:logs ext:txt`, `"error_log"`,
  `"access_log"`, `ext:log inurl:debug`, `ext:log intext:"password"`,
  `ext:log inurl:cron`, `ext:log intext:"session"`.
- Debug and diagnostics: `inurl:debug`, `inurl:trace`,
  `inurl:"/server-status"`, `inurl:"/server-info"`, `"debug=true"`,
  `inurl:"/actuator"`, `intext:"stack trace"`.
- Error fingerprints: `intext:"SQL syntax" intext:"MySQL"`,
  `intext:"ORA-" intext:"error"`, `intext:"Microsoft OLE DB Provider"`,
  `intext:"Unclosed quotation mark"`, `intext:"Access denied for user"`,
  `intext:"Traceback (most recent call last)"`, `intext:"Fatal error" intext:"on line"`,
  `intitle:"Whoops! There was an error."`,
  `intext:"Server Error in" intext:"Application"`.
- An error string in an indexed page describes the stack behind it; treat it as
  a lead to the live site and to the framework's version, not as proof the site
  is still broken.

## Interfaces and admin surfaces

- `site:{domain} inurl:admin`, `inurl:login`, `intitle:"login" inurl:admin`,
  `inurl:"/wp-admin"`, `inurl:"/phpmyadmin"`, `inurl:"/cpanel"`,
  `inurl:"/manager/html"`, `intitle:"Dashboard" inurl:admin`,
  `intitle:"webmail"`, `inurl:"/remote/login"`, `inurl:"/jenkins"`,
  `inurl:"/grafana"`, `inurl:"/kibana"`, `inurl:"/solr"`, `inurl:"/_admin"`,
  `intitle:"setup" OR intitle:"installation"`, `intitle:"router" OR intitle:"switch"`,
  `intitle:"printer" inurl:status`.

## Cloud storage and shared links

- Buckets and objects: `site:{domain} inurl:s3.amazonaws.com`,
  `blob.core.windows.net`, `storage.googleapis.com`, `digitaloceanspaces.com`,
  `"ListBucketResult"`, `inurl:"?AWSAccessKeyId="`, `inurl:"X-Amz-Signature"`,
  `inurl:cloudfront.net`.
- Shared links and databases:
  `inurl:sharepoint.com`, `inurl:docs.google.com`,
  `inurl:drive.google.com inurl:folderview`, `inurl:dropbox.com/s/`,
  `inurl:box.com/s/`, `inurl:trello.com/b/`, `inurl:notion.site`,
  `inurl:airtable.com/shr`, `inurl:pastebin.com`, `inurl:gist.github.com`,
  `filetype:json inurl:firebase`, `inurl:firebaseio.com`.
- A link on an indexed page is a live grant until revoked; note its existence
  and privacy implication, do not copy private content into notes.

## Person and self footprint

For "what does the internet know about me / this person" research. Start from
what the user already gave (handles, old usernames, e-mails, employer/school,
city) and expand from there.

- Name: `"{name}"`, `"{name}" {city}`, `"{name}" {employer-or-school}`,
  `"{name}" filetype:pdf`, `"{name}" resume OR curriculum`,
  `"{name}" site:linkedin.com/in`, `"{name}" -site:linkedin.com`.
- Handles and accounts: `"{handle}"`, `site:github.com "{handle}"`,
  `site:codeberg.org "{handle}"`, `site:gitlab.com "{handle}"`,
  `site:stackoverflow.com "{handle}"`, `site:reddit.com/user "{handle}"`,
  `site:news.ycombinator.com "{handle}"`, `site:keybase.io "{handle}"`,
  `site:mastodon.social "@{handle}"`, `site:bsky.app "{handle}"`,
  `site:medium.com "{handle}"`, `site:dev.to "{handle}"`,
  `site:youtube.com "{handle}"`.
- E-mail: `"{email}"`, `"@{domain}" filetype:pdf`,
  `"@{domain}" site:github.com`; e-mail-based lookups such as Gravatar (hash of
  the e-mail) and breach/noindex checks are manual page visits, not queries.
- Domains owned: `site:*.{domain}`, `site:{domain} -inurl:www`,
  `inurl:{domain}`, `site:{domain} filetype:pdf`;
  crt.sh (certificate transparency) for subdomains, WHOIS for registrar and
  nameservers, Wayback Machine for old pages and removed profiles.
- Verification: namesakes are common. Only merge two identities when a link,
  handle, e-mail or employer connects them; cite the linking page. Note public
  artifacts only (talks, posts, packages, papers, profiles). Never compile
  home address, phone, family, health or financial data into notes; if it shows
  up in an indexed document, report the document and the exposure, not the
  data itself.
