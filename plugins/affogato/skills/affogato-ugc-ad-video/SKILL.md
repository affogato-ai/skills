---
name: affogato-ugc-ad-video
description: Turn one product photo into a short video ad with Affogato — a three-scene product film for TikTok, Reels, Shorts or a paid social placement, or a UGC-style clip of a person showing the product. Use when the user says "make a video ad for my product", "UGC ad", "TikTok ad from this product photo", "product video", "turn this product shot into a Reel" or similar.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# Product photo → video ad

Needs the Affogato MCP server (`https://api.affogato.ai/mcp`). Without it, use
the REST verbs in the `affogato-generate` skill (`POST /v1/studios/product-film`).

## Tool sequence

1. `get_account` — read `credits.balance`, `agent.daily_cap`, `agent.confirm_threshold`.
2. Get the product photo as a file id (see "Taking the file").
3. `list_product_templates` — keep the entries with `kind: "video"`. Their keys
   are `film-0` … `film-15` (Clean studio, Stone pedestal, Golden hour, Water
   splash, Botanical, Color pop, Bathroom shelf, Midnight gloss, Floating forms,
   Ingredient story, Desk essentials, Sand & sun, Gift edit, Fresh drop, Marble
   minimal, Weekend ritual). Read the live list; do not invent a key. Show the
   user two or three that fit, with `preview_url`.
4. Tell the user what you will run and get a yes (see "Quote and confirm").
5. `product_film` with `product_file`, `template_key`, and:

   | Parameter | Valid values | Default |
   |---|---|---|
   | `aspect` | `1:1`, `9:16`, `16:9` | `1:1` |
   | `duration` | integer 3–30 (seconds) | 5 |
   | `resolution` | `720p`, `1080p` | `720p` |
   | `brief` | free text: offer, tone, what must stay readable | empty |

   Use `9:16` for TikTok, Reels and Shorts, `1:1` for feed, `16:9` for YouTube.
   There is no `4:5` for film.
6. `wait_for_generation` (25 s per call) until `succeeded`. Video takes one to
   several minutes. Show `outputs[].url`.

`product_film` picks the engine itself; it has no `model` parameter. The
product is an identity reference, not the first frame, so the ad may open on
a different angle of it.

## A person showing the product (UGC style)

When the user wants a creator-style clip instead of a product film, use
`reference_to_video` with the product photo in `images` and a prompt that says
what `#Image1` is ("the bottle in #Image1"). Valid values: `duration` integer
4–30, `resolution` `480p` | `720p` | `1080p`, `aspect_ratio` `auto` | `21:9` |
`16:9` | `4:3` | `1:1` | `3:4` | `9:16`, `audio` true | false. Describe a
generated presenter ("a woman in her twenties with curly hair"); for a
recurring presenter use the `affogato-consistent-character` skill.

## Quote and confirm

- UGC clip: `estimate_cost {model_id: "seedance-2-5-ref2v-modelark", input: {prompt, source_image: [FILE], duration, resolution, aspect_ratio}}`
  quotes it without charging. `480p` costs under half of `720p`;
  `1080p` costs about 2.5 times `720p`. Draft at `480p`.
- `product_film` has no catalog row to estimate. Say so, propose one 5 s
  `720p` draft, and get a yes before calling it. Report `credits_charged`
  from the result, then quote longer or 1080p cuts from that number (price
  scales with seconds and resolution).
- If a call returns `status: confirmation_required`, nothing was charged:
  tell the user the quoted `credits`, and only after a yes call again with
  the same arguments plus `confirm_credits` set to that number.
- Every call to a generation tool starts a new paid generation. Never call
  one again to check progress.

## Taking the file

- A public image URL: pass it straight in `product_file`.
- A file on the user's device or attached to the chat: `request_upload` with
  `purpose: "A clear photo of your product on a plain background"`,
  `kind: "image"`. Show `upload_url` as a link, wait for the user to say
  it is done, then `get_upload` with the `request_id` and use `files[0].id`.
  `waiting` means ask again, not poll; `expired` means request a new link.
- With an API key and a local path: `python scripts/affogato.py upload <path>`
  from the `affogato-generate` skill.

## Common errors

| Error | What to do |
|---|---|
| `provider_invalid_input` naming a parameter or value | Use only the values in the tables above; the message lists what is allowed. |
| `insufficient_credits` | Stop. Tell the user the shortfall; they add credits at affogato.ai. Agent spend needs a paid or topped-up workspace. |
| Daily cap reached | Stop; the cap resets daily and is set on the Developers page of the app. |
| `failed` with `content_policy` | Do not resend the same input. Refunded in full. |
| `429` | Wait for `Retry-After`. A personal workspace runs 10 generations at once, a team 25. |

## Worked example

User: "Make a 9:16 TikTok ad for this serum, bright and clean, 8 seconds."

1. `get_account`.
2. `request_upload {purpose: "A clear photo of the serum bottle", kind: "image"}` → user uploads → `get_upload` → `FILE`.
3. `list_product_templates` → offer `film-0` (Clean studio film) and `film-13` (Fresh drop film).
4. "I'll run a 5-second 720p draft first so we know the price, then the 8-second cut. OK?"
5. `product_film {product_file: FILE, template_key: "film-13", aspect: "9:16", duration: 5, resolution: "720p", brief: "Bright, clean skincare ad. Keep the label readable. End on the bottle."}`
6. `wait_for_generation` until `succeeded`; show the URL and `credits_charged`; quote the 8-second version from it and ask before running it.
