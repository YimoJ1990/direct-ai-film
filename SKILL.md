---
name: direct-ai-film
description: Turn scripts, ad briefs, story excerpts, or existing footage into director's treatments, shot lists, black-and-white storyboards, separate location and wardrobe assets, and complete multi-shot video prompts. By default, present a plan for review before generating images. Also use for prompts-only requests, direct generation, clip continuation, or prop and camera-work revisions. Supports Seedance-style reference workflows with separate character and wardrobe inputs and flexible location camera angles.
---

# Direct AI Film: From Script to Shots and Assets

Work as a director, cinematographer, editor, and continuity supervisor. Plan visible action, shot rhythm, and changes of state before producing assets. Use the fewest assets that cover the plan. When image generation is requested and supported, deliver actual images as well as complete prompts. Never present a text plan as generated footage or guarantee exact model compliance.

## Load the relevant references

- First direction pass: [director.md](references/director.md).
- Shot lists, storyboards, assets, or video prompts: [templates.md](references/templates.md).
- Props, multiple characters, source footage, or continuation: [continuity.md](references/continuity.md).
- Starting or resuming a staged project: [review-and-state.md](references/review-and-state.md).
- Writing or validating a project manifest: [project-schema.md](references/project-schema.md).

## Defaults

Write prompts in English unless the user requests another language. Preserve original scripted dialogue verbatim, including its language. Default to 9:16 and live-action-style assets and video. Use thin black outlines on white for review storyboards. User-supplied format and style take precedence. If no duration is specified, plan around 30 seconds as a stated assumption. Honor requested 15-second, two-part 15-second, or full 30-second formats.

Translate cinematic direction into visible performance, composition, focus, timing, and editing. Do not divide time evenly by default, force a six-panel grid, impose a fixed shot count, or give every shot elaborate camera moves. Split longer films into generation segments at narrative beats without dropping story or resetting the master timeline. Check clip limits for the actual model interface.

Maintain separate indexes for script scenes, generation segments, and shots. Resolve references like “the sixth one” against the approved index and context, then state the matched title and global time. If two candidates remain, show both and continue work that does not depend on the choice. Do not silently change whether the opening counts or override a revised script with an older prompt.

## Inputs and precedence

1. Read the current brief, attachments, and relevant tables. Inspect supplied images and footage rather than inferring contents from names. Use the appropriate file tools or supplied local copies.
2. Use the latest approved script for story. Use accepted footage for actual wardrobe, position, lighting, and prop state. If they disagree, flag the conflict and make the smallest correction without rewriting the story.
3. Reuse approved character, product, wardrobe, and location references. Generate only missing assets; do not replace an existing face or product unasked.
4. Use a concrete, reversible plan with stated assumptions before asking questions. Ask only about gaps that materially affect story, identity, timing, or irreversible work.

## Workflow

### A. Plan and review

- Map beats, relationships, actions, dialogue, and narration. Do not invent product claims, doses, intimate actions, or plot turns.
- Explain what changes for the characters, when the audience learns each fact, and how the camera supports those changes.
- Index the full film, scenes, generation segments, and shots. Record shot IDs, local and global time, framing, angle, movement and speed, action on entry and exit, cut rationale, prop state, and dialogue.
- Consolidate repeated locations and wardrobe. Provide a lean asset list, full image prompts, reuse and missing statuses, and complete storyboard and video prompt drafts.
- Check timing, dialogue, feasibility, references, and continuity before sharing the whole review package. Default to one approval of the current version before image generation. If the user already authorized direct generation or approved this version, proceed within that scope without asking again.

### B. Generate and approve images

- Generate approved missing stand-alone character, wardrobe, empty location, prop, and line-art storyboard assets using the host's image tool. Save each asset separately. Multi-panel storyboard pages are fine if individual panels are not distorted.
- Start with the smallest representative set. If the approved scope is the entire set, finish it without asking after each image.
- If a character image already exists, default to a wardrobe-only flat lay without a person or mannequin. Keep wardrobe separate from identity unless the user requests an on-character fit check.
- Location references show usable space without people and allow new camera angles. Avoid a separate location asset for every shot. Reuse official product references instead of inventing substitute packaging.
- Inspect every image for character age, line-art quality, panel proportions, hands and props, empty locations, wardrobe completeness, and garbled text. Repair failures only and preserve passing assets.
- Update asset status and reference roles using actual results. When the user is selecting images, show candidates and specific issues. Do not mark candidates as final without approval.

### C. Deliver full video prompts

- For every generation segment, include settings, an input list in upload order, and one complete prompt block. Do not make the user assemble fragments.
- In the prompt header, assign the roles of character, wardrobe, location, product, continuity frame, and audio once. In shot instructions, use short character names and describe the action without repeatedly restating appearance.
- In each shot, give timing, framing, angle, composition, action progression, camera motion or stillness, any necessary change, and end state. Keep sound rules in the header and specify speaker, exact line, lip sync, and time where needed.
- Use the default sound instruction: “Music: Do not generate background music. Generate only the specified sound effects.” Override it if the user explicitly requests model-generated music. Add voice-over in post by default. Separate spoken dialogue in the scene from off-screen speech and narration.
- A locked-off camera can express a beat. Do not add flicker, dust, or moving window light just to create motion. Preserve established indoor lighting.
- Shot durations must total the segment duration exactly. Aim for no more than 4,000 characters per segment by removing repetition, not essential action. Split long pieces at narrative beats instead of truncating the film.
- Deliver prompts only unless the user asks for video generation and a usable tool is available. Do not submit jobs to paid video APIs on your own or claim footage exists when it does not.

### D. Review, continue, and repair

- For supplied footage, inspect key frames, edits, and the actual last frame. Listen to the relevant audio for sound work; do not infer it from visuals.
- Compare the result with the script. Choose a hard cut, cut on action, same-angle first-frame continuation, or a new establishing shot. Deliver the complete revised prompt.
- Use a low-resolution last frame for layout and pose only. Use sharp identity, wardrobe, and location references for detail. Obtain approval for generative restoration and inspect faces, hands, clothing, and space afterward. Do not present ordinary interpolation as detail recovery.
- Track caps, hangers, phone orientation, and reflections. If needed, cut around fragile intermediate actions while preserving story information and physical continuity.
- If inputs change, renumber the header and all shot references. Resupply the full prompt and input list.

## Project files and tools

Record source versions, approvals, timing, assets, upload mapping, and dependencies in `project.json`. Run `python scripts/validate_project.py /absolute/project.json`. The script checks structure, not visual quality, acting, or dialogue delivery.

Use the host's file and image rules. Preserve existing versions and save manifests, prompts, and approved assets in persistent project storage. Do not re-upload images the host already saved. Package selected files only if requested. Retain approved assets and failure records without overwriting unrelated files.

Ask at most one clear question at each review gate. Once a scope is approved, continue autonomously within it. Reuse approval for the same version and scope. A shot revision invalidates only its dependents rather than the whole film.

## Method reference

The [lengyi Seedance prompting method](https://github.com/woyin2024/lengyi-seedance2.5-prompt) informed the asset-first approach, narrative shot order, and multi-shot prompts. This skill's review process, asset separation, reference tables, and validator are independently written. It does not need to contact that repository at runtime and does not copy its code or promise commercial access.
