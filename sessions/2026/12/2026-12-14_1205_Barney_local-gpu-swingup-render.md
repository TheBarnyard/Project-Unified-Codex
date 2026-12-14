---
type: session
date: 2026-12-14
time: 12:05 (local)
member: Ryan
ai: Claude project thread
topics: [simulation, presentation]
status: done
pages_applied: yes
transcript: none
---
# Local-GPU render kit: triple swing-up at 1440p / 1000 fps

## Goal
Ryan wanted the Gate 3 triple swing-up video (aluminum arm 1 model) rendered at 2560x1440 and 480+ fps, highest
fidelity, ending ~2-3 s after the catch, rendered on his own PC/GPU so it is faster than the cloud render
(the Gate 3 thread kept rendering in parallel).

## What happened
- Built a self-contained kit from RL_Triple_A18 (`pendulum_env.py`, `plan_expert.py`, triple model + 69 meshes, plan)
  plus a new `render_hifi.py`. Project files: `Gate3/LocalRender/TripleSwingupRender1440.zip` (+ README.md).
- `render_hifi.py` runs the same sim as `record.py --task triple_swingup --plan` (seed 10000) but renders after every
  1 ms physics step (hooks `mj_step`), so 1000 fps = 1000 distinct frames. Studio copy of the MJCF (sky, floor, table,
  3 lights, 8192 shadows, 8x MSAA, 2x supersampling then Lanczos to 1440p), NVENC encode with fallback to x264.
- Stops 3 s after the catch (`--after`), `--also-fps 250 50` writes extra copies, `--test` = 0.3 s 720p check.

## Findings
- Catch (all arms within 12 deg, < 2 rad/s, staying up 0.5 s) at 3.25 s; video = 6.25 s, ~6,250 frames [SIM].
- The studio scene changes nothing in the motion: qpos identical (max diff 0.0) over 8 s vs the plain model [SIM].
- Cloud containers render on CPU only: 2.7 fps at 720p here, so a 1440p/1000 fps render takes hours there; use a GPU PC.

## Changed
- Project files only: `Gate3/LocalRender/`. No team code changed.

## Open questions and next steps
- Not yet run on Ryan's PC (RTX 4060): check speed and that the pip ffmpeg has NVENC (else `winget install Gyan.FFmpeg`).
