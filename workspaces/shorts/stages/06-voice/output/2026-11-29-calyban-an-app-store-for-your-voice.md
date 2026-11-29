# Voice: 2026-11-29-calyban-an-app-store-for-your

Stage 04 wrote the spoken-form narration into this stage's output as its input
contract (`[slug]-narration.txt`, `[slug]-narration.norm.json`, written by
`skills/script-gates/scripts/normalize_narration.py`).

The voice run itself (chatterbox synthesis, whisper alignment, captions, QA)
runs on the DGX Spark via `build/build.py --once` once the hub note reaches
`ready-to-build`. This note exists only to fill the hub Artifacts link while
that run is pending; the table below will be overwritten by the Spark's own
`[slug]-voice.md` report when voice completes.

| Field | Value |
|-------|-------|
| Format | short |
| Engine | chatterbox (pending Spark run) |
| Words | 106 |
| Normalizer scenes changed | 0 |
| Status | pending Spark build |

## Files (inputs, committed)

`2026-11-29-calyban-an-app-store-for-your-narration.txt`,
`2026-11-29-calyban-an-app-store-for-your-narration.norm.json`

Audio and alignment artifacts live in `$BLAI_BUILD_DIR/2026-11-29-calyban-an-app-store-for-your/voice/` once rendered (binaries are never committed).
