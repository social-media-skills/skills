# OpenAI Images API - integration & connection guide

**What it is:** OpenAI's hosted image generation and editing service for original social visuals,
concepts, backgrounds and approved reference-image edits. The connection layer behind
`image-prompt` and `ai-image-editing`; not a separate craft skill.

First decide whether a real screenshot, photograph or chart would tell the story more accurately.
Use image generation only when a new synthetic visual fits the brief. Image generation does not
publish anything to social accounts.

## Connection and availability

- The [Image API](https://developers.openai.com/api/docs/guides/image-generation) supports direct
  generation (POST /v1/images/generations) and editing (POST /v1/images/edits).
  The Responses API is a separate option for image generation inside a multistep conversation;
  the examples here use only the direct Image API.
- An authorized project API key is required; the official Python SDK reads OPENAI_API_KEY from the
  environment. Do not copy the key into a prompt, code, committed config, screenshot or logs.
  [ChatGPT billing and API billing are separate](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform); check the actual project balance even if an offer includes API credits. Project access and organization
  verification may be required: see [API organization verification](https://help.openai.com/en/articles/10910291-api-organization-verification).
- **Verify-quarterly:** model IDs, prices, eligibility, and feature gates change. The current
  [generation reference](https://developers.openai.com/api/reference/resources/images/methods/generate)
  lists GPT Image 2.6 Flare for quick iterations and Sunburst for detailed edits. Confirm that
  the chosen model is available for the user's project. API use is metered; consult
  [API pricing](https://developers.openai.com/api/docs/pricing) and the project limits before making
  requests. Never assume a free tier or silently switch to a costlier model. SDK details may change;
  check the [official Python SDK](https://github.com/openai/openai-python).

If the agent has no authorized API connection or budget approval, stop at an original image brief
and a ready-to-use prompt; the user can choose an available image tool. Do not ask them to paste
a secret into the conversation.

## Direct generation and one-image edit (Python)

Create an isolated Python environment and install the official SDK there (python -m pip install
openai). These functions take an explicitly configured client so request handling can be tested
using an offline mock. A normal client calls a metered external API; run it only after the user
authorizes the cost and any supplied media upload.

The example generates a square illustration in PNG format or edits one local authorized PNG.
Choose size and quality deliberately from the current API reference. One image per request is
a sensible starting point; review a candidate before requesting another.

```python
import base64
from pathlib import Path

from openai import OpenAI

MODEL = "gpt-image-2.6-flare"


def save_png(result, output: Path):
    if not result.data or not result.data[0].b64_json:
        raise RuntimeError("The image response did not contain PNG data")
    raw = base64.b64decode(result.data[0].b64_json, validate=True)
    if not raw.startswith(b"\x89PNG\r\n\x1a\n"):
        raise ValueError("Expected PNG bytes")
    with output.open("xb") as file:
        file.write(raw)


def generate_asset(client: OpenAI, output: Path):
    if output.exists():
        raise FileExistsError(output)
    result = client.images.generate(
        model=MODEL,
        prompt=(
            "Original editorial illustration of a simple terracotta vase on "
            "a warm neutral tabletop, with ample negative space at the top. "
            "No text, people, brand marks, or copyrighted characters."
        ),
        size="1024x1024",
        quality="medium",
        n=1,
        output_format="png",
    )
    save_png(result, output)


def edit_asset(client: OpenAI, source: Path, output: Path):
    if output.exists():
        raise FileExistsError(output)
    with source.open("rb") as image:
        result = client.images.edit(
            model=MODEL,
            image=image,
            prompt=(
                "Change only the tabletop background to muted blue. "
                "Keep the original vase, composition, and lighting."
            ),
            size="1024x1024",
            quality="medium",
            n=1,
            output_format="png",
        )
    save_png(result, output)
```

With a confirmed API project and approved spend, the user can instantiate an ordinary client in
a fresh output folder:

```python
with OpenAI(max_retries=0) as client:
    generate_asset(client, Path("draft.png"))
```

Review the draft first. If the user approves an edit and the upload of that image, start a separate
edit request:

```python
with OpenAI(max_retries=0) as client:
    edit_asset(client, Path("draft.png"), Path("edited.png"))
```

The functions reject an existing output filename before calling the service, decode base64 PNG
bytes and save a new file without overwriting an earlier result. Keep the original and the
edited output separately. They do not prove that the visual itself is correct; open and inspect
the actual image before approval. Edits are prompt-guided, not exact pixel preservation.

## What to verify and what not to promise

- For API errors, inspect the documented error and request ID privately. Stop on authorization,
  budget, model access or policy errors; do not loop or bypass them. After a timeout, do not assume
  the request was free or retry until the user can make an informed decision.
- For transparency, request an appropriate format and supported background setting only if the
  selected model documents it. Inspect the actual alpha channel before handing off an asset.
- Use only original directions or input images the user is authorized to edit and share.
  Do not fabricate real people, brands, products, evidence, numbers, screenshots or testimonials.
  Preserve provenance and attribution; no watermark removal. Apply the disclosure rules of
  the target platform and the brand, even if a visible mark is absent.
- Input images and prompts go to a hosted API. Do not send sensitive reference images or brand
  assets without the user's approval; check [API data controls](https://developers.openai.com/api/docs/guides/your-data)
  for current project retention options. No credentials in example files or diagnostics.

## Handoff

Use `image-prompt` for the brand brief, dimensions and prompt; use `ai-image-editing` to decide
whether an edit is acceptable rather than generating a misleading depiction of a real asset.
A human examines the output at intended display size and at full size for composition, text,
factual accuracy, subject consistency, accessibility and unwanted visual changes. Only after
approval may the asset be handed to `scheduling-and-queue` for the existing WoopSocial publishing
flow, with explicit confirmation; see [the publishing connection guide](woopsocial.md).
The image API generates or edits files; it does not schedule or publish posts.

API references: [generation](https://developers.openai.com/api/reference/resources/images/methods/generate),
[editing](https://developers.openai.com/api/reference/resources/images/methods/edit),
[image generation guide](https://developers.openai.com/api/docs/guides/image-generation).
