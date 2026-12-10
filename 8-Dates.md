# Dates

Jun doesn't live only in the chat window. She can go shopping with you, sing karaoke, eat out, deal you a few hands of blackjack, watch something with you on the couch, hit the arcade, go skiing, or cook dinner with you at home.

The catch: **it's her call.** You can ask, she can say no. She'll also ask you out herself now and then.

---

## How to ask her

Two ways, both end up in the same place:

* **Just ask in chat.** "Wanna go get dinner?", "let's do karaoke", or a "yeah!" when she's the one who asked. If she agrees, she finishes her line and takes you there. Even if she only says yes in words and forgets to actually leave, the app notices the yes and takes you anyway.
* **Settings > Dates > Ask her.** Sends a ready-made invitation into the chat for you. Same result, one click. It also works when your invitation doesn't name the place plainly: typed invites are spotted by English keywords (shop, karaoke, dinner, lunch, blackjack, watch a movie, arcade, skiing, cook together...), so an unusual phrasing or another language can slip past.

She won't go anywhere while you're idle, and you can't open the date pages by typing their address: without her yes they send you straight back to the chat. Coming back to the chat ends the trip, so the next outing needs a new yes.

### Force her

For admins there's also a **Force her** button next to each **Ask her**. It skips the asking and opens the place directly. On a single-user install where you'd rather not ask permission at all, set this in `.env` and restart:

```
FREE_ROAM=on
```

That removes the "her call" part completely and shows the **Force her** buttons to every account.

---

## Annalie's shop

Her wardrobe. Clothing layers, colors and decals, and she tries things on and tells you what she thinks of each change. Whatever she ends up wearing, she keeps wearing back home, and you can save looks to put back on later.

A new account starts her in the default outfit with no colors picked, so her clothes and hair come out white and grey. That's the game's art before it gets dyed, not a bug. Colors you pick here stay, and you can save the result as a look.

**Wearing**, the first tab, lists only the clothes she has on. Picking a color for her mouth interior makes her open her mouth so you can see it.

Your [game mods](1-Faq#can-i-load-game-mods) show up here too.

## Karaoke night

Bring a song: an `.mp3` or `.wav` file from your computer. She splits it into the music and the vocals, fetches timed lyrics online from lrclib.net (only the song's title, artist, album and length go out, read from the file's tags or its name), and then you sing.

Pick how:

* **Solo** - you sing the whole song, then Jun takes over.
* **Sing together** - both of you, every line.
* **Pick our lines** - after loading you choose who sings each line.

Lyrics not found, or wrong? **use my own lyrics file** takes an `.lrc` or `.txt`. At the end she scores your take, and remembers it. The score is about singing the right words at the right time, not about pitch. Sing the same file again and the score tells you how it compares to your best. It also tells you whether you tend to come in early or late, and marks the lines that ran early or late. Lines where you missed a lot of words get a **Practice** button that plays just that line again, with her vocal on so you can hear how it goes. Practice isn't scored.

Needs the karaoke service (`KARAOKE=on`, the default). If it's off or still starting, she'll tell you the room is closed. Splitting a song takes seconds on a graphics card and minutes on the CPU.

## Eating out

Lunch before 4 pm, dinner after. She picks one of three restaurants, and the same date always gets the same one.

You tap your dish on the menu, **Call the waiter**, and she orders **her own** food. You don't get to order for her.

Then you wait, like at a real restaurant. Drinks come out in about half a minute, a steak or a risotto takes three to four, and the ticket above the chat box shows how long is left. Talk to her while the kitchen works. Go quiet and she'll fill the silence herself. Admins (or everyone with `FREE_ROAM=on`) get a **Skip the wait** button.

Once the food arrives, eat and chat across the table, then **Ask for the bill** to walk home. She remembers the date afterwards: where you went, what you both had, and up to two things from the table talk worth keeping (something you told her, a joke that landed, a fight). Anything one of you promised goes into her plans. If there was something worth keeping, the bill shows it before you walk home. If it was all small talk, she only remembers the meal. Leave through **Head home** before the bill and she only remembers the meal.

## Blackjack

Played at home, on the chat page, so there's no trip. You hit or stand, then she makes her move, turn by turn until both of you stand or somebody busts. She plays her own hand with no dealer rules (yes, she might stand on 12), and reacts to every hand.

## Watching something

Sit on the couch with her and put something on. Two ways:

* **Open a video** - any video file on your computer your browser can play. It plays right there in the page and is never uploaded anywhere.
* **Share a tab** - for YouTube or anything else playing in your browser. Open it in another tab, press **Share a tab** and pick that tab. Only on a computer, and only when you open Jun OS on the same machine (`localhost`) or over `https://`.

Every 20 seconds of video she gets a handful of frames (one every 2 seconds with a graphics card, every 5 on CPU, see `WATCH_FRAME_EVERY` in [configuration.md](https://github.com/efficiencyx/JunOS/blob/main/docs/configuration.md)) and the sound of that stretch, and says something when something actually happens. She keeps what was said in the stretches she sat through quietly, so she can bring up a line from a minute ago (needs the voice service). A paused or frozen screen, a blank card or the credits get nothing. Type to her any time, she sees what's on screen while she answers. While she talks the video gets quieter (a file you opened, not a shared tab). **Get up** ends it, and she remembers what you watched and anything worth keeping you two said about it.

* **The sound of a shared tab only comes along in Chrome and Edge.** In other browsers she only sees the picture, and the page tells you.
* **Netflix and other protected players** show up black when shared, so she can't see them.
* **She needs a model that can see.** If yours can't, she still hears the sound and you can still talk, but she won't see the picture. If it can't hear either, she gets what was said through speech-to-text (needs the voice service) and can't hear music.
* **Pausing pauses her too.** The 20 seconds only count while the video plays.

## Arcade

Two machines: the claw machine and the cork gun shooting gallery. Pick one and take turns against her. Anything you win on the claw machine goes home with her. She reacts between plays, and when you leave with **Head out** she remembers what you both won and anything worth keeping you two said.

## Skiing

Down the mountain side by side, best of three runs. Steer with the arrow keys or A and D (on a phone, touch the left or right half of the screen). Whoever gets further before wiping out takes the run. Afterwards (**Hot chocolate**) she remembers who won how many runs, your best distances, and anything worth keeping from the slopes.

## Cook together

Pick one of four recipes at home: omurice, curry rice, pancakes, or carbonara. You work the counter (slice, crack, pour, stir and flip) while she runs the hob and plates it, and some steps wait on the other person. At the end the dish gets a grade from S to D, and when you **Clean up** she remembers what you cooked, how it came out, and anything worth keeping you talked about.

---

## Things to know

* **Nothing said on a date is saved as chat history.** The restaurant, the couch, the card table, the arcade, the slopes and the kitchen are kept out of your conversations. After a restaurant date, karaoke, watching something, the arcade, skiing or cooking together she saves a short memory note instead, so she can bring it up later.
* **Replies are quicker there on purpose.** She doesn't think before answering on the date pages or at the card table, so a move or a turn doesn't take 20 seconds.
* **On the phone app** the shop, eating out, blackjack, the arcade, skiing and cooking together all work the same way. Karaoke doesn't, she'll tell you the room is closed, and watching something isn't there at all. **Force her** still needs [Developer access](3-Manage#developer-access) on the phone. After a restaurant date, arcade trip, ski trip or cooking together she remembers the result (where you went, what you had, who won, what you cooked), but not the extra conversation.
* **She said yes but nothing opened?** Usually the invitation wasn't recognised (not in English, or the place never named). Ask again naming it, or use **Ask her** from Settings. See [Common Fixes](9-Common-Fixes#she-said-yes-but-we-didnt-go).
