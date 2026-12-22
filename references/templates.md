# Deliverable Templates

## 1. Review package

Open with the segment name, global time range, planned generation count, source version, and important assumptions. Explain the emotional arc, primary viewpoint, information reveals, pacing, and edit transitions.

| Shot ID | Local and global time | Framing and angle | Movement and focus | Start and end of action | Cast | Prop states | Dialogue and speaker | Reason for cut |
|---|---|---|---|---|---|---|---|---|

| Asset ID | Name and role | Existing, missing, or reused | Shots | Quantity to generate | Complete prompt |
|---|---|---|---|---|---|

Use one base environment per location. Morning and night can be variants unless the layout changes. A cardigan can be a layer rather than a new outfit. List a prop separately only when it matters in close-up, across cuts, or for product identity.

Provide complete storyboard and video prompt drafts per segment. List two to four real open decisions, or just ask for review if nothing is unresolved. For a long script, first provide the master index and consolidated assets, then complete each segment within the approved scope and distinguish what is delivered from what remains.

## 2. Standalone asset image prompts

Each prompt must stand alone: identify the object or location, design and materials, framing, proportions, light, output style, and exclusions for identity or text. Avoid references such as “see above.”

- **Character:** Generate only missing approved characters. Specify age, identifying features, hairstyle, front or slight three-quarter angle, neutral expression, even soft light, plain background, and realistic proportions.
- **Wardrobe:** Specify top, bottom, shoes, and approved accessories. Use product flat-lay photography on light gray, with realistic seams, texture, and folds. Include every listed piece. No people, bodies, mannequins, invented accessories, lettering, logos, or montage. Save each outfit separately.
- **Location:** Describe the layout, furniture, materials, time, and lighting. Show usable space at eye height with natural medium-wide perspective and room to act. No people, shadows of people, faces in reflections, readable signs, or watermarks. Borrow only layout from a storyboard, not its lines, borders, or characters.
- **Prop:** Specify one item, structure, scale, materials, required front or side view, and clean background. Reuse official product references; do not redesign the packaging.

## 3. Black-and-white line-art storyboard

Use the approved shot count and split across pages when needed. Keep reading order and protect each panel's actual video aspect ratio. Do not force a six-panel layout or stretch characters. Keep labels outside panel borders where possible. Check every panel after generation; correct labels with a layout tool instead of regenerating the page.

**Prompt template:** Create a black-and-white line-art storyboard for [scene name and global range]. Use [actual count] panels in left-to-right, top-to-bottom order. Each panel is [video aspect ratio]; choose a page aspect ratio that fits. White background, thin black outlines, white interiors for hair and clothing, no gray, shading, black fills, hatching, sketch texture, or color. Reference Image 1 only for [identity role] and Image 2 only for [wardrobe role]; specify all other inputs explicitly. No speech balloons or fine product and screen text. Show one clear instant per panel, not motion trails. Close-ups retain crown, chin, and shoulders. Full-body panels retain head and feet. Make hand, object, and contact geometry clear without compressing bodies.

For each panel specify shot ID, local and global time, framing, angle, people present, visible instant, prop state, background position, and exact external label. If an intermediate action was cut, show its before and after states only. A line-art storyboard is a framing plan, not the default style of final footage.

## 4. Complete video prompt

Put settings and inputs in upload order before one complete prompt block. Number references without overlap and rewrite the mapping if inputs change.

```text
Subjects: [character and key object names].
Characters: Image 1 defines [identity] only; Image 3 defines [identity] only. Do not inherit wardrobe.
Wardrobe: Image 2 defines what [character] wears; Image 4 defines what [character] wears. Do not inherit the reference model's identity.
Location: Image 5 defines [materials, decor, layout] only. Use the specified camera angles and keep the physical space, light direction, and object states consistent.
Props or product: Image 6 defines [structure, count, and open/closed state].
Continuity: [first-frame position, input number if applicable, prior ending state and next action; omit if unused].
Music: Do not generate background music. Generate only the specified sound effects.
Sound: [no dialogue or narration, or specify speaker, language, exact line, vocal quality, and on/off-screen or post-production role].
Specs: [aspect ratio, segment duration, style, subtitle and watermark requirements].
Shot 1 | 0.0–… s | [location, scale, position, main camera movement and speed, action progression, composition, end state].
Shot 2 | …–… s | [full shot instructions, ending exactly at segment duration].
```

Replace placeholders and remove unused inputs. When correcting one item, reissue the full prompt unless the user wants only the replacement line. Name the speaker and preserve the original line; other characters listen rather than moving their lips. Off-screen dialogue does not require a visible character to speak. Composite fine text, captions, and ingredient graphics in post; preserve the supplied brand reference without inventing lettering.

## 5. Files and handoff

Use clear names and asset IDs. Separate character, wardrobe, location, prop, and storyboard files. Package approved images, asset index, complete prompts, and approval version only if requested. Exclude failed candidates and credentials. Mark each item delivered, awaiting review, failed, or missing input.
