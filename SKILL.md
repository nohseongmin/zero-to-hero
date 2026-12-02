---
name: zero-to-hero
description: Build and playtest a small, complete game from a screenshot, drawing, or one-line idea. Use when the user wants a runnable game build and source files. Covers concept interpretation, community skill selection, asset integration, and release verification.
license: MIT
---

# Zero To Hero

Take one creative input through to a playable build. Work in the user's game project or a new game directory. Keep the skill installation separate from generated games.

## 1. Decide what the player does

Inspect the supplied image or read the idea. For an image, identify the details a player should recognize at gameplay scale. For a sentence, identify the action or tension worth preserving. If the host cannot see the attachment, request a short description. For a screenshot of an existing game, design original characters, assets, and levels.

Write a short working brief with the input cues, your interpretation, the player's repeated choice, the game's ending, and one question playtesting should answer. Choose reversible details yourself and proceed with the build.

Give the first scene a recognizable point of view. Pick a concrete detail from the input and decide how it shapes both the composition and a player action. For a tiny boat in enormous waves, a low camera could let a crest briefly hide the harbor light, making the moment it reappears a steering cue. For an abstract game, a relationship between shapes, motion, or silence can do the same work. If the user supplies visual direction, carry its distinctive proportions, framing, or marks into play.

Honor the requested engine, platform, and input device. With no preference, build a short single-player browser game. Prefer a self-contained HTML build when it suits the game. Choose a target device or test environment, a frame-time target, and the busiest representative scene. Rank the project's priorities up front. A useful default is reliable controls and completion, then stable frame pacing, then readable action, then decorative detail.

## 2. Build one complete round

Implement the smallest version that lets a player discover the controls, make a meaningful choice, reach an outcome, and start another round. Use simple art that preserves cues needed for play. If silhouette or color carries a rule, represent it in the first build. Run the round before adding more content.

Choose one moment worth refining early. Render it at playing size and try its decisive input. Match the character, scenery, and interface in scale and visual treatment. Give that input a response specific to the action through motion, timing, or sound. Keep interface copy that helps the player act, understand a consequence, or hear a character's voice. If a title card, status panel, or effect competes with the action, try the scene without it before commissioning more art.

## 3. Route work to skills when they help

At the first scene and after each playtest finding, define the next job by its input, expected output, and acceptance check. Look in project and installed skills first. Search a public skill registry or an upstream repository when the task needs specialist tools or is likely to recur. Read the candidate's instructions and inspect its scripts, engine support, permissions, and license before use. Use existing authorization for installs, uploads, and paid calls. When authorization or a compatible tool is unavailable, take the local route if it can meet the brief.

| Observed need | Skill or tool to look for | Trial before adopting |
| --- | --- | --- |
| First-time players miss a warning | Visual playtesting or game UI review | Replay the encounter with no coaching. Check whether the warning is visible before the player must act. |
| The frame stalls when a crowd appears | Profiler for the target runtime | Reproduce the stall and identify its cause before choosing an optimization. |
| The same prop family needs several variants | Asset generation and engine import | Try one prop. For 3D, a tool such as Tripo can supply a candidate and Blender can refine it. Compare shape, scale, readability, and frame cost in the actual scene. |

If a specialist skill helps, record its source, revision when available, and the conditions under which the trial passed. If it fails, keep the last working build and try a simpler approach. The core workflow can run with locally authored assets.

## 4. Review the experience and iterate

Play the round, exercise the core choices, and measure frame times in the busy scene. Reproduce and fix gameplay issues. Complete the following visual review in addition to those checks.

1. **Send a real gameplay scene to an independent evaluator.** Spawn a separate, vision-capable reviewer agent, or use a separate agent session on hosts without native subagents. Give it a neutral player task and access to the running build. Save a **before** screenshot at playing size during a meaningful action, or a short clip for a motion issue. Record how to reach that moment: level, checkpoint or seed, input sequence, camera, and viewport as applicable. If the reviewer cannot open the build, attach the actual capture for it to inspect. Keep source code and the builder's explanation out of the review.
2. **Get visual feedback before editing.** Ask the evaluator what draws its eye, which detail feels out of place, and what the player needs to see at that instant. Have it identify a visible detail at a location or timestamp, explain its effect, and state what an improvement would look like. If this scene yields no actionable finding, try another representative moment. Keep honest findings; an unneeded change cannot establish that a visual issue was fixed.
3. **Revise and recapture.** Make a targeted visual change for the chosen finding. Replay the recorded sequence and save a separate **after** capture. Match the gameplay event, camera, viewport, and relevant game state so the reviewer can judge the change. When exact replay is unavailable, disclose any difference and retake the capture if it could explain the apparent improvement.
4. **Return both captures to the evaluator.** Have it inspect the pair and cite the visible difference against its original criterion. Record its verdict: **pass** when the requested improvement is visible and no new visual obstruction appears, or **revise** with the remaining problem. On revise, edit and recapture the same moment and submit it again. Recheck gameplay and frame pacing after a visual fix affects them.

Keep the two captures with the playtest report and identify the evaluator, scene, feedback, change, and comparison verdict. Only an independent agent's passing comparison closes visual review. Builder self-review, human feedback, and automated gameplay tests can supplement it. If an independent evaluator, usable capture pair, actionable revision, or passing verdict is missing, deliver the best available build as **visual review incomplete** and name the missing evidence.

## 5. Ship the build you tested

Package the actual game with its runtime assets. For the default browser target, deliver an entry HTML file and any required local files together. If it needs HTTP, give a tested local launch command and state its prerequisites. For other targets, export a runnable package for the requested platform.

Open the packaged copy in a clean location away from the source tree. From that copy:

- Start a fresh session and discover the controls from the game.
- Exercise the core choice and reach its intended ending. Check failure or recovery when the design includes it.
- Restart and verify a fresh round. Check for missing assets and runtime errors.
- Recheck the reference cues, the playtest question, and frame pacing in the representative scene. State the device or environment actually tested.

Hand over the build entry point, editable source, launch instructions, third-party notices where required, and the playtest report with links to the before and after captures. Mark the game complete only after the packaged round passes and the visual review passes for the delivered appearance. If the reviewed scene changes during packaging or a later edit, send a fresh capture from the release candidate for comparison before closing. If execution is unavailable, label the build unverified.
