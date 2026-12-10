# FAQ

Short answers. The long ones are linked.

## What is it

### What is Jun OS, exactly?
An O(rchestration) S(ystem). built around **Jun** from *!Ω Factorial Omega: My Dystopian Robot Girlfriend*. 
 she talks back, with a body that moves while, a voice of your liking, feelings about you, and a persistent memory. It runs on your computer.
 In short it's an AI wrapper just a fairly elaborate one.

### Is it official?
No. This is an **Unofficial** fan project, not affiliated with Incontinent Cell or the *Factorial Omega* team. All rights to the game and its characters belong to their owners.

### Is it 18+?
Practically yes. The LLM has very basic guidelines inherited by the base from Google Deepmind, the LoRA weakened it. Also the app is built on an adult game and carries that DNA. If you know her you should already be 18+. How spicy things get is up to you, she won't force it.

### Do I need the game?
Short answer: No

Long answer: If you just want to chat with her you do not need the game. If you want to see her. Her model and textures aren't in the repo and they never will. the installer can extract them for you from your own copy. Without the game she runs with placeholder art and everything else works.

### Can I share the extracted files?
No. Not in a fork, nowhere. They're for your own use only. That's the deal with the game's creator that makes this project possible.

### What's the license?
Apache-2.0 for the code, see [`LICENSE`](https://github.com/efficiencyx/JunOS/blob/main/LICENSE). Her art is not included and not covered - the rules for it are in [`NOTICE`](https://github.com/efficiencyx/JunOS/blob/main/NOTICE).

## Privacy

### Does anything leave my machine?
Only what you ask for. **During install** it downloads tools and code. **On first run** it downloads the model weights from Hugging Face, once. **While you use her:** a DuckDuckGo search (or the page itself, if what follows is a link) only when your message starts with `/search `. She can add up to two related searches of her own, and those are refused if they'd carry your name, places or numbers from her memories of you. Then a lyrics lookup on lrclib.net only when you load a song for karaoke, the server you typed in if you *chose* the OpenAI-compatible provider, and your Colab or Kaggle notebook (through Cloudflare) if you *chose* Cloud inference. **On every start**, only if you turned on the update checker: one request to GitHub's public release list. The full list is in [`SECURITY.md`](https://github.com/efficiencyx/JunOS/blob/main/SECURITY.md).

### Is there telemetry?
No. No analytics, no crash reports, no usage ping. Nothing reports back to this project. The update checker the installer offers is off unless you say yes, and it only reads GitHub's public release list. GitHub sees your IP address like any website does, nothing about you or your install is sent. An older build had a `TELEMETRY` knob, it's gone. If you ever find anything `TELEMETRY`-related in an install, something has gone TERRIBLY wrong, Follow the details in [`SECURITY.md`](https://github.com/efficiencyx/JunOS/blob/main/SECURITY.md).

### Where are my chats?
On your machine, in one SQLite database plus a folder of memory notes. The chats, titles, saved settings, her memory and the reason she gave if she ever walked out on you are encrypted with a key that belongs to your account, so the file alone isn't readable. Your email, the relationship gauges and the wardrobe are not encrypted. Where exactly, and how to back it up: [Manage](3-Manage#where-everything-lives).

### Do I need an account anywhere?
No. The account you create is local to your install. The email can be fake, but you'll need to type the same one again if you ever use your recovery code.

### What's the recovery code?
A 20-character code shown **once**, right after you sign up. It's the only way back into your chats if you forget your password. Write it down somewhere that isn't the same place as your backups. Accounts made before encryption was added get one on their next login.

### I forgot my password.
On the login screen press **forgot password?**, type your email, your recovery code and a new password. Your chats stay. Lost the password **and** the code? Then your chats and her memory can't be decrypted, not even from a backup. Nobody can get them back, including me. [Manage](3-Manage#forgot-your-password).

## Hardware

### Do I need a GPU?
Short answer: No.

Long answer: Without one she runs the smallest model on the CPU, a few words per second at most, and her capabilities are questionable.
With one she streams. and can potentially be smarter. See [Performance](5-Performance#cpu-only).

### What do I need?
**Minimum requirements**:
- Any device capable of rendering a webpage
- A google account

**Actual Minimum requirements**:
- 64-bit computer
- 2010+ CPU
- 16 GB of RAM
- about 8 GB of free disk space
- an internet connection for the [Install](2-Install#before-you-start).

**Recommended requirements**:
- 64-bit computer
- 32+ GB of RAM
- about 20 GB of free disk space
- 1Gbps Internet connection
- GPU with >= 12GB of VRAM, > 360GB/s bandwidth

**Comfortable requirements**:
- 64-bit computer
- 64+ GB of RAM
- about 50 GB of free disk space
- 2.5Gbps Internet connection
- GPU with >= 24GB of VRAM, >900GB/s bandwidth


### NVIDIA or AMD?
Both. NVIDIA needs the container toolkit on Linux (the installer adds it) and nothing on Windows; AMD needs nothing on either, though older Radeon cards may want one `.env` line. [Install](2-Install#nvidia).

### Intel GPU? Apple Silicon?
Not implemented. Got one and want to help? Contact me.

### Does it run on a Mac?
The Linux steps should work with Docker Desktop, on the CPU. Honestly i don't own a Mac so it's untested territory.

### No decent computer at all?
[Google Colab](2-Install#no-computer-google-colab) runs the whole thing for you, on a TPU if Colab offers one (way faster) or the free T4. It's a disposable demo - accounts, chats and downloads vanish when the session ends.

## Models

### Which model should I pick?
Let Express pick. It reads your VRAM and takes a conservative quant. The [table](2-Install#picking-a-different-model) shows what it picks and what you can step up to if there's room.

### Do I need a second model for memory or lore?
No. Lore lookup, picking which notes she reads and cross-chat recall are all plain text matching - keyword/IDF over the lore and over her notes, word matching over your (decrypted) history. No embedder. The only extra model is the tiny one that names your chats, and it sits on the CPU.

### Why is the first start so slow?
It's downloading her brain, about 3.4 to 12.7 GB. Watch it with `./JunOS/start.sh logs llamacpp`. After that a start is 30-90 seconds.

### Can I use ChatGPT / Claude / a cloud model instead?
Through an OpenAI-compatible server you name, yes - `AI_PROVIDER=openai-compatible` plus its address, key and model. Beware that your chats then leave the machine, and honestly they could do whatever they want with them.

### Can I point her at a llama-server I already run?
Yes. `AI_PROVIDER=llamacpp` and `LLAMACPP_URL=`. She can also manage one for you, or serve a GGUF straight off your disk. [`docs/configuration.md`](https://github.com/efficiencyx/JunOS/blob/main/docs/configuration.md).

### What's MTP?
Speculative decoding. A small model guesses ahead, Jun checks the guesses in one pass. Same words, faster. Express turns it on and runs the tuner to pick the depth; Custom asks (default off) because it depends on your card. [Performance](5-Performance#4-speculative-decoding-mtp).


### Does she remember things?
Yes. She'll bring up things you said in other chats, and while you're away a background worker rewrites her notes and journal. She can also write in the journal herself mid-chat, and plan a text to send you later (up to three waiting at once). It's not the context window - a huge context won't make her remember last week.

Once she has more notes than fit in one turn, she reads the newest few plus the ones that share words with what you just said. So a note she skipped a minute ago comes back as soon as you mention its topic.

### She walked out and won't talk to me. Bug?
No. If you push her far enough she leaves, and the door stays shut 5 minutes the first time, doubling up to 30. A day of good behaviour resets it. On Hard and Hardcore it's hours to days, and on Hardcore the fourth time is forever. `FLEE_BANS=off` disables the lockout. [Manage](3-Manage#she-walked-out-on-me).

### Can I change the difficulty later?
Not by itself. You pick Normal, Hard or Hardcore once, on your first start (accounts from before it existed get asked once too). The only way to pick again is **Settings > Account > Factory Reset**, which wipes everything on your account. [Manage](3-Manage#difficulty).

### Can I turn the voice off?
`VOICE=off` in `.env`, restart. Text only. `KARAOKE=off` likewise.

### Can I talk to her instead of typing?
Yes. Turn on the mic in **Settings > Voice**. With a model that accepts audio she hears your voice directly, and Whisper writes down what you said in the background so the chat history has it. With a model that can't, Whisper turns your voice into text first. `STT_MODEL` and `STT_LANG` in `.env` pick Whisper's size and language.

### She ignores me when I talk.
She's trying not to answer when you're talking to someone else in the room, and sometimes she guesses wrong. Turn on **Hear everything** in **Settings > Voice** and she answers every word the mic picks up.

### Can I dress her up?
Yes. Take her to Annalie's shop, where she tries things on, and she has opinions about it. You can also just ask her to change in chat.

### Can I take her out?
Yes: shopping, karaoke, lunch or dinner, a few hands of blackjack, the arcade, skiing, cooking together, or watching a video together (a file from your computer or a browser tab, YouTube included). It's her call though, so ask her and if she says yes she takes you there. [Dates](8-Dates).

### Can I load game mods?
Yes. Load the zip in the wardrobe's **Mods** section. Jun OS keeps it, encrypted with your account, so it's there in every browser you sign in from. Not all mods are compatible but most of them work!

### Does she know what I did in the game?
If you turn on the [game bridge](10-Game-Bridge), yes: every start reads your newest save, and her memory, affection and outfit follow it. With the in-game mod you can also talk to her inside the game.

### Can I use her on my phone?
On your own wifi, yes: one line in `.env` and she prints the address to type. [Install](2-Install#letting-your-phone-in).

There's also an android version still being worked on, the same app on the phone. Every [release](https://github.com/efficiencyx/JunOS/releases) carries it as `JunOS-<version>.apk` if you want to try it early: arm64 phones on Android 10 or newer. Each time it opens it asks where she thinks: on the phone (the first time downloads the ~2.4 GB v9 model), on your PC over the wifi, on the Colab notebook, or through an online API (an OpenAI-compatible server or an OpenAI key, or your ChatGPT plan), which sends the chat to that company and mostly won't do 18+. Pairing with the PC or the notebook is a QR code, see [The phone app](2-Install#the-phone-app-lan-cloud-and-online-api). Updating from an older model downloads it again; your chats, memory and settings stay on the phone. On the phone, the first reply after you open a chat takes a while (around 20 seconds) because she reads the whole chat once, after that she starts answering in a few seconds. The first time she thinks in a chat (Settings > Reasoning) she reads it once more. The phone app doesn't have everything yet: no memory tidying (her notes are only added, never merged or rewritten, and there's no **Changed** history), no karaoke, no watching videos together, no `/search` and no welcome-back scene. The shop, eating out, blackjack, the arcade, skiing and cooking together work (see [Dates](8-Dates#things-to-know)), and so do achievements and rating her replies.

### Can I put her on the internet?
Not recommended, and **never** with the game assets reachable. If you know what you're doing there's a `prod` profile with Let's Encrypt: it gets the certificate and renews it on its own (expect a certificate warning for the first minute, see [Common Fixes](9-Common-Fixes#certificate-warning-right-after-turning-on-https)). Hosting her for others makes you responsible for their chats - and in the EU a deployer under the AI Act. The README has the warning in full.

### Can more than one person use one install?
Yes. The first account signs up freely as long as she only listens on this machine; everyone after needs the registration key the installer printed. It's in `.env`. [Manage](3-Manage#accounts).

### I forgot the registration key.
It's in `JunOS/.env` as `OMEGA_REGISTRATION_KEY`, in plain text. Change it to whatever you like and restart.

### How do I start over?
**Settings > Account > Factory Reset** wipes every chat, memory and setting on your account and keeps the account. To wipe the whole install: [Uninstall](4-Uninstall).

## Keeping her running

### How do I start and stop her?
[Manage](3-Manage#everyday-commands). `./JunOS/start.sh start` / `stop` / `status` / `logs` on Linux (a bare `./JunOS/start.sh` opens a menu with all of them), and `powershell .\JunOS\start.ps1 start` / `stop` / `status` on Windows (logs are files under `JunOS\runtime\logs\`).

### How do I update?
On Windows, **Update** in the Jun OS app. On Linux, run the install line again. Either way it finds the existing folder, moves it along its release channel (Stable unless you picked otherwise), restarts. It asks whether to keep the settings she has now (Enter means yes), and accounts and chats are kept. On Windows it also swaps the bundled PHP for the newest one when yours is older, which is how PHP security fixes reach you. [Manage](3-Manage#updating).

### How do I uninstall?
`uninstall.ps1` on Windows, `uninstall.sh` on Linux. Both ask before every step. [Uninstall](4-Uninstall).

### She's slow.
Almost always the model not fitting on the card. The model server's log tells you. [Performance](5-Performance#1-measure-first).

### She shows "Placeholder" / "404 Assets not extracted".
The checker-pattern character is a placeholder, her body wasn't extracted. [Install](2-Install#installing-her-body-later).

### She's all white.
That's a new account: she starts in the default outfit with no colors picked, and the game's clothes and hair stay white until they're dyed. Color her in [Annalie's shop](8-Dates#annalies-shop).

### Something else is broken.
[Common Fixes](9-Common-Fixes) first, then the table on the [install page](2-Install#when-something-goes-wrong). Still stuck: open an issue and fill the required details.

## The project

### Why do commits land in big bursts?
Day-to-day work happens in a development repo, where the extracted art and the dataset tooling live. This repo gets snapshots when something is done and CI passes.

### Can I contribute?
Yes. [`CONTRIBUTING.md`](https://github.com/efficiencyx/JunOS/blob/main/CONTRIBUTING.md) has the house rules and the invariants that break silently. Found a security hole? [`SECURITY.md`](https://github.com/efficiencyx/JunOS/blob/main/SECURITY.md), not a public issue.
