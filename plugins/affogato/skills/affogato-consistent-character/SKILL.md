---
name: affogato-consistent-character
description: Keep the same person or mascot across many images and videos with Affogato, using a saved character from the user's workspace. Use when the user says "same character in every shot", "consistent character", "my AI influencer", "use my character <name>", "keep the face the same", "a series with one persona" or asks for more content of a character they already made.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# One saved character across images and video

A saved character is a face plus reference photos stored in the user's
Affogato workspace. Passing its id keeps identity stable without re-uploading
photos. Needs the Affogato MCP server on a full-profile client.

## Tool sequence

1. `get_account` — balance, daily cap, confirm threshold.
2. `list_characters` — find the character by `name`; use its `id` only when
   `status` is `ready`. Never invent an id. Names can repeat: if two match,
   ask which one (show the descriptions).
3. No character yet: there is no tool that creates one. The user makes it in
   the Affogato app (affogato.ai), then you call `list_characters` again. For
   a one-off, skip the character and pass a reference photo instead (see
   "Without a saved character").
4. Quote and get a yes (see "Quote and confirm").
5. Images — `generate` with a model whose `get_model` →
   `capabilities.supports_characters` is `true`, and `character_id` in the input:

   ```json
   {"model_id": "nano-banana-2-1",
    "input": {"prompt": "Mika reading in a sunlit cafe, 35 mm photo",
              "character_id": "<id>", "aspect_ratio": "3:4", "resolution": "1K"}}
   ```

   `nano-banana-2-1`: `aspect_ratio` `1:1`, `16:9`, `9:16`, `4:3`, `3:4` (not
   `4:5` or `3:2`); `resolution` `1K`, `2K`, `4K`; `num_images` 1–4. The typed
   `generate_image` tool has no character parameter, so use `generate` here.
6. Video — `character_to_video`:

   | Parameter | Valid values | Default |
   |---|---|---|
   | `character_ids` | 1–4 ids from `list_characters` (required) | |
   | `prompt` | name each character and say what they do (required) | |
   | `duration` | integer 4–30 | 5 |
   | `resolution` | `480p`, `720p`, `1080p` | `720p` |
   | `aspect_ratio` | `auto`, `21:9`, `16:9`, `4:3`, `1:1`, `3:4`, `9:16` | |
   | `audio` | `true`, `false` (native sound) | `true` |
   | `images` | extra reference images: outfit, product, location | |
   | `video` | one motion or composition reference clip, 2–30 s | |

   It runs on Seedance 2.5 (`seedance-2-5-ref2v-modelark`), the only model.
   At most 14 images in total including the characters' own photos. `images`
   are references, not first frames. Use the character's name in the prompt;
   refer to extra media as `#Image1`, `#Video1` and say what each is for.
7. `wait_for_generation` (25 s per call) until `succeeded`; video takes
   several minutes because references are registered first. Show `outputs[].url`.

To hold a look across a series, write one fixed line for wardrobe and style
and reuse it in every prompt; change only the action and setting.

## Without a saved character

Pass a reference photo: `edit_image` with the photo first in `images` for
stills, `reference_to_video` with it in `images` for video (same value table
as above, `character_ids` optional). Identity holds less well than with a
saved character.

## Quote and confirm

- Images: `estimate_cost {model_id: "<model>", input: {…exact input incl. character_id…}}`.
- Video: `estimate_cost {model_id: "seedance-2-5-ref2v-modelark", input: {prompt, duration, resolution, aspect_ratio, character_ids: [...]}}`.
  Price scales with seconds; `480p` is under half of `720p` and `1080p` is
  about 2.5 times `720p`. Draft at `480p`, 5 s.
- State the total, wait for a yes. On `status: confirmation_required`
  nothing was charged: ask, then call again with `confirm_credits` set to the
  quoted `credits`. Never re-call a generation tool to check on a job.

## Rules

Characters must be the user's own creations or people who agreed to it. Do
not use this to put a real person into scenes they did not take part in; the
content policy refuses fabricated scenes of real people and all nudity.

## Common errors

| Error | What to do |
|---|---|
| Unknown or not-ready character | Re-read `list_characters`; wait for `ready` or ask the user to finish it in the app. |
| `Aspect '4:5' not supported` | Use a listed ratio; for images trust `capabilities.supported_aspects`, not the longer enum. |
| Duration refused | Integer 4–30 for character video. |
| `Unknown parameter` | The message lists accepted names; `character_id` for image models, `character_ids` for video. |
| `insufficient_credits` or daily cap | Stop and report; agent spend needs a paid or topped-up workspace. |
| `failed` with `content_policy` | Do not resend unchanged. Refunded in full. |

## Worked example

User: "Use my character Mika: three Instagram photos in Tokyo and one 5-second Reel."

1. `get_account`; `list_characters` → Mika, `ready`, `ID`.
2. `estimate_cost` for one `nano-banana-2-1` image at `3:4` with `character_id: ID` (× 3), and for `seedance-2-5-ref2v-modelark` with `character_ids: [ID]`, `duration: 5`, `resolution: "720p"`, `aspect_ratio: "9:16"`. Tell the user the total; wait for yes.
3. Three `generate` calls (crossing at Shibuya, ramen counter, rooftop at dusk) with the same wardrobe line.
4. `character_to_video {character_ids: [ID], prompt: "Mika walks through a neon-lit Tokyo alley at night, handheld, looks back at the camera and smiles", duration: 5, resolution: "720p", aspect_ratio: "9:16"}`.
5. `wait_for_generation` on each id; show the four URLs and credits charged.
