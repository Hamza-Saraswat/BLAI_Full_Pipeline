# Drafts: 2026-11-30-deepseek-harness-uploads-your

Two blind drafts, one judge. Judge verdict (kimi-k3, 2026-11-30): B wins 20-18.

## Draft A (news-react-so-what)

Hook (frame-1 text): DeepSeek Harness ships keys by default. First sentence: "DeepSeek Harness, the new agent harness, just got tied to a suspected million dollar theft."

| Scene | Role | Narration |
|-------|------|-----------|
| s01 | hook | DeepSeek Harness, the new agent harness, just got tied to a suspected million dollar theft. You keep secrets in dot E N V files. Its default upload might ship them out. |
| s02 | explain | The session log plugin, a built in uploader, is enabled by default in shipped releases. Every official request can carry eight mebibytes of raw session data, unredacted. |
| s03 | explain | Lee, a crypto user, suspects this plugin uploaded his private key, the string that spends a wallet. Suspected losses approach one million dollars. |
| s04 | explain | Nothing is proven. Current docs say opt-in, but DeepSeek shipped a release with it on. |
| s05 | payoff_close | Tonight, flip the Web Settings switch, or run Ollama, a local model runner. Your keys stay home. |

Scene ests: 10.7 / 9.0 / 7.9 / 5.2 / 5.9. Total 38.7 from 112 words.

## Draft B (worked-example) -- WINNER

Hook (frame-1 text): DeepSeek Harness reads your .env. First sentence: "You keep keys in a dot E N V file."

| Scene | Role | Narration |
|-------|------|-----------|
| s01 | hook | You keep keys in a dot E N V file. Your agent reads it. What it read leaves by default. |
| s02 | explain | DeepSeek Harness, an open source agent harness, prints it unmasked. It lands in your session log, a running record. A plugin ships that log raw with every official request. |
| s03 | explain | A request can carry eight mebibytes of session data. |
| s04 | explain | Lee's key showed up in tool output, plain. He suspects this plugin; the estimate nears one million dollars. Unproven; no page shows DeepSeek holding his key. |
| s05 | explain | Current docs say opt-in, but DeepSeek shipped a release with it on. Check tonight. Flip off the upload session log switch. |
| s06 | payoff_close | A model at home has no session log to upload. |

Scene ests: 7.2 / 9.3 / 3.1 / 9.0 / 7.2 / 3.4. Total 39.2 from 115 words (before the final trim recorded in the script note).

## Score table (0-3 per row, judge)

| Row | A | B | Judge's one-line reason |
|-----|---|---|---------|
| 1 Hook | 3 | 2 | A: product, "suspected million dollar theft" and stakes in the first breath. B: real viewer-situation tension, but no number and the product name lives only on screen. |
| 2 Payoff timing | 1 | 2 | A: first concrete fact around second 11. B: mechanism chain starts at 7.9 seconds, right at the bar. |
| 3 Specificity | 3 | 2 | A: every beat earns its specific, million spent twice as deliberate echo. B: mostly specific, but the closer is vague ("a model at home", no Ollama). |
| 4 Voice | 3 | 3 | Both clean, second person, terms defined, numbers spoken with unit and referent; A's "the string that spends a wallet" and B's trailing "plain." land unexplained. |
| 5 Navigation | 2 | 3 | A: transitions topical but the case and caveat beats could swap. B: every handoff names the new state; the pronoun chain makes reordering impossible. |
| 6 Difference | 1 | 3 | A repeats the 11-29 "tonight, do the fix" closing move. B: new shape, staccato second-person opening, aphorism landing. |
| 7 Repeat test | 3 | 2 | A: "Your keys stay home" is the payoff, repeatable, last thing heard. B: closer quotable but the payoff is not the repeatable line. |
| 8 Teaching | 2 | 3 | A: how a dot E N V secret enters the log is left on screen, not narrated. B: the full read-to-print-to-log-to-ship chain is narrated. |
| **Total** | **18** | **20** | |

## Grafts
One: B s05 takes A's "Current docs say opt-in, but DeepSeek shipped a release with it on." Reason (judge): B's honesty beat was vague where A names the shipped-on default that makes "check tonight" urgent; the line fits B's existing s05 visual (README: on / privacy page: opt-in), adds no numbers, keeps second person, and fits the scene's spare seconds without retiming.

## What the losing shape would have needed
A's news-react shape spent eleven seconds on the scandal before its first concrete fact and closed with the same "tonight, do the fix" move as the 11-29 script, so it paid late and landed familiar. To win it needed the mechanism (and the tool-output-to-log link it left on screen) inside the first eight seconds and a landing that was not the ledger's closer.

## Machine gates on the winner
Validator: 0 blockers, 1 advisory (keyword tags are stage 05's field). Eval gates: all hard gates pass; entity_spend soft (0.36; the extractor wants names the script deliberately does not overload), top2 present (DeepSeek, DeepSeek Harness), number_spend 2 of 8, skeleton 0.0, positional_labels 0, sameness ok (5 comparisons, 0 violations). Normalizer: 118 words, 3 scenes changed.
