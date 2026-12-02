# Humanoid Decision Showcase: Plan of Action

By Pierce Rudman

Contains data from NVIDIA PhysicalAI-Human-1M-100K, CC BY 4.0

A plan for a simulated Unitree G1 humanoid that walks, picks up and places blocks, and makes a checkable decision when an obstacle appears. Week 1 delivers learned walking plus a baseline pickup. A printed version of this brief is in [humanoid-showcase-plan.pdf](humanoid-showcase-plan.pdf).

Figures marked *(est.)* are estimates, not measurements. This is a planning document; the work has not started.

## Contents

- [Goal](#goal)
- [Technical findings](#technical-findings)
- [Architecture](#architecture)
- [Success criteria](#success-criteria)
- [Phases and week-1 day plan](#phases-and-week-1-day-plan)
- [Owners and review gates](#owners-and-review-gates)
- [Proof and credibility checklist](#proof-and-credibility-checklist)
- [Live demo design](#live-demo-design)
- [Video shot list](#video-shot-list)
- [Compute and budget](#compute-and-budget)
- [Risks and mitigations](#risks-and-mitigations)
- [Open decisions](#open-decisions)

## Goal

Show investors and clients a simulated Unitree G1 humanoid that:

1. Walks around a room with a learned walking policy.
2. Picks up and places blocks.
3. Makes a real, checkable decision when an obstacle appears (reroutes, waits, or moves the obstacle), with no hocus pocus.

A *real decision* means the chosen action is a computed function of what the robot sensed. Change the stimulus and the choice changes. Anyone can replay the run from the logs and see the same choice.

**Deliverables**

- **Rendered video:** smooth chase/follow camera, 8–10 s max per angle, real-time pacing, no clipping.
- **Live interactive demo:** a viewer drops obstacles and watches the robot decide.

**Constraints.** Simulation only. MuJoCo Playground with Unitree G1. About one week for walking plus a pickup, then later phases. Cloud GPU budget of $50. The team does the build; review happens at the gates below.

## Technical findings

These findings shaped the plan. The hand path is still an open decision.

| Check | Finding | Effect on the plan |
|---|---|---|
| Playground layout | MuJoCo Playground was restructured. The main branch now ships a Warp / RSL-RL stack with SO-101, YAM, and a G1 whole-body motion-tracking task (BeyondMimic style). The original JAX / MJX / Brax environments, including `G1JoystickFlatTerrain` and `G1JoystickRoughTerrain`, live under `rss2025/` and are on PyPI only up to `playground==0.2.0`. There is no G1 joystick task in the new `tasks/` folder. | Walking comes from the `rss2025` G1 joystick environments (JAX / MJX). Pin versions on day 1. |
| Walking training time | The Playground paper reports G1 flat-ground training “under 30 minutes on two RTX 4090.” A community reproduction on one Colab A100 took about 90 minutes for about 2×10⁸ steps. The published recipe is 200M flat steps, then a 100M rough-terrain finetune. | A single RTX 4070 Ti is est. 2–4 h per flat run, longer with the rough finetune (est.). Train locally first. |
| JAX on Windows | JAX has no native-Windows NVIDIA GPU support. WSL2 is listed as experimental and needs Windows 10 21H2 or later plus the NVIDIA Windows driver. Windows 10 reached end of support on 14 October 2025. | Train in WSL2 on the local workstation. Day 1 gate: `jax.devices()` shows the GPU, otherwise fall back to a small cloud box. |
| G1 hands | The stock 29-DoF G1 model has no fingers. MuJoCo Menagerie has `g1_with_hands.xml` (43 DoF, 7-DoF hands with Dex3-1-style joints: thumb 0–2, index 0–1, middle 0–1). Dex3-1 is a three-finger hand, not a five-finger human hand. LeRobot’s G1 MuJoCo repository also has Dex1 grippers and other end effectors. The Playground G1 walking XML is a feet-only collision model. | Grasping needs a second model with real hand collisions. The walking policy and the manipulation scene therefore use different MJCF models (a sim-to-sim gap, and a named risk). Default hand: Dex3-1, with a simple gripper as fallback. This choice is still open. |
| Human-1M-100K | Licensed CC BY 4.0; commercial use is allowed with attribution. The content is egocentric video, language labels, head pose, and 21 keypoints per human hand (positions and per-joint quaternions, with masks and confidence), in LeRobot v3.0 format. The dataset card names no target robot and ships no robot retargeting files. Retargeting is shown only in the Explorer Space. The card is silent on consent and face blurring; CC BY does not cover people’s privacy or publicity rights. | Human-1M cannot drive a G1 hand directly. A retargeter has to be written (human keypoints to Dex3-1 joints, plus wrist pose to arm IK). Human-1M is used for reach, grasp, and place trajectories, timing, and grasp pre-shapes, mainly in phase 4, not week 1. No source human video goes into investor material until it has been checked. |
| CPU workstation | A secondary workstation has no GPU, 8 CPUs, and 15 GB RAM. | That machine handles CPU rendering, log analysis, and documentation. Training runs on the local GPU workstation. |

**Net effect.** Week 1 uses a learned walking policy plus a classical arm controller for the pickup. The Human-1M-learned hand policy moves to phase 4, where it can be compared against the week-1 baseline.

## Architecture

Every component is labeled on screen and in the docs as **Learned**, **Planned (classical)**, **Scripted**, or **Privileged sim state**. No component is unlabeled. The renderer reads the decision log, so the overlay cannot disagree with what the robot did.

```mermaid
flowchart LR
  stim["Obstacle appears<br/>hidden seed or viewer click"]
  sense["Sense<br/>simulated range sensor<br/>to occupancy grid"]
  decide["Decide<br/>reroute, wait, or<br/>move the obstacle"]
  act["Act<br/>waypoint follower to<br/>velocity command"]
  walk["Walking policy<br/>Learned RL, legs"]
  arm["Arm and hand<br/>Week 1: scripted IK + grasp<br/>Phase 4: Human-1M policy"]
  phys["MuJoCo physics<br/>real collisions and contact"]
  render["Renderer<br/>reads the same decision log"]

  stim --> sense --> decide --> act
  act --> walk --> phys
  act --> arm --> phys
  phys --> render
```

![System architecture: sense, decide, act, then a learned walking policy and an arm-and-hand controller, all stepping into MuJoCo physics and a log-driven renderer.](architecture.png)

The sense stage is a head-mounted simulated range sensor (ray casts) that fills an occupancy grid. It is disclosed as a simulated sensor, not camera vision. The decide stage is a cost-based planner (A* on an inflated grid, plus option costs). Every decision is written to a log at decision time: time, sensed state, options, costs, and choice.

## Success criteria

Numeric targets below are proposals, to be set at gate 0.

| Milestone | Success looks like |
|---|---|
| **Week 1** (walking + pickup) | (a) The learned G1 policy walks to commanded waypoints, turns, and stops, over 20 runs from randomized starts, with at most 1 fall (proposed). (b) A standing G1 picks a 5–6 cm block from a table and places it in a zone, in at least 14 of 20 randomized trials (proposed; the honest number is published whatever it is). (c) An obstacle appears mid-walk and the robot reroutes without contact in at least 18 of 20 runs (proposed). (d) The log, overlay, and A/B harness work. (e) First chase-cam clips are rendered. |
| **Phase 2** (integrated) | Walk to the table, pick, carry, and place in one continuous run, in at least 12 of 20 end-to-end trials (proposed). Live demo v1 runs on the local workstation. |
| **Phase 3** (decision depth) | At least three distinct decision types are visible (reroute, wait, move the blocking block). Same-start / different-obstacle A/B proof for each. A 30-run seeded eval with raw logs published. Investor video cut v1. |
| **Phase 4** (Human-1M hands) | A hand policy trained from Human-1M-derived references matches or beats the week-1 scripted grasp on the same 20-trial test, or we report that it does not. A GR00T fine-tune is only a quoted option and requires approval. |

## Phases and week-1 day plan

Day 1 is the first working day after a go-ahead. Durations are estimates.

| Day | Work | Owners | Output |
|---|---|---|---|
| 1 | Check WSL2 and JAX GPU on the local workstation (`winver`, `wsl --version`, `jax.devices()`). Pin Playground (`rss2025`, `playground==0.2.0`) and MuJoCo versions. Smoke-train `G1JoystickFlatTerrain` and record steps/s. Load Menagerie `g1_with_hands.xml`. Download Human-1M sample episodes. License and attribution memo. | Engineering, hands-on build, research | Environment check report, steps/s, gate 1 |
| 2 | Launch walking run 1 (flat, then rough finetune, local). Build the scene: floor, table, blocks, obstacle pool. Define the log schema (append-only JSONL with a hash chain). | Engineering, hands-on build | Run 1 training, scene MJCF, log schema |
| 3 | Evaluate walking policy 1. Waypoint follower. Start arm IK and Dex3-1 grasp on the standing robot. Decide the arms-versus-walking approach (arms commanded externally; walking trained with random arm poses as a disturbance). | Evals, engineering, hands-on build | Walking eval v1, IK reach demo |
| 4 | Pick-and-place on a standing robot, 20 randomized trials. Launch walking run 2 (arm-robust) overnight. **Gate 2: mid-week review.** If grasp success is under 30% by now, switch to the gripper fallback. | Hands-on build, engineering, evals | Pickup baseline numbers, gate 2 decision |
| 5 | Decision-layer MVP: range sensor, occupancy grid, A*, options, overlay, hidden-seed obstacle drop from the pool. | Engineering, hands-on build | Reroute working in sim |
| 6 | Eval batch: 20 same-start / different-obstacle pairs with hidden seeds. Claims and label review. First chase-cam renders on the CPU workstation (CPU / EGL). | Evals, claims review, hands-on build | Eval report, raw logs, first clips |
| 7 | Review packet: numbers, clips, honest-misses list, open issues. **Gate 3.** Buffer for slips. | Coordination, all | Week-1 milestone review |

| Phase | Time (est.) | Scope |
|---|---|---|
| 2: integrate | Week 2 to 3 | Walking with arms and a carried block; walk-pick-place in one run; live demo v1 |
| 3: decision depth + video | Week 3 to 4 | Wait / reroute / move-the-blocker decisions; full proof harness; investor video v1 |
| 4: Human-1M hands | Week 5 to 6 | Retargeter, hand reference set, small policy, comparison against the scripted baseline |
| 5 (deferred) | Open | GR00T fine-tune; only with a quote, and it requires approval |

## Owners and review gates

| Role | Responsibility |
|---|---|
| Coordination | Review packets, milestone documentation, and the review gates |
| Research | Dataset and license fit, retargeting research, Human-1M sample analysis, attribution wording |
| Engineering | Stack, versions, training setup, cloud GPU and spend tracking, scene and controller engineering |
| Evals | Seeds, A/B harness, failure diagnostics, published numbers |
| Claims review | Honesty-of-claims review, component labels, and a privacy check on dataset material |
| Hands-on build | Step-by-step execution on the workstations, and renders |
| Pierce Rudman | Reviews at each gate, and approves local-workstation access and anything public |

| Gate | When | Decision |
|---|---|---|
| 0 | Before day 1 | Approve the plan, success targets, start date, and open decisions; confirm spend approval |
| 1 | End of day 1 | Local WSL2 training is acceptable, or use a small cloud box |
| 2 | Day 4 | Hand strategy: Dex3-1 or gripper fallback |
| 3 | Day 7 | Week-1 milestone accepted, or one fix cycle |
| 4 | End of each phase | Accept the phase and set the next scope |
| 5 | Before anything leaves the team | Claims review is done; approval is required for external or public use |

## Proof and credibility checklist

- [ ] Hidden random seeds: obstacle position and type are drawn from a seed. The SHA-256 of the seed is committed to the log before the run starts. The seed is revealed after.
- [ ] Live decision overlay rendered from the decision log, not from a separate script. Logged at decision time (sim step, wall time, sensed state, options, costs, choice).
- [ ] Same-start / different-obstacle runs: identical initial state and physics seed, the obstacle differs, the trajectories differ. Shown side by side.
- [ ] Raw logs kept for every run (decision JSONL, joint states, contacts, config, git commit, library versions), hash-chained.
- [ ] Component labels (Learned / Planned / Scripted / Privileged sim state) on screen and in the docs.
- [ ] Honest-misses policy: every run is counted. Failures and falls are reported with the success rate. At least one failure or recovery clip is in the video. No cherry-picked takes.
- [ ] Decorative or overlay elements do not touch the physics.
- [ ] Non-clipping check: an automated max-penetration scan plus a camera-versus-geometry ray check on every render.
- [ ] Claims review before anything external. Attribution line present.

## Live demo design

- **Runs on** the local workstation (Ryzen 7 5800X, RTX 4070 Ti). The walking policy is a small network exported to run on CPU, with native MuJoCo physics. Expected to run in real time (est., benchmarked on day 2). Viewers watch by screen share. No hosting cost.
- **Viewer interaction.** A browser page next to the 3D view shows a top-down map. The viewer clicks to drop an obstacle (box, cylinder, or block) and picks “random (hidden seed)” or “place it myself.”
- **Obstacle mechanics.** Obstacles come from a pre-allocated pool of real physical bodies parked off-stage and teleported in, so they have full mass and collisions.
- **On screen.** Live decision overlay (options, costs, chosen action), component labels, a run counter with a success/miss tally, and the attribution footer.
- **Fallbacks.** Replay of logged runs if the workstation is busy; a “reset to start” button; replay clearly separated from live mode.
- **Not tested yet.** A CPU-only workstation could host a lower-frame-rate version; unverified.

## Video shot list

Each angle is 8–10 s max, with a smooth critically damped chase camera and look-ahead, real-time pacing (no speed-up unless labeled), and no clipping.

| # | Shot | Length |
|---|---|---|
| 1 | Cold open: wide chase, G1 walks a waypoint path | 8 s |
| 2 | Side chase: gait close-up | 8 s |
| 3 | Top-down: obstacle appears, overlay shows options and costs | 8 s |
| 4 | Chase from behind: robot reroutes around it | 9 s |
| 5 | Split screen: same start, obstacle left vs right, different routes | 10 s |
| 6 | Overlay close-up: decision log line at decision time | 8 s |
| 7 | Approach to table, three-quarter angle | 8 s |
| 8 | Hand close-up: grasp | 9 s |
| 9 | Carry and place | 9 s |
| 10 | (Phase 3) Blocking block: decides to move it vs go around | 2 × 9 s |
| 11 | Honest miss: failed grasp or stumble, then recovery | 8 s |
| 12 | End card: run counts, seeds, success rate, attribution line | 6 s |

## Compute and budget

GPU time on the local workstation is not billed. Cloud rates were not looked up. The cost view below uses a rough $0.50–$2 per GPU-hour *(est.)*, so $50 buys roughly 25–100 GPU-hours.

| Phase | Local GPU hours (est.) | Cloud cap | What the cloud money is for |
|---|---|---|---|
| Week 1 | 10–20 h | $0 default, up to $5 | Only if WSL2 / JAX fails or the local run is too slow |
| 2 | 20–40 h | $12 | Walking-with-arms retrain sweep |
| 3 | 10–20 h | $8 | Robustness retrain, extra eval seeds |
| 4 | 20+ h | $15 | Hand-policy experiments |
| Reserve | | $10 | Overruns |
| **Total cap** | | **$50** | Hard stop at 80% spent, then a decision on how to continue |

Rendering and log analysis run on the CPU workstation (no cost). A GR00T fine-tune is deferred: it is likely above $50 and would need a quote. Cloud spend requires approval.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Dex3-1 grasp is unreliable in MuJoCo | Larger blocks (5–6 cm), power grasp, friction tuning; gate 2 switch to a simple gripper |
| Walking policy trained in one model, run in another (sim-to-sim gap) | Evaluate early on the final model; retrain with the arm payload and random arm poses |
| WSL2 / JAX GPU does not work on Windows 10 Home | Day 1 check; $5 cloud fallback |
| Playground repository moved; versions drift | Pin versions on day 1; vendor a copy of the G1 environment |
| Training longer than estimated | Smaller env count, fewer steps, accept a smaller policy; cloud cap |
| “Decision” looks scripted | Overlay from the log, hash-committed seeds, same-start A/B, counterfactual replay |
| Overclaiming (for example “learned from human video”) | Claims review; the week-1 pickup is labeled Scripted |
| Dataset privacy and publicity rights | No source human footage in investor material until checked; attribution everywhere |
| Windows 10 is out of support | Keep it patched and away from risky use; consider Windows 11 or a Linux workstation |
| Scope creep | Phase gates; one new decision type at a time |

## Open decisions

1. Hand: Dex3-1 first with a gripper fallback (recommended), or gripper from the start.
2. Perception disclosure: simulated range sensor (recommended) versus camera vision (much more work).
3. Decision layer: classical planner first (recommended); add an LLM / VLM layer later only if it is logged and labeled.
4. Live demo host: local workstation by screen share (recommended) versus a paid cloud host.
5. Success thresholds in the criteria section: accept or change.
6. Start date, and how access to the local workstation is approved.
7. Spend, public or investor release, and use of the company name require approval.
8. Motion-capture datasets: skip LAFAN1 / AMASS-based imitation for investor material because of non-commercial license caveats, unless research clears the licenses.
9. Name for the showcase.

---

Contains data from NVIDIA PhysicalAI-Human-1M-100K, CC BY 4.0
