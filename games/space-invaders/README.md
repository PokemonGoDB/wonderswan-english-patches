# Space Invaders (WonderSwan) - AI English translation patch v1.0

**Space Invaders** (スペースインベーダー) is Sunsoft's 1999 WonderSwan version of Taito's 1978 arcade game, licensed by Bandai. It has the original arcade game for one player and a two-player battle mode over the link cable. It was released only in Japan. The game itself plays in English already (SCORE, ROUND, GAME OVER, WIN!, LOSE!), but every menu, the option and two-player screens, the link screens and the intro caption are Japanese pictures. This patch redraws all of them in English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Every Japanese picture in the game:** Game Select (ORIGINAL MODE, 2P BATTLE MODE, OPTION SETTINGS), the Options screen, the two-player match select and settings box, the link wait screen, the hidden Sound Test, and an unused link-error screen.
* **The intro caption:** the line that scrolls across the screen after power-on is redrawn as `THE INVADER CRAZE OF 1978 IS HERE!`, at the size of the original's lettering.
* **Lettering:** the menus use 14-pixel capitals, the same height as the original's kana, in the same boxes and positions.
* **File size:** the patched ROM is **1 MiB, the same size as the original**. Saves are unchanged. I have not tried it on real hardware.

**Hidden extras**

* **Sound Test:** on the Options screen, put the cursor on BACK TO SELECT, hold the **Y4** button, then press **A** (hold Y4 first). It plays the game's sounds and music by number, and it's in English in this patch.
* **One-console versus mode:** hold **Y2** and **Y4** while choosing 2P BATTLE MODE to play the two-player battle on one console, as the game's manual describes. Player 1 moves with X4/X2 and fires with B. Player 2 moves with Y4/Y2 and fires with A; in the settings box, player 2 moves the cursor with Y1/Y3, changes values with Y2/Y4 and confirms with A.
* **DEBUG MODE page in PAUSE:** the game has a debug page (no death, speeds and timers) opened by a cheat key sequence that I didn't work out. Its labels were already English and are unchanged.

**My choices, in short** (I answered all 10 decision items on 2026-12-08)

* **Options:** `PLAYER STOCK` for the number of cannons you start with, as the Japanese says, and `EXTEND` for the extra-life score.
* **Two-player:** `2P BATTLE MODE`; match lengths `BEST OF 1 / 3 / 5`; the settings box keeps EASY / NORMAL / HARD and draws an infinity sign for "unlimited" stock, because the word doesn't fit.
* **Link wait:** `WAITING FOR LINK` / `29 SEC LEFT`. The game itself places the two countdown digits apart, as in the original.

**Changes from the original game**

* **Caption lettering:** the original's caption is thin grey lettering. The English is bold black, because a thin weight disappeared into the striped invader that scrolls behind it. The size matches the original's digits.
* **Infinity sign:** the settings box shows ∞ where the original says 無限 ("unlimited").
* **Unused link-error screen:** the ROM holds a 通信エラー ("communication error") screen that nothing in the game shows; every cable cut just returns both consoles to Game Select. It's translated anyway (`LINK ERROR`), so no Japanese is left.
* **No game code was changed** beyond what the English pictures need. No rule, number or save format was changed.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its picture text, redrew every label in English and rebuilt the ROM.
* The final build passed the automated checks (10 of 10 that apply; the text-box sweep doesn't apply, as the game has no text boxes):
  * the build against the original: same size, valid checksum, changes only in the picture banks;
  * a runtime detector that logs every tile drawn, with no Japanese reaching the screen (the control run on the original finds its Japanese);
  * the attract loop with no input, 40,000 frames;
  * two emulated consoles linked by cable, through every two-player screen, with the cable cut at every point, and the one-console versus mode played through to the end of a match;
  * single-player rounds past round 1, the mystery ship, extra life and game over;
  * every graphics resource in the ROM rendered and checked for Japanese;
  * a soak of random presses over 2.15 million frames with no freezes;
  * an alignment check of every screen against the original, and a font-size check.
* One independent review of the finished game found no faults. After it, a last pass reached every remaining screen, which added only the link-error picture.

**What was not seen on screen** (please report anything odd)

* **No human playtest.** It was checked with scripted routes and saved states in an emulator, not on real hardware, and not against a second real WonderSwan.
* The two-player draw (`DRAW!`, English in the original) and a mystery-ship hit were reached by setting game memory, not by natural play. The DEBUG MODE page was opened the same way, as the cheat code wasn't worked out.
* Sound wasn't listened to.

**Changelog**

* **v1.0**: first public release. Same day: the one-console versus mode was described wrongly at first (as a developer test where no battle starts); it is a full mode and has been played through on the patched game, all in English. The patch file did not change.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen (already English in the original)

   ![Title screen (already English in the original)](images/01-title.png)

2. Intro caption, the whole scrolling line (original above, English below)

   ![Intro caption, the whole scrolling line (original above, English below)](images/02-intro-caption.png)

3. Game Select

   ![Game Select](images/03-game-select.png)

4. Options

   ![Options](images/04-options.png)

5. A one-player game (already English in the original)

   ![A one-player game (already English in the original)](images/05-one-player-game.png)

6. Sound Test (hidden: see "Hidden extras")

   ![Sound Test (hidden: see "Hidden extras")](images/06-sound-test.png)

7. Link wait screen

   ![Link wait screen](images/07-link-wait.png)

8. Two-player match select

   ![Two-player match select](images/08-match-select.png)

9. Two-player settings box (both consoles)

   ![Two-player settings box (both consoles)](images/09-battle-settings.png)

10. The unused link-error screen

   ![The unused link-error screen](images/10-link-error.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Space Invaders (Japan).ws** (1,048,576 bytes, CRC32 `8D83014F`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `space-invaders-en-1.0.bps`; the result is 1,048,576 bytes and should be CRC32 FD211F68.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `8D83014F`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `space-invaders-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/space-invaders-v1.0).

**Known issues**

* It hasn't been played through by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
