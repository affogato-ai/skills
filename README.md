# Affogato skills

Agent skills and a Claude Code plugin for [Affogato](https://affogato.ai): make video
ads, product photos, talking heads, headshots, voiceovers and multi-shot videos, or
generate with any model Affogato serves, from Claude Code, Cursor, Codex and any agent
that reads [Agent Skills](https://agentskills.io).

## Install

Claude Code (plugin marketplace, includes the MCP server):

```
/plugin marketplace add affogato-ai/skills
/plugin install affogato@affogato
```

Any skills-aware agent:

```
npx skills add affogato-ai/skills
```

Connect the MCP server directly (OAuth sign-in, no key):

```
claude mcp add --transport http affogato https://api.affogato.ai/mcp
```

ChatGPT: add the official Affogato plugin from ChatGPT's plugin directory, then sign in.
It has a smaller, curated tool set (images, video, speech, product shots).

https://chatgpt.com/plugins/plugin_asdk_app_6b0579fb02d48191bd01d4e6dad9701a

REST access for scripts: create a key at https://affogato.ai/app/developers (paid
plans) and `export AFFOGATO_API_KEY=afg_...`.

## Skills

Each skill is a recipe for one job: the tool sequence, the model to pick, the
parameter values that are valid, a credit quote and a confirm step before
anything is spent.

| Job | Skill | What you get |
|---|---|---|
| Video ad from a product photo | `affogato-ugc-ad-video` | A three-scene product film (1:1, 9:16 or 16:9, 3–30 s), or a UGC-style clip of a person with the product. |
| Presenter video from a script | `affogato-talking-head` | A person on a set speaking your script: still, voice, then video. |
| Product photo set | `affogato-product-photos` | One product photo in several scene templates, plus custom scenes. |
| Ad variations in bulk | `affogato-ad-variations` | N image or video variants, quoted up front and run in waves inside a credit budget. |
| Same character everywhere | `affogato-consistent-character` | A saved character across images and video. |
| Voiceover and lipsync | `affogato-voiceover-lipsync` | Speech from text in library voices, and a video lipsynced to it. |
| Professional headshots | `affogato-headshots` | Headshots from one photo in curated styles (corporate, tech, creative and more). |
| Multi-shot video | `affogato-storyboard-to-video` | Keyframes per shot, approved, then animated and joined. |
| Anything else | `affogato-generate` | The low-level path: list models, quote credits, generate, wait, download; upload inputs. Works with the MCP server or an API key (`scripts/affogato.py`, stdlib only). |
| Studio reference | `affogato-studios` | One-table reference for the studio tools and `/v1/studios/*` verbs. |

Generations spend the credits of the connected Affogato workspace (a paid or
topped-up one). Every recipe quotes first and asks before spending.

## Links

- API docs: https://affogato.ai/developers · reference: https://affogato.ai/developers/reference
- MCP server: https://affogato.ai/mcp
- ChatGPT plugin: https://affogato.ai/mcp/chatgpt
- Agent summary: https://affogato.ai/developers/llms.txt

MIT.
