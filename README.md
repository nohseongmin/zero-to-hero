# Zero To Hero

Give your coding agent a screenshot, a sketch, or a one-line idea. It uses Zero To Hero to build a small game you can play from start to finish.

The default target is a single-player browser game. You can specify another engine or platform. The builder needs file access and a way to run or export that target. Completing visual review requires a separate agent that can inspect gameplay screenshots or clips. The skill itself is plain Markdown.

## Try it

Download the repository or clone it:

```sh
git clone https://github.com/nohseongmin/zero-to-hero.git
```

1. For a host with skill discovery, copy the `zero-to-hero` folder containing [SKILL.md](SKILL.md) into its skills directory. For other coding agents, attach the file or point the agent to it directly.
2. Open a game workspace and give the agent one of the prompts below. Attach the image when using a visual prompt.
3. Open the build using the launch instructions returned by the agent. You also get the editable source, credits for third-party assets where needed, and a short playtest report.

**One-line idea**

> Use Zero To Hero. Make a game about a moth that can cross the garden only while the porch lights are on.

**Screenshot or sketch**

> Follow the attached SKILL.md. Turn this drawing into a short playable game. Keep the sense of scale between the tiny boat and the enormous waves.

## How it works

```mermaid
flowchart TD
    A["Screenshot, sketch, or idea"] --> B["Choose the core action, priorities, and ending"]
    B --> C["Build one complete round"]
    C --> D["Play the build and measure the busy scene"]
    D --> E["Evaluator inspects a gameplay capture and gives visual feedback"]
    E --> F["Builder revises the scene and replays the same moment"]
    F --> G{"Evaluator compares both captures. Does the fix pass?"}
    G -->|Revise| F
    G -->|Pass| H["Package and play the exported copy"]
    H --> I{"Does the packaged round pass with the reviewed appearance?"}
    I -->|Needs work| D
    I -->|Yes| J["Deliver the build, source, and comparison evidence"]
    E -->|Review unavailable| K["Deliver with visual review incomplete"]
    G -->|Comparison unavailable| K
```

For example, the evaluator might spot spray hiding a warning just before a boat hits a wave. The builder adjusts the effect, replays the same wave from the same camera, and returns both frames. The evaluator checks whether the warning is now visible in time. The handoff includes both captures and its verdict. A solo playtest can still produce a runnable build marked **visual review incomplete**.

Community skills and external art tools are optional. Try them on one representative problem or asset and keep the result if it works in the game.

Released under the [MIT License](LICENSE).
