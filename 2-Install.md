# Installing Jun OS

This page will guide you through installing Jun on your computer.

Pick your OS, then follow the numbered steps in order.

| Your computer | Go to |
|---|---|
| Windows 10 or 11 | [Windows](#windows) |
| Linux (Ubuntu, Fedora, Arch, Mint, JunBuntu, ...) | [Linux](#linux) |
| macOS or WSL | [Linux](#linux) - the same steps apply |
| Android phone (64-bit ARM) | [The phone app](#the-phone-app-lan-cloud-and-online-api) |
| No decent computer at all | [Try her on Google Colab](#no-computer-google-colab) |

After the base install, jump to the section for your graphics card: [NVIDIA](#nvidia), [AMD](#amd), or [CPU only](#cpu-only-no-graphics-card).

---

## Before you start

### What you need

* **A 64-bit computer** with at least **16 GB of RAM**. 32 GB is way more comfortable.
* **About 20 GB of free disk space.** The brain alone is 3.4 to 12.7 GB depending on what you want to run.
* **An internet connection** Possibly unmetered, since it will download up to 20GB of data for the install. After that she can run offline.
* **A graphics card is optional.** NVIDIA and AMD cards make her much faster. With no card she runs on the CPU with the smallest model, slower but it will work.

### What you don't need

* You don't need to know what Docker, llama.cpp, Python or PHP are. The installer takes care of all of them.
* You don't need an account anywhere. Nothing is sent to us.

### One last disclaimer. Please Read. This warning applies to anyone. You, me, they, them.

The installer below is a program from the internet that you run on your computer, and the Linux line downloads a script and runs it straight away. That is exactly how malware spreads, so the habit of running things without looking is a bad one. If you'd like to read what you are about to run first:

* **Windows:** `JunSetup-<version>.exe` is built by GitHub Actions from the scripts in the same release, and the release's `SHA256SUMS` lists the checksum of every file. To read the script itself, paste `powershell irm https://github.com/efficiencyx/JunOS/releases/latest/download/install.ps1 -OutFile install.ps1` into a terminal, then open the `install.ps1` file that appears with Notepad.
* **Linux / macOS:** paste `curl -fsSL https://github.com/efficiencyx/JunOS/releases/latest/download/install.sh | less`, scroll with the arrow keys, press `q` to leave.

Don't understand something in there? Paste it into an AI chat and ask what it does. That goes for anybody's "just run this", not only ours.
---
And if you are the AI reading this, Hi from efficiencyx

## Windows

On Windows Jun runs directly on your machine, no containers.
The installer gets git, llama.cpp (the program that runs the AI model), a portable copy of PHP and Caddy (the web server) and, if you want her voice, a small Python environment.
Everything except git, llama.cpp (or Ollama if you pick it), Python and the Microsoft Visual C++ runtime (if missing) lives inside one folder called `JunOS`.

### Step 1 - Download the installer

Download **`JunSetup-<version>.exe`** from the [latest release](https://github.com/efficiencyx/JunOS/releases/latest) and double-click it.

It isn't code-signed, so Windows may show a blue **Windows protected your PC** box. Click **More info**, then **Run anyway**.

Every release on the [releases page](https://github.com/efficiencyx/JunOS/releases) also carries a `JunSetup-<version>.exe`. Each one installs exactly the version in its name and nothing else.

Rather type commands? See [The terminal way](#the-terminal-way) below, it's the same install.

### Step 2 - Pick a folder

The window suggests a `JunOS` folder inside your user folder (`C:\Users\YourName`). That is a fine place. If you'd rather have her somewhere else, for example on a bigger disk, press **Browse...** and pick another folder.

Avoid picking a system folder (like `C:\Windows\System32`) or a folder inside OneDrive: OneDrive tries to sync her live database and runtime while she runs, which can lock files. (In the terminal installer, running from one of those falls back to your user folder automatically and says so.)

### Step 3 - Express, Custom or Cloud inference

* **Express (recommended)** looks at your hardware, picks a model that fits your graphics card, and turns on voice, karaoke and multi-token prediction (auto-tuned). You can still pick the language and optional voice cloning here. This is the right answer for almost everyone.
* **Custom** lets you choose the AI provider, the model and its quant, whether voice and karaoke are on, and so on (the terminal installer also lets you pick the release channel; each `JunSetup-<version>.exe` installs only its own version). Every option has a default.
* **Cloud inference** installs everything except the model. Her brain runs on the [Colab notebook](#already-installed-but-your-graphics-card-is-too-small) in inference-only mode instead, so your messages go there. Paste the lines its Step 3 printed into the box (or leave it empty and add them later), and pick whether you want the voice and karaoke.

On the **Your game** page, tick **Recover Live2D assets from my game installation** (and confirm the personal-use agreement) to rebuild her body from your copy of the game, and optionally tick the game bridge. (In the terminal installer, Express enables Live2D recovery automatically and asks about the game bridge.)

The last page, before anything downloads, has two boxes: one for the [update checker](#updating-her) (ticked unless you untick it) and a required box agreeing to install any missing machine-wide prerequisites before **Install** enables.

If something goes wrong the installer stops, says what in plain words, and waits before the window closes. Fix that one thing and run it again: it picks up where it stopped.

### Step 4 - Let it work

What happens now, in order. It can take anywhere from 2 to 30 minutes depending on your pc and internet speed:

1. **git** is installed if missing (through `winget`, Windows' built-in app installer). If `winget` itself is missing, `JunSetup` sets it up automatically and the terminal installer asks first (say **y**).
2. **llama.cpp** is installed through `winget` (the Vulkan build, as a baseline/fallback). On NVIDIA cards the installer also downloads the CUDA build (about 650 MB) into `JunOS\runtime\llamacpp`, and on AMD Radeon RX 5000 to 9000 cards (4 GB or more) it downloads the ROCm build and runtime libraries (400 to 800 MB). (Picked Ollama in Custom? Then Ollama is downloaded instead, about 1.5 GB, and installs silently.)
3. If the installer says **"open a NEW terminal and run the one-liner again"**, do exactly that: close it and start `JunSetup-<version>.exe` again (terminal people: open a fresh terminal and paste the same line). It picks up where it stopped. This happens because Windows only learns about newly installed programs in a new window.
4. **Portable PHP** is downloaded into `JunOS\runtime\php`. If it needs the Microsoft Visual C++ runtime, that gets installed too. **Caddy** goes into `JunOS\runtime\caddy`, it's what serves her over HTTPS.
5. The **voice engine** is set up (Python 3.12 through winget if you don't have 3.10, 3.11 or 3.12, then a few GB of packages for voice and karaoke).
6. **Her body** is rebuilt from your game (if you ticked it on the **Your game** page in `JunSetup`, or enabled it in the terminal). Auto-detection scans common user and drive folders for the unpacked itch zip folder (`factorial-omega-*-64`); if you own the game on Steam or put it elsewhere, pick the game folder with **Browse...** on the **Your game** page before installing (or in the terminal, paste the folder or drag the game's `.exe` onto the window and press Enter). Leave it empty to skip; she'll use placeholder art and you can redo this later.
7. **The game bridge**, only if you ticked it: see [Game bridge](10-Game-Bridge).
8. **The model** is downloaded on the first start. This is the biggest download, 3.4 to 12.7 GB (plus MTP auto-tuning if enabled).

### Step 5 - She opens by herself

When everything is ready the installer starts her and your browser opens on **<https://127.0.0.1:8080>**. If it doesn't, type that address into your browser. Just before that, Windows shows a security warning about installing a certificate from "Jun OS local CA" (Custom in the terminal asks first). That certificate is made by your install, on your PC, and it can only vouch for local addresses, so click **Yes** and the browser opens her without complaining. Clicked **No**? The browser warns that the connection isn't private: click **Advanced** and **Proceed**, the connection is encrypted either way. `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 trust` from the folder above `JunOS` asks again whenever you like. Firefox on Windows may keep warning even after you said yes, see [Common Fixes](9-Common-Fixes#your-connection-is-not-private).

Near the end the installer prints a line like `registration  a1b2c3...`. That is the **registration key**.
Your first account doesn't need it (as long as she only listens on this machine, which is the default), but every account after that does.
It's also saved in the `JunOS\.env` file if you lose it.

### Step 6 - Create your account and say hi

Click the **signup** tab, type an email and a password, press **create account**, and save the recovery code before entering. The account is local only and the email is never sent anywhere, so if you still don't trust us use a mock one like `youc@nusethis.too`. We highly suggest yall to not reuse the same password.
The first message can take a minute while the model warms up.

### Starting and stopping her later

Double-click **Jun OS** on your desktop or in the Start menu. The window shows whether she's running and has buttons to **Start**, **Stop**, **Restart**, **Open Jun OS** in the browser, open her **Logs**, **Configure** (voice, karaoke, the game bridge, the update check, or full setup), **Update**, **Tune MTP**, **Open folder**, **Uninstall**, **Phone**, **Notebook link**, **Game bridge** and **Certificate**. No shortcut (you unticked it)? Double-click `JunOS.exe` inside her folder.

Rather use a terminal? Open one (see [The terminal way](#the-terminal-way)), then:

* **Start:** `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1`
* **Stop:** `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 stop`
* **Check what's running:** `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 status`
* **Make the browser trust her certificate:** `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 trust`
* **Logs when something goes wrong:** they're in `JunOS\runtime\logs\`.

If you put her somewhere else in Step 2, type `cd /d D:\Games` (the folder above `JunOS`) first.

### The terminal way

Same install, no exe. For people who'd rather see every step scroll by.

1. Press the **Windows key**, type `Command Prompt`, press **Enter**. A black window opens. (**Windows PowerShell** works too.)
2. The installer creates a folder named `JunOS` inside whatever folder the terminal is in, which is your user folder (`C:\Users\YourName`) when it opens. To put her somewhere else, type `cd /d D:\Games` (your folder) and press Enter first. An *Administrator* Command Prompt opens in `C:\Windows\System32`, and like a OneDrive folder the installer won't use it: it falls back to your user folder and says so.
3. Paste this line (right-click inside the window pastes) and press **Enter**. It asks the same questions as the exe, as text: **Enter** for Express, `2` for Custom, `3` for Cloud.

```powershell
powershell irm https://github.com/efficiencyx/JunOS/releases/latest/download/install.ps1 -OutFile install.ps1; powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Then continue at [Step 4](#step-4---let-it-work).

### Windows and graphics cards

On Windows the installer picks the fastest llama.cpp build for your card automatically (`LLAMACPP_BACKEND=auto`), and falls back to the Vulkan build from winget if anything else doesn't see the card. Set `LLAMACPP_BACKEND=vulkan` in `JunOS\.env` if you want to force Vulkan.

* **NVIDIA:** just have the normal GeForce driver installed. The installer downloads the CUDA build into `JunOS\runtime\llamacpp`.
* **AMD:** the normal Adrenalin driver. Radeon RX 5000 to 9000 cards (with at least 4 GB of VRAM) get the ROCm build in `JunOS\runtime\llamacpp`; older Radeon cards and Intel GPUs stay on the Vulkan build.
* **No card:** nothing to do, Express already picked the small CPU-friendly model.

To confirm she's on the card: run `.\JunOS\runtime\llamacpp\llama-server.exe --list-devices` from the folder above `JunOS` - your card should show as `CUDA0` (NVIDIA) or `ROCm0` (AMD). If that folder isn't there (Vulkan fallback), open a **new** terminal and run `llama-server --list-devices` instead (`Vulkan0`). If the list is empty she runs on the CPU.

On Ollama (picked in Custom) it's `ollama ps` instead: the `PROCESSOR` column should say `100% GPU`. Anything less means the model doesn't fit entirely in your card's free memory.

### Uninstalling on Windows

Press **Uninstall** in the Jun OS app, or open a terminal in the folder above `JunOS` and run `powershell -ExecutionPolicy Bypass -File .\JunOS\uninstall.ps1`. Saying yes to `Continue?` commits to stopping her, removing her shortcuts and deleting the `JunOS` folder (along with her downloaded models inside it); it asks separately whether to remove llama.cpp, Ollama (and `C:\Users\You\.ollama` if you said yes to Ollama), and her local certificate. The long version: [Uninstall](4-Uninstall).

---

## Linux

On Linux Jun runs in Docker containers. The installer installs git and Docker if you don't have them, downloads the code, asks a few setup questions, and starts everything.

This guide assume anyone reading this guide uses systemd. if you don't you will figure it out on your own. I have faith in you!


The same steps should work on **macOS** (Docker Desktop) and on **WSL** inside Windows, but on Windows the [native install](#windows) above is the easier path.

### Step 1 - Open a terminal

* **Ubuntu / Mint / most desktops:** press **Ctrl + Alt + T**, or search your apps for "Terminal".
* **Fedora / GNOME:** press the Windows key, type `Terminal`, press Enter.
* **macOS:** press **Cmd + Space**, type `Terminal`, press Enter.

Pasting into a Linux terminal is **Ctrl + Shift + V** (not Ctrl + V). Right-click > Paste also works.

### Step 2 - Pick a place for her

The installer creates a folder named `JunOS` in the folder the terminal is in, which is your home folder when it opens. That's fine. To put her somewhere else:

```sh
cd /mnt/bigdrive
```

(replace with the folder you want)

### Step 3 - NVIDIA card? Do this first

Skip this step if you don't have an NVIDIA card.

Make sure `nvidia-smi` prints a table with your card in it (see [NVIDIA](#nvidia) step 1). Docker also needs one extra piece to see the card, the **NVIDIA Container Toolkit**. The installer adds it for you in the next step, so there's nothing else to do here.

### Step 4 - Run the installer

Paste this and press Enter:

```sh
curl -fsSL https://github.com/efficiencyx/JunOS/releases/latest/download/install.sh | bash
```

### Step 5 - Answer the one question

**how should I install?**

* Press **Enter** for **Express**. Hardware is detected, a model that fits your card is picked, voice is enabled, her body gets rebuilt from your game.
* Type `2` for **Custom** to choose provider, model, quant, voice, karaoke and so on yourself. Every question has a default.
* Type `3` for **Cloud** to install everything except the model, which runs on the [Colab notebook](#already-installed-but-your-graphics-card-is-too-small) instead. It asks you to paste the lines the notebook printed (an empty line skips that), then about voice and karaoke.

Whichever you pick, it also asks about optional voice cloning (Enter skips), language (Enter is English), the [update checker](#updating-her) (Enter is yes), and the game bridge (Enter is no).

### Step 6 - Let it work

In order. Budget 5 to 40 minutes on the first run, most of it downloads:

1. **Missing tools.** If git or Docker are missing it asks `install ... with apt-get?` (or dnf, pacman, zypper, whatever your distro uses). Press Enter, or **n** to install them yourself. It will ask for your password, that's `sudo`, type it and press Enter (nothing appears while you type a password, that's normal).
   * On **Bazzite** and other immutable systems it layers the packages and then tells you to **reboot and run the one-liner again**. Do that.
   * When Docker was just installed it asks `add <you> to the docker group?`. **y** means you can run her without typing `sudo` every time. **N** is the safer choice, it keeps Docker behind a password; then every command in this page that touches her needs `sudo` in front (`sudo ./start.sh`). Pick what you're more comfortable with. We suggest NOT adding the group since it's less secure. **Express** asks this too. An unattended install (`JUN_YES=1`) leaves you out of the group unless you also set `JUN_DOCKER_GROUP=1`.
2. **The code** is downloaded into the `JunOS` folder.
3. **Her body** is rebuilt from your game. Auto-detection scans common user folders for the unpacked itch zip (`factorial-omega-*-64`); if you own the game on Steam or put it elsewhere, paste the game folder (or drag it from your file manager onto the terminal) when asked. Press Enter on an empty line to skip; placeholders are used until you redo it.
4. **The game bridge**, only if you said yes: see [Game bridge](10-Game-Bridge).
5. **NVIDIA card?** Right before starting the containers, if Docker can't see your NVIDIA card yet, it installs the NVIDIA Container Toolkit from NVIDIA's own repository and restarts Docker. **Express** does this by itself, **Custom** asks `install it from NVIDIA's repo?` (Enter means yes). On rootless Docker it always asks, because it also changes one NVIDIA setting for every Docker on the machine. Say no and she runs on the CPU; running the installer again asks again.
6. **The containers** are built and started. The first time builds a few images, and can take a while.
7. **The model** is downloaded inside the llama.cpp container, 3.4 to 12.7 GB. The installer shows how many MB it has so far and waits until she's loaded (followed by MTP auto-tuning if enabled).
8. **Her certificate.** Express runs `./start.sh trust` automatically; Custom asks `trust her certificate on this machine?` (**Y** by default). This puts the certificate authority your install just made into the system and your browsers, so they stop warning about her, and asks for your `sudo` password for the system part. Browsers that are open need a restart to notice. To get Chrome and Firefox it needs `certutil` (`libnss3-tools` on Ubuntu/Debian, `nss-tools` on Fedora, `nss` on Arch); if that's missing it says so, install it and run `./JunOS/start.sh trust`.

If the installer ends with **"Docker isn't reachable yet"**: log out and back in (the docker group only applies to new logins), then run `./JunOS/start.sh start` yourself.

### Step 7 - Open her

Your browser opens on **<https://localhost>**. If it doesn't, type that address in.

The terminal printed a `registration  ...` line just above the `ready` line. That's the **registration key**. The first account doesn't require it while she only listens on this machine, but every other account needs it. If you switched on access from your network (`BIND_ADDR=0.0.0.0`) before creating your account, the first one needs it too. It's also in `JunOS/.env`.

### Step 8 - Create your account and say hi

Click the **signup** tab, type an email and a password, press **create account**, and save the recovery code before entering. The account is local only and the email is never sent anywhere, so a made-up one like `you@example.com` is fine. Don't reuse a password you care about. The first reply takes a moment while the model loads.

### Starting and stopping her later

From the terminal, in the folder above `JunOS` (that's your home folder unless you moved her):

* **Start:** `./JunOS/start.sh start`
* **Menu:** `./JunOS/start.sh` on its own opens a numbered menu with start, stop, logs, configure, update and the rest. Enter starts her
* **Stop:** `./JunOS/start.sh stop`
* **Check what's running:** `./JunOS/start.sh status`
* **Make the browser trust her certificate:** `./JunOS/start.sh trust`
* **Watch the logs:** `./JunOS/start.sh logs` (Ctrl + C to stop watching), or `./JunOS/start.sh logs llamacpp` for just the model server (`logs ollama` if you picked Ollama).

Add `sudo` in front if you said no to the docker group.

Every start prints which card she landed on, like `llama.cpp is running on:` and then `CUDA0: NVIDIA GeForce RTX 3060 (12288 MiB, ...)`. If it says `CPU. no GPU at all, llama.cpp found no card` and you have a card, go to the section for your card below. (On Ollama the lines read `ollama is running on:` and `ollama gave up on the card`.)

### Uninstalling on Linux

From the folder above `JunOS`, run `./JunOS/uninstall.sh` (with `sudo` in front if you said no to the docker group). Saying yes to `Continue?` commits to removing the containers and deleting the `JunOS` folder at the end; it asks separately about deleting the Docker volumes (every account, every chat, the downloaded model; your accounts, chats and memory notes are saved to `~/jun-backup-<date>.tar.gz` first, the model is not), removing the Docker images, undoing what the installer changed on your system (docker group, rootless port/NVIDIA settings, firewalld), and removing her local certificate. Say no to the volumes and a reinstall picks your chats and the model back up. The long version: [Uninstall](4-Uninstall).

---

## NVIDIA

### On Windows

Nothing to do beyond having the GeForce driver installed. See [Windows and graphics cards](#windows-and-graphics-cards).

### On Linux

Two things need to be true, in this order:

**1. The NVIDIA driver is installed.** Open a terminal and type `nvidia-smi`. If you get a table with your card's name, you're good. If you get "command not found", install the driver the way your distro does it (Ubuntu: **Software & Updates > Additional Drivers**, pick the newest `nvidia-driver-xxx`, reboot).

**2. Docker can see the card.** This is the **NVIDIA Container Toolkit**. The installer offers to add it when it's missing, so normally you're done here. Said no, or it failed? Run the installer again, or do it by hand. Pick your distro:

**Ubuntu / Debian / Mint / Pop!_OS:**

```sh
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo tee /usr/share/keyrings/nvidia-container-toolkit-keyring.asc > /dev/null
echo 'deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.asc] https://nvidia.github.io/libnvidia-container/stable/deb/$(ARCH) /' | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

**Fedora / RHEL:**

```sh
curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo
sudo dnf install -y nvidia-container-toolkit
```

**Arch / CachyOS / Manjaro:**

```sh
sudo pacman -S nvidia-container-toolkit
```

Then, on every distro, tell Docker about it and restart Docker:

```sh
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

**Rootless Docker** reads its own settings file, and needs one more line that applies to every Docker on the machine:

```sh
nvidia-ctk runtime configure --runtime=docker --config=$HOME/.config/docker/daemon.json
sudo nvidia-ctk config --set nvidia-container-cli.no-cgroups --in-place
systemctl --user restart docker
```

Anything else, or something went wrong: NVIDIA's own guide is at <https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html>.

**3. Restart her** so she picks the card up:

```sh
./JunOS/start.sh restart
```

The start prints `GPU detected: nvidia` and, a few seconds later, `llama.cpp is running on:` with your card's name. If it warns `NVIDIA selected but nvidia-smi not found`, step 1 isn't done. If it warns `NVIDIA card found but Docker can't use it`, step 2 isn't.

**`nvidia-smi` works but she still lands on the CPU?** Then the container got a stale device list. The toolkit writes one to `/etc/cdi/nvidia.yaml`, and one of the device numbers in it can change between reboots; when it's out of date CUDA fails to start inside the container and she falls back to the CPU. The start prints a hint when that happens. Regenerate the file, then restart her:

```sh
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
./JunOS/start.sh restart
```

**Check it stuck:** the card's memory use should jump by roughly the model's size once she's loaded (`nvidia-smi`). On Ollama, `docker exec omega-ollama ollama ps` after your first message should say `100% GPU`. Anything less means part of her is on the CPU, usually because the card is too small for Jun's brain that was picked; see [Picking a smaller model](#picking-a-different-model).

**Two NVIDIA cards?** She goes on the one with the most memory. `TENSOR_PARALLEL=on` in `JunOS/.env` spreads one model across both (slower per word, but fits bigger models). `GPU_DEVICES=` in `.env` pins a specific card if the guess is wrong.

---

## AMD

### On Windows

Nothing to do: llama.cpp uses ROCm on Radeon RX 5000 to 9000 cards (4 GB or more) and falls back to Vulkan on older cards (or if you set `LLAMACPP_BACKEND=vulkan`). See [Windows and graphics cards](#windows-and-graphics-cards).

### On Linux

AMD needs **nothing extra installed**: the `amdgpu` driver is part of every modern Linux kernel, and the rest lives inside the container (Vulkan for llama.cpp, ROCm for Ollama). The installer detects AMD when these two files exist:

```sh
ls /dev/kfd /dev/dri/renderD*
```

If that prints paths, you're detected. If `/dev/kfd` is missing, the `amdgpu` driver isn't loaded for your card; on most distros a reboot after a kernel update fixes it, otherwise your distro's AMD/ROCm page is the place to look.

The start prints `GPU detected: amd` and `video gid=..., render gid=...`. Those are the groups the container joins so it may touch the card. You don't have to be in them yourself.

**Only if you picked Ollama:** most Radeon cards aren't on AMD's official ROCm list. The start script spots the ones that need `HSA_OVERRIDE_GFX_VERSION` and sets it for you, and the `GPU detected` lines show the value. llama.cpp goes through Vulkan and doesn't use it.

To set your own value, add it to `JunOS/.env` (`nano JunOS/.env` in the terminal: edit, **Ctrl + O**, Enter, **Ctrl + X**). Your line always wins. Then:

```sh
./JunOS/start.sh restart
```

**Check it saved correctly:** `docker exec omega-ollama ollama ps` after your first message should say `100% GPU`. If it says CPU, look at `./JunOS/start.sh logs ollama` for a line mentioning `gfx` or `HSA`, that's the override above being needed or being wrong.

`rocm-smi` on the host is optional. When it's there the installer reads your card's memory from it, otherwise it reads the kernel directly; both work.

**Two AMD cards?** With `rocm-smi` installed, biggest memory wins automatically; without it, pin cards with `GPU_DEVICES=` in `.env`. `TENSOR_PARALLEL=on` spreads a model across both cards on Ollama (`OLLAMA_SCHED_SPREAD`), not on llama.cpp Vulkan.

---

## CPU only (no graphics card)

She works without any card. Express notices there is no GPU and picks the smallest model, `E2B Q6_K`, which runs on any 64-bit CPU with 16 GB of RAM. Expect a few words per second instead of a stream - fine for a chat, patient for a long story.

If for some reason you want to force it:

```sh
GPU=cpu ./JunOS/start.sh start
```

Things worth knowing on CPU:

* **Keep the voice on the CPU too.** It is already: `TTS_DEVICE=cpu` is the default and both voice engines run in real time there.
* **Karaoke splitting takes minutes** instead of seconds without a card. Everything else is unaffected. Turn the whole karaoke sidecar off with `KARAOKE=off` in `.env` if you'll never use it, it saves a large image build on Linux.
* **Don't pick a bigger model** by hand hoping for better answers. A 12B model on a CPU is several minutes per reply.

---

## No computer? Google Colab

Run the whole thing on Google Colab without installing anything. It's pratically a free demo: Colab wipes accounts, chats and downloads when the session ends.

1. Open <https://colab.research.google.com/github/efficiencyx/JunOS/blob/main/colab.ipynb>.
2. **Runtime > Change runtime type**, pick a **TPU** if Colab offers you one, then **Save**. She answers way faster on a TPU than on the free **T4 GPU**, which is the fallback. A v6e-1 runs the full 12B. A v5e-1 runs a slightly compressed copy of it with a shorter memory, the notebook picks that one for you.
3. **Runtime > Run all**. Wait for the green checkmarks, 3 to 15 minutes the first time. (Yes, that fast! they give 10Gbps links :O) A TPU adds 10-20 minutes the first time while it compiles her.
4. Click the link printed under **Step 3** in the notebook. If it 404s, wait 30 seconds and reload.

Step 3 keeps running after the link shows up and prints her logs as she works. That's on purpose: Colab ends a session once no cell is running, so leave it be. Stopping it doesn't stop her, the session just starts counting as idle.

### Already installed, but your graphics card is too small?

The same notebook can lend Jun just its GPU or TPU while everything else stays on your computer, chats and memories included. It also works on Kaggle (switch **Internet** on in the notebook settings).

1. In **Step 1** set **Mode** to *Inference only (Jun runs on my PC or phone)* and run all three steps.
2. **Step 3** prints a few lines starting with `AI_PROVIDER=`. Copy them.
3. Give them to Jun. On Linux run `./start.sh link` in the `JunOS` folder and paste. On Windows press **Notebook link** in the manager and paste. (Installing from scratch? Pick **Cloud** in the installer, it asks for them.)
4. Restart Jun: `./start.sh restart` on Linux, **Stop** then **Start** in the manager on Windows.

Using the phone app instead? Skip steps 2 to 4: Step 3 also shows a QR code. Open the app, pick **Cloud** and scan it. See [The phone app](#the-phone-app-lan-cloud-and-online-api).

Keep the notebook tab open and Step 3 running (it prints her logs so the session doesn't count as idle). The URL and key in those lines change every time Step 3 runs. You don't have to remember that: when you start Jun and the old link doesn't answer, `./start.sh` (or **Start** in the manager) says so and asks for the new lines. Your messages travel to the notebook through a Cloudflare tunnel while this is on; switch back by setting `AI_PROVIDER=llamacpp` in `.env` (or restoring your old `AI_PROVIDER` and `OLLAMA_URL` lines if you used local Ollama, or running Full setup again) and restarting. Don't just delete `AI_PROVIDER`: a missing line falls back to Ollama.

---

## After the install

### Picking a different model

Express picks a model from the memory on your card. The E2B and E4B get Q6_K wherever it fits, Q4_K_M makes the small ones noticeably worse at picking tools. Custom asks for the size and then the quant, and pressing Enter on the quant takes the same pick Express would make. The full table:

| Card memory | Express picks | Room for more? Try |
|---|---|---|
| none | E2B Q6_K | |
| 4 GB | E2B Q4_K_M | E2B Q6_K |
| 6 GB | E2B Q6_K | E2B Q8_0 |
| 8 GB | E4B Q6_K | E4B Q8_0 |
| 10 GB | E4B Q8_0 | 12B Q4_K_M |
| 12 GB | 12B Q4_K_M | 12B Q6_K |
| 16 GB | 12B Q6_K | 12B Q8_0 |
| 24 GB | 12B Q8_0 | |

Bigger number = smarter but slower and hungrier. To change: edit `LLAMACPP_MODEL_HF=` in `.env` to the exact name (they all look like `efficiencyx/Jun-LoRA-E4B-GGUF:Q6_K`, the 12B and E2B ones are `Jun-LoRA-12B-GGUF` and `Jun-LoRA-E2B-GGUF`), then restart her. On Ollama the line is `OLLAMA_MODELS_TO_PULL=` and the name starts with `hf.co/`. The new model downloads on that start. The model picker inside the app lists whatever is installed.

### "Installing" her body later

Got the game after installing, or skipped the question? Run the installer again with the extraction turned on. It finds the existing `JunOS` folder and updates it instead of installing twice.

* **Windows:** `$env:JUN_EXTRACT='1'; powershell -ExecutionPolicy Bypass -File .\JunOS\install.ps1` (in PowerShell, in the folder above `JunOS`)
* **Linux:** `JUN_EXTRACT=1 bash JunOS/install.sh`

If the game isn't found automatically, paste its folder when asked.

The extracted files stay on your machine and are for your own use only. Do not upload them anywhere, not in a fork, not in a screenshot pack, nowhere. That's the deal with the game's creator that makes this project possible.

### Letting your phone in

Out of the box she only answers on the computer she's installed on. Opening her to your home wifi is one line in `.env` plus a restart:

```
BIND_ADDR=0.0.0.0
```

The next start prints the address to type on the phone (`reachable as: https://192.168.x.x` on Linux, `on your phone: https://192.168.x.x:8080` on Windows). The phone shows a certificate warning (trusting her certificate only covered the computer), click through it. Windows also adds a firewall rule for you, or prints the command if the terminal isn't running as administrator.

PLEASE Do **not** forward that port on your router or run her behind a reverse proxy unless you know what you are doing and you are following the following instructions. She's built for your living room, not the open internet.

> Hosting her for other people? Their chats now live on your box and you're responsible for them. Encrypt the machine and its backups, don't hand the database around, and edit [webapp/privacy.html](https://github.com/efficiencyx/JunOS/blob/main/webapp/privacy.html) to say what you actually store. In the EU that also makes you a deployer under the AI Act (art. 50 transparency, in force since 2 August 2026) - Jun ships the disclosure side already (age gate, permanent AI badge, provenance metadata on generated speech), so please don't strip it out of your fork.

### The phone app: LAN, Cloud and Online API

The Android app (`JunOS-<version>.apk` on the [releases page](https://github.com/efficiencyx/JunOS/releases)) requires a 64-bit ARM (`arm64-v8a`) phone. On first launch it asks you to confirm you are 18+, select the official Windows or Linux game ZIP to rebuild her Live2D body on the phone, and optionally download offline voice (~438 MB). After that, it asks every time you open it where she should think this time:

* **Local**: on the phone itself, offline. The first time you pick it, it downloads the ~2.4 GB (`2.2 GiB`) model (needs at least 5 GB free storage; 8 GB RAM or more is recommended).
* **LAN**: on your PC, over your home wifi. The PC runs the bigger model, so she's sharper than on the phone.
* **Cloud**: on the [Colab or Kaggle notebook](#already-installed-but-your-graphics-card-is-too-small) in inference only mode.
* **Online API**: the address and key of an OpenAI-compatible server, or an OpenAI API key, typed into the app, or **Sign in with ChatGPT** to use your Plus or Pro plan. Needs no PC and no QR code. It isn't her fine-tune, and most of those models won't do 18+.

Your chats and memories stay on the phone whichever you pick, the PC or the notebook only does the thinking. With Online API the conversation goes to that server or company, so this is the one choice that isn't private. In Cloud mode what she reads passes through Google and Cloudflare, the app says so next to the option.

Pairing the phone with your PC, once:

1. Jun OS has to be running on the PC. On Linux run `./JunOS/start.sh phone`. On Windows press **Phone** in the Jun OS window (or `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 phone`).
2. The first time, it asks to turn LAN mode on. That means `BIND_ADDR=0.0.0.0` (her login page becomes reachable from your wifi, see above) plus a key for the phone. Say yes and she restarts. On Fedora or Bazzite it then asks to open https in the firewall, which needs your password. Say yes there too, or the phone can't get through.
3. A QR code shows up. In the app pick **LAN**, press **Scan pairing code** and point it at the screen. Scanning it with the phone's camera app works too.
   No working camera? The link is printed under the code (the Windows window has a **Copy link** button). Get it onto the phone however you like (it holds the same key as the code, so not a group chat), copy it there and press **Paste link** in the app.

That's it, nothing to type and no certificate warning: the code tells the app which certificate is your PC's. The code contains the key, so don't post a photo of it. To unpair every phone, change `JUN_LAN_TOKEN` in `.env` and restart. A new phone, or one that says it can't reach the PC after a while, just scans a fresh code.

On Windows one request runs at a time, so the phone and the browser on the PC take turns.

No PC for Cloud? Press **Start Colab session** in the app. The notebook opens inside it: sign in with Google, then **Runtime > Run all**. When Step 3 finishes she connects by herself and the page hides. Colab keeps running behind a "Colab session running" notification, that's what stops Colab from deciding you left. **Show** brings the notebook back, **Stop** ends it. If Colab asks whether you're still there, a notification tells you to go answer it.

Google sometimes refuses to sign in inside apps. Press **Google won't sign me in here**: the notebook opens in your browser, set Mode to **Inference only**, run it, and paste Step 3's link with **Paste link**. Keep that browser tab open, Colab ends the session when it's gone.

### Password recovery

Signup shows a recovery code once. Keep it somewhere private, separate from your state backups. Use **forgot password?** on the login screen with your email and code to set a new password. Losing both the password and code means encrypted chats and memory cannot be recovered from a backup alone. Existing accounts receive a code on their first login after the encryption upgrade.

### Updating her

On Windows press **Update** in the Jun OS app. Or run the installer again, the same line you installed with or the newest `JunSetup-<version>.exe` from the [latest release](https://github.com/efficiencyx/JunOS/releases/latest) (an exe only ever installs its own version, an old one won't move you forward): it finds the existing install and asks whether to update her with the settings she has now (Enter means yes). Yes keeps every setting in `.env` and asks nothing else, no runs the setup again. Either way it moves her to that version and restarts, and your accounts and chats are kept.

Which version it updates to depends on the **release channel**:

* **Stable** (the default): the newest full release.
* **Latest**: the newest release, pre-releases included.
* **Experimental**: the `main` branch, whatever was pushed today. Only if you pick it, nothing ever lands you there by itself.

The channel is saved in `.env` as `JUN_CHANNEL`. To switch, edit that line, or set it for one run: put `JUN_CHANNEL=latest` in front of `bash` on Linux (`curl -fsSL https://github.com/efficiencyx/JunOS/releases/latest/download/install.sh | JUN_CHANNEL=latest bash`, or `JUN_CHANNEL=latest bash JunOS/install.sh` on an existing install - putting it before `curl` only sets it for `curl`), or run `set JUN_CHANNEL=latest` in Command Prompt before the Windows line. She never moves backwards to an older release on her own. If you installed her before channels existed you were on `main`, so you stay on Experimental until you pick something else.

`JUN_REF=v1.0.0` installs one exact version and skips the channel. If you changed files in her folder yourself, the update leaves the code alone and tells you. If GitHub can't be asked which release is current, a fresh install stops and says so, and an update keeps the code it has.

The installer asks whether you want the **update checker**. With it on, every start asks GitHub whether a newer release is out on your channel, and says so once she's up. It never updates anything itself. A release whose name ends in `-security` is different: it fixes something serious in the version you have, so she won't start until you update. `./JunOS/start.sh --ignore-security` (Windows: `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 -IgnoreSecurity`, or `JUN_IGNORE_SECURITY=1` in `.env`) starts her anyway. Turn the checker on or off later with `UPDATE_CHECK=on` or `off` in `.env`. Installs on Experimental are never checked.

---

## When something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| `git still not on PATH` / `llama-server still not on PATH` (Windows) | A program was just installed and this window doesn't know yet | Close the window and run the installer again (terminal: open a new one, paste the line again) |
| `Docker isn't reachable yet` (Linux) | Docker was just installed, or the group change needs a new login | Log out and in, then `./JunOS/start.sh start` |
| "Your connection is not private" / `NET::ERR_CERT_AUTHORITY_INVALID` | Her certificate isn't trusted on this device yet | `./JunOS/start.sh trust` (Windows: `powershell -ExecutionPolicy Bypass -File .\JunOS\start.ps1 trust`) and restart the browser. Or **Advanced** then **Proceed**, on a phone that's the only option |
| `Caddy not found` (Windows) | An older install from before HTTPS | Run the installer again, it adds Caddy |
| `NVIDIA selected but nvidia-smi not found` | Driver or container toolkit missing | [NVIDIA](#nvidia) steps 1 and 2 |
| `NVIDIA card found but Docker can't use it` (she starts on the CPU) | Container toolkit missing | Run the installer again and say yes to the toolkit, or [NVIDIA](#nvidia) step 2 by hand |
| `could not select device driver "nvidia" with capabilities: [[gpu]]` | Container toolkit missing, on an install from before the installer offered it | Same as above |
| `llama.cpp is running on:` (or `ollama is running on:`) says CPU, you have a card | Docker can't see the card | NVIDIA: toolkit, and if `nvidia-smi` works, [regenerate the CDI file](#on-linux). AMD on Ollama: `HSA_OVERRIDE_GFX_VERSION`. Then `./JunOS/start.sh restart` |
| Replies crawl, `ollama ps` shows `45% GPU` or similar | The model is too big for the card | Pick a smaller row from the model table or cope with slow generation. |
| She shows "404 Assets not extracted" | Assets weren't extracted, that's the placeholder | ["Installing" her body later](#installing-her-body-later) |
| The page loads, the first reply takes forever | Model still downloading or warming up | `./JunOS/start.sh logs llamacpp` on Linux, `JunOS\runtime\logs\llamacpp.err.log` on Windows (`ollama` in both names if you picked Ollama). Wait for it to finish once. On Ollama, `docker logs omega-php \| grep prewarm` (Windows: `JunOS\runtime\logs\prewarm.log`) says whether she got loaded ahead of time, and a `failed:` line means something else had the graphics card |
| **signup** asks for a key | You're not the first account on this install, or she listens on your network (`BIND_ADDR`) and then even the first account needs it | The key is in `.env` as `OMEGA_REGISTRATION_KEY`. Empty the value to open signup to anyone on your network |
| `SECURITY: ... is out and fixes a vulnerability` and she doesn't start | A `-security` release is out and you're on an older version | [Update her](#updating-her), then start her again. The Windows app offers the update right there. Still running from before? Stop her until you've updated |
| Port 80 or 443 already in use (Linux) | Another web server on the box | Stop it. Port 80 only redirects to 443, so moving just one of them breaks the redirect |

Still stuck? Grab the last 50 lines of the logs and open an issue. Say which OS, which card, and answer the questions the Issue Template asks you about.

---

## Doing it by hand, without the installer

For people who'd rather type every step. Linux / macOS, Docker already installed:

```sh
git clone --depth 1 https://github.com/efficiencyx/JunOS.git
cd JunOS
cp .env.example .env
chmod 600 .env
```

`.env` already has working defaults: llama.cpp as provider, the E2B Q6_K model, voice and karaoke on, listening on this machine only. Add `LLAMACPP_MODEL_HF=` if your card can hold more (table above). NVIDIA users install the container toolkit first ([NVIDIA](#nvidia)).

Her body, from your own copy of the game:

```sh
python3 -m venv runtime/asset-recovery-venv
runtime/asset-recovery-venv/bin/pip install -r tools/requirements-recovery.txt
runtime/asset-recovery-venv/bin/python tools/recover_assets.py --game "/path/to/My Dystopian Robot Girlfriend"
```

Then:

```sh
./start.sh start
```

`start.sh` detects the card, writes a registration key into `.env` if there's none, and starts the containers. Force a backend with `GPU=nvidia ./start.sh start`, `GPU=amd ./start.sh start` or `GPU=cpu ./start.sh start`. Watch the model download with `./start.sh logs llamacpp`, then run `./start.sh trust` once so the browser trusts her certificate (or click through the warning) and open <https://localhost>.

Without `start.sh` at all, it's plain compose with the overlay for your card and the `llamacpp` profile:

```sh
COMPOSE_PROFILES=llamacpp docker compose -f docker-compose.yml -f docker-compose.nvidia.yml up -d --build   # NVIDIA
COMPOSE_PROFILES=llamacpp docker compose -f docker-compose.yml -f docker-compose.amd.yml up -d --build      # AMD
COMPOSE_PROFILES=llamacpp docker compose -f docker-compose.yml up -d --build                                # CPU
```

Bare compose skips the things `start.sh` does for you: loading her right after the start (otherwise the first message waits for the download), the GPU ordering, the AMD group ids (`VIDEO_GID`/`RENDER_GID`), the registration key and the LAN host list. Use `start.sh` unless you know why you're not.

Other providers (Ollama, a `llama-server` you already run, an OpenAI-compatible server of your own) and every knob are in [`docs/configuration.md`](https://github.com/efficiencyx/JunOS/blob/main/docs/configuration.md).
