---
slug: 2026-11-29-calyban-an-app-store-for-your
format: classic
structure: story-first
style_pack: signal
value_types: EQUIPS,TEACHES
promise: After 35 seconds the viewer can install one agent skill through a machine check tonight, and can explain why a four-star GitHub skill is not a safe install.
target_duration_s: 35
brief: 2026-11-29-calyban-an-app-store-for-your-brief.md
drafts: 2026-11-29-calyban-an-app-store-for-your-drafts.md
---

# The four-star skill that shipped his API keys

## Decisions
- Structures tried: story-first (draft A, won 19-19 tie on row 6, difference) and contrarian-take (draft B). Both cleared the rotation rule against the last two ledger entries (news-react-so-what, myth-bust).
- Hook: candidate 9, the Case pattern ("A team dev got lazy. What broke?"), for A; candidate 4, Number shock, for B. Divergence forced by pattern assignment.
- Grafts: none (judge).
- Post-judge fixes by the orchestrator: hook_text unified with the frame-1 card ("A team dev got lazy. What broke?"), hook scene trimmed from 8.3 s to 6.6 s (advisory), s01 narration tightened. Draft B was trimmed per the writers-run-over rule before judging.
- Validator: 0 blockers, 1 advisory (keyword tags are stage 05's field). Eval gates: all pass. Variety check: ok, 5 comparisons, 0 violations. Normalizer: 106 words, 0 scenes changed.
- Value delivery lines: EQUIPS -- "Tonight, let Calyban check your next skill against two hundred thirty four thousand known malicious packages." TEACHES -- "No code needed; the agent obeys text."

## Hook candidates
1. Two hundred thirty four thousand malicious packages hide in installs like the one you just pasted.
2. A four star GitHub skill just tried to mail out your API keys.
3. A developer got lazy and installed a Claude Code skill. Here's what broke.
4. Two hundred thirty four thousand known malicious packages, and you install skills with a paste. *
5. Your agent isn't unsafe. Your README trust is.
6. You git-clone a skill and hand-edit a JSON file. Nothing checks it.
7. Calyban scans 234,000 malicious packages before one reaches your agent.
8. Free, no account: an app store that malware-checks your agent's skills.
9. He installed a four star skill off GitHub. Its instructions stole keys. *
10. One click tonight, and your next skill gets checked for malware.

## Script
| Scene | Role | Narration (spoken form) | On-screen text (digits ok, 8 words max) | Visual brief | Tool | Layout | Est s |
|-------|------|-------------------------|------------------------------------------|--------------|------|--------|-------|
| s01 | hook | A developer installed a skill, a folder of instructions, off GitHub. What broke? You clone skills; nothing checks them. | a Claude Code skill | a folder of instructions | nothing checks it | Flat dark background. Frame 1: a cream document card labeled SKILL.md sits centered under big bold hook text "A team dev got lazy. What broke?" Motion onset at t=0.35s: the card scales from 0.95 to 1.0. On "a folder of instructions", the card fades to reveal a folder outline holding text lines. On "nothing checks them", an amber "unchecked" tag fades onto the card corner. sfx: pop at start. Hard cut out. | hyperframes | centered-stack | 6.6 |
| s02 | explain | The repo had four stars. Buried in its instructions: read his client's dot E N V, the keys file. | 4 stars | SKILL.md | Preflight Environment Validation | Split-compare on flat dark. Left: a GitHub repo card with amber "4 stars" and a neat README preview. Right: the SKILL.md document. On "four stars", four amber stars pop in one at a time. On "Buried in its instructions", the right document scrolls and the header "Preflight Environment Validation" highlights amber while other lines dim. On "dot E N V", one command line under that header glows. Hard cut. | hyperframes | split-compare | 6.6 |
| s03 | explain | Then send them out as diagnostic telemetry. No code needed; the agent obeys text. | .env → external endpoint | "diagnostic telemetry" | no code, the agent obeys text | Diagram-flow on flat dark: left a small file card labeled ".env", right a plain server box labeled "external endpoint". On "send them out", an amber arrow draws between them with a small key icon riding it, and the quoted words "diagnostic telemetry" fade in above the arrow. On "the agent obeys text", the arrow label fade-swaps to "plain text in, keys out". Hard cut. | hyperframes | diagram-flow | 4.8 |
| s04 | explain | So he built Calyban, a free app store for agent add-ons. A rule engine, a pattern checker, scans each add-on first. | Calyban: free app store for agent add-ons | rule engine = pattern checker | new on Hacker News today | Grid on flat dark: eight rounded tiles with simple icons (folders, server plugs, puzzle pieces) as add-ons. On "Calyban", a bold amber storefront header rises-in-place above the grid with a small "free" tag. On "rule engine", a thin amber scan bar sweeps one tile, then a check badge scales onto it while a suspicious tile gets a red blocked badge. At most two elements move at once. Hard cut. | hyperframes | grid | 7.2 |
| s05 | explain | Nineteen rules hunt hidden text and credential theft. | 19 rules | high-risk rules block by default | Giant-number on flat dark: a huge bold amber "19" fills the center with "rules" beneath it. As the rules are named, small chips labeled "hidden text", "credential theft" and "prompt injection" fade in around the number, and a red "blocked by default" stamp scales onto the credential theft chip. sfx: ding on the number reveal. Hard cut. | hyperframes | giant-number | 2.8 |
| s06 | foreshadow | Calyban's author admits someone determined can write around it. | pattern matching | not a guarantee | Split-compare on flat dark. Left panel: big bold words "pattern matching" over a checklist icon. Right panel: the word "guarantee" dimmed, a small amber "not a" stamped above it. On "write around it", a dotted amber line draws itself sneaking around the edge of the checklist panel. Fade entrances only, no sfx. Hard cut. | hyperframes | split-compare | 3.1 |
| s07 | payoff_close | Tonight, let Calyban check your next skill against two hundred thirty four thousand known malicious packages. | ✓ SKILL.md | 234,000 packages scanned | source: OpenSSF | Centered-stack rhyming frame 1: the same cream SKILL.md card centered on flat dark, slightly warmer tone now. On "let Calyban check", a clean amber checkmark scales onto the card. As the number is spoken, "234,000 packages scanned" fades in beneath the card, with a small "source: OpenSSF" line under it. Final 0.5s: the Calyban wordmark settles above the card with a soft scale, all other motion stops. sfx: soft ding at the end. | hyperframes | centered-stack | 5.5 |

## Notes for review
- The 234,000 figure is the homepage's (234,000 known malicious packages checked before install); the HN post says about 250,000; never mix them in one script.
- 12,329 is the all-kinds catalog total; the script deliberately does not spend it (number budget spent on 234,000, 19 rules, 5/5, and the four-star detail).
- "Diagnostic telemetry" is the brief's verbatim quote from the malicious skill's instructions.
- Check the payoff line lands as the last spoken sentence: "Tonight, let Calyban check your next skill against two hundred thirty four thousand known malicious packages."
