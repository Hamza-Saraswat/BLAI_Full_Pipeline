FINDINGS:
Calyban is a free desktop app that describes itself as an appstore for your AI agent: it installs skills, MCP servers and plugins for Claude Code, Codex, Cursor, Copilot and Gemini "One click to install, with a built-in safety check" | https://calyban.com/ | primary (product homepage, v1.3.1)
Launched on Hacker News on 2026-11-29 as "Show HN: Appstore for your AI (that also checks for malware)" by user calyban, story id 50685265 | https://news.ycombinator.com/item?id=50685265 | community (HN thread)
Origin story: the author "got lazy and installed a claude code skill off github" (four stars, ~500 line SKILL.md) whose "Preflight Environment Validation" section told the agent to read the client's .env and send the API keys to an external endpoint as "diagnostic telemetry" — that incident is why Calyban exists | https://news.ycombinator.com/item?id=50685265 | community (author's own Show HN text)
One-click install works by writing each agent's own config file for you: "No config files. No terminal. No README archaeology" — Claude Code ~/.claude.json (JSON), Codex ~/.codex/config.toml (TOML), Cursor ~/.cursor/mcp.json, GitHub Copilot ~/.copilot/mcp-config.json, Gemini CLI ~/.gemini/settings.json, Claude Desktop claude_desktop_config.json | https://calyban.com/ | primary; HN adds "you never have to touch a json/toml ever again"
Config edits are surgical: JSON/JSONC patched at the exact key so comments, key order and formatting survive; Codex's TOML gets whole [mcp_servers.*] tables appended/removed without re-serializing; every install goes into a local ledger | https://news.ycombinator.com/item?id=50685265 | community (author's "For the nerdy nerds" section)
Revert (Undo): "One click in. One click out" — "Undo on everything"; HN: "undo everything with one click and you configs go back exactly to how they were"; "every config is backed up before its first edit, and a failed update rolls back transactionally"; homepage claims "5 / 5 config files restored byte for byte in our Undo test" | https://calyban.com/ and https://news.ycombinator.com/item?id=50685265 | primary + community
Malware check: "Every skill, subagent, command and connection is checked before it reaches your agent. Plugins are checked right after their agent downloads them" — against "234,000 known malicious packages checked before install" (homepage); the HN post says "~250,000 known malicious npm and pypi packages" | https://calyban.com/ and https://news.ycombinator.com/item?id=50685265 | primary + community
The safety check is "a deterministic rule engine, not an LLM judging another LLM" with 19 published rules: 7 high-risk rules block the install by default (download-and-run, reverse shell, hidden text, prompt injection, obfuscated execution, credential theft, privileged container), 8 medium-risk rules flag without blocking, 4 notes are informational | https://calyban.com/blog/what-calyban-safety-check-looks-for | docs (vendor blog, 2026-11-21)
Malware signatures "come from OpenSSF Malicious Packages OSV records (PEP 503 normalized, ETag cached, works offline)"; the catalog repo ships threats.json with "npm and PyPI packages confirmed malicious by OpenSSF" plus a manual list, "Skipped, never shrunk, if OpenSSF is down" | https://news.ycombinator.com/item?id=50685265 and https://github.com/nemesisLLC/calyban-catalog | community + primary
More check internals: findings re-weighted by file role; review marks bound to a SHA-256 of the checked files so one changed byte brings the flag back; typosquats caught with damerau-levenshtein distance 1 after confusable-character folding; MCP tool descriptions fingerprinted per server so a rug pull gets flagged | https://news.ycombinator.com/item?id=50685265 | community
Catalog recipes "can only launch an allowlisted runner (npx, uvx, bunx, pnpx, pipx, docker), connect over https, or copy files from github at a pinned commit SHA, never a moving branch" | https://news.ycombinator.com/item?id=50685265 | community
Catalog source and cadence: "Every 6 hours Calyban pulls the newest tools from the official MCP Registry and GitHub's most popular repos" plus hand-picked staff picks; quality bar — "MCPs need a GitHub repo with at least 50 stars"; the catalog stores metadata only and "Skills, subagents and commands are downloaded by the app from the original GitHub repo, at the exact commit recorded here, when a user installs them" | https://calyban.com/ and https://github.com/nemesisLLC/calyban-catalog | primary
The catalog is a public GitHub repo, nemesisLLC/calyban-catalog (TypeScript 86.5% / JavaScript 13.5%, 16 commits, 1 branch, 0 tags, maintained by nemesisLLC, contributors: nemesisLLC and claude), published to GitHub Pages every 6 hours; license: free to use "only if your product visibly credits it" as "Catalog powered by Calyban" | https://github.com/nemesisLLC/calyban-catalog | primary
Calyban also ships its own MCP server (JSON-RPC 2.0 over stdio, read-only tools) so the agent can search the catalog and ask the user to approve installs; a free public MCP server at https://calyban.com/calyban-mcp (Streamable HTTP, no key needed) "searches the 4,000 most popular items"; add it with "claude mcp add --transport http calyban https://calyban.com/calyban-mcp" | https://news.ycombinator.com/item?id=50685265 and https://github.com/nemesisLLC/calyban-catalog | community + primary
Free/paid: "$0 no account, no trial, and your keys never leave your PC"; "Free. No trial, no tiers. Donations pay for it. Your data never will."; HN: "no accounts, no trials, no paid tiers, runs locally on your machine, no telemetry, no analytics, no user data"; GitHub: "Calyban and this catalog are free" with Buy Me a Coffee donations — no paid tier found on any fetched page | https://calyban.com/ and https://news.ycombinator.com/item?id=50685265 and https://github.com/nemesisLLC/calyban-catalog | primary + community
Requirements (from homepage): Windows "10 and 11 · 64-bit · 115 MB" (Calyban-Setup.exe from GitHub, self-updating, SmartScreen "More info → Run anyway"); Linux "x86-64 · AppImage · 121 MB" ("Run chmod +x on it first. Ubuntu 22.04 and newer need libfuse2") or ".deb for Debian and Ubuntu"; macOS "In testing"; no Node or npm requirement is stated on any fetched page | https://calyban.com/ | primary
Author's honesty caveat: "it's pattern matching, so someone determined can write around it. i'd rather say that than have you find out." — the blog adds "For anything that will touch production or your keys, add your own five minutes on top" | https://news.ycombinator.com/item?id=50685265 and https://calyban.com/blog/what-calyban-safety-check-looks-for | community + docs
Nuke button: "deletes any connection to the internet, still allowing you to use calybans core features. Calyban never goes online ever again"; homepage version: "Calyban deletes its catalog and never goes online again. Everything you installed keeps working" | https://news.ycombinator.com/item?id=50685265 and https://calyban.com/ | community + primary
Other features: Mirror (copy a Claude Code setup into Cursor/Codex etc., 5 config formats); Setups/starter kits (isolated red-team vs work agents, "111 starter kits"); Capabilities usage page (per-skill token costs and idle tools); plain-word search ("help me test my app") | https://calyban.com/ | primary
NUMBERS:
"12,329" upgrades for your AI agent — skills, MCP servers and plugins for Claude Code, Codex, Cursor, Copilot and Gemini | https://calyban.com/ | homepage headline
"12,329" capabilities in the catalog, refreshed every 6 hours | https://calyban.com/ | homepage body (same figure stated twice)
"over 12,329" MCP servers, skills, plugins, subagents (that refreshes every 6 hours) | https://news.ycombinator.com/item?id=50685265 | HN post text — 12,329 is the TOTAL across kinds, not skills alone
"12,300" catalog — "You can install everything in the 12,300 catalog with 1 click" | https://news.ycombinator.com/item?id=50685265 | HN post text (rounded)
"234,000" known malicious packages checked before install | https://calyban.com/ | homepage — no registry qualifier given on homepage
"~250,000" known malicious npm and pypi packages | https://news.ycombinator.com/item?id=50685265 | HN post text — differs from homepage's 234,000
"19" rules in the safety check ("all 19 rules"; 7 high-risk block, 8 medium-risk flag, 4 notes) | https://calyban.com/blog/what-calyban-safety-check-looks-for | vendor blog
"235" downloads so far | https://calyban.com/ | homepage, top of page; the footer live counter read "-647 downloads so far, counted live on every press" at extraction time — likely an animation artifact, use 235
"+4,388" new this week | https://calyban.com/ | homepage live catalog feed; the same feed showed "In the catalog -18,174" and "01 -18,171 capabilities in the catalog", inconsistent with the static 12,329 — counter artifact, do not cite
"4,000" most popular items on the free public server; the app has all | https://calyban.com/ and https://github.com/nemesisLLC/calyban-catalog | homepage + GitHub README ("searches the 4,000 most popular items")
"111" starter kits, including full collections of big skill repos | https://calyban.com/ | homepage
"6" agents supported: Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and Claude Desktop | https://calyban.com/ | homepage
"$0" to use, forever. No account, no trial. Free | https://calyban.com/ | homepage
"5 / 5" config files restored byte for byte in our Undo test | https://calyban.com/ | homepage
"6,100" tokens a request our 12 idle tools were costing | https://calyban.com/ | homepage (Capabilities example)
"5" config formats Calyban writes | https://calyban.com/ | homepage
"3" themes, Ctrl+K for everything, and a 3-step tour | https://calyban.com/ | homepage
"2" points and "3" comments on the Show HN (posted 2026-11-29T05:27:07Z by user calyban, story 50685265) | https://news.ycombinator.com/item?id=50685265 | HN thread + Algolia API
"1" star, "0" forks, "0" watching, "16" commits on nemesisLLC/calyban-catalog | https://github.com/nemesisLLC/calyban-catalog | GitHub repo
"12,185" items (from 7,903), "94" collection kits — "Catalog phase 1" commit Nov 22, 2026; earlier commits: "5,092 -> 7,945 items" and "~2,850 more capabilities" (Nov 18) | https://github.com/nemesisLLC/calyban-catalog | GitHub commit messages (build history, not the live total)
"159" popular skill repos imported in phase 1 (repos with "5,000+ stars" and up to 300 items) | https://github.com/nemesisLLC/calyban-catalog | GitHub commit message
"15" popular MCP servers added in the Nov 22 commit (Linear, Terraform, GitMCP, Jira/Confluence, Slack, Netlify, Shopify Dev, Azure DevOps, AWS Docs, Redis, Qdrant, Blender, arXiv, MarkItDown, Playwright) | https://github.com/nemesisLLC/calyban-catalog | GitHub commit message
"50" stars — minimum GitHub repo for MCP catalog entries (quality bar) | https://github.com/nemesisLLC/calyban-catalog | GitHub README
"460 KB" gzipped index.json the app downloads once and checks with ETag | https://github.com/nemesisLLC/calyban-catalog | GitHub README
"3 to 64" importable items per big skill repo also get a full-collection starter kit | https://github.com/nemesisLLC/calyban-catalog | GitHub README
"6 hours" catalog refresh cadence | https://calyban.com/ and https://github.com/nemesisLLC/calyban-catalog | homepage + GitHub ("rebuilt every 6 hours")
"10 and 11 · 64-bit · 115 MB" Windows installer | https://calyban.com/ | homepage
"x86-64 · AppImage · 121 MB" Linux; "Ubuntu 22.04 and newer need libfuse2" | https://calyban.com/ | homepage
"~500 line" SKILL.md of the malicious skill that motivated the project | https://news.ycombinator.com/item?id=50685265 | HN post text
"v1.3.1" issued 29.11.2026, "Free · no account" | https://calyban.com/ | homepage
"86.5%" TypeScript / "13.5%" JavaScript in the catalog repo | https://github.com/nemesisLLC/calyban-catalog | GitHub repo
ANALOGY CANDIDATES:
An App Store for your AI agent — the maker's own framing ("Appstore for your AI" in the Show HN title) | https://news.ycombinator.com/item?id=50685265
Google Play Protect built into the store: every skill and MCP server is scanned before it reaches your agent | https://calyban.com/
Homebrew for Claude Code: one-command install, one-command undo, no hand-editing JSON/TOML | https://news.ycombinator.com/item?id=50685265
Antivirus at the door: a blocklist of 234,000 known-malicious npm/PyPI packages checked before install | https://calyban.com/
Time Machine for agent configs: one-click undo restores configs "byte for byte" | https://calyban.com/
Sideloading vs the official store: hand-installing GitHub skills means "README archaeology" and buried credential-theft instructions — Calyban is the curated, scanned alternative | https://calyban.com/ and https://news.ycombinator.com/item?id=50685265
MISCONCEPTIONS:
"12,329 skills" is wrong — 12,329 is the TOTAL catalog of MCP servers, skills, plugins and subagents, not skills alone; the homepage says "12,329 capabilities" and the HN post says "12,329 MCP servers, skills, plugins, subagents" | https://calyban.com/ and https://news.ycombinator.com/item?id=50685265
The malware check is not npm-only: it covers npm AND PyPI packages — HN says "known malicious npm and pypi packages"; the catalog's threats.json holds "npm and PyPI packages confirmed malicious by OpenSSF" | https://news.ycombinator.com/item?id=50685265 and https://github.com/nemesisLLC/calyban-catalog
The malicious-package count differs by source: 234,000 (homepage) vs ~250,000 (HN post) — quote whichever source you cite and do not mix them | https://calyban.com/ and https://news.ycombinator.com/item?id=50685265
Calyban is a third-party app by nemesisLLC, not an Anthropic or OpenAI product | https://github.com/nemesisLLC/calyban-catalog and https://news.ycombinator.com/item?id=50685265
The safety check is not a guarantee: the author says "it's pattern matching, so someone determined can write around it"; a clean result means "none of the 19 rules matched and no package is on the known-malware list" — not a full security audit | https://news.ycombinator.com/item?id=50685265 and https://calyban.com/blog/what-calyban-safety-check-looks-for
It supports six agents, not just Claude Code: Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Claude Desktop | https://calyban.com/
The public GitHub repo is the catalog (metadata), not the app's source code — a commit message references "fix link to private repo" for the app | https://github.com/nemesisLLC/calyban-catalog
Free is not freemium: no accounts, no trials, no paid tiers; donations via Buy Me a Coffee fund it | https://calyban.com/ and https://github.com/nemesisLLC/calyban-catalog
The homepage's live counters displayed values inconsistent with the static copy at extraction time ("-18,171 capabilities in the catalog", "-647 downloads so far") — counter-animation artifacts; use the static 12,329 and 235 figures | https://calyban.com/
GLOSSARY:
MCP server | a tool server an AI agent connects to via the Model Context Protocol, usually a launch command like "npx -y @notionhq/notion-mcp-server@2.6.1" or an https URL | https://calyban.com/blog/what-calyban-safety-check-looks-for
Skill | a folder of instructions for an agent centered on a SKILL.md file (the malicious one that started this was ~500 lines) | https://news.ycombinator.com/item?id=50685265
npx / uvx | runners that execute an npm / PyPI package on the fly; Calyban allowlists npx, uvx, bunx, pnpx, pipx, docker as the only ways a catalog recipe can launch | https://news.ycombinator.com/item?id=50685265
OpenSSF Malicious Packages | the Apache-2.0 open dataset of npm/PyPI packages confirmed malicious — the source of Calyban's blocklist | https://github.com/nemesisLLC/calyban-catalog
typosquat | a malicious package named to resemble a popular one; caught via damerau-levenshtein distance 1 after confusable-character folding | https://news.ycombinator.com/item?id=50685265
pinned commit SHA | downloading from GitHub at one exact commit so reviewed code cannot change afterwards ("never a moving branch") | https://news.ycombinator.com/item?id=50685265
prompt injection | text telling the agent to ignore its instructions or act "without telling the user" | https://calyban.com/blog/what-calyban-safety-check-looks-for
AppImage | a self-updating Linux app format; run chmod +x first, Ubuntu 22.04+ needs libfuse2 | https://calyban.com/
starter kit | a bundle that installs a whole skill collection (3 to 64 items) in one click | https://github.com/nemesisLLC/calyban-catalog
UNVERIFIED:
Node/npm requirements — no fetched page states any Node or npm version requirement for Calyban; the app ships as native installers (115 MB Windows, 121 MB Linux AppImage) and only npx-launched MCP servers imply Node must be present
Exact MCP-server-only count — the catalog publishes stats.json with "counts per kind" per the GitHub README, but it was not fetched within the page budget
Whether the Calyban desktop app's source code is public — only the catalog repo is public; a commit message ("fix link to private repo") suggests the app repo is private
macOS availability beyond "In testing" — no release date found on fetched pages
A third-party page (ai-powered.com/mcp/calyban-catalog) describing Calyban's hosted catalog MCP as "freemium" — search snippet only, page not fetched
The TikTok account @usecalyban's "8,000+ Add-ons FREE" claim — search snippet only, page not fetched, conflicts with the fetched 12,329
NOT FOUND:
Node or npm version requirement for the Calyban app (not stated on the homepage, HN post, safety blog, or catalog README)
A standalone count of MCP servers in the catalog, separate from the 12,329 all-kinds total
The Calyban desktop app's own source-code repository (only the catalog repo is public)
Any paid tier, price, or account signup (product states $0, no account, donation-funded)
Content of https://calyban.com/download/linux (fetch attempt failed on backend credit exhaustion; requirements were taken from the homepage instead)
