---
name: affogato-voiceover-lipsync
description: Make a voiceover from text and, when needed, sync a video's lips to it with Affogato. Use when the user says "voiceover for this script", "text to speech", "narrate this", "dub this video", "change what they say", "lipsync this clip to this audio", "make the video speak Spanish" or supplies a video plus new audio or lines.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# Voiceover, and lipsync to a video

Two jobs that chain: text → speech, then speech + video → lipsynced video.
Either works alone. Needs the Affogato MCP server; `lipsync` is on
full-profile clients only (not the ChatGPT plugin). REST:
`/v1/studios/text-to-speech`, `/v1/studios/lipsync`.

Only lipsync footage the user owns or has permission to change. Do not use
it to put words in a real person's mouth without their consent.

## Tool sequence

1. `get_account` — balance, daily cap, confirm threshold.
2. `list_voices` — each voice has `voice` (the value to pass), `gender`,
   `accent`, `languages`, `preview_url` and the `models` it works with. Offer
   two or three with preview links.
3. Quote and get a yes (see "Quote and confirm").
4. `text_to_speech`:

   | Parameter | Valid values |
   |---|---|
   | `text` | required; at most 5,000 characters per call |
   | `voice` | a `voice` value from `list_voices` (leave out for the model's default) |
   | `model` | one of that voice's `models` |

   `wait_for_generation`; the audio is `outputs[0]` (`url`, `id`, `duration_ms`).
   For a script over 5,000 characters, split at paragraph breaks and make
   one file per part. Stop here if the user only wanted audio.
5. Video and audio as file ids (see "Taking the file"). An output from step 4
   or from an earlier generation is already a file: pass its `id`.
6. `lipsync`:

   | Parameter | Valid values | Default |
   |---|---|---|
   | `video_file` | file id (required) | |
   | `audio_file` | file id (required) | |
   | `model` | `sync-lipsync-v3`, `sync-lipsync-2-draft`, `heygen-lipsync-speed`, `heygen-lipsync-precision` | leave out |
   | `length_mode` | `cut_off`, `loop`, `bounce`, `silence`, `remap` | `cut_off` |

   `length_mode` sets how a video and a voice track of different lengths are
   reconciled. Keep `cut_off` unless the user asks otherwise, and tell them
   the lengths differ before you render.
7. `wait_for_generation` (25 s per call) until `succeeded`; show `outputs[].url`.

## Which model

Speech, priced per 1,000 characters:

| Model | Use it for |
|---|---|
| `elevenlabs-tts-v4` | default: most natural, 70+ languages, language auto-detected |
| `elevenlabs-tts-v4-turbo` | drafts and long scripts at half the price |
| `elevenlabs-tts-v3` | acted reads with inline tags like `[whispers]`, `[laughs]` |
| `gemini-3-1-flash-tts` | style steered in plain words, 80+ languages |
| `minimax-speech-28-hd` | character voices, 37 languages |
| `kokoro-tts` | cheapest; English only |

Lipsync, priced per second of rendered video:

| Model | Use it for |
|---|---|
| `sync-lipsync-v3` | final quality |
| `sync-lipsync-2-draft` | a cheap preview, about a third of the v3 price |
| `heygen-lipsync-speed` | fast dubbing and audio replacement |
| `heygen-lipsync-precision` | close-ups that need better mouth shapes |

Preview with a draft model, then render the approved take once on the final one.

## Quote and confirm

`estimate_cost` is free and validates the input:

- Speech: `{model_id: "<tts model>", input: {text, voice}}`.
- Lipsync: `{model_id: "<lipsync model>", input: {duration: <seconds>}}`,
  `duration` 1–300. Use the length that will be rendered (per `length_mode`).

Tell the user the total and wait for a yes. A `status: confirmation_required`
result means nothing was charged: ask, then call again with `confirm_credits`
set to the quoted `credits`. Never call a generation tool again to check
progress; each call is a new paid job.

## Taking the file

`request_upload {purpose: "The video to lipsync", kind: "video"}` (and
`kind: "audio"` for the user's own recording) → show `upload_url` → when the
user says done, `get_upload` → `files[0].id`. Public URLs can be imported with
`upload_file`. Best video input: one speaker, face visible and mostly
frontal, mouth not covered.

## Common errors

| Error | What to do |
|---|---|
| Text over 5,000 characters | Split the script and make several files. |
| Voice refused for the model | Use a model from that voice's `models`. |
| Unknown `length_mode` or `model` | Use the exact values above. |
| Wrong language or accent | Pick a voice whose `languages` include it; write the script in that language. |
| `insufficient_credits` or daily cap | Stop and report; agent spend needs a paid or topped-up workspace. |
| `failed` | Read `error`; failed jobs are refunded in full. Do not resend a `content_policy` refusal. |

## Worked example

User: "Dub this 18-second product demo into Spanish with a warm female voice."

1. `get_account`; `request_upload {purpose: "The product demo video", kind: "video"}` → `get_upload` → `VIDEO`.
2. Translate the script to Spanish. `list_voices` → `Matilda` (Spanish in `languages`) on `elevenlabs-tts-v4`.
3. `estimate_cost` for the speech and for `sync-lipsync-v3` with `duration: 18`; tell the user the total; wait for yes.
4. `text_to_speech {text: SPANISH, voice: "Matilda", model: "elevenlabs-tts-v4"}` → wait → `AUDIO`; share the audio for a listen.
5. `lipsync {video_file: VIDEO, audio_file: AUDIO, model: "sync-lipsync-v3"}` → `wait_for_generation` → show the URL and credits charged.
