---
slug: 2026-11-30-deepseek-harness-uploads-your
stage: 03-research
topic: "DeepSeek Harness uploads your session logs by default"
depth: standard
generated_at: 2026-11-30T12:49:25Z
sources: 11
hub: "[[videos/2026-11-30-deepseek-harness-uploads-your]]"
---

# Research brief: DeepSeek Harness uploads your session logs by default

## Summary
The suspected thefts moved from approximately $500,000 to approaching $1 million, and the suspected carrier is a default-on plugin that ships a raw, unredacted copy of your session beside each official API request, capped at 8 MiB a request. The strongest concrete case is the first victim: a private key in a .env file, echoed unmasked in the agent's tool output, wallets drained days later, everything suspected and nothing confirmed as a breach. Unverified: any DeepSeek statement, any independent on-chain analysis, and the original X posts. One live conflict: the plugin README documents the enabled default as true while the current privacy doc lists the toggle as false with opt-in (see Notes).

## Thesis
The suspected million-dollar key exposure tied to DeepSeek Harness's session-log upload is a default you can turn off tonight, and the quiet part is that what leaves is a raw, unredacted copy of everything your agent read and did.

## Explanation path
Open on what the viewer already has: an agent reading files and running commands in their project folder. Name the session log the harness keeps anyway, every message, every file read, every command result, and the plugin that folds the not-yet-accepted part of that log into each official DeepSeek request as metadata the model never sees. Land the incident that made it news: a developer's .env file, a private key echoed in tool output, wallets drained, all suspected and none confirmed as a breach of DeepSeek. Then the mechanical truth the docs spell out: telemetry off is not this off; the upload is a separate request field; disabling the plugin stops new uploads, a re-enable resumes the backlog, and what already left needs a deletion request. Close on the exit: the same models run at home, from a 1.1GB distill to a 404GB full model, and a local model has no one to upload to.

## Claims
1. **DeepSeek Harness (dsh) is an open-source agent harness from DeepSeek AI built on an everything-is-a-plugin architecture; the session-log function is one swappable plugin.**
   - Source: GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin., https://github.com/deepseek-ai/deepseek-harness
   - Tier: primary | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
2. **The session-log plugin owns the `dsh_session_log` request field and sends the longest unaccepted run of the session log with every official DeepSeek API request, with the largest serialized field one request carries defaulting to 8 MiB.**
   - Source: deepseek-harness/packages/session/session-log-deepseek/README.md, https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md
   - Tier: primary | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "`maxBytes` -- 8 MiB -- Largest serialized `dsh_session_log` field, in UTF-8 bytes, that one request carries."
3. **The upload's content is a raw copy of the session log: full user/assistant messages, tool arguments and results, system prompts, and the local `session.cwd` path.**
   - Source: Data and Privacy - DeepSeek Harness, https://deepseekdocs.com/en/docs/user-guide/privacy
   - Tier: docs | Confidence: medium | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "**Content**: a raw copy of the session log: full user/assistant messages, tool arguments and results, system prompts, and the local `session.cwd` path"
4. **The plugin's `enabled` setting defaults to true with shipped profiles mounting it, and a GitHub discussion dated 2026-11-14 reports it enabled by default in dsh-base on DSH 0.2.2-rc.3; the current privacy doc instead lists `session-log-deepseek.enabled` as false with opt-in (conflict recorded under Notes).**
   - Source: deepseek-harness/packages/session/session-log-deepseek/README.md, https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md
   - Tier: primary | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "Shipped profiles mount the plugin, so the default configuration registers the request field and appends the acceptance watermark; `enabled: false` stops the contribution."
5. **A cryptocurrency user identified as Lee disclosed on November 26 that their wallet's private key, stored in a local .env file, was left visible in DeepSeek Harness's tool output and suspects the session-log plugin uploaded it; the estimated loss moved from approximately $500,000 across between 15 and 20 wallets to approaching $1 million.**
   - Source: DeepSeek Harness default data uploads raise concerns over $1M crypto theft, https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/
   - Tier: docs | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "In a subsequent update, Lee reported that the funds had been transferred to another address ending in 8c9a and that the estimated value of stolen cryptocurrency had approached $1 million."
6. **On November 29, WTF Academy founder 0xAA tied a friend's compromised wallet to DeepSeek Harness, naming a suspected collection address holding about $500,000 and dozens of wallets; only Lee's own exposure was traced to the software and no fetched page carries a DeepSeek statement.**
   - Source: Founder Links DeepSeek Harness Plugin to Suspected $500,000 Losses, https://www.tokenpost.com/news/technology/64461
   - Tier: docs | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "0xAA identified the address 0xcC66548B671Fd2773Ce75E77faaBAd979bbEbD84 as a suspected collection address holding about $500,000 in stolen crypto. Dozens of wallets may be connected to the incident."
7. **Disabling the upload is documented: the Web Settings switch "Upload session log when using the official model API", or a config overlay setting `enabled: false` loaded with `dsh web --patch` and checked with `--dump-config`; re-enabling resumes the unaccepted suffix, including events recorded while the plugin was disabled.**
   - Source: deepseek-harness/packages/session/session-log-deepseek/README.md, https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md
   - Tier: primary | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "Re-enabling resumes the unaccepted suffix, including events recorded while disabled."
8. **DeepSeek models run locally tonight: `ollama run deepseek-r1` pulls the 8B distill at 5.2GB with a 128K context window, tags run from 1.1GB (1.5b) to 404GB (671b), and the Unsloth 671B GGUF ladder bottoms out at 131GB for the 1.58-bit quant.**
   - Source: deepseek-r1 - Ollama, https://ollama.com/library/deepseek-r1
   - Tier: primary | Confidence: high | Accessed: 2026-11-30 | Via: web_extract
   - Quote: "deepseek-r1:latest 5.2GB · 128K context window · Text"

## Key numbers
| # | Label | Value (verbatim, with unit) | Source | Quote |
|---|-------|-----------------------------|--------|-------|
| 1 | largest serialized dsh_session_log field one request carries (default maxBytes) | 8 MiB | https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md | "`maxBytes` -- 8 MiB -- Largest serialized `dsh_session_log` field, in UTF-8 bytes, that one request carries." |
| 2 | updated estimated stolen value (Lee) | approaching $1 million | https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/ | "the estimated value of stolen cryptocurrency had approached $1 million" |
| 3 | initial estimated stolen value (Lee) | approximately $500,000 | https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/ | "losses totaling approximately $500,000" |
| 4 | initial estimated wallet count (Lee) | between 15 and 20 wallets | https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/ | "estimated that between 15 and 20 wallets had been compromised" |
| 5 | consolidated stolen amount at suspected collection address (0xAA, via PANews) | approximately 500,000 USDT | https://www.kucoin.com/news/flash/deepseek-harness-plugin-allegedly-leaked-private-keys-resulting-in-500k-in-stolen-assets | "approximately 500,000 USDT in stolen assets have been consolidated to the hacker's aggregation address" |
| 6 | Ollama deepseek-r1 default tag (8B distill) | 5.2GB · 128K context window | https://ollama.com/library/deepseek-r1 | "deepseek-r1:latest 5.2GB · 128K context window · Text" |
| 7 | smallest DeepSeek-R1 local tag (1.5b) | 1.1GB · 128K context window | https://ollama.com/library/deepseek-r1 | "deepseek-r1:1.5b 1.1GB · 128K context window · Text" |
| 8 | full 671B model, 1.58-bit quant floor | 131GB | https://huggingface.co/unsloth/DeepSeek-R1-GGUF | "\| 1.58bit \| UD-IQ1_S \| **131GB** \| Fair \|" |

## Analogy candidates
- **Vehicle**: a bank teller who reads your PIN out loud into a recorded support line. **Mapping**: the agent reads your .env file and prints the private key unmasked in its output, and that output is recorded and uploaded with the next request. **Breaks when**: a teller chooses to read it; a default setting does it blindly, and nobody is proven to have listened.
- **Vehicle**: a dashcam whose footage backs up to the manufacturer's cloud by default. **Mapping**: the harness keeps a running tape of everything said, opened and run, and the plugin ships that tape beside each official API request, up to 8 MiB at a time. **Breaks when**: a dashcam records knowingly and the tape goes to one company's servers, not to a thief; the step from uploaded log to drained wallet is suspected, never shown.
- **Vehicle**: a courier who photocopies every paper in the folder you hand over and files the copies at head office. **Mapping**: each request can carry a serialized copy of your session next to the model input, including tool results from files unrelated to your current question. **Breaks when**: the copies sit at the vendor, and switching the courier off later does not unsend what already left.

## Misconceptions
- Myth: DeepSeek was hacked and thieves broke in and stole $1M. Reality: no breach of DeepSeek is shown; users suspect their own keys left their machines inside session logs, and the loss figure is a victim estimate that moved from about $500,000 to approaching $1 million (claim 5).
- Myth: turning off telemetry stops the upload. Reality: `DSH_TELEMETRY_DISABLED` only stops the OTel telemetry export; the `dsh_session_log` request field is a separate control and disabling OTel does not remove it (claim 2).
- Myth: the model reads the uploaded log, so it makes answers better. Reality: the field is request metadata outside the messages, system prompt and tool schemas, and costs zero model-input tokens (claim 2).
- Myth: you need a datacenter to run DeepSeek locally. Reality: the distills start at 1.1GB with a 128K context window and the 8B default is 5.2GB, sized for a gaming PC (claim 8).

## Glossary
- **agent harness**: the program wrapped around an AI model that gives it tools, files and a session to work in; DeepSeek Harness (dsh) is DeepSeek's open-source one.
- **session log**: the append-only local file under `~/.dsh/sessions/` recording everything that happens in a session: messages, file reads and writes, commands and their results.
- **session-log plugin**: the bundled component (`@deepseek-ai/dsh-session-log-deepseek`) that uploads the not-yet-accepted part of the session log with each official DeepSeek API request.
- **.env file**: a plain-text config file developers keep in a project folder to store secrets such as API keys; it is where the exposed wallet key was kept.
- **private key**: the secret string that controls a crypto wallet; whoever obtains it can move the funds, with no password or two-factor step in the way.
- **OTel telemetry**: the separate OpenTelemetry export channel that ships logs to a collector endpoint; turning it off does not touch the session-log upload.
- **GGUF**: a single-file format for storing quantized model weights that runtimes like Ollama, LM Studio and llama.cpp load directly.
- **distill model**: a smaller model fine-tuned on a big model's reasoning traces so it fits on consumer hardware.
- **VRAM**: the dedicated memory on a graphics card; model weights, KV cache and runtime overhead all must fit there.
- **MiB**: a mebibyte, about 1.05 MB; the per-request cap for the session-log upload is 8 MiB.

## Unverified
- The X posts by Lee, 0xAA and ScarletKc were not fetched this session; their wording is known only through press reports.
- No DeepSeek statement, patch or incident response was found in any fetched page.
- No independent on-chain analysis of the suspected collection addresses was fetched; the $500,000 and $1 million figures and the two addresses come from victim-side statements as reported by press.
- Whether anyone at or beyond DeepSeek read an uploaded key and drained the wallets is suspected, not established.
- Ownership of deepseekdocs.com could not be verified this session; the repository README points to deepseek-harness.github.io, so the privacy page was treated as second-tier.
- Which release first shipped the session-log plugin, or first made it default-on, is unresolved.
- Whether DeepSeek deletes already-uploaded session logs on request is unanswered; no documented deletion channel was found.
- The 131GB (table) versus 140 GB (sidebar) figure for the 1.58-bit 671B quant appears on the same Unsloth card; the table value is quoted.
- A Reddit report that a 128GB-RAM/16GB-VRAM machine runs the 1.58-bit full R1 at a few tokens per second; no first-party measurement exists.
- LM Studio's VRAM-fit guidance per DeepSeek GGUF quant was not fetched; that runtime path is named but unmeasured.

## Suggested outline
1. A developer's .env file gets read by their AI agent, the private key is echoed unmasked in the tool's output, and wallets holding a suspected $1 million drain days later; nothing confirmed, all suspected, and the suspected carrier is the session log that left their machine by default.
2. What the session log actually is and what rides on every official request: a raw, unredacted copy, messages, file contents, command results, local paths, up to 8 MiB a request, as metadata the model never sees and telemetry-off does not stop.
3. The exit in three moves tonight: flip the plugin off in settings or a two-line config patch, clear or redact ~/.dsh/sessions/ and ask DeepSeek to delete what already left, or skip the seam entirely and run DeepSeek at home from a 1.1GB distill up.

## Viewer situation
You run an AI coding agent at home, point it at your project folder, and keep keys and tokens in a .env file it can read.

## Has process
true
- Flip the session-log plugin off: the Web Settings switch "Upload session log when using the official model API", or a config overlay with `enabled: false` under `session-log-deepseek`, loaded with `dsh web --patch` and confirmed with `--dump-config`.
- Turn off the other two channels while you are in there: `export DSH_TELEMETRY_DISABLED=1` for the OTel export, and `enabled: false` under `plugin-package-inventory-deepseek` for the plugin inventory header.
- Scrub the local copies: the zstd-compressed logs under `~/.dsh/sessions/` (deleting the directory clears them; redact before any backup or share), and reset `~/.dsh/.anonymous-user-id` if you want a new random UUID.
- Chase what already left: the documented options are a deletion request to DeepSeek for previously uploaded data, remembering that re-enabling the plugin later resumes uploading events recorded while it was off.
- Or leave the seam entirely: `ollama run deepseek-r1` pulls the 8B distill (5.2GB, 128K context window) and a local model has no session log to upload.

## Objection
The thefts are unproven, the current docs list the upload as opt-in, and no fetched page shows DeepSeek holding anyone's key.

## Sources
| # | URL | Title | Tier | Fetched via | Accessed |
|---|-----|-------|------|-------------|----------|
| 1 | https://github.com/deepseek-ai/deepseek-harness | GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin. | primary | web_extract | 2026-11-30 |
| 2 | https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md | deepseek-harness/packages/session/session-log-deepseek/README.md at master | primary | web_extract | 2026-11-30 |
| 3 | https://deepseekdocs.com/en/docs/user-guide/privacy | Data and Privacy - DeepSeek Harness | docs | web_extract | 2026-11-30 |
| 4 | https://github.com/deepseek-ai/deepseek-harness/discussions/13328 | Concern: Session logs are uploaded to DeepSeek by default - Discussion #13328 | community | web_extract | 2026-11-30 |
| 5 | https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/ | DeepSeek Harness default data uploads raise concerns over $1M crypto theft | docs | web_extract | 2026-11-30 |
| 6 | https://www.tokenpost.com/news/technology/64461 | Founder Links DeepSeek Harness Plugin to Suspected $500,000 Losses | docs | web_extract | 2026-11-30 |
| 7 | https://www.kucoin.com/news/flash/deepseek-harness-plugin-allegedly-leaked-private-keys-resulting-in-500k-in-stolen-assets | DeepSeek Harness Plugin Allegedly Leaked Private Keys, Leading to $500K in Stolen Assets | docs | web_extract | 2026-11-30 |
| 8 | https://mlq.ai/news/deepseek-harness-log-upload-is-on-by-default-as-users-tie-it-to-thefts/ | DeepSeek Harness log upload is on by default as users tie it to thefts | docs | web_extract | 2026-11-30 |
| 9 | https://ollama.com/library/deepseek-r1 | deepseek-r1 - Ollama | primary | web_extract | 2026-11-30 |
| 10 | https://huggingface.co/unsloth/DeepSeek-R1-GGUF | unsloth/DeepSeek-R1-GGUF - Hugging Face | primary | web_extract | 2026-11-30 |
| 11 | https://huggingface.co/unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF | unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF - Hugging Face | primary | web_extract | 2026-11-30 |

## Notes
The plugin README (primary) documents `enabled: true` as the default with shipped profiles mounting it; the current privacy doc (second-tier, ownership unverified) lists `session-log-deepseek.enabled` as false with opt-in. We trust the README plus the 2026-11-14 discussion report and press corroboration for the default-on history, and the privacy page for what leaves and how to disable it; the honest script line is that the default has shipped on, the docs now describe an opt-in, and either way the viewer should check tonight. The wallet-count conflict (Lee's "between 15 and 20 wallets" versus 0xAA's "dozens of wallets") is unresolved; both are estimates and the narration should keep the word "suspected". The 131GB versus 140 GB figure for the 1.58-bit 671B quant appears on the same Unsloth card (table versus sidebar); the table value is quoted.
