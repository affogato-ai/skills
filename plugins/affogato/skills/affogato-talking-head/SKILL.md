---
name: affogato-talking-head
description: Make a presenter video from a script with Affogato — a person on a set speaking the user's words in a chosen voice. Use when the user says "talking head video", "AI presenter", "spokesperson video", "avatar reading my script", "explainer with a host", "make me say this on camera" or gives a script plus a face photo.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# Script → presenter video with voice

Three paid steps: a still of the person on a set, the speech, then the video.
Needs the Affogato MCP server on a full-profile client (Claude Code, Claude,
Cursor, Codex). These tools are not in the ChatGPT plugin. REST equivalents:
`/v1/studios/talking-head/keyframe`, `/v1/studios/text-to-speech`,
`/v1/studios/talking-head/video`.

Only use a face the user owns or has permission to use.

## Tool sequence

1. `get_account` — balance, daily cap, confirm threshold.
2. Face: a file id from an upload (see "Taking the file"), or the
   `face_file_id` of a saved character from `list_characters`.
3. `list_talking_head_sets` — pick a set `id` (News desk, Podcast corner,
   Classroom, Creator desk, Bookshelf office, Kitchen counter, City balcony,
   Midnight neon, Cozy living room, Clean studio, and seasonal sets). Read the
   live list.
4. `list_voices` — pick a `voice` and one of the `models` listed on that voice.
5. Quote all three steps and get a yes (see "Quote and confirm").
6. `talking_head_keyframe`:

   | Parameter | Valid values | Default |
   |---|---|---|
   | `face_file` | file id (required) | |
   | `set_item_id` | an `id` from `list_talking_head_sets` | |
   | `set_file` | file id of the user's own background, instead of a set | |
   | `framing` | `close_up`, `waist_up`, `wide` | `waist_up` |
   | `format` | `landscape`, `portrait` | `landscape` |
   | `notes` | wardrobe, pose, mood | empty |

   `wait_for_generation`, show the still, and get approval before the video.
   The keyframe file id is `outputs[0].id`.
7. `text_to_speech` with `text` (at most 5,000 characters per call), `voice`
   and `model`. `wait_for_generation`; the speech file id is `outputs[0].id`
   and `duration_ms` is the real length.
8. `talking_head_video` with `keyframe_file`, `speech_file` and `engine`:

   | Engine | Use it for | Notes |
   |---|---|---|
   | `kling-ai-avatar-v2` (default) | most videos, long scripts | about a third of the premium price; leave `motion_prompt` out |
   | `omnihuman-15` | hero pieces that need gestures | accepts `motion_prompt` (gestures, energy, up to 1,000 characters) |

   Speech must be 2–60 seconds per call. For a longer script, split it at
   sentence breaks into segments under 60 s, make one speech file and one
   video per segment with the same keyframe, then join the clips (for
   example `ffmpeg -f concat`).
9. `wait_for_generation` until `succeeded`; show `outputs[].url`.

## Which voice model

Priced per 1,000 characters of text. `elevenlabs-tts-v4` is the default
choice for natural narration in 70+ languages; `elevenlabs-tts-v4-turbo` is
half its price for drafts; `elevenlabs-tts-v3` takes inline tags like
`[whispers]`; `kokoro-tts` is the cheapest and English only. A voice only
works with the models listed on it in `list_voices`.

## Quote and confirm

Quote before the first paid call, with `estimate_cost` (free):

- Speech: `model_id` = the voice model, `input: {text, voice}`.
- Video: `model_id` = the engine, `input: {duration: <seconds>}`. Before the
  speech exists, estimate seconds as words ÷ 2.5 and round up. The video is
  billed per second of speech.
- Keyframe: an image price with no catalog row to estimate; say it is one
  image and report its `credits_charged`.

Give the user one total and wait for a yes. After the speech is made, re-quote
the video from the real `duration_ms` if it differs. If any call returns
`status: confirmation_required`, nothing was charged: ask, then call again
with `confirm_credits` set to the quoted `credits`. Never re-call a generation
tool to check on a job.

## Taking the file

`request_upload {purpose: "A clear, front-facing photo of the presenter", kind: "image"}`
→ show `upload_url` → when the user says it is done, `get_upload` with the
`request_id` → `files[0].id`. A public URL can be imported with `upload_file`.
Chat attachments cannot be passed directly.

## Common errors

| Error | What to do |
|---|---|
| Duration outside 2–60 | Split the script into shorter segments. |
| `motion_prompt` refused | It works with `omnihuman-15` only. |
| Voice not valid for the model | Use a `model` from that voice's `models` list. |
| `get_upload` returns `waiting` / `expired` | Ask the user to finish / call `request_upload` again. |
| `insufficient_credits` or daily cap | Stop and tell the user; agent spend needs a paid or topped-up workspace. |
| `failed` with `content_policy` | Do not resend it. Failed generations are refunded in full. |

## Worked example

User: "Make a 20-second vertical video of me announcing our Friday launch. Here's my photo and the script."

1. `get_account`; `request_upload` → `get_upload` → `FACE`.
2. `list_talking_head_sets` → Creator desk. `list_voices` → `Alice` on `elevenlabs-tts-v4`.
3. `estimate_cost {model_id: "elevenlabs-tts-v4", input: {text: SCRIPT, voice: "Alice"}}` and `estimate_cost {model_id: "kling-ai-avatar-v2", input: {duration: 20}}`; tell the user the total plus one image for the still; wait for yes.
4. `talking_head_keyframe {face_file: FACE, set_item_id: SET, framing: "waist_up", format: "portrait"}` → wait → show → approved → `KEYFRAME`.
5. `text_to_speech {text: SCRIPT, voice: "Alice", model: "elevenlabs-tts-v4"}` → wait → `SPEECH`.
6. `talking_head_video {keyframe_file: KEYFRAME, speech_file: SPEECH, engine: "kling-ai-avatar-v2"}` → `wait_for_generation` → show the URL and total `credits_charged`.
