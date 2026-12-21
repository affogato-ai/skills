---
name: affogato-product-photos
description: Turn one product photo into a set of ad-ready product images in different scenes with Affogato (studio, lifestyle, luxury, seasonal). Use when the user says "product photos", "product shots", "lifestyle images for my product", "put my product in different scenes", "ecommerce photos", "Amazon/Shopify listing images" or uploads a product picture and asks for more.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# One product photo → a set of scenes

Needs the Affogato MCP server (`https://api.affogato.ai/mcp`). REST
equivalent: `POST /v1/studios/product-shot` (see `affogato-generate`).

## Tool sequence

1. `get_account` — balance, daily cap, confirm threshold.
2. Get the product photo as a file id (see "Taking the file").
3. `list_product_templates` — keep `kind: "image"`. Keys are `photo-0` …
   `photo-15`: Clean studio, Stone pedestal, Golden hour, Water splash,
   Botanical, Color pop, Bathroom shelf, Midnight gloss, Floating forms,
   Ingredient story, Desk essentials, Sand & sun, Gift edit, Fresh drop,
   Marble minimal, Weekend ritual. Read the live list; never invent a key.
4. Propose a set: usually one clean shot (`photo-0`), two or three lifestyle
   scenes, one bold one. Show `preview_url` for each.
5. Quote the whole set and get a yes (see "Quote and confirm").
6. One `product_shot` call per scene:

   | Parameter | Valid values | Default |
   |---|---|---|
   | `product_file` | file id or public URL (required) | |
   | `template_key` | an image key from step 3 (required) | |
   | `aspect` | `1:1`, `3:4`, `4:3`, `9:16`, `16:9` | `1:1` |
   | `num_images` | 1–4 | 1 |
   | `brief` | offer copy, props, mood, what must stay readable | empty |

   Do not send `4:5`: the photo engine refuses it. For a 4:5 feed crop make
   `3:4` and crop. Start the calls together, then `wait_for_generation` on
   each id (25 s per call) until `succeeded`.
7. Show every `outputs[].url` with its scene name and `credits_charged`.

`product_shot` routes to the engine itself; it has no `model` parameter.

## A scene that is not a template

Use `edit_image` with the product photo first in `images` and a prompt that
describes the new scene and says to keep the product unchanged.
`nano-banana-2-1-edit` (default) keeps the product in place and takes extra
reference images; `seedream-v5-5-edit` is stronger at keeping label text.
For the Nano Banana models `aspect_ratio` must be `1:1`, `16:9`, `9:16`, `4:3`
or `3:4` (not `4:5`, not `3:2`), `resolution` `1K`, `2K` or `4K`, `num_images`
1–4. Leave `aspect_ratio` out to keep the photo's shape.

## Quote and confirm

- Template scenes: `estimate_cost {model_id: "product-photo-router", input: {prompt: "<scene>", source_image: FILE}}`
  returns the most one image can cost; the engine may charge less. Total =
  that × scenes × `num_images`.
- Custom scenes: `estimate_cost` with the edit model and the exact input
  (`source_image: [FILE]`, `resolution`, `num_images`). 2K and 4K cost more.
- Tell the user the total and the number of images, then wait for a yes.
- `status: confirmation_required` means nothing was charged: ask, then call
  again with `confirm_credits` set to the quoted `credits`.
- Never repeat a generation call to check on it; that buys a second image.

## Taking the file

`request_upload {purpose: "A clear photo of your product", kind: "image"}`
→ show `upload_url` → when the user says done, `get_upload` → `files[0].id`.
A public URL can go straight into `product_file`. Best input: the whole
product visible, plain background, label facing the camera.

## Common errors

| Error | What to do |
|---|---|
| `Aspect '4:5' not supported` | Use one of the five ratios above. |
| `Unknown parameter` | Send only the parameters listed; the message names the accepted ones. |
| Unknown `template_key` | Re-read `list_product_templates`; film keys (`film-*`) are for `product_film`. |
| `insufficient_credits` or daily cap | Stop and report the shortfall; agent spend needs a paid or topped-up workspace. |
| `failed` with `content_policy` | Do not resend. Refunded in full. |
| `429` | Wait for `Retry-After`; 10 generations in flight per personal workspace, 25 per team. |

## Worked example

User: "Here's my candle. I need five listing images, square."

1. `get_account`; `request_upload` → `get_upload` → `FILE`.
2. `list_product_templates` → propose `photo-0` Clean studio, `photo-2` Golden hour, `photo-10` Desk essentials, `photo-12` Gift edit, `photo-14` Marble minimal.
3. `estimate_cost {model_id: "product-photo-router", input: {prompt: "candle on a marble surface", source_image: FILE}}` → multiply by 5 → "Five images, at most N credits. Go ahead?"
4. Five `product_shot {product_file: FILE, template_key: KEY, aspect: "1:1", brief: "Soy candle, warm and calm. Keep the label readable."}` calls.
5. `wait_for_generation` on each id; show the five URLs and the credits spent.
