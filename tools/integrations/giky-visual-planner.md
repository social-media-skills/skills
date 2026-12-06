# Giky API Visual Planner

Use this connection when an organic social brief calls for an original image or short clip and the editor needs to check model support and cost before requesting generation. A restaurant announcing an event, for example, can plan a short ambience loop with space for a real event title in the edit. Use the existing `ai-video` workflow for creative direction and review.

- [Giky API](https://gikyapi.com/)
- [Live model catalog](https://gikyapi.com/api/catalog)
- [MCP setup](https://gikyapi.com/docs/mcp/)
- [Billing and credits](https://gikyapi.com/docs/billing/)

## Connect and check the brief

1. In Gemini CLI, install the [publisher's Visual Planner extension](https://github.com/shisan12323/giky-api-visual-planner) with `gemini extensions install https://github.com/shisan12323/giky-api-visual-planner`. The extension enables the two read-only discovery tools at the public MCP endpoint. In another supported MCP client, use the documented connection steps and keep discovery separate from authenticated generation.
2. Use `list_models` to find the required media operation. Use `get_model` to check the current schema, limits and rate conditions for one available model. These reads use the public catalog and need no Giky credential.
3. Return the brief, supported settings, and an itemized estimate before opening a generation request. If the requested aspect ratio, duration, resolution or required fields cannot be verified, return the missing information and stop at the brief.

The Gemini extension exposes discovery only. For generation after approval, follow the official MCP setup or REST documentation in a separately configured client. Use the user's own account and credentials. Keep secrets in the client's secure configuration and out of prompts, logs and exported briefs.

## Billing and limits (verify-quarterly)

Generation consumes prepaid credits. Check the current rate row for the selected operation and settings, including charges based on duration or reference inputs where applicable. If the quote, balance, or account permission is unclear, confirm it with the user before calling a generation tool. A Gemini CLI host can charge separately.

Use source assets the team has permission to share. Keep signage, faces and identifiers out of placeholder footage unless the operator has approved them. Add verified venue details, captions and accessibility text during editing. Move the approved final media to the scheduling workflow only after a separate user confirmation. See the [WoopSocial integration](woopsocial.md) for the repository's publishing route.

## Example with synthetic inputs

- **Input** A fictional café has an evening event. Plan a five-second vertical clip with a daylight table, gentle steam, stable exposure and room for an event title. Use no people, signage or reference uploads.
- **Output** Return a short shot brief, any catalog-validated duration and aspect ratio, an itemized estimate, and three review points covering the loop seam, exposure and caption space. Hand off the brief without starting a generation job.
- **Example cost** USD 0 in Giky generation charges because this example stops at planning and submits no job.

See the [pinned restaurant ambience workflow](https://github.com/shisan12323/giky-api-visual-planner/blob/7e894edac96bd933d539e4aea6cf74e843b023b6/skills/giky-restaurant-social-loop/SKILL.md) for the original example and boundaries. This integration guide cites the existing workflow and supplies its own documentation.
