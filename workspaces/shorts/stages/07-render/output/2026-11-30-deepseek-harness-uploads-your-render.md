---
slug: 2026-11-30-deepseek-harness-uploads-your
duration_s: 36.30
gate_lint: pass
gate_safe_zone: pass
gate_loop: pass
loop_ssim: 0.841774
---

# Render: 2026-11-30-deepseek-harness-uploads-your

Scripted render (`scene_worker.py` per scene, `assemble.py`, `render_note.py`) at 2026-11-30T13:56:52Z.

## Gates
- lint_video --final: pass (duration 36.30 s)
- safe_zone_check: pass
- loop_check: similar (ssim 0.841774)
- Length: 36.30 s; narration 35.40 s
- Scenes: 6/6 storyboard scenes rendered (s01, s02, s03, s04, s05, s06)
- Captions: 115 words; sfx cues none; music none

## Scene timings and attempts

| Scene | Target s | Delivered s | Attempts | Model | Flags |
|-------|----------|-------------|----------|-------|-------|
| s01 | 5.44 | 5.47 | 3 | glm-5.3 |  |
| s02 | 8.91 | 8.93 | 1 | glm-5.3-flash |  |
| s03 | 2.87 | 2.90 | 2 | glm-5.3-flash |  |
| s04 | 8.68 | 8.70 | 3 | glm-5.3 |  |
| s05 | 6.90 | 6.90 | 1 | glm-5.3-flash |  |
| s06 | 3.40 | 3.40 | 2 | glm-5.3-flash |  |

## Assembly
- video total 36.30s vs narration 35.40s (segments win; check scene durations)
- props: /home/buildlocalai/blai/builds/2026-11-30-deepseek-harness-uploads-your/render/2026-11-30-deepseek-harness-uploads-your-props.json

## Decisions (unattended)
- scripted render: no checkpoint reached a human; every gate above is machine-decided

## Card
- gate card sent: message_id 416
