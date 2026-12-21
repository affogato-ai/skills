---
name: affogato-ad-variations
description: Produce a batch of ad creative variants with Affogato under a credit budget — N images or short videos that vary hook, scene, format or copy, quoted up front and run in controlled waves. Use when the user says "make 20 variations", "batch of ad creatives", "A/B test creatives", "generate variants for Meta/TikTok ads", "bulk generate", or asks for many images or clips in one go.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# A batch of N variants, quoted first, inside a budget

Batches are where credits go fast. This recipe fixes the order: plan, quote
the whole batch, agree a budget, run a pilot, then run the rest in waves.
Needs the Affogato MCP server on a full-profile client (it uses
`estimate_cost` and `generate`).

## Tool sequence

1. `get_account` — `credits.balance`, `agent.spend_today`, `agent.daily_cap`,
   `agent.confirm_threshold`. The batch cannot exceed
   `daily_cap − spend_today` today, whatever the balance.
2. Write the variant plan as a table: what changes per variant (hook, scene,
   aspect, copy) and what stays fixed. Keep the model and settings the same
   across the batch so one quote covers all.
3. Inputs: upload shared files once (see "Taking the file") and reuse the ids.
4. Quote one variant with `estimate_cost` (free), using the exact model and
   input. Batch total = quote × N. Show: N, credits each, total, balance, and
   room left under the daily cap.
5. Ask for a budget in credits and a go-ahead. Do not start without both.
6. Pilot: run 1–2 variants, show them, and confirm the look before the rest.
7. Run the rest in waves. Start at most 8 at a time on a personal workspace
   (the limit is 10 in flight, 25 for a team), `wait_for_generation` on each
   id, then start the next wave. Keep a running total of `credits_charged`
   and stop before a wave that would pass the budget.
8. Report a table: variant, generation id, credits charged, URL. List
   anything that failed (failed and cancelled jobs are refunded in full).

## Model and valid values

Pick by what varies. Read the price from `estimate_cost`, not from memory.

| Job | Tool and model | Valid values |
|---|---|---|
| Image variants from text | `generate_image`, `nano-banana-2-1` (default; legible text) | `aspect_ratio` `1:1`, `16:9`, `9:16`, `4:3`, `3:4`; `resolution` `1K`, `2K`, `4K`; `num_images` 1–4 |
| Fast, cheap drafts | `generate_image`, `flux-schnell` | check `get_model` |
| Variants of a product or source image | `edit_image`, `nano-banana-2-1-edit` | same ratios and resolutions; `num_images` 1–4 |
| Product in template scenes | `product_shot` | `aspect` `1:1`, `3:4`, `4:3`, `9:16`, `16:9`; `num_images` 1–4 |
| Short video variants from a still | `image_to_video`, `gemini-omni-flash-1-2-image-to-video` (default) | `duration` any integer 3–15; `resolution` `360p`, `720p`, `1080p`, `4k`; `aspect_ratio` `16:9` or `9:16` only |

Nano Banana models refuse `4:5` and `3:2` even though their schema lists
them; for a 4:5 placement make `3:4` and crop. `num_images` up to 4 gives
same-prompt variations in one call and multiplies the price. Draft video at
`360p` (a third of `720p`), then re-render the winners.

For `estimate_cost` and `generate`, the first image of an image-to-video
model goes in `start_image`; the typed `image_to_video` tool calls it
`image`. Native sound is `audio` on typed tools and `generate_audio` on
`generate`.

## Rules that protect the budget

- A call to any generation tool starts a new paid job. Never call one again
  to poll or "retry"; use `wait_for_generation` / `get_generation`.
- If the session is interrupted, `list_generations` shows what already ran.
  Resume from there; do not restart the batch.
- `status: confirmation_required` means that call was not started. Ask the
  user, then call again with `confirm_credits` set to the quoted `credits`.
- Re-run a failed variant once at most, and only after reading its error.
- Stop at the budget even if variants remain, and say how many are left.

## Taking the file

`request_upload {purpose: "The product photo or base creative", kind: "image", max_files: N}`
→ show `upload_url` → when the user says done, `get_upload` → `files[].id`.
Public URLs can be passed directly. Outputs of earlier generations are files:
pass an output's `id` as the next input.

## Common errors

| Error | What to do |
|---|---|
| `Unknown parameter '<x>'` | The message lists the accepted names; fix the plan once, not per call. |
| `Aspect '<x>' not supported` / `'duration' must be one of` | Use a listed value; `get_model` → `capabilities.supported_aspects` and `supported_durations` are the truth. |
| `429` | Too many in flight or too many requests: wait for `Retry-After`, shrink the wave. |
| Daily cap reached | Stop. It resets daily; the user sets it on the Developers page of the app. |
| `insufficient_credits` | Stop and report the shortfall; agent spend needs a paid or topped-up workspace. |
| `failed` with `content_policy` | Drop or reword that variant; do not resend it unchanged. |

## Worked example

User: "Give me 12 square ad images for our running shoe: 4 hooks × 3 scenes. Budget 150 credits."

1. `get_account` → balance and cap room are above 150.
2. Plan table: hooks (speed, comfort, price, sustainability) × scenes (track, city street, studio).
3. `request_upload` → `get_upload` → `SHOE`.
4. `estimate_cost {model_id: "nano-banana-2-1-edit", input: {prompt: "<variant 1>", source_image: [SHOE], aspect_ratio: "1:1", resolution: "1K"}}` → credits each × 12 → "12 images, N credits, inside your 150. Start with two as a pilot?"
5. Pilot two `edit_image` calls → show → approved.
6. Remaining ten in two waves of five; `wait_for_generation` each; running total after each wave.
7. Final table of 12 with ids, credits and URLs.
