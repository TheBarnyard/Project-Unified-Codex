---
type: session
date: 2026-11-26
time: 14:52 (UTC)
member: Barney
ai: Claude project thread
topics: [Math, arms-and-model, presentations]
status: done
pages_applied: yes
transcript: none
---
# Showcase library: every video, sim and math page in one artifact

## Goal
Barney asked for one place that shows the best videos and sims of the project for each arm count, each sim style (HTML, MuJoCo) and the math teaching pages, easy to switch between and easy to show on a laptop or a phone.

## What happened
- Built the [Pendulum Showcase](https://claude.ai/artifact/1M9sJuMi9zMhFWJBAFdou3) artifact (private): 47 items in 4 groups (Overview, 1 arm, 2 arms, 3 arms), filters (All / Videos / Interactive / Math). Laptop: list + big viewer + caption with talking points, keys ← → (also PageUp/PageDown for clickers), F full screen, H hide panels, Space pause, S slow motion (1×, ½×, ¼×), 1/2/3/0 jump to a group. Phone: same link, stacked layout with group tabs, swipe on videos, sticky Prev/Next bar, full-screen button.
- New clips [SIM]: MuJoCo kinematic replays drawn with the team's arm STLs (RL folder models): double same 3.5 s, whip 4.5 s, folded 4.5 s and a whip 3.0 s abort with arm 2 inertia +10 % (digital-twin runs from `DoubleSwingUp_V2/visuals/tools/runs_compact.json`); single swing-up from `Math/Single/sims/sim_run.npz`; triple 4.0 s plan (`RL_Triple_V2` v2j `model/triple_swingup_plan.json`); and a 1-2-3 arms side-by-side montage.
- Math: all `Math/Single`, `Math/Double`, `Math/Triple` pages built into static HTML chapters with MathJax SVG equations (0 TeX errors), chapter picker, text size buttons; the falling-arm PDF as 11 swipeable pages.
- Embedded copies: V2 swing-up sims, V2 swing-up 3D, swing-up styles, falling-arm solver, digital twin v3 (Pyodide files copied server side), new arms 3D viewer. Links out: cart motor torque math, unified launcher design.
- Source and build scripts: project files `Showcase/` (README there).

## Findings
- Single sim run (`sim_run.npz`): first catch at 5.29 s, loses it at 6.19 s, swings again and holds from 7.95 s; mode changes again near 30.4-32.3 s [SIM].
- Single sim angle sign is opposite to the double/triple code: + θ is toward −x there (fit of θ̈ vs a cos θ gives +5.1); the double twin runs and the n-link plans use + toward +x [SIM].

## Dead ends
- None.

## Decisions
- One adaptive link instead of separate laptop and phone pages, so there is only one thing to keep up to date.

## Changed
- Code: none of the team's code touched. New artifact + project files `Showcase/`.

## Open questions and next steps
- The MuJoCo clips are replays of simulations, not physics runs in MuJoCo; the triple clip replays the open-loop plan.
- To share the showcase with teammates, use the artifact's Share menu.
