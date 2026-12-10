# Uninstalling Jun

Short page. She doesn't spread herself around: on Windows everything is one folder plus llama.cpp (or Ollama), on Linux it's one folder plus a few Docker volumes.

Stop her first either way.

---

## Windows

Press **Uninstall** in the Jun OS app, or from a terminal in the folder above `JunOS` run:

```powershell
powershell -ExecutionPolicy Bypass -File .\JunOS\uninstall.ps1
```

It touches nothing until you confirm step 1 (which commits to stopping her, removing her shortcuts and deleting the `JunOS` folder at the end), and asks separately before each optional machine-wide step:

1. **Continue?** - everything after this is destructive.
2. It stops her services (`start.ps1 stop`), plus anything else still running from the `JunOS` folder.
3. **Uninstall llama.cpp too?** Only asked if it's installed. It's a normal machine-wide app (from winget). `n` keeps it for whatever else you use it for. The models and CUDA/ROCm build Jun downloaded for it live in the `JunOS` folder and go with it.
4. **Uninstall Ollama too?** Same, only if it's there.
5. **Also delete `C:\Users\You\.ollama`?** Only asked if you said yes to uninstalling Ollama and that folder exists (for example, an Ollama install you had before Jun). It prints the size first, because it's usually several GB of models that have nothing to do with her.
6. **Remove Jun's local certificate authority from your trust store?** Only asked if you trusted her certificate. Windows asks you to confirm once more.
7. It removes the **Jun OS** shortcuts on your desktop and in the Start menu that point to this folder.
8. It deletes the `JunOS` folder. If something still holds a file in it, the window stays open with the error instead of closing, see [Common Fixes](9-Common-Fixes#windows-stop-doesnt-stop-her-or-the-uninstaller-cant-delete-the-folder).

That last step takes your chats, memories, settings, her weights and her extracted body with it. There is no undo - [back up](3-Manage#backups) `JunOS\runtime\state` first if you might want her back.

Add `-Yes` to skip every prompt: stops her, removes llama.cpp and Ollama (including `C:\Users\You\.ollama` and any non-Jun models in it), removes her local certificate (Windows still shows its own confirmation dialog for that), removes shortcuts, and deletes the `JunOS` folder. Don't type it unless you mean all of it.

**Left behind on purpose:** git, any Python installed for voice or asset extraction, and the Microsoft Visual C++ runtime (if installed for PHP). They're general-purpose tools you may use elsewhere; remove them from **Settings > Apps** if you don't. If you turned on LAN/phone access, the Windows Firewall rule (`Jun OS (8080)`) also stays until you remove it in an admin PowerShell with `Remove-NetFirewallRule -DisplayName "Jun OS (8080)"`. If you installed the game bridge mod, its files in your game folder stay too (see [Game bridge](10-Game-Bridge)).

---

## Linux

From the folder above `JunOS` (or anywhere, it finds itself):

```sh
./JunOS/uninstall.sh
```

Same shape as the Windows one - confirming step 1 commits to removing the containers and deleting the `JunOS` folder at the end, and each optional data or system cleanup step asks separately:

1. **Continue?**
2. It stops and removes the containers, including ones from profiles you have switched off right now (voice, karaoke, ollama, llamacpp).
3. **Also delete the Docker volumes?** This is the one that matters: those volumes hold every account, every conversation, every memory and the downloaded weights, and they normally survive a reinstall. Say `n` and a later reinstall picks up exactly where you left off.
   Say `y` and it **tars the state volume to `~/jun-backup-<date>.tar.gz` before deleting it**, with the stack already down so the database isn't mid-write. The weights aren't backed up, they re-download.
4. **Also remove the Docker images?** They rebuild on a reinstall. Yes saves a few GB.
5. **Remove you from the docker group?** Only asked if the installer added you. It takes effect at your next login.
6. **Restore the port setting?** Only asked if you're on rootless Docker and the installer let normal programs use port 80 and up. This puts the old value back.
7. **Turn NVIDIA's no-cgroups back off?** Only asked if you're on rootless Docker and the installer turned it on so containers could use your card.
8. **Close https in firewalld?** Only asked if pairing the phone opened it (Fedora, Bazzite).
9. **Remove Jun's local certificate authority from this machine's trust stores?** Only asked if you trusted her certificate. It takes it out of the system store (your `sudo` password) and the browsers it was added to.
10. It deletes the `JunOS` folder.

`./JunOS/uninstall.sh -y` skips every question and takes all of it: containers, volumes, images, the system changes, folder. The backup tarball is still written.

Add `sudo` in front if you said no to the docker group during the install.

**Left behind on purpose:** Docker, git, any Python installed for the asset extraction, and the NVIDIA Container Toolkit (the uninstaller prints which of NVIDIA's repository files the installer added). Package manager's job, not ours. If you installed the game bridge mod, its files in your game folder (`MelonLoader`, `Mods/JunBridge.dll`, `Plugins/JunBridge.LinuxFix.dll`, `junos-game.sh`, `UserData/JunBridge.*`) stay too (see [Game bridge](10-Game-Bridge)).

Installed before the uninstaller learned to undo the system changes? Then it has no record of them, and you undo them by hand:

```sh
sudo gpasswd -d "$USER" docker
sudo rm /etc/sysctl.d/99-jun-unprivileged-ports.conf
sudo sysctl net.ipv4.ip_unprivileged_port_start=1024
```

Restoring that backup later, into a fresh install that's stopped:

```sh
docker run --rm -v omega_omega_state:/state -v "$HOME":/in alpine \
  sh -c 'rm -rf /state/* && tar xzf /in/jun-backup-<date>.tar.gz -C /state'
```

The volume is `omega_omega_state` whatever the install folder was called (the Compose project is named `omega`); `docker volume ls` confirms it.

The chats and memories in that backup are encrypted. They only open again with each account's password or recovery code, so keep those if you plan to come back.

---

## Android

Uninstall **Jun OS** normally from Android's app settings. All of its data (chats, memories, recovered assets, offline voice and the ~2.4 GB local model) lives in the app's private storage and goes away with it.
