---
slug: 2026-11-29-calyban-an-app-store-for-your
duration_s: 37.00
gate_lint: pass
gate_safe_zone: pass
gate_loop: pass
loop_ssim: 0.614529
---

# Render: 2026-11-29-calyban-an-app-store-for-your

Scripted render (`scene_worker.py` per scene, `assemble.py`, `render_note.py`) at 2026-11-29T13:32:59Z.

## Gates
- lint_video --final: pass (duration 37.00 s)
- safe_zone_check: pass
- loop_check: similar (ssim 0.614529)
- Length: 37.00 s; narration 36.00 s
- Scenes: 7/7 storyboard scenes rendered (s01, s02, s03, s04, s05, s06, s07)
- Captions: 106 words; sfx cues none; music none

## Scene timings and attempts

| Scene | Target s | Delivered s | Attempts | Model | Flags |
|-------|----------|-------------|----------|-------|-------|
| s01 | 7.04 | 7.03 | 1 | glm-5.3-flash |  |
| s02 | 5.91 | 5.93 | 4 | glm-5.3 |  |
| s03 | 4.40 | 4.40 | 1 | glm-5.3-flash |  |
| s04 | 7.67 | 7.70 | 3 | glm-5.3 |  |
| s05 | 2.74 | 2.77 | 2 | glm-5.3-flash |  |
| s06 | 3.20 | 3.20 | 1 | glm-5.3-flash | motion inside the first 0.5s (rule 10 stillness) |
| s07 | 5.96 | 5.97 | 3 | glm-5.3 |  |

## Assembly
- video total 37.00s vs narration 36.00s (segments win; check scene durations)
- props: /home/buildlocalai/blai/builds/2026-11-29-calyban-an-app-store-for-your/render/2026-11-29-calyban-an-app-store-for-your-props.json

## Decisions (unattended)
- scripted render: no checkpoint reached a human; every gate above is machine-decided

## Card
- gate card sent: message_id 413
