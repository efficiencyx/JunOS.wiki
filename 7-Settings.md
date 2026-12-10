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
| Speed test | Phone app (local mode) only. Times her on the phone's GPU and CPU and keeps the faster one. Takes a minute or two, and she can't talk meanwhile |
| Her texts as notifications | While you're away she writes you a few texts, and sometimes she plans one herself in a chat ("I'll ask how the exam went tomorrow"). With this on, each one pops up as a notification when it's due, as long as the page stays open (minimized is fine), even after you stop the server. Close the page and they wait for you in the chat. Only shows where the browser allows notifications: `localhost`, `https://`, or the phone app, where they arrive with the app closed. On the phone this switch is also what lets her plan texts at all, since there's nowhere else for them to show up |
| Reasoning | How hard she thinks before answering: `auto`, `low`, `medium`, `high`. **Auto** decides per message and only thinks on the hard ones. Higher is smarter on tricky questions and slower to start talking |
| Think | Shows her chain of thought as it streams. Ignored when Reasoning is `auto` |
| Language | The app's language. **Auto** follows your browser. English, Italiano, Deutsch, Français, Español, Português (Brasil), Polski, हिन्दी, 简体中文, 繁體中文（台灣）, 日本語. Changing it reloads the page. Only the app's text and her pre-written lines change: Jun answers in whatever language you write to her in |

## Voice

| Setting | What it does |
|---|---|
| Master volume | Her voice and the karaoke playback, everywhere on the site |
| Enable voice | Speak replies out loud |
| Engine | **Kokoro** or **Pocket-TTS**. Both run on the CPU in real time |
| Language | **Auto-detect** picks the language from what she writes. Kokoro speaks English, French, Hindi, Italian, Mandarin, Brazilian Portuguese and Spanish. Pocket-TTS speaks English, French, German, Italian, Japanese, Polish, Portuguese and Spanish. On the phone app only English Kokoro is available, so this row is hidden |
| Voice | Which voice the engine uses. On Kokoro each language has its own voices: pick the language first to change its voice. Audio clips (`.wav`, `.mp3`, `.flac`, `.ogg`) placed in `JunOS/voices/` also appear under Pocket-TTS when voice cloning is set up with `HF_TOKEN`. **Play** next to it says one line in that voice and language, press again to stop |
| Speed | Playback speed, 0.5x to 2.0x. Kokoro only; Pocket-TTS keeps its own pace |
| Chunk size | **Small**, **Normal** or **Large**. Smaller chunks start talking sooner, bigger ones sound smoother |
| Wait for her voice | Holds her words and reactions back so they show up as she says them instead of as she writes them |
| Microphone | Talk to her instead of typing. Use headphones, on speakers she can hear herself |
| Interrupt her | Talking over her cuts her off. Turn it off if she keeps interrupting herself |
| Hear everything | **Off:** she stays quiet when you're talking to someone else in the room. **On:** she answers every word the mic picks up |
| End-of-turn pause | How long you have to be silent before she answers. Lower feels snappier but cuts you off mid-thought |

Empty Engine and Voice lists mean the voice service isn't running (`VOICE=off` in `.env`, or it crashed, see [Common Fixes](9-Common-Fixes#no-voice)). The mic can still work without it if your model hears audio directly.

## Dates

Shopping, karaoke, blackjack, eating out, watching something, the arcade, skiing and cooking together. Each row has an **Ask her** button, and she decides. Everything about it is on the [Dates](8-Dates) page.

## Memory

| Setting | What it does |
|---|---|
| Relationship | Her affection, trust and tension toward you right now. She moves these herself, a little every reply. Read-only unless you're an admin |
| Saved memories | The notes she keeps about you between chats, grouped by category, plus her journal. Click one to read it, see where it came from (a chat, a date or outing, karaoke, the game, her memory pass, sorting with her, or you) and open that chat at the line it came from. If her memory pass rewrote it, **Changed** lists what it used to say. You can also add one by hand with **Add**. To change a note, open it and **Ask her to change this**: she reads your ask and decides. She won't touch fights, betrayals or other things that hurt, or the key facts (your name, promises, boundaries), and she won't rewrite what happened in your favour. Her answer shows right there. Admins get a text box with **Save** and **Delete** instead, on her journal entries too, plus **Hold to delete all memories** below the add bar. Anything that deletes for good, here or anywhere else in the app, wants the button held for 3 seconds |
| Timeline | How affection, trust and tension moved over time, with your dates marked and the times she walked out in red. Hover it to see the values at that moment |

Her memory tidies itself up in the background when you're idle, you'll see "Jun is tidying her memory" in the chat while it happens. Come back in the middle of it and you can sit with her at her filing cabinet, or interrupt her. If the model gets stuck repeating itself, she asks it again up to three times. After that the chat says she broke, and she tries the whole thing again about ten minutes later. The Android app doesn't do this: on the phone her notes are only ever added, never tidied or rewritten, so there's no **Changed** list and no journal update.

## Privacy

A link to the privacy notice: what she stores on this machine and what she never sends anywhere.

## Account

| Setting | What it does |
|---|---|
| About | Version info. Also the secret door to [Developer access](3-Manage#developer-access) |
| Password | Current and new password, then **Change**. Your recovery code keeps working, and every other device gets signed out. Not in the phone app, it has no accounts |
| Rated replies | Admins only. **Export** downloads every reply you gave a thumbs up or down, with the chat before it, as a JSONL file. They stay on this machine until you download them. The phone app asks where to save it |
| Game bridge | Only there when the bridge is on. Shows when the game last synced. Signing in from the game pairs it, **Pair** is only for a game on another PC (paste the token as `Token` under `[Sync]` in the game's `UserData/JunBridge.cfg`). **Unpair** cuts the game off. See [Game bridge](10-Game-Bridge). Not in the phone app |
| Factory Reset | Hold the button for 3 seconds. Erases every conversation, memory and setting on **your** account, and you pick your [difficulty](3-Manage#difficulty) again. The account itself survives. No undo |
| Sign out | Ends the session on this device |

## Developer (admins only)

Only visible after you unlocked [Developer access](3-Manage#developer-access). **System prompt > Reload** reloads her personality file from the server if you edited it. The on-screen HUD (`Ctrl+Shift+D`, showing tokens/s, VRAM, RAM, loaded model, and a live log of the memory pass), **Run now** to start a memory pass without waiting for her to go idle, **First-run tour > Replay** to play the tour from your first start again on your account only (with a list next to it picking which version of her lines plays: as she is, white like a fresh install, already coloured, or the one for installs without the game art), **Difficulty** to switch Normal / Hard / Hardcore without a reset, **Walkout strikes** (`+1` / `-1`), **Lift ban** to lift a running lockout or undo a Hardcore ending, and **Preview lock screen** to show the Hardcore goodbye with your real data (the wipe button is off there). While she's out, admins also get **Hold to skip (dev)** on the timed lockout screen (skips to its last 3 seconds) and **Unblock (dev)** on a Hardcore lockout. Below that: a switch to stop her idle nudges, sliders to set her relationship gauges directly, and a log of her actions. Under that, the last turn laid bare: your message exactly as the model got it (with everything the app added after it), the system prompt, her chain of thought, and her raw reply with all the tags still in (each with a **copy** button, handy for bug reports), followed by every tool call she made (readable or as raw JSON, with **clear**) and any missing Live2D parameters.
