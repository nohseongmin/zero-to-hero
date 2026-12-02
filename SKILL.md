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

Give a reviewer the build and a neutral player task such as “Finish the first round.” Keep source code, implementation notes, and the intended solution out of the reviewer's context. Use a separate agent, a fresh session, or a human player where available. A solo agent can perform a self-review and label it as such.

Capture the opening, a consequential choice, and the outcome. Use a clip or input trace for timing issues and screenshots for spatial issues. Measure frame times in the busy scene on the named environment. A still image cannot establish input feel or smoothness. When a capability is missing, collect the evidence available and identify the unverified claim.

After the neutral playtest, show the reviewer a gameplay frame with the title hidden and a short sequence of the main action. Ask “What do you remember about this place or action?” and “Which detail could move unchanged into an unrelated game?” Compare their observations with the brief. A familiar control or a clear health bar can earn its place. If the scene's identity comes only from its labels, revise the framing, silhouette, or action feedback and compare the same moment again. Preserve readability and frame pacing during the revision.

For each finding, record the scene or timestamp, player action, observed effect, and retest condition. Fix the highest-priority issue, replay the same sequence under comparable conditions, and check earlier passing behavior. Compare the result with the original input before polishing assets. Stop polishing when the acceptance checks pass. If the available budget runs out first, deliver the best working build and identify the remaining blockers.

## 5. Ship the build you tested

Package the actual game with its runtime assets. For the default browser target, deliver an entry HTML file and any required local files together. If it needs HTTP, give a tested local launch command and state its prerequisites. For other targets, export a runnable package for the requested platform.

Open the packaged copy in a clean location away from the source tree. From that copy:

- Start a fresh session and discover the controls from the game.
- Exercise the core choice and reach its intended ending. Check failure or recovery when the design includes it.
- Restart and verify a fresh round. Check for missing assets and runtime errors.
- Recheck the reference cues, the playtest question, and frame pacing in the representative scene. State the device or environment actually tested.

Hand over the build entry point, editable source, launch instructions, and any required third-party credits or license notices. Briefly report the interpretation, what was played, and unresolved issues. If execution is unavailable, hand over the artifact as an unverified build. Claim completion only for checks that actually ran.
