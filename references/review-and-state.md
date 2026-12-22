# Review and Project Resumption

## Versioned approval

Track output progress as `planned → plan_approved → images_generated → assets_approved → prompts_ready`. These stages do not grant tool access or indicate a background job.

Default to one request for approval of the current plan before generating images. An explicit request to generate the whole approved scope can bypass that pause; record the wording and version, then perform internal checks. Deliver text-only prompts without waiting for image approval.

- “The plan looks good” approves the displayed version and scope.
- “Generate the location first” approves the location only.
- “Continue” or “okay” inherits a scope only when directly answering a clear review request. An ambiguous reply is not authorization to use a paid API.
- “Generate directly” skips only the relevant review stop and does not waive quality checks.
- When a revision is requested, update the version and invalidate approvals only for changed dependencies. Changing a dress affects its asset, storyboard panels, and shots, not unrelated scenes.

At a review stop, show the complete package and explain that approval normally precedes image generation. Do not stop again once the user has approved that version. Image approval is not video API authorization.

## Internal review checklist

1. Current story, exact dialogue, scene names, and global times match.
2. Pacing varies for a reason; actions and camera movements are achievable in the available window.
3. Timing is contiguous and sums exactly. Segment limits do not shorten the whole film.
4. Dialogue fits naturally, with the correct speaker, presence, and off-screen treatment.
5. Asset list is lean; reuse approved identities and products; separate identity and wardrobe.
6. Location references preserve layout without freezing camera angles. Check axis and sightlines.
7. Critical props have a source, destination, orientation, count, and state; mirrors and contact are physically plausible.
8. Storyboard and video prompts match the current version and shot IDs; motion is not drawn as ghosting.
9. Approvals, outcomes, failures, and file versions are traceable.

## Resume and deliver

Save the manifest, shot list, asset list, complete prompts, and approved files in persistent project storage. Record approval wording or timestamp and scope, not credentials. Resume from the latest project version, then apply newer user corrections.

A manifest stage alone is not proof of generation. If the host lacks image generation, deliver the completed text and explain the limitation rather than substituting SVGs and calling them generated images. Work through approved batches without unnecessary pauses. Preserve passing results and record unresolved failures.
