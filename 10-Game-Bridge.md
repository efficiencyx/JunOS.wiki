# Game bridge

If you play *My Dystopian Robot Girlfriend*, Jun OS can keep up with it:

* what happened in the game ends up in her memory
* the game's sympathy and her affection follow each other
* the wardrobe picks up what she's wearing in the game
* with the in-game mod, a **Talk (AI)** button in the game talks to this Jun, voice included

Everything stays on your computer. Jun OS reads your save folder, and the mod only talks to your own Jun OS.

## Turning it on

The installer asks *bridge her with your game save?* Say **y**. In `JunSetup.exe` it's the **Bridge her with my game save** box on the Live2D assets page. Already installed? Run the installer again with the bridge on (terminal: `JUN_BRIDGE=1`), it updates the existing `JunOS` folder.

The game has to have saved at least once, otherwise there's no save to find yet. If the installer also finds the game folder (Steam is found by itself, anything else you point it at), it puts the in-game mod there too.

Then pair it:

1. Sign in to Jun OS, open **Settings > Account > Game bridge** and press **Pair**. Copy the token, it's only shown once.
2. Run `./JunOS/start.sh bridge` (Windows: `powershell .\JunOS\start.ps1 bridge`). It asks for the token and your Jun OS login and writes them into the mod's settings in the game folder. The login is for the in-game chat. On Linux, also run `./JunOS/start.sh trust` once if you haven't, the mod only talks to her over https.

From now on every start of Jun OS reads your newest save and prints a `bridge:` line saying what it did.

## Without the mod

Only the save is read, once per start. Her affection follows the game, new things that happened go into her memory, and the wardrobe takes the game's outfit if you changed it there and not in Jun OS.

Her affection goes back into the game only with `GAME_SAVE_WRITE=on` in `JunOS/.env`. It's off by default. When it's on, Jun OS keeps a copy of the save first, changes only that one number, and never touches the save while the game is open.

## With the mod

The game and Jun OS stay in step while you play, about once a minute, and the **Talk (AI)** button chats with her. Jun OS has to be running.

* **Windows**: nothing else to do, start the game normally.
* **Linux, native game**: the installer puts `junos-game.sh` in the game folder. In Steam, set the game's launch options to `"<game folder>/junos-game.sh" # %command%`. The first start takes a minute while it gets set up.
* **Linux, Proton (Windows version)**: set the launch options to `WINEDLLOVERRIDES="version=n,b" %command%`.

The phone app and the Colab notebook don't read game saves. A mod on your PC can still talk to a Jun OS running on Colab.

## Rules

* Jun OS has the last say. If you played the game and chatted with her between two starts, both count.
* Loading an older save, or a different playthrough, doesn't move her affection.
* Nothing from the game gets added twice, even if you switch save slots.
* Anything past 1000 sympathy is 100 affection, and the game keeps its own number while she's at 100.

**Unpair** in the same Settings row cuts the mod off. A factory reset wipes the bridge too.

Something not working? [Common Fixes](9-Common-Fixes#the-game-bridge-doesnt-pick-anything-up).
