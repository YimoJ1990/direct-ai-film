# Project Manifest: project.json

Use UTF-8 JSON. The validator uses the Python standard library. Add project-specific fields as needed without including credentials.

## Fields

- `project_id`, `version`: nonempty strings. Versions such as `v1` and `v2` work well.
- `mode`: `review`, `direct`, or `prompts_only`.
- `stage`: `planned`, `plan_approved`, `images_generated`, `assets_approved`, or `prompts_ready`.
- `source`: source name, required `version`, and actual input provenance.
- `approvals`: entries with `scope` (`plan`, `images`, `assets`, `prompts`), `version`, and `evidence` (user wording or timestamp). Use optional `asset_ids` or `segment_ids` to document narrower approval.
- `assets`: entries with `id`, `type` (`character`, `clothing`, `scene`, `prop`, `product`, `continuity_frame`, `style`), `status` (`existing`, `missing`, `candidate`, `approved`, `generated`, `failed`), and `name`. For image generation, keep the prompt and any output path or Library ID. Use `owner` to associate wardrobe with a character asset.
- `segments`: entries with `id`, `title`, `scene_id`, `global_start`, `duration`, `references`, and `shots`.
- `references`: entries with sequential `index` starting at 1, an existing `asset_id`, and a descriptive `role`. Use the separate `first_frame_asset_id` for a continuity frame instead of assuming it is Image 1.
- `shots`: entries with `id`, `start`, `end`, `characters` (character asset IDs), `action`, `camera`, and `end_state`. Optional fields include `dialogue` (character ID as `speaker`, `text`, and optional boolean `offscreen`), `props_before`, `props_after`, and `cut_reason`.

All times are in seconds. Local segment time starts at zero. Segments are contiguous on the master timeline unless `allow_global_gaps` is set to `true`. Shot IDs are project-wide, for example `S02-A-01`, even if a clip prompt labels it “Shot 1.”

```bash
python scripts/validate_project.py /absolute/path/project.json
```

Exit code 0 means structural validation passed, 1 means a validation error, and 2 means the input could not be read or parsed. Warnings require human judgment, for example about dialogue timing. Validation does not establish medical accuracy, visual quality, character consistency, or actual authorization; check those in the current project.
