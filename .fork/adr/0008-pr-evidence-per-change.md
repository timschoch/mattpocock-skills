# `pr` Evidence: a before and after per changed thing, screenshots inline

One fork edit to `pr`: Evidence gets one `###` heading per changed thing, each with its own `**❌ Before:**` and `**✅ After:**` line. Each screenshot sits right under its line, with a caption. The Evidence section adds the screenshot rules: same view before and after, cropped to the changed element, the change outlined in red, and how to link the image.

## Why

Upstream gives one Before / After line for the whole PR and says nothing about where screenshots go. Reviewers got every image in one block at the end, labelled only by file name, and could not tell which image proves which change. This happened in laptop sessions and in factory runs.

## Why two ways to link an image

The factory worker (timschoch/factory#339, worker-v2.8.0) uploads the screenshots of a run itself: the agent writes `![<caption>](screenshot:<file>.png)` and the worker swaps in the image URL. GitHub's attachment upload refuses the worker's App token, so the agent can not upload them in a run. On a laptop no worker exists, so the agent uploads the images and links their URLs. The skill names no upload tool: the agent picks what its environment offers.

## Files this governs

| File | Fork edit |
| --- | --- |
| `skills/engineering/pr/SKILL.md` | Evidence block in the template, and the screenshot rules in the Evidence section |
| `docs/engineering/pr.md` | Evidence bullet in "The template", and the answer on where screenshots go |

Provenance: timschoch/mattpocock-skills#31 (2026-12-06).

## Resolving a conflict here

- Template Evidence block: if upstream reshapes it, keep the fork's per-change block and fold upstream's new intent into it.
- Screenshot rules: additive, keep them. If upstream adds its own screenshot rules, merge by intent and keep the `screenshot:` link rule.
- Docs page: take upstream's text, then make the two answers match the skill again.
