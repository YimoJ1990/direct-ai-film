# Direct AI Film

Turn scripts, ad briefs, and story excerpts into director's treatments, shot lists, black-and-white line-art storyboards, standalone asset prompts, and ready-to-use video prompts.

## What you can do

- Start from a script: break down the story, consolidate assets, and design shots. Generate images after the plan is approved.
- Use one step on its own: write a video prompt for one scene, add a location or wardrobe reference, revise camera work, continue a clip, or fix prop continuity.
- Reuse existing characters and products. Keep character identity and wardrobe references separate.
- Use location references for layout and materials without copying the reference camera angle. Vary the pace according to action and emotion.

## Install and use

Download or clone the repository. Put the entire `direct-ai-film` folder in your agent's supported skills directory. Agents that support skills should start at [SKILL.md](SKILL.md). Other agents can read that file directly and load the relevant references as needed.

Image generation requires an image tool provided by the host. You can use the video prompts independently. This skill does not include a video model or access to a commercial API.

### Try these prompts

> Turn this script into a director's shot list. Show me the plan first and don't generate images yet.

> Give me the complete video prompt and ordered input list for Scene 3 only. Make it 30 seconds and use separate character and wardrobe references.

> The camera work feels flat. Keep the story and vary the pacing and cuts on action.

> Continue from the previous clip's last frame. Preserve wardrobe, location, and prop state.

## Repository layout

- [SKILL.md](SKILL.md): skill entry point and workflow.
- [references/](references/): direction, output templates, continuity, approvals, and project structure.
- [scripts/validate_project.py](scripts/validate_project.py): project structure validation. Run `python scripts/validate_project.py /path/to/project.json`.
- [agents/openai.yaml](agents/openai.yaml) and [assets/icon.svg](assets/icon.svg): display metadata and icon for compatible hosts.

Prompts default to English. Keep scripted dialogue in its original language and wording unless the user requests a translation or rewrite. The default format is 9:16 with photorealistic assets and video; review storyboards use black outlines on white. User instructions override these defaults. Check model limits in the actual interface before planning generation.

## Method reference

The asset-first and multi-shot approach was informed by the [lengyi Seedance prompting method](https://github.com/woyin2024/lengyi-seedance2.5-prompt). The direction references, review gates, asset separation rules, and validation script are independently written.
