# Zero To Hero

Give your coding agent a screenshot, a sketch, or a one-line idea. It uses Zero To Hero to build a small game you can play from start to finish.

The default target is a single-player browser game. You can specify another engine or platform. The agent needs file access and a way to run or export that target. Visual review also needs a reviewer who can see the game. The skill itself is plain Markdown.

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
    D --> E{"Do the gameplay and visual checks pass?"}
    E -->|No| F["Choose the most important problem"]
    F --> G["Use a suitable community skill or fix it directly"]
    G --> D
    E -->|Yes| H["Package and play the exported copy"]
    H --> I{"Does the packaged round work?"}
    I -->|No| F
    I -->|Yes| J["Deliver build, source, and launch instructions"]
```

The reviewer gets a player task and the running game. The builder gets observations it can reproduce. For example, if a warning disappears behind spray, the builder can replay that wave after adjusting the effect. A frame-time spike in the same scene calls for profiling before changing the art.

The first playable scene also sets the game's visual direction. The agent picks a detail from the input that affects what the player sees and does. After playtesting, the reviewer looks at a frame with the title hidden and describes what they remember. That gives the builder a specific moment to refine while the game is still small.

Community skills and external art tools are optional. The workflow tries them on one representative problem or asset and keeps the result if it works in the game. A second agent can review the build, a human can play it, or a solo agent can report its own playtest.

Released under the [MIT License](LICENSE).
