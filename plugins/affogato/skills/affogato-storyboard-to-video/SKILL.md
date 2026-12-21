---
name: affogato-storyboard-to-video
description: Build a multi-shot video from a storyboard with Affogato — generate a keyframe image per shot, get them approved, then animate each with image-to-video and join the clips. Use when the user says "storyboard to video", "turn this script into a video", "make a short film / trailer / explainer with several shots", "animate these frames", "keyframes then video" or describes a sequence of scenes.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# Storyboard → keyframes → video

Images are cheap and fast; video is slow and costs far more. So lock the look
in stills first, then animate only approved frames. Needs the Affogato MCP
server.

## Tool sequence

1. `get_account` — balance, daily cap, confirm threshold.
2. Write the shot list: for each shot a keyframe description, the motion,
   and a length. Choose one aspect for the whole film: `16:9` or `9:16`.
3. Quote the keyframes and get a yes (see "Quote and confirm").
4. Keyframes:
   - Shot 1: `generate_image` (`nano-banana-2-1` by default) with the chosen
     `aspect_ratio`.
   - Later shots: `edit_image` with shot 1's output `id` in `images` and a
     prompt for the new frame ("same woman and coat, now inside the train").
     This holds characters, palette and style. For a recurring saved
     character use the `affogato-consistent-character` skill instead.
   - User-supplied frames: take them in (see "Taking the file").
5. Show the keyframes as a numbered board. Fix weak frames now, with
   `edit_image`; each fix is one image.
6. Quote the video pass, clip by clip, and get a yes.
7. `image_to_video` per shot: `image` = the keyframe's file id, `prompt` =
   motion only (subject action, camera move), plus `duration`, `resolution`,
   `aspect_ratio`, `audio`. For a continuous cut into the next shot, set
   `end_image` to the next keyframe.
8. `wait_for_generation` on every id (25 s per call) until `succeeded`. Video
   takes one to several minutes per clip.
9. Join: Affogato returns separate clips. Download `outputs[].url` and
   concatenate locally, for example
   `ffmpeg -f concat -safe 0 -i list.txt -c copy film.mp4`, or hand the
   clips to the user in order.

## Which video model, and its valid values

Durations are refused when off the list. Pass exactly these.

| `model` | Use it for | `duration` (s) | `resolution` | `aspect_ratio` |
|---|---|---|---|---|
| `gemini-omni-flash-1-2-image-to-video` (default) | most shots: low price, native audio, end frame | any integer 3–15 | `360p`, `720p`, `1080p`, `4k` | `16:9`, `9:16` only |
| `kling-v4-i2v` | cinematic hero shots, end frame | 5, 10 or 15 | `720p`, `1080p` (default `1080p`) | `16:9`, `9:16`, `1:1` |
| `seedance-2-5-i2v-modelark` | long takes, native audio, end frame | any integer 4–30 | `480p`, `720p`, `1080p` | leave out: framing follows the first image |
| `kling-o3-std-i2v`, `minimax-h3-max-i2v`, `pixverse-c1-i2v` | alternatives | 5, 10 or 15 | check `get_model` | check `get_model` |
| `wan-3-0-i2v` | flexible lengths | 2–30 | check `get_model` | check `get_model` |

Leave `aspect_ratio` out to follow the keyframe's shape; naming a different
ratio recomposes the scene. Keyframes for the default model must therefore
be `16:9` or `9:16`. Keyframe ratios on `nano-banana-2-1`: `1:1`, `16:9`,
`9:16`, `4:3`, `3:4` only (`4:5` and `3:2` are refused); `resolution` `1K`,
`2K`, `4K`. One model for every shot keeps motion and grade consistent.

## Quote and confirm

`estimate_cost` is free and runs the same validation as generating:

- Keyframe: `{model_id: "nano-banana-2-1", input: {prompt, aspect_ratio, resolution}}` × shots.
- Clip: `{model_id: "<video model>", input: {prompt, duration, resolution, aspect_ratio, start_image: KEYFRAME}}`.
  Note the names on this path: `start_image` (the typed tool says `image`)
  and `generate_audio` (the typed tool says `audio`).

Quote the two passes separately: stills first, then, after approval, the
sum of all clips. Video price scales with seconds and resolution; draft at
the lowest resolution and re-render only the final cut higher. Wait for a
yes each time. On `status: confirmation_required` nothing was charged: ask,
then call again with `confirm_credits` set to the quoted `credits`. Never
call a generation tool again to check on a job; each call is a new paid one.

## Taking the file

`request_upload {purpose: "Your storyboard frames, in order", kind: "image", max_files: N}`
→ show `upload_url` → when the user says done, `get_upload` → `files[].id`.
Public URLs can be passed directly in `image`. Generated keyframes need no
upload: use `outputs[0].id`.

## Common errors

| Error | What to do |
|---|---|
| `'duration' must be one of [5, 10, 15]` | Round the shot to a listed length or switch to a model with free lengths. |
| `'aspect_ratio' must be one of ['16:9', '9:16']` | The default model has no `1:1`; use `kling-v4-i2v` for square. |
| `Aspect '4:5' not supported` on a keyframe | Use `3:4` or `9:16`. |
| `Unknown parameter` | The message lists the accepted names for that model. |
| `429` | Wait for `Retry-After`; at most 10 generations in flight per personal workspace, 25 per team. |
| `insufficient_credits` or daily cap | Stop and report; agent spend needs a paid or topped-up workspace. |
| `failed` | Read `error`; refunded in full. Reword a `content_policy` refusal, do not resend it. |

## Worked example

User: "A 20-second vertical teaser for our coffee brand: beans, pour, first sip, logo cup on a windowsill."

1. `get_account`. Shot list: four shots, 5 s each, `9:16`.
2. `estimate_cost` for one `nano-banana-2-1` keyframe × 4 → tell the user → yes.
3. `generate_image {prompt: "Macro of roasted coffee beans tumbling, warm morning light, 35 mm", aspect_ratio: "9:16"}` → `K1`; three `edit_image {images: [K1], prompt: "Same warm light and palette: …"}` → `K2`–`K4`. Show the board; approved.
4. `estimate_cost {model_id: "gemini-omni-flash-1-2-image-to-video", input: {prompt: "slow push in, beans tumble", duration: 5, resolution: "720p", aspect_ratio: "9:16", start_image: K1}}` × 4 → tell the user the total → yes.
5. Four `image_to_video {image: Kn, prompt: "<motion>", duration: 5, resolution: "720p", aspect_ratio: "9:16"}` calls; `wait_for_generation` on each.
6. Download the four clips, join with ffmpeg, report total credits charged.
