# Settings

Everything in the app's settings menu, tab by tab. Open it with the gear in the top right, or by clicking your name at the bottom of the side menu.

These are per-account and saved on the server, so they follow you to your phone. The knobs for the whole install (model downloads, voice on/off, ports...) live in `.env` instead, see [Manage > Changing a setting](3-Manage#changing-a-setting).

---

## General

| Setting | What it does |
|---|---|
| Your name | What Jun calls you |
| Companion name | What you call her |
| Model | Which installed model answers. Lists everything that's been downloaded, see [Swapping the model](3-Manage#swapping-the-model) |
| Reasoning | How hard she thinks before answering: `auto`, `low`, `medium`, `high`. **Auto** decides per message and only thinks on the hard ones. Higher is smarter on tricky questions and slower to start talking |
| Think | Shows her chain of thought as it streams. Ignored when Reasoning is `auto` |
| System prompt | Reloads her personality file from the server. You only need it if you edited that file |

## Voice

| Setting | What it does |
|---|---|
| Master volume | Her voice and the karaoke playback, everywhere on the site |
| Enable voice | Speak replies out loud |
| Engine | **Kokoro** or **Pocket-TTS**. Both run on the CPU in real time |
| Voice | Which voice the engine uses |
| Language | Pocket-TTS only. **Auto-detect** picks the language of each reply from its text |
| Speed | Playback speed, 0.5x to 2.0x |
| Microphone | Talk to her instead of typing. Use headphones, on speakers she can hear herself |
| Interrupt her | Talking over her cuts her off. Turn it off if she keeps interrupting herself |
| Hear everything | **Off:** she stays quiet when you're talking to someone else in the room. **On:** she answers every word the mic picks up |
| End-of-turn pause | How long you have to be silent before she answers. Lower feels snappier but cuts you off mid-thought |

Empty Engine and Voice lists mean the voice service isn't running (`VOICE=off` in `.env`, or it crashed, see [Common Fixes](9-Common-Fixes#no-voice)). The mic can still work without it if your model hears audio directly.

## Dates

Shopping, karaoke, blackjack and eating out. Each row has an **Ask her** button, and she decides. Everything about it is on the [Dates](8-Dates) page.

## Memory

| Setting | What it does |
|---|---|
| Relationship | Her affection, trust and tension toward you right now. She moves these herself, a little every reply. Read-only unless you're an admin |
| Saved memories | The notes she keeps about you between chats, grouped by category, plus her journal. Click one to read it, see where it came from (a chat, a date, karaoke, her memory pass, or you) and open that chat at the line it came from. If her memory pass rewrote it, **Changed** lists what it used to say. You can also add one by hand with **Add** |

Her memory tidies itself up in the background when you're idle, you'll see "Tidying memories" in the chat while it happens. Come back in the middle of it and you can sit with her at her filing cabinet, or interrupt her. If the model gets stuck repeating itself, she asks it again up to three times. After that the chat says she broke, and she tries the whole thing again about ten minutes later. The Android app doesn't do this: on the phone her notes are only ever added, never tidied or rewritten, so there's no **Changed** list and no journal update.

## Privacy

A link to the privacy notice: what she stores on this machine and what she never sends anywhere.

## Account

| Setting | What it does |
|---|---|
| About | Version info. Also the secret door to [Developer access](3-Manage#developer-access) |
| Factory Reset | Erases every conversation, memory and setting on **your** account. The account itself survives. No undo |
| Sign out | Ends the session on this device |

## Developer (admins only)

Only visible after you unlocked [Developer access](3-Manage#developer-access). The on-screen HUD (tokens/s, VRAM, RAM, loaded model, and a live log of the memory pass), **Run now** to start a memory pass without waiting for her to go idle, a switch to stop her idle nudges, sliders to set her relationship gauges directly, and a log of her actions. Under that, the last turn laid bare: your message exactly as the model got it (with everything the app added after it), the system prompt, her chain of thought, her raw reply with all the tags still in, and every tool call she made, readable or as raw JSON. Each one has a copy button, handy for bug reports.
