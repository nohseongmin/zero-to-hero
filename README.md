# Zero To Hero

Give your coding agent a screenshot, a sketch, or a one-line idea. It builds a small game you can play from start to finish, produces the art and sound for its central action, and tests the packaged build.

![A yellow tower crane lifts a steel beam beside the red steel frame of a building under construction](docs/images/cover.webp)

*Original concept art for this guide. The gameplay captures below come from a separate playtest.*

[Quick start](#quick-start) · [See a playtest](#a-playtest-in-two-frames) · [Read the skill](SKILL.md) · [MIT license](LICENSE)

## Quick start

1. Download this repository or clone it.

   ```sh
   git clone https://github.com/nohseongmin/zero-to-hero.git
   ```

2. Open a game workspace in your coding agent. Attach [SKILL.md](SKILL.md), or copy the `zero-to-hero` folder into the host's skills directory if it supports skill discovery.
3. Give the agent a prompt. Attach the image if you are starting from a sketch or screenshot.

   > Use Zero To Hero. Build a game about a lock keeper guiding the last barge home before the fog rolls in. Deliver a playable build.

   > Use Zero To Hero with this sketch. Keep the tiny boat and the enormous waves. Let me steer by watching for the harbor light between crests.

The default is a short, single-player browser game. To target another engine, platform, or input device, name it in the prompt. The host needs a way to write, run, and package the game. A second agent or independent agent session must be able to see gameplay captures to close visual review. Sound review needs someone who can hear the running game or its recorded mix.

## A playtest in two frames

In *Lock No. 4*, the player waits for a signal before moving the barge. In the first capture the lamp reads **GO** and the status says the gate is open. Look at the water directly in front of the bow.

| Before the fix | After the fix |
| --- | --- |
| ![The green GO signal is lit while the gate arms still meet across the channel](docs/images/lock-before.png) | ![At the same barge position, both gate arms lie against the banks and the channel is clear](docs/images/lock-after.png) |

An independent evaluator spotted the contradiction. The builder changed how the open gate was drawn, replayed the same input at the same barge position and camera, and sent both frames back. The evaluator confirmed that the passage was visibly clear. These captures document a visual-review trial. The audio example below illustrates how to run a listening review.

## Produce the art and sound for one encounter

Suppose the brief is a night-driving game and the moment that matters is losing grip on a wet corner.

| | What the builder produces | What the reviewer checks |
| --- | --- | --- |
| **Graphics** | A car and roadside art made for the driving camera. Start with supplied artwork, generate a missing illustration or texture, or import a suitable model and materials. Try the first asset at its actual size before making the rest. | As the car turns, can the player still read its silhouette and see the edge of the road? Inspect the integrated scene during the maneuver. |
| **Sound** | An engine under load and a tire sound tied to loss of grip. Use a recording, licensed sound, authorized generator, or a synth patch designed for the action. Let the scrub fade as traction returns. | Listen through entry, slide, and recovery with the complete mix playing. Can the listener tell when grip returns? If the engine masks the cue, adjust the mix and replay the same inputs at the same listening volume. |

Pixel art, procedural graphics, and synthesized sounds can suit the brief. Temporary sprites and test beeps count as prototype assets. Community skills can help with specific jobs such as sprite preparation, model optimization, or Foley. The builder tries a candidate on one asset or event before applying it across the game.

<details>
<summary><strong>Follow the build and review loop</strong></summary>

```mermaid
flowchart TD
    A["Screenshot, sketch, or idea"] --> B["Build one round and produce its art and sound"]
    B --> C["Capture a consequential moment in play"]
    C --> D["Independent evaluator gives visual feedback"]
    D --> E["Revise and capture the same moment"]
    E --> F{"Does the side-by-side comparison pass?"}
    F -->|Revise| E
    F -->|Pass| G{"Does the in-game mix pass listening review?"}
    G -->|Revise| H["Adjust the sound and replay the encounter"]
    H --> G
    G -->|Pass or intentionally silent| I["Package and play the exported copy"]
    I --> J{"Does the delivered round pass?"}
    J -->|Yes| K["Deliver the build, source, credits, and review evidence"]
    J -->|Needs work| B
    D -->|Review unavailable| L["Deliver with visual review incomplete"]
    G -->|No listener| M["Deliver with audio review incomplete"]
```

</details>

## What comes with a finished game

- **Playable build and launch instructions.** The agent opens the packaged copy in a clean location, plays through the outcome, and checks restart.
- **Editable source and asset credits.** The credits identify the art and sound that actually shipped, where they came from, and any required attribution.
- **Review evidence.** You get matched before-and-after captures with the visual evaluator's verdict, plus a clip of the in-game mix for a game with sound. An explicitly silent brief is recorded as such.

If either review cannot be performed, the handoff names the missing check. You can still try the build and see what remains.

## License and image credits

The skill, README, and project-created illustrations and captures in this repository are distributed under the [MIT License](LICENSE). Keep the copyright and permission notice when redistributing them.

| README image | Origin |
| --- | --- |
| Steel construction site cover | Original AI-generated editorial illustration made for this repository. |
| *Lock No. 4* comparison | Unedited gameplay screenshots from the project's visual-review trial, captured in Edge at 900 × 600. |

For games you build with the skill, keep the license and attribution information for each third-party asset in the game's own credits. The repository's MIT license covers the materials distributed here. Assets brought in from a library, pack, or external service retain their applicable terms.
