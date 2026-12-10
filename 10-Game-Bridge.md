# Game bridge

If you play *My Dystopian Robot Girlfriend*, Jun OS can keep up with it:

* what happened in the game ends up in her memory
* the game's sympathy and her affection follow each other
* the wardrobe picks up what she's wearing in the game, styles, logos, makeup and colours included
* with the in-game mod, a **Talk (AI)** button in the game talks to this Jun (voice included), she speaks up on her own, and she can change her clothes or take you out in the game

Everything stays on your computer. Jun OS reads your save folder, and the mod only talks to your own Jun OS.

## Turning it on

The installer asks *bridge her with your game save?* Say **y**. In `JunSetup.exe` it's the **Bridge her with my game save** box on the Your game page. Already installed? Turn it on from **Configure** (or the **Game bridge** button) in `JunOS.exe` on Windows, from the `start.sh` menu on Linux, or by running the installer again with `JUN_BRIDGE=1`.

You don't need a save yet, she picks it up the first time you play. The installer looks for the game in every Steam library and for the itch.io download in Downloads, Desktop, Documents and Games. If it can't find it, it asks (drag the game's `.exe` onto the window). Then it puts the in-game mod there and **opens the game once** for a minute or two so the mod loader can set itself up. It closes by itself, leave it alone.

Then:

1. Start Jun OS and make your account, if you haven't.
2. Start the game. A box asks for your Jun OS email and password. That's the only setup.

Press **F8** in the game to open Jun OS settings whenever you need them (if ModSettingsMenu is installed, **F8** opens the game's Options menu, where the page lives under **Options > Mod settings > Jun OS**). Choose **Sign in** there to open the sign-in box: enter your webapp email, choose **Next**, then enter your password and choose **Sign in**. The password is masked. If your keyboard's `@` combination does nothing (for example Italian AltGr + ò), choose **Insert @** in the email popup. It inserts at the cursor; keyboard paste still works. **Not now** or closing the popup cancels sign-in. If chat, history, voice or pairing returns 401 or 403, the box opens automatically and the request tries once more after you sign in.

The game remembers the sign-in for 30 days (or until you change your password), then the box comes back. **Not now** closes it, it asks again the next time you talk to her in the game.

From now on every start of Jun OS reads your newest save and prints a `bridge:` line saying what it did.

## Without the mod

Only the save is read, once per start. Her affection follows the game, new things that happened go into her memory, and the wardrobe takes the game's outfit if you changed it there and not in Jun OS. Reload the page to see it. Makeup needs the game's art extracted again if you installed before it came in. Mod clothes she wears in the game show up too once you load that mod's zip in the wardrobe's Mods section (once, from any browser), until then a built-in piece stands in.

Her affection goes back into the game only with `GAME_SAVE_WRITE=on` in `JunOS/.env`. It's off by default. When it's on, Jun OS keeps a copy of the save first, changes only that one number, and never touches the save while the game is open.

## With the mod

The game and Jun OS stay in step while you play, about once a minute, and the **Talk (AI)** button chats with her. Jun OS has to be running. Every save has its own chat, and it shows up in Jun OS's chat list like any other. Type `/reset` in the game's chat box to start a new one, the old one stays in the list.

* **In-game settings**: press **F8** (or open **Options > Mod settings > Jun OS** with ModSettingsMenu) to sign in, pick her voice engine, voice, speed, volume and lip sync, change her thinking level, toggle sync, or adjust how often she speaks first and how long her expression stays after a chat.
* **She talks first**: she greets you when you come back, reacts when you come home, wake up, finish a minigame (chess, old maid, word chain) or touch her (headpats, holding hands, stroking her face), speaks up if you go idle, and can invite you to bed.
* **She sees and acts in the game**: she hears scripted dialogue, notices touches and outfit changes, can change her own clothes in the game when you ask, and can take you out to Annalie's shop, a restaurant date, karaoke, or the cinema.

* **Windows**: nothing else to do, start the game normally.
* **Linux, native game**: the installer puts `junos-game.sh` in the game folder. In Steam, set the game's launch options to `"<game folder>/junos-game.sh" # %command%`. The first start takes a minute while it gets set up.
* **Linux, Proton (Windows version)**: set the launch options to `WINEDLLOVERRIDES="version=n,b" %command%`. The first start from Steam takes a minute while the mod loader sets itself up.

For native Linux startup crashes (and the stray process MelonLoader can leave behind after you quit), use stock MelonLoader 0.7.3 and LinuxFix 0.2.1 or newer in `Plugins/JunBridge.LinuxFix.dll`. It fixes the wrong hook target, the later memory overwrite, and cleans up that stray process on startup and quit. Close the game and replace that DLL, or rerun the bridge installer after updating to a release carrying it. It supplies its native helper automatically under `UserData/JunBridge.LinuxFix/`, with no extra download or loader replacement. Windows and Proton keep their normal loader. If it still crashes, save `MelonLoader/Latest.log` before restarting. The plugin cannot fix a crash that happens before it loads; .NET garbage-collection or tiering settings aren't needed for this fix.

The phone app and the Colab notebook don't read game saves. A mod on your PC can still talk to a Jun OS running on Colab.

## Rules

* Jun OS has the last say. If you played the game and chatted with her between two starts, both count.
* Loading an older save, or a different playthrough, doesn't move her affection.
* Nothing from the game gets added twice, even if you switch save slots.
* Anything past 1000 sympathy is 100 affection, and the game keeps its own number while she's at 100.

**Unpair** under Settings > Account > Game bridge cuts the mod off until it signs in again. A factory reset wipes the bridge too.

Something not working? [Common Fixes](9-Common-Fixes#the-game-bridge-doesnt-pick-anything-up).
