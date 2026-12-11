# Star Hearts: Hoshi to Daichi no Shisha - Taikenban (WonderSwan Color) - AI English translation patch v1.0


**Star Hearts: Hoshi to Daichi no Shisha - Taikenban** (スターハーツ ～星と大地の使者～ 体験版) is the trial version of Bandai's 2001 action RPG for the WonderSwan Color. It was never sold: copies were given away in a prize draw run by the magazine Famitsu. You play the opening of Star Hearts as the child of Inde Village's chief, on the day of your coming-of-age trial, and the trial ends with a scene made just for it. This patch translates it into English, using our translation of the [full game](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/star-hearts-v1.4).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story and dialogue**, including the lines written only for the trial.
* **All the menus**, with the names and descriptions of the weapons, armor, items, magic and Arts.
* **Everything drawn as a picture:** the title logo with its TRIAL badge, the new-game screens, the menu headings, the world map and the "To Be Continued" screen.
* **Left in Japanese:** three developer test rooms and a developer sound list that can't be reached by playing.
* **File size:** the ROM grows from 4 to 8 MiB to hold the English.

**How the trial differs from the full game**

* **It ends early, on purpose.** Partway through, the hero is caught and put in a cage, and the captions send you to the full version.
* **Characters know it's a trial.** The chief says you may do as you please because it only goes so far, a boy outside the village asks you to buy the full version, and a shopkeeper refuses to open.
* **It's an earlier build.** It has about two thirds as many different lines as the full game. Most of them are word for word the same, some items and magic have older names, and the e-Pet can't be used.
* **The date is different.** The last screen says the game goes on sale on September 20, 2001. It came out on September 27.
* **The opening is shorter:** you start in the chief's tent, without the full game's first scene.
* **The developers left things behind:** three test rooms (with a stand that hands out the best weapons), boss rooms, a room selector and a sound test. Nothing in the trial leads to any of them.

**Your name sets your starting stats**

As in the Japanese game, the name you type decides your hero's starting Life, Magic and stats, and what some treasure chests hold. The default name, Danda, starts with 80 Life and 60 Magic. The name VJUMP, a magazine code, gives an extra-strong start.

**Changes from the original**

* **Saves work in full.** The trial declares 8 KB of save memory but uses 32 KB, so emulators can lose the end of a save. The patched ROM declares 32 KB.
* Nothing else about how the game plays was changed.

**My choices, in short**

* **The badge** on the title says TRIAL, in the same stone letters as the logo.
* **"Out September 20, 2001"** is the date ribbon on the last screen, redrawn in red brush letters like the Japanese.
* **Names and terms** are the ones from our translation of the full game.

**How it was made: AI translation, independent checks, human decisions**

* Claude matched the trial's text to the full game's, translated what was new or changed from the Japanese, and rebuilt the ROM.
* The final build passed its automated checks: 6,275 text boxes drawn in the game with nothing overflowing, no Japanese found during random play (the same test on the original finds it), 170 screens compared with the original, and a long random-button test.
* An independent review of the whole trial was done, and I answered every decision by hand.

**What was not seen on screen** (please report anything odd)

* **No one has played it from start to finish.** It was checked in an emulator with scripted routes, and later areas were reached by test versions that start there. It has not been tried on real hardware, and sound wasn't listened to.
* **Developer Edition:** the title menu, the sound test, the room-number screen and landings in maps 5, 479, 480, 481 and 1E8 were checked on screen; cancelling the New Game screens after Room Select and Continue with a real save were tried and work. The 267 developer-room lines were all read in a chained test of every box, but not all at their own signs and characters.

**Changelog**

* **v1.0**: first public release (2026-12-10).
* **v1.0, Developer Edition added** (2026-12-11): a second patch with the developer test rooms and sound test in English and two extra title-menu items; the standard patch is unchanged.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself, and our translation of the full game.
* No other English translation of the trial was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. The opening story

   ![The opening story](images/02-story.png)

3. Naming your hero

   ![Naming your hero](images/03-name.png)

4. Your birthday and blood type

   ![Your birthday and blood type](images/04-birthday.png)

5. The village chief

   ![The village chief](images/05-chief.png)

6. Wampa, the village elder

   ![Wampa, the village elder](images/06-wampa.png)

7. Main menu

   ![Main menu](images/07-menu.png)

8. Weapons

   ![Weapons](images/08-weapons.png)

9. Equipment items

   ![Equipment items](images/09-items.png)

10. Status

   ![Status](images/10-status.png)

11. World map

   ![World map](images/11-map.png)

12. A shop that is closed in the trial

   ![A shop that is closed in the trial](images/12-shop.png)

13. The end of the trial

   ![The end of the trial](images/13-ending.png)

14. The last screen, with the release date

   ![The last screen, with the release date](images/14-continued.png)

Developer Edition only (both sides English; nothing in the Japanese trial opens these screens):

15. Title menu: standard patch on the left, Developer Edition with Sound Test and Room Select on the right

   ![Title menu: standard patch on the left, Developer Edition with Sound Test and Room Select on the right](images/15-dev-title.png)

16. The developer sound test, with its labels in English

   ![The developer sound test, with its labels in English](images/16-dev-sound-test.png)

17. Room Select: the room-number screen, and a developer test room with its signs

   ![Room Select: the room-number screen, and a developer test room with its signs](images/17-dev-room-select.png)

**Developer Edition**

A second patch for the same trial, next to the standard one, which is unchanged. Use the standard one to play; this one is for people who want to look at what the developers left in the trial. Everything in the standard patch is included.

* **The developer test rooms in English.** The 267 text boxes of the three test rooms (maps 479-481) are translated; the standard patch leaves them in Japanese.
* **The developer sound test in English.** All 368 labels are translated.
* **A way to open them.** In the original nothing in the trial leads to the sound test or the room selector. In this edition the title menu has two extra items in a third row: **Sound Test** (B goes back to the title) and **Room Select** (pick a map and two room numbers with the X buttons and press A; the usual New Game screens follow, and the game starts at that map and room). The old key combinations also work: hold Y-up and Y-down, or Y-right and Y-left, and press A or START.
* **A fixed screen.** The room-number screen draws the digits A to F wrongly in the original; this edition draws them correctly.
* Only A leaves the room-number screen. It stops at map 1E8, the highest map that exists (the original lets you pick numbers up to 1F8, and the game crashes on those). Map 481 has no usable room 1; enter room numbers 0 and 0 for it.
* These are the developers' unfinished tools. Some rooms are odd or empty, and that is how the original is.

**How to patch**

Apply the BPS file to the Japanese ROM **Star Hearts - Hoshi to Daichi no Shisha - Taikenban (Japan).wsc** (4,194,304 bytes, CRC32 `9874E9A2`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result is 8,388,608 bytes.

* Standard: `star-hearts-taikenban-en-1.0.bps`; the result should be CRC32 132D6A94.
* Developer Edition: `star-hearts-taikenban-en-developer-1.0.bps`; the result should be CRC32 0E9DAAD4.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese trial to apply it. It does not fit the full game, which has [its own patch](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/star-hearts-v1.4).

**Download:** `star-hearts-taikenban-en-1.0.bps` (standard) and `star-hearts-taikenban-en-developer-1.0.bps` (Developer Edition) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/star-hearts-taikenban-v1.0).

**Known issues**

* It hasn't been played start to finish by a person. If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
