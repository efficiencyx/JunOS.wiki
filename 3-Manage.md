# Managing Jun

The [install page](2-Install) got her running. This page is everything after that: starting and stopping her, reading logs, changing the model, handling accounts, backups and updates.

Everything here assumes the install folder is called `JunOS` and sits in the folder your terminal opens in (your home folder on Linux, `C:\Users\YourName` on Windows). If you put her somewhere else, `cd` there first.

| I want to | Go to |
|---|---|
| Start, stop, restart her | [Everyday commands](#everyday-commands) |
| See what's wrong | [Logs](#logs) and [Is she healthy?](#is-she-healthy) |
| Change a setting | [Changing a setting](#changing-a-setting) |
| Give her a bigger/smaller brain | [Swapping the model](#swapping-the-model) |
| Add or remove people | [Accounts](#accounts) |
| Get back in after forgetting a password | [Forgot your password](#forgot-your-password) |
| Keep my chats safe | [Backups](#backups) |
| Get the newest version | [Updating](#updating) |
| Use her from the phone app | [The phone app](2-Install#the-phone-app-lan-cloud-and-online-api) |

---

## Where everything lives

Two very different layouts, because Linux runs her in Docker and Windows doesn't.

### Linux (Docker)

| What | Where |
|---|---|
| Code, `.env`, `start.sh` | the `JunOS` folder |
| Accounts, chats, memories, settings | Docker volume `omega_omega_state`, mounted at `/var/lib/omega` inside the php container (the database is `omega.sqlite`, her notes are in `memory/`) |
| Downloaded model weights | Docker volume `omega_llamacpp_cache` (`omega_ollama_data` on Ollama) |
| Logs | inside the containers, read with `./JunOS/start.sh logs` |

The `omega_` prefix is the Compose project name (`name: omega` in `docker-compose.yml`), so the volumes are called that whatever you named the install folder. `docker volume ls` lists them.

The important consequence: **deleting the `JunOS` folder does not delete your chats.** They sit in the volumes and a reinstall picks them straight back up. That's [uninstall](4-Uninstall)'s problem, not this page's.

### Windows (no containers)

Everything is inside the `JunOS` folder.

| What | Where |
|---|---|
| Code, `.env`, `start.ps1` | `JunOS\` |
| Accounts, chats, memories, settings | `JunOS\runtime\state\` (the database is `omega.sqlite`, her notes are in `memory\`) |
| Downloaded model weights | `JunOS\runtime\llama-cache\` (`JunOS\runtime\ollama-models\` on Ollama) |
| Logs | `JunOS\runtime\logs\` |
| Portable PHP | `JunOS\runtime\php\` |
| Which processes she started | `JunOS\runtime\pids.json` |
| Her certificate and the authority that signs it | `JunOS\runtime\caddy\tls\` |

Deleting the `JunOS` folder on Windows **does** take the chats and the weights with it. Back up first if you care: [Backups](#backups).

---

## Everyday commands

### Linux

Run these from the folder above `JunOS`:

| What | Command |
|---|---|
| Start | `./JunOS/start.sh start` |
| Start without opening the browser | `JUN_NO_BROWSER=1 ./JunOS/start.sh start` |
| Open the menu | `./JunOS/start.sh` |
| Stop | `./JunOS/start.sh stop` |
| Restart (after editing `.env`) | `./JunOS/start.sh restart` |
| What's running | `./JunOS/start.sh status` |
| Follow all logs | `./JunOS/start.sh logs` |
| Follow one service's logs | `./JunOS/start.sh logs llamacpp` |
| Make the browser trust her certificate | `./JunOS/start.sh trust` |
| Paste new lines from the [Colab notebook](2-Install#already-installed-but-your-graphics-card-is-too-small) | `./JunOS/start.sh link` |
| Show the QR code that pairs the [phone app](2-Install#the-phone-app-lan-cloud-and-online-api) | `./JunOS/start.sh phone` |
| Point the game bridge mod at her again | `./JunOS/start.sh bridge` |

A bare `./JunOS/start.sh` in a terminal opens her menu, a numbered list (`1`-`13`) in three sections: her (start, stop, restart, status, logs), setup (configure, update, tune MTP, uninstall) and connections (phone, notebook link, game bridge, certificate). Enter starts her. **Configure** turns voice, karaoke, song splitting (when karaoke is on), the game bridge and the update check on and off without touching anything else, or runs the whole setup again. Everything in the her and connections sections also works as a word after `./JunOS/start.sh`, as in the table; the setup items run their own scripts (`install.sh`, `mtp-autotune.sh`, `uninstall.sh`). `start` (or `up`) skips the menu and starts her straight away, and so does `JUN_NO_MENU=1`.

`restart` rebuilds the containers before bringing them back up, so it's also what you run after pulling new code by hand.

If you said **no** to the docker group during the install, every one of those needs `sudo` in front.

Every start prints which card she landed on:

```
llama.cpp is running on:
  CUDA0: NVIDIA GeForce RTX 3060 (12288 MiB, 11530 MiB free)
```

If the second line says `CPU. no GPU at all, llama.cpp found no card` (on Ollama: `ollama gave up on the card`) and you have one, see [NVIDIA](2-Install#nvidia) or [AMD](2-Install#amd).

Anything you type after the subcommand is passed to Docker Compose untouched, so `./JunOS/start.sh logs --tail 50 php` works, and a bare `./JunOS/start.sh --build php` rebuilds just the web container.

**Forcing a backend.** She auto-detects the card. To override for one run:

```sh
GPU=cpu ./JunOS/start.sh      # also: GPU=nvidia, GPU=amd
```

### Windows

The easy way: double-click **Jun OS** on your desktop or in the Start menu. The window shows whether she's running and has its buttons in three sections. **Her**: **Start**, **Stop**, **Restart**, **Open Jun OS**, **Logs**. **Setup**: **Configure** (voice, karaoke, the game bridge and the update check on and off, or the full setup again), **Update**, **Tune MTP**, **Open folder**, **Uninstall**. **Connections**: **Phone** (the QR code that pairs the [phone app](2-Install#the-phone-app-lan-cloud-and-online-api)), **Notebook link** (paste the lines from the [Colab notebook](2-Install#already-installed-but-your-graphics-card-is-too-small)), **Game bridge** (points the game mod at her again) and **Certificate** (makes the browser trust her). No shortcut? Double-click `JunOS.exe` inside the `JunOS` folder. Installs from before the app existed get it (and the shortcut) the next time you run the installer.

The terminal way, from the folder above `JunOS`:

| What | Command |
|---|---|
| Start | `powershell .\JunOS\start.ps1` |
| Start without opening the browser | `powershell .\JunOS\start.ps1 -NoBrowser` |
| Stop | `powershell .\JunOS\start.ps1 stop` |
| What's running | `powershell .\JunOS\start.ps1 status` |
| Make the browser trust her certificate | `powershell .\JunOS\start.ps1 trust` |
| Paste new lines from the Colab notebook | `powershell .\JunOS\start.ps1 link` |
| Show the QR code that pairs the phone app | `powershell .\JunOS\start.ps1 phone` |
| Point the game bridge mod at her again | `powershell .\JunOS\start.ps1 bridge` |

There is no `restart` on Windows. Run `stop`, then start her again. (Starting her twice in a row mostly works: the web server and the memory worker get replaced, and a llama-server or Ollama that's already up is reused. `stop` first is the version that always does what you meant.)

`status` prints one line per service and then pokes the web UI:

```
  ▸ service status
    ✓ caddy      running (pid 18240)
    ✓ php        running (pid 18244)
    ✓ memory     running (pid 18250)
    ✓ tts        running (pid 18260)
    ✓ llamacpp   running (pid 17012)
    ✓ web UI     https://127.0.0.1:8080
```

`caddy` is the web server that does the HTTPS. `memory` is the background worker that tidies chats into long-term memories. `ollama` shows up there instead of `llamacpp` if you picked Ollama.

---

## Logs

**Linux:** `./JunOS/start.sh logs <service>`, Ctrl + C to stop watching. The services are `nginx`, `php`, `llamacpp`, `tts`, `karaoke`, and `ollama` / `certbot` if you use them.

**Windows:** plain text files in `JunOS\runtime\logs\`, two per service, `<name>.log` for normal output and `<name>.err.log` for errors. The names are `caddy`, `php`, `memory`, `tts`, `llamacpp`, `ollama` (and `prewarm` on Ollama). Open them in Notepad, or tail one live:

```powershell
Get-Content .\JunOS\runtime\logs\php.err.log -Wait -Tail 50
```

Which one do you want? `llamacpp` (or `ollama`) for anything about the model - downloads, out-of-memory, it running on the CPU when it shouldn't. `php` for the app itself - login, chat, memory, settings. `tts` for the voice. `karaoke` for song splitting.

When you open an issue, the last ~50 lines of the relevant one is what we need.

---

## Changing a setting

Every knob lives in `JunOS/.env`. The full list of what each one does is on the [Settings](7-Settings) page and in [`docs/configuration.md`](https://github.com/efficiencyx/JunOS/blob/main/docs/configuration.md). The mechanics are the same for all of them:

1. Open `JunOS/.env` in a text editor (`nano JunOS/.env` on Linux: edit, **Ctrl + O**, Enter, **Ctrl + X**).
2. Edit or add the line. One `KEY=value` per line, no spaces around the `=`, no quotes needed.
3. Restart her: `./JunOS/start.sh restart` on Linux, `stop` then start on Windows.

Voice, karaoke, the game bridge and the update check also have switches in the Linux menu (plus song splitting when karaoke is on) and in **Configure** in the Windows app. Both edit `.env` for you; the Linux menu offers to restart when needed, while the Windows app runs the installer when you turn voice, karaoke or the bridge on and reminds you to restart for the rest.

Nothing in `.env` is read while she's running, so a change that "did nothing" is almost always a missed restart.

A few that matter for day-to-day running:

| Line | What it does |
|---|---|
| `VOICE=off` | no speech or mic transcription (and no karaoke on Windows, where they share one process). Stops the voice sidecar from starting at all |
| `KARAOKE=off` | no song splitting. On Linux this turns the karaoke container off on restart and skips building its large image. On Windows it only applies during install or **Configure** |
| `FLEE_BANS=off` | she can no longer time you out for being awful to her, see [She walked out on me](#she-walked-out-on-me) |
| `FREE_ROAM=on` | she no longer decides when you go out, every account gets the **Force her** buttons, see [Dates](8-Dates) |
| `OMEGA_NUM_CTX=` | how much conversation she keeps in her head. Bigger costs VRAM |
| `BIND_ADDR=0.0.0.0` | let other devices on your wifi reach her (still HTTPS, the phone gets a certificate warning to click through). Read the warning on the [install page](2-Install#letting-your-phone-in) first |

`.env` holds your registration key, pairing tokens and any API keys you set. Keep it to `chmod 600` on Linux (the installer does this) and don't paste it into an issue.

---

## Swapping the model

The model she thinks with is `LLAMACPP_MODEL_HF=` in `.env` (`OLLAMA_MODELS_TO_PULL=` if you picked Ollama). Pick a name from the table on the [install page](2-Install#picking-a-different-model), put it in, restart. The new weights download on that start - watch `./JunOS/start.sh logs llamacpp` (Linux) or `JunOS\runtime\logs\llamacpp.err.log` (Windows), because the first start with a new model is a 2-12 GB download and she won't answer until it lands.

The names all look like this:

```
LLAMACPP_MODEL_HF=efficiencyx/Jun-LoRA-E4B-GGUF:Q6_K
OLLAMA_MODELS_TO_PULL=hf.co/efficiencyx/Jun-LoRA-E4B-GGUF:Q6_K
```

`E2B` is the small one, `E4B` the middle, `12B` the big one. The `:Q4_K_M` / `:Q6_K` / `:Q8_0` suffix is how much precision is kept, higher is smarter but heavier.

The old model is **not** deleted. On llama.cpp you can list several names separated by commas, and the picker in the app's settings offers all of them (the first is the one she starts on). On Ollama the picker lists everything already pulled, so you can switch without touching `.env` at all.

Getting rid of a model you don't want any more, on llama.cpp (this removes every quant of that size):

```sh
docker exec omega-llamacpp rm -rf /root/.cache/llama.cpp/huggingface/hub/models--efficiencyx--Jun-LoRA-12B-GGUF   # Linux
```

On Windows delete the folder `JunOS\runtime\llama-cache\huggingface\hub\models--efficiencyx--Jun-LoRA-12B-GGUF`.

On Ollama:

```sh
docker exec omega-ollama ollama rm hf.co/efficiencyx/Jun-LoRA-12B-GGUF:Q8_0   # Linux
```

```powershell
ollama rm hf.co/efficiencyx/Jun-LoRA-12B-GGUF:Q8_0                            # Windows, while she is running
```

Run that on Windows while Jun is up: `ollama rm` talks to the running Ollama server that `start.ps1` started, which already points at `JunOS\runtime\ollama-models` (or your existing Ollama Desktop store if you had one open).

If she answers slowly after a swap, she probably didn't fit on the card: see [Is she healthy?](#is-she-healthy).

---

## Accounts

### The registration key

The **first** account on a fresh install signs up with no key, as long as she only listens on this machine (`BIND_ADDR=127.0.0.1`, the default). Opened her to your network before making your account? Then the first one needs the key too. Every account after that needs the key the installer generated and printed at the end. It lives in `.env`:

```
OMEGA_REGISTRATION_KEY=a1b2c3d4e5f6...
```

Hand that to the people you want to let in. Changing it is a normal `.env` edit plus a restart, and it locks out nobody who already has an account - the key only guards signup.

**Opening signup to anyone who can reach her:** set the line to nothing.

```
OMEGA_REGISTRATION_KEY=
```

Keep the empty line there. An empty value is read as "you meant this", and updates leave it alone; **delete** the line and the next start (on Linux) or install run generates a fresh key and quietly closes signup again.

Only do this if she's bound to `127.0.0.1`, or you trust everyone on your network. It's not a password.

### Forgot your password

On the login screen press **forgot password?**, then type the account's email, its recovery code and a new password. The chats and memories stay, you're signed out everywhere else, and the same recovery code keeps working afterwards. Five tries an hour, then it makes you wait.

The recovery code is shown once at signup (older accounts got theirs on the first login after the encryption update). Lost both the password and the code? Then that account's chats and memory can't be opened any more. Not by you, not by an admin, not from a backup. The only way forward is a new account.

**Do not reset a password by editing the database.** The password also unlocks the account's encryption key, so a password written straight into the `users` table lets the login through the first check and then fails with "Your data key would not open. Use your recovery code." Use the recovery code instead.

### Deleting an account

There's no admin screen for this, on purpose - it's a one-user-per-house program. You do it in the database.

**Linux** - list who exists:

```sh
docker exec -i omega-php php -r 'foreach ((new PDO("sqlite:/var/lib/omega/omega.sqlite"))->query("SELECT id, email, role FROM users") as $u) echo "$u[id]  $u[email]  $u[role]\n";'
```

**Windows** - same thing, from the folder above `JunOS`:

```powershell
.\JunOS\runtime\php\php.exe -r 'foreach ((new PDO("sqlite:JunOS/runtime/state/omega.sqlite"))->query("SELECT id, email, role FROM users") as $u) echo "$u[id]  $u[email]  $u[role]\n";'
```

Removing someone by the id the listing printed:

```sh
docker exec -i omega-php php -r 'echo (new PDO("sqlite:/var/lib/omega/omega.sqlite"))->exec("DELETE FROM users WHERE id = 3"), " row(s)\n";'
```

On Windows it's the same line with `.\JunOS\runtime\php\php.exe -r` in front of the quoted code and `sqlite:JunOS/runtime/state/omega.sqlite` as the path.

Two warnings. Take a [backup](#backups) before anything with the word DELETE in it. And deleting the user leaves their conversations and memory files behind, orphaned to a user id nobody holds any more (still encrypted, so nobody can read them either) - if you want those gone too, sign in as them and run Factory Reset first, then delete the account.

On Windows, stop her before writing to the database, so the web server and the memory worker aren't holding it open. On Linux the `docker exec` goes through the same container the app runs in, so it's safe while she's up.

### Factory reset (one account)

In the app: **Settings > Account > Factory Reset**, and hold the button for 3 seconds. It erases every conversation, memory, relationship score, wardrobe preset, loaded mod and preference belonging to the account you're signed in as, and signs out your other sessions. The account and the password survive. Other accounts are untouched.

There is no undo. Back up first if you might want it back. You pick your [difficulty](#difficulty) again afterwards.

### Developer access

Should i even mention this if i want this to be secret?
Well you ventured into the wiki and read all the yap before this so i think you deserve it. here you go: Admin is a hidden role that unlocks the developer panel, the on-screen stats HUD, mood editing, her status pill and the reset-pose button in the top bar, the **Force her** buttons in [Dates](8-Dates), and the dataset review tool (SIKE! that's for my testers only!). It's off unless you deliberately turn it on.

1. Add a key of your choosing to `.env`, then restart:

   ```
   OMEGA_DEV_KEY=whatever-you-like
   ```

2. In the app, open **Settings > Account** and tap the word **About** seven times. A "Developer access" row appears.
3. Paste the key, press **Unlock**. The page reloads with the developer tab visible.

Without `OMEGA_DEV_KEY` in `.env` the unlock is refused no matter what you type. Five wrong tries an hour and it stops answering for a while.

The phone app works the same way (tap **About** seven times), except the key isn't in a `.env`. It's built into the app. If you find it, it's yours.

---

## Difficulty

On your first start she asks how hard she should be on you. You pick once.

- **Normal**: she gets over things, and when she walks out she's back in minutes.
- **Hard**: everything nice you do counts half, everything mean counts one and a half times, and walkouts last hours to days.
- **Hardcore**: nice counts a fifth, mean counts double, she loses patience sooner, and the fourth walkout ends it for good.

To pick again you need a [factory reset](#factory-reset-one-account). Admins can switch it in the Developer tab without wiping anything.

---

## She walked out on me

Jun can end a conversation and refuse to talk for a bit. It's deliberate. It usually doesn't come out of nowhere: when her mood keeps going sour over several replies in a row, leaving starts to cross her mind, and she still decides whether you've earned it. The lockout starts at 5 minutes and doubles each time it happens, capped at 30. A day without one resets the counter. history, settings and the rest of the app keep working the whole time if you decide to rip the lockout screen.

How long depends on the difficulty you picked:

| | Normal | Hard | Hardcore |
|---|---|---|---|
| Walkouts | 5 min, 10, 20, then 30 | 1 hour, 4 hours, then a day each time | 4 hours, a day, two days, then she's gone |
| Forgiven | all of it after a clean day | one walkout per two clean weeks | never |

On Hardcore the fourth walkout is the end. Two of three separate checks (leaning different ways) have to agree she really had a reason to leave before it counts. After that the app only shows the note she left: how far you got her to fall, and everything she remembered about you, torn up. The only way back is holding **wipe everything**, which is a [factory reset](#factory-reset-one-account) and starts over with a new her.

If you'd rather she couldn't lock you out: `FLEE_BANS=off` in `.env`, then restart (she can still walk out mid-scene, without the timeout or permanent block). The reason she gave for leaving is stored encrypted, like the chats. Clearing one by hand means deleting your row from the `user_bans` table, which is more work than waiting 5 minutes.

---

## Backups

The whole of her - accounts, chats, memories, relationship state, wardrobe, loaded mods - is one folder: the SQLite database plus her memory notes next to it. The commands below copy the whole folder. Model weights are not worth backing up; they re-download.

**Linux**, with her stopped:

```sh
./JunOS/start.sh stop
docker run --rm -v omega_omega_state:/state -v "$PWD":/out alpine \
  tar czf /out/junos-backup.tar.gz -C /state .
./JunOS/start.sh start
```

Restoring, into an install that's stopped:

```sh
docker run --rm -v omega_omega_state:/state -v "$PWD":/in alpine \
  sh -c 'rm -rf /state/* && tar xzf /in/junos-backup.tar.gz -C /state'
```

**Windows**, with her stopped, copy the folder:

```powershell
powershell .\JunOS\start.ps1 stop
Copy-Item .\JunOS\runtime\state -Destination .\junos-backup -Recurse
```

Restore by copying it back over `JunOS\runtime\state`.

Copying the database while she's running can catch a half-written write. Stop her first, it takes four seconds.

And the boring reminder: chats and memories inside the backup are encrypted, but only with a key your password or recovery code unlocks. **The backup is useless without one of them**, so keep the recovery code somewhere safe (not in the same place as the backup). Emails, relationship scores and the wardrobe are stored unencrypted, and a backup made before the encryption update is plain readable text. Store it like you'd store a diary.

---

## Updating

On Windows press **Update** in the Jun OS app. Or run the installer again, the same line you installed with or the newest `JunSetup-<version>.exe` from the [latest release](https://github.com/efficiencyx/JunOS/releases/latest) (an exe only ever installs its own version, an old one won't move you forward): it finds the existing folder and asks whether to update her with the settings she has now (Enter means yes). Yes keeps every setting in `.env` and asks nothing else: provider, model, voice, karaoke and shortcuts stay as they are. No runs the setup again. Either way it moves her to that version and restarts her, and your accounts and chats are kept. The Linux menu's **Update** entry does the same.

The channel is `JUN_CHANNEL` in `.env`: `stable` (newest full release, the default), `latest` (newest release, pre-releases included) or `experimental` (`main`). Change it there, or for one run put `JUN_CHANNEL=latest` in front of the Linux line (`set JUN_CHANNEL=latest` in Command Prompt first on Windows). Installs from before channels existed stay on `experimental` until you pick. She never steps back to an older release on her own. The [install page](2-Install#updating-her) has the details.

**Linux:**

```sh
curl -fsSL https://github.com/efficiencyx/JunOS/releases/latest/download/install.sh | bash
```

**Windows, from a terminal:**

```powershell
powershell irm https://github.com/efficiencyx/JunOS/releases/latest/download/install.ps1 -OutFile install.ps1; powershell -ExecutionPolicy Bypass -File .\install.ps1
```

It runs from wherever you are - inside the `JunOS` folder or in the folder above it, both work, it walks up looking for the install before it considers cloning a second one.

If it says files were changed by hand or it couldn't fast-forward, you have local edits or a branch of your own, and it keeps the code that's on disk rather than stomping on it. Sort the git state out yourself and re-run:

```sh
git -C JunOS status
```

### The update checker

If you said yes when the installer asked, every start asks GitHub whether a newer release is out on your channel, and tells you once she's up. That's all it does, updating is still you. The exception is a release whose name ends in `-security`: it fixes something serious in the version you run, so she refuses to start until you update. The Windows app offers the update right away. Can't update yet? `./JunOS/start.sh --ignore-security` or `powershell .\JunOS\start.ps1 -IgnoreSecurity` starts her anyway, `JUN_IGNORE_SECURITY=1` in `.env` makes that stick (the Windows app goes through `.env`). Turn the checker on or off with `UPDATE_CHECK=on` or `off` in `.env`. On the `experimental` channel (`main`), you're normally not on a release tag so it stays quiet.

Updates never rewrite an `.env` value you set. New settings arrive commented out in `.env.example`, so it's worth a look after a big update to see what's new.

### When her model gets an update

New versions of her model go up on Hugging Face under the same names, so you don't have to change anything to get them. When the start notices yours is older it asks first: yes downloads it (a few GB, the first start takes longer) and, once she's loaded, offers to delete the old file. No keeps the one you have, and the next start asks again. The Windows app asks the same two questions in small windows before it starts her. The same check catches a broken download: if the file on disk isn't the size Hugging Face says, the start deletes it and downloads it again without asking. `LLAMACPP_OFFLINE=on` in `.env` stops the checking for good, she then only uses what's already downloaded. On Ollama there's no question, the new one downloads on the next start and Ollama drops the old one by itself.

---

## Is she healthy?

Three questions, in order.

**1. Are the services up?** `./JunOS/start.sh status` / `powershell .\JunOS\start.ps1 status`. Anything missing, go read that service's [log](#logs).

**2. Is she on the graphics card?** On llama.cpp, look in the `llamacpp` [log](#logs) for `offloaded 49/49 layers to GPU` (the numbers depend on the model). Fewer layers than the total means part of her runs on the processor. On Ollama, send her a message first so the model is loaded, then:

```sh
docker exec omega-ollama ollama ps    # Linux
ollama ps                             # Windows, in a new terminal
```

where `100% GPU` in the `PROCESSOR` column is what you want. Either way, a model that didn't fit has the rest running on the processor, which is why she's slow. Either pick a smaller row from the [model table](2-Install#picking-a-different-model) or close whatever else is eating VRAM.

**3. Is the web UI answering?** <https://localhost> on Linux, <https://127.0.0.1:8080> on Windows (a certificate warning means her certificate isn't trusted here yet, see [Common Fixes](9-Common-Fixes#your-connection-is-not-private)). The first reply after a start is always slow - the model is being loaded into the card. The second one tells you the truth about her speed.

For the specific "she's slow and I want her faster" conversation, see [Performance](5-Performance).

---

## Turning pieces off

She's four moving parts and you don't have to run them all. Each is a change in `.env` plus a restart.

| Line | What you lose | What you get back |
|---|---|---|
| `VOICE=off` | speech and mic transcription (and karaoke on Windows, where they share one process) | a few hundred MB of RAM, a faster start |
| `KARAOKE=off` | singing with jun (Linux runtime toggle; on Windows use **Configure** or the installer) | on Linux, a large image is never built or started |
| `AI_PROVIDER=openai-compatible` (plus `OPENAI_COMPAT_BASE_URL`, `OPENAI_COMPAT_MODEL` and `OPENAI_COMPAT_API_KEY`) | she stops being local | your card does nothing, but read [SECURITY.md](https://github.com/efficiencyx/JunOS/blob/main/SECURITY.md) first |

Turning voice or karaoke back on is the same change and another restart on Linux (`KARAOKE=on` rebuilds the image it skipped, so give that start a few minutes). On Windows, use **Configure** in the Jun OS app or re-run the installer so it sets up the voice/karaoke environment.
