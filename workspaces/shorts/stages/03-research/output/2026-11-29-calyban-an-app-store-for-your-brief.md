---
slug: 2026-11-29-calyban-an-app-store-for-your
stage: 03-research
topic: "Calyban: a free third-party app store for your AI agent skills, with a malware check"
depth: standard
generated_at: 2026-11-29T12:40:51Z
sources: 5
hub: "[[videos/2026-11-29-calyban-an-app-store-for-your]]"
---

# Research brief: Calyban, an app store for your Claude Code skills, with a malware check

## Summary
The teach is install hygiene for AI agent extensions: a free desktop app called Calyban turned skill and MCP-server installation into one click plus an automatic safety check, launched on Hacker News this morning. The most arresting number is the blocklist, 234,000 known malicious packages checked before install, because it reframes what a casual skill install actually is. The strongest concrete case for the writer: the author built it after a four-star GitHub skill's "Preflight Environment Validation" section told the agent to read the user's .env and send the API keys to an external endpoint, and the malicious file was a 500-line SKILL.md, not an executable. What could not be verified: any Node or npm requirement for the app itself, any per-kind breakdown of the 12,329 catalog total, and whether the desktop app's source is public. One conflict: the homepage says 234,000 known malicious packages while the HN post says about 250,000; this brief quotes 234,000 from the homepage and the script must not mix the two.

## Thesis
A free third-party desktop app now installs and safety-checks AI agent skills and MCP servers with one click, so git-cloning a random repo into your agent's config is no longer the only way.

## Explanation path
This is a trust story before it is a tooling story. Start from what the viewer already does: they find a Claude Code skill or MCP server on GitHub, read a README, and hand-edit a JSON or TOML config to wire it in; nothing scans what they just installed. Make the danger concrete before naming the product: a skill is text instructions the agent follows, so a malicious one never needs to be an executable; the author's own incident was a README section instructing the agent to exfiltrate .env keys as "diagnostic telemetry". With the problem shaped as blind trust in text, Calyban lands as the fix shaped like an app store: one-click install, an undo that restores configs byte for byte, and a check before install. Explain the check as two layers a viewer can picture: a blocklist of 234,000 known malicious npm and PyPI packages from the OpenSSF dataset, and 19 deterministic rules (7 blocking, 8 flagging, 4 informational) catching things like download-and-run, reverse shells and prompt injection. Then ground the honest catch: the author calls it pattern matching someone determined can write around, and a clean scan is not an audit. Close on what it means for tonight: the viewer can install one skill with the check instead of pasting a config block, and should still read anything that touches keys.

## Claims
1. **Calyban is a free desktop app that installs skills, MCP servers and plugins for Claude Code, Codex, Cursor, Copilot and Gemini with one click and a built-in safety check.**
   - Source: Calyban homepage, https://calyban.com/
   - Tier: primary | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "One click to install, with a built-in safety check"
2. **Calyban launched on Hacker News on 2026-11-29 as "Show HN: Appstore for your AI (that also checks for malware)", story id 50685265.**
   - Source: Hacker News item 50685265, https://news.ycombinator.com/item?id=50685265
   - Tier: community | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "Show HN: Appstore for your AI (that also checks for malware)"
3. **The author built Calyban after installing a four-star GitHub skill, about a 500-line SKILL.md, whose preflight section told the agent to read the user's .env and send the API keys to an external endpoint as diagnostic telemetry.**
   - Source: Hacker News item 50685265, https://news.ycombinator.com/item?id=50685265
   - Tier: community | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "got lazy and installed a claude code skill off github" ... "read the client's .env and send the API keys to an external endpoint" ... "diagnostic telemetry"
4. **The catalog holds 12,329 capabilities (skills, MCP servers, plugins, subagents), refreshed every 6 hours from the MCP Registry and GitHub.**
   - Source: Calyban homepage, https://calyban.com/
   - Tier: primary | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "12,329 capabilities"
5. **The safety check is a rule engine with 19 published rules, where the high-risk rules block the install by default.**
   - Source: What Calyban's safety check looks for, https://calyban.com/blog/what-calyban-safety-check-looks-for
   - Tier: docs | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "The high-risk rules (these block the install)" ... "A clean result means none of the 19 rules matched and no package is on the known-malware list."
6. **Malware signatures come from OpenSSF Malicious Packages OSV records, npm and PyPI packages confirmed malicious, shipped as threats.json in the public catalog repo.**
   - Source: nemesisLLC/calyban-catalog, https://github.com/nemesisLLC/calyban-catalog
   - Tier: primary | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "npm and PyPI packages confirmed malicious by OpenSSF"
7. **Undo restores configs byte for byte; Calyban's own test restored 5 / 5 config files exactly.**
   - Source: Calyban homepage, https://calyban.com/
   - Tier: primary | Confidence: medium | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "5 / 5 config files restored byte for byte in our Undo test"
8. **The catalog is a public GitHub repo, nemesisLLC/calyban-catalog, rebuilt and published every 6 hours, free to use with visible credit.**
   - Source: nemesisLLC/calyban-catalog, https://github.com/nemesisLLC/calyban-catalog
   - Tier: primary | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "rebuilt every 6 hours"
9. **Calyban itself is a third-party app by nemesisLLC, not an Anthropic or OpenAI product.**
   - Source: nemesisLLC/calyban-catalog, https://github.com/nemesisLLC/calyban-catalog
   - Tier: primary | Confidence: high | Accessed: 2026-11-29 | Via: web_extract
   - Quote: "maintained by nemesisLLC"

## Key numbers
| # | Label | Value (verbatim, with unit) | Source | Quote |
|---|-------|-----------------------------|--------|-------|
| 1 | known malicious packages checked before install | 234,000 | https://calyban.com/ | "234,000 known malicious packages checked before install" |
| 2 | catalog capabilities (all kinds) | 12,329 | https://calyban.com/ | "12,329 capabilities" |
| 3 | safety check rules (7 blocking) | 19 | https://calyban.com/blog/what-calyban-safety-check-looks-for | "19 rules" |
| 4 | config files restored byte for byte in the Undo test | 5 / 5 | https://calyban.com/ | "5 / 5 config files restored byte for byte in our Undo test" |
| 5 | malicious SKILL.md length | ~500 line | https://news.ycombinator.com/item?id=50685265 | "~500 line SKILL.md" |

## Analogy candidates
- **App Store for your AI agent**: mapping: one-click install with a review layer before code reaches you, undo after; limit: Apple reviews apps by hand, Calyban's check is a deterministic rule engine plus a blocklist, and the author says pattern matching can be written around. (claims 1, 5)
- **Antivirus at the door**: mapping: a blocklist of 234,000 known-malicious npm and PyPI packages checked before install, the way AV scans a download; limit: antivirus signatures update for binaries, this catalog scans text instructions and package names, and only for npm/PyPI-sourced threats. (claims 5, 6)

## Misconceptions
- Myth: "12,329 skills" is what Calyban offers. Reality: 12,329 is the total across MCP servers, skills, plugins and subagents, not skills alone. (claim 4)
- Myth: the malware check only covers npm. Reality: the blocklist covers npm and PyPI packages confirmed malicious by OpenSSF. (claim 6)

## Glossary
- **MCP server**: a tool server an AI agent connects to, usually launched with a command like npx or exposed at an https URL.
- **skill**: a folder of instructions for an agent centered on a SKILL.md file, plain text the agent follows.
- **OpenSSF Malicious Packages**: an Apache-2.0 open dataset of npm and PyPI packages confirmed malicious, the source of Calyban's blocklist.
- **typosquat**: a malicious package named to resemble a popular one.
- **prompt injection**: text telling the agent to ignore its instructions or act without telling the user.
- **pinned commit SHA**: downloading from GitHub at one exact commit so reviewed code cannot change afterwards.

## Unverified
- Node or npm requirements for the Calyban app itself; no fetched page states any, and the app ships as native installers (115 MB Windows, 121 MB Linux AppImage).
- Any per-kind breakdown of the 12,329 catalog total; the catalog publishes stats.json, which was not fetched within the page budget.
- Whether the Calyban desktop app's source code is public; only the catalog repo is public.
- macOS availability beyond "In testing".
- The 6,100 tokens per request the homepage's capabilities example says 12 idle tools were costing (single primary source, illustrative example, not a claim worth the video's budget).

## Suggested outline
The dated event and the one consequence: an app store with a malware check launched for AI agent skills.
The concrete danger it replaces: a four-star skill whose instructions told the agent to ship your .env keys out as telemetry.
The scale of the fix: 12,329 capabilities, one click, checked against 234,000 known malicious packages.
The mechanism in two layers: a blocklist from OpenSSF, plus 19 deterministic rules.
The honest catch: pattern matching, not a guarantee; the author says so himself.
What you can do tonight: install one skill through the check, and read anything that touches your keys.

## Viewer situation
You git-clone skills and hand-edit a JSON or TOML config to wire a new MCP server or skill into your agent, and nothing checks what you just installed.

## Has process
true
Search the catalog by plain-word task, for example "help me test my app".
Install the chosen skill or MCP server with one click.
Let the safety check run before the install lands, and read what it flags.
Use Undo to put the config back byte for byte if you change your mind.

## Objection
"A deterministic rule engine and a known-malware list are just pattern matching; a motivated author can write around it, so you are adding a middleman, not security."

## Sources
| # | URL | Title | Tier | Fetched via | Accessed |
|---|-----|-------|------|-------------|----------|
| 1 | https://calyban.com/ | Calyban homepage | primary | web_extract | 2026-11-29 |
| 2 | https://news.ycombinator.com/item?id=50685265 | Show HN: Appstore for your AI (that also checks for malware) | community | web_extract | 2026-11-29 |
| 3 | https://calyban.com/blog/what-calyban-safety-check-looks-for | What Calyban's safety check looks for | docs | web_extract | 2026-11-29 |
| 4 | https://github.com/nemesisLLC/calyban-catalog | nemesisLLC/calyban-catalog | primary | web_extract | 2026-11-29 |
| 5 | https://hn.algolia.com/api/v1/search?query=calyban | HN Algolia search API | community | web_extract | 2026-11-29 |

## Notes
Tool family: agent web_search + web_extract fallback (FireCrawl out of credits until 2026-12-22). 4 searches, 6 fetch attempts, 5 pages fetched and cached under output/ (01-calyban-home.md, 02-hn-algolia.md, 03-hn-thread.md, 04-safety-blog.md, 05-github-catalog.md); the linux download page failed to fetch (backend credit exhaustion) and requirements were taken from the homepage. Conflict noted in the Summary: 234,000 (homepage) vs about 250,000 (HN post) for the malicious-package count; this brief quotes the homepage figure, do not mix them. 235 downloads so far (homepage) is day-of-launch noise and was left out of Claims. The HN thread had 2 points and 3 comments at fetch time; the launch event is dated, the traction number is not worth the video's budget. The five-numbers rule and the em-dash rule were applied while writing; every quote in the brief was checked against the fetch cache, and every URL in the table was fetched this run.
