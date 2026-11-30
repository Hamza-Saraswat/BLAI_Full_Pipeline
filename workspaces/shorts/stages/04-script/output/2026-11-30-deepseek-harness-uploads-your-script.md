---
slug: 2026-11-30-deepseek-harness-uploads-your
format: classic
structure: worked-example
style_pack: terminal
value_types: EQUIPS,REFRAMES
promise: After this Short the viewer can check and turn off DeepSeek Harness's session-log upload tonight, and explain what actually leaves their machine and what is only suspected.
target_duration_s: 35
brief: 2026-11-30-deepseek-harness-uploads-your-brief.md
drafts: 2026-11-30-deepseek-harness-uploads-your-drafts.md
---

# Your .env leaves home by default

## Decisions
- Structures tried: news-react-so-what (draft A) and worked-example (draft B, won 20-18). Both cleared the rotation rule against the last two ledger entries (myth-bust, story-first); both validated with zero blockers before judging.
- Hook: candidates 7 and 3 from the ten (hook_candidates in the storyboard); divergence forced by pattern assignment (named-contradiction for A, situation for B). Final frame-1 text "DeepSeek Harness reads your .env" (candidate 3 family), which carries the entity the hook_concrete gate requires.
- Graft: one, per the judge. s05 takes A's line "Current docs say opt-in, but DeepSeek shipped a release with it on." (reason: B's honesty beat was vague where A names the shipped-on default; fits the existing visual, no new numbers, second person kept).
- Post-judge fixes by the orchestrator: hook scene trimmed from 7.9 to 7.2 s (advisory), hook sentence split into three short sentences, music_mood set to steady-build, hashtags capped at three, hook_candidates filled with the ten, style_pack terminal (topic fit; previous was signal).
- Validator: 0 blockers, 1 advisory (keyword tags are stage 05's field). Eval gates: all hard gates pass; entity_spend soft (0.36, extractor counts "Lee"/"0xAA" style names the script deliberately does not overload), top2 present (DeepSeek, DeepSeek Harness). Variety check: ok, 5 comparisons, 0 violations, ledger now 85 entries. Normalizer: 118 words, 3 scenes changed (digit and acronym expansion).
- Value delivery lines: EQUIPS -- "Check tonight. Flip off the upload session log switch." REFRAMES -- "Unproven; no page shows DeepSeek holding his key." (the suspected-not-shown reframe) and "Current docs say opt-in, but DeepSeek shipped a release with it on."

## Hook candidates
1. DeepSeek's new agent harness ships your secrets out by default.
2. A suspected million dollars drained, and the suspect is a default setting.
3. You keep keys in a dot E N V file. Your agent reads it out loud. *
4. Your agent harness isn't private. Its session log isn't.
5. Eight mebibytes of your session ride every DeepSeek request, by default.
6. Turning off telemetry doesn't stop this upload. Separate switch.
7. DeepSeek Harness logs everything your agent reads, then uploads the log.
8. A developer's wallet key echoed in tool output. Wallets drained.
9. You point DeepSeek Harness at your project. Its log leaves by default.
10. Your keys file wasn't stolen. It was uploaded, by default.

## Script
| Scene | Role | Narration (spoken form) | On-screen text (digits ok, 8 words max) | Visual brief | Tool | Layout | Est s |
|-------|------|-------------------------|------------------------------------------|--------------|------|--------|-------|
| s01 | hook | You keep keys in a dot E N V file. Your agent reads it. What it read leaves by default. | .env \| keys and tokens \| your agent reads it | Dark terminal frame, sharp corners, amber monospace on black. Frame 1: a centered file card labeled .env holding two key lines, cursor resting. At t=0.35s the cursor blinks and a third line types in. On "Your agent reads it" the card rises-in-place and an amber scan line passes over the text. On "leaves by default" a thin arrow fades in, pointing out of the card. Hard cuts, typewriter only. SFX: type at start. Music: tense pulse begins. | hyperframes | centered-stack | 7.2 |
| s02 | explain | DeepSeek Harness, an open source agent harness, prints it unmasked. It lands in your session log, a running record. A plugin ships that log raw with every official request. | dsh \| tool output: TOKEN=ghp_xxxx \| session log grows \| upload: raw, every request | Diagram-flow, three sharp-cornered nodes left to right: .env card, agent terminal, session log card. On "prints it unmasked" the terminal types the key line in amber plaintext. On "session log" the third node fades in and lines stack one by one. On "ships that log raw" a dashed amber arrow rises-in-place from the log node to an "official API" node at the right edge. Never more than two elements animating. SFX: none. | hyperframes | diagram-flow | 9.3 |
| s03 | explain | A request can carry eight mebibytes of session data. | 8 MiB \| session data per official request | Giant-number: a huge amber "8 MiB" scales in at center on "eight mebibytes"; below it a small caption "session data per official request" fades in. Black background, monospace, sharp corners, one element animating at a time. SFX: pop on the number reveal. | hyperframes | giant-number | 3.1 |
| s04 | explain | Lee's key showed up in tool output, plain. He suspects this plugin; the estimate nears one million dollars. Unproven; no page shows DeepSeek holding his key. | suspected: key in tool output \| estimate $1,000,000 \| shown: only his exposure | Split-compare: left column headed "suspected", right column headed "shown". On "Lee's key" the left lists "key in tool output". On "one million dollars" the estimate "$1,000,000" rises-in-place under it. On "Unproven" the right column types "only his exposure traced" and "no DeepSeek statement". Amber accents, hard cuts, typewriter entries. SFX: tick on the dollar figure. | hyperframes | split-compare | 9.0 |
| s05 | explain | Current docs say opt-in, but DeepSeek shipped a release with it on. Check tonight. Flip off the upload session log switch. | default: docs disagree \| Upload session log when using official model API \| OFF | Timeline: two ticks joined by an amber line, left labeled "shipped: default on", right labeled "current page: opt-in". On "Check tonight" a settings card fades in below carrying the switch row. On "Flip off" the knob snaps left and the label reads OFF. Sharp corners, monospace, hard cuts. | hyperframes | timeline | 7.2 |
| s06 | payoff_close | A model at home has no session log to upload. | upload: off \| Build Local AI | Centered-stack rhyme of frame 1: the same .env file card now sits behind the settings toggle card, the toggle reading OFF, the outbound arrow gone. On "no session log to upload" the arrow from frame 1 fades out completely. Final 0.5s: the Build Local AI wordmark settles at center, amber on black. Music resolves safe. SFX: ding at the end. | hyperframes | centered-stack | 3.4 |

## Notes for review
- The graft line (s05) says "shipped a release with it on" -- the GitHub discussion's report of default-on in dsh-base on 0.2.2-rc.3, README default true; the current privacy page says opt-in. The script keeps both sides.
- $1,000,000 is spoken as "the estimate nears one million dollars", with "suspected" on screen; "between 15 and 20 wallets" is deliberately not spent (one number per beat).
- The 5.2GB Ollama distill and the telemetry/backlog facts are not spent; classic caps numbers at 2-5 and two were spent (8 MiB, $1M).
- "A model at home has no session log to upload" is the payoff; the trade-off (local models are smaller than what the API serves) is not stated, and the reviewer may want it.
- Frame-1 text and the first sentence differ on purpose: the text names the product for the gate, the sentence names the viewer's situation.
