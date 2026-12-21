---
name: affogato-headshots
description: Make professional headshots from one photo of a person with Affogato — LinkedIn, team page, speaker bio, actor or ID-style portraits in a chosen style. Use when the user says "professional headshot", "LinkedIn photo", "corporate headshots for my team", "new profile picture from this selfie", "speaker bio photo" or uploads a selfie and asks for a polished portrait.
license: MIT
metadata:
  author: Affogato
  version: "0.2.0"
  homepage: https://affogato.ai/developers
---

# One photo → professional headshots

Needs the Affogato MCP server on a full-profile client (`headshot` is not in
the ChatGPT plugin). REST: `POST /v1/studios/headshot`.

Use only a photo of the user, or of someone who agreed to it.

## Tool sequence

1. `get_account` — balance, daily cap, confirm threshold.
2. Face photo as a file id (see "Taking the file"), or a saved character's
   `id` from `list_characters`.
3. `list_headshot_styles` — returns `styles[]` (`id`, `label`, `industry`,
   `description`, `preview_url`) and the `controls` vocabulary. Industries:
   Corporate, Tech, Creative, Legal & Finance, Healthcare, Real Estate,
   Academic, Actor & Talent, Trades & Field, Editorial. Offer two or three
   styles with previews. "Corporate grey" is the safe default.
4. Say what you will make and get a yes (see "Quote and confirm").
5. `headshot`:

   | Parameter | Valid values | Default |
   |---|---|---|
   | `face_file` or `character_id` | one of them is required | |
   | `style_item_id` | a style `id` from step 3 (not its `key` or `label`) | |
   | `controls` | object of overrides, exact strings below | |
   | `notes` | free text: glasses on, keep the beard, hair tied back | empty |
   | `aspect` | `3:4`, `1:1`, `4:3` | `3:4` |

   `controls` keys and their exact values:

   - `framing`: `Head and shoulders`, `Chest up`, `Waist up`, `Three-quarter`, `Tight square crop`, `ID photo framing`
   - `background`: `Studio grey`, `Studio white`, `Charcoal`, `Deep navy`, `Warm neutral`, `Office bokeh`, `Bookshelf`, `Outdoor greenery`, `Urban exterior`, `Brick wall`, `Window-lit interior`, `Solid black`
   - `wardrobe`: `Keep what I'm wearing`, `Business formal suit`, `Business casual blazer`, `Shirt, no jacket`, `Knitwear`, `Turtleneck`, `Smart casual tee`, `Scrubs`, `Lab coat`, `Hi-vis workwear`, `Chef whites`, `Academic attire`
   - `lighting`: `Soft studio key`, `Rembrandt`, `Butterfly beauty light`, `Split dramatic`, `High key`, `Low key`, `Natural window light`, `Golden hour`
   - `expression`: `Warm smile`, `Subtle smile`, `Neutral confident`, `Serious`, `Approachable laugh`
   - `retouch`: `Natural`, `Lightly polished`, `None`

   Pick a style first and add at most one or two controls; a style already
   sets lighting, wardrobe and background. Re-read the live vocabulary if a
   value is refused.
6. `wait_for_generation` (25 s per call) until `succeeded`; show `outputs[].url`.

`headshot` routes to its engine itself; there is no `model` parameter. The
"ID photo look" style is not a certified passport photo; say so if asked.

## Quote and confirm

There is no catalog row to estimate a headshot, so the price is known from
the first result. Before spending: tell the user it is one image-priced
generation per headshot, say how many you plan, and get a yes. Make one,
report its `credits_charged`, then quote the rest as that × count and confirm
before a batch (several styles, or a whole team).

If a call returns `status: confirmation_required`, nothing was charged: ask,
then call again with `confirm_credits` set to the quoted `credits`. Never
repeat a `headshot` call to check on it; that buys another one.

## Taking the file

`request_upload {purpose: "A clear, well-lit photo of your face, looking at the camera", kind: "image"}`
→ show `upload_url` → when the user says done, `get_upload` → `files[0].id`.
For a team, set `max_files` to the head count and keep a name → file id map.
A public URL can be imported with `upload_file`. Chat attachments cannot be
passed directly. Best input: one person, face unobstructed, no heavy filter.

## Common errors

| Error | What to do |
|---|---|
| Style not found | Pass the style's `id` (a UUID), not `key` or `label`. |
| Control value refused | Use the exact strings above, including capitals and punctuation. |
| No face / several faces | Ask for a photo of one person, facing the camera. |
| `get_upload` `waiting` / `expired` | Ask the user to finish / call `request_upload` again. |
| `insufficient_credits` or daily cap | Stop and report; agent spend needs a paid or topped-up workspace. |
| `failed` with `content_policy` | Do not resend. Failed generations are refunded in full. |

## Worked example

User: "Turn this selfie into a LinkedIn headshot, navy background, friendly."

1. `get_account`; `request_upload` → `get_upload` → `FACE`.
2. `list_headshot_styles` → "Boardroom navy" (`STYLE`), also offer "Corporate grey".
3. "I'll make one headshot first (one image-priced generation) and tell you the cost. OK?"
4. `headshot {face_file: FACE, style_item_id: STYLE, controls: {"expression": "Warm smile", "wardrobe": "Business casual blazer"}, aspect: "1:1"}`.
5. `wait_for_generation` → show the URL and `credits_charged`; offer a second style at the same price.
