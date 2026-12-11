# Shin Nihon Pro Wrestling - Toukon Retsuden (WonderSwan) - AI English translation patch v1.0

**Shin Nihon Pro Wrestling - Toukon Retsuden** (新日本プロレスリング 闘魂烈伝) is Tomy's 1999 WonderSwan game of the New Japan Pro-Wrestling league, released only in Japan. Six of its stars are in the ring: Hashimoto, Chono, Mutoh, Sasaki, Tenzan and Liger. You can chase the IWGP heavyweight title, enter the G1 Climax round-robin, race the clock in Time Attack, or practise in Training. This patch puts the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

The game holds no text at all: every word is a picture. So everything below was redrawn by hand, in the style and at the size of the original lettering.

* **The title screen:** the TOUKON RETSUDEN brush logo and the NEW JAPAN / PRO-WRESTLING wordmark.
* **The intro story** and the main menu.
* **The wrestlers' names:** on the wrestler select screens, the bars under the ring, the match cards, the G1 table and standings, and the Time Attack ranking.
* **Match cards and results:** match numbers, the title match and its defenses, the match time, and all 16 ways a match can finish (PINFALL, FIGURE-FOUR LEGLOCK, SCORPION DEATHLOCK and so on).
* **The save-error messages.**
* **File size:** the patched ROM is the same size as the original, 1 MiB. I have not tried it on real hardware.

**My choices, in short** (I answered all 14 decision items on 2026-12-09; the full list is in the project's DECISIONS file)

* **Surnames:** the original shows full names in kanji; in English only the surnames fit the bars and cards at full letter size.
* **MUTOH**, not Muto: that is how the game's own English caption spells him.
* **LYGER stays on Liger's intro card.** It's the original game's own English lettering. Everywhere else he is LIGER.
* **Finishing holds** use the names English-speaking wrestling fans know, not romanised Japanese.
* **IWGP HEAVYWEIGHT TITLE:** "Championship" is wider than the screen.

**Changes from the original game**

* **The G1 table is wider**, so HASHIMOTO fits in full, and it is centred again at its new width.
* **Match times** are written 2'42", as the game's own ranking screen writes them.
* **The title wordmark takes two lines** instead of one, at the original's letter height.
* **Saves** are interchangeable with the Japanese version.
* **No rule, move or number was changed.**

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its pictures, translated and redrew every word, and rebuilt the ROM.
* The final build passed all 9 automated checks:
  * the rebuilt ROM differs from the original only where it should;
  * a comparison of every picture drawn against the original's Japanese lettering, over all 18 of the game's scenes and 720,000 frames of random play from 20 saved states, found no Japanese left (the same check on the original finds it);
  * the full attract loop, a G1 Climax played through to the credits, 133 screens captured and read, and a random-press soak of 2.1 million frames.
* Every screen was compared with the original side by side for alignment, and one independent review of the finished game found one fault, now fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The save-error messages only appear with a faulty save; they were seen on a test ROM.
* The ranking has names for two wrestlers, Kanemoto and Kojima, who aren't in the game. They're in English, but they can't appear in normal play.
* The game has an unused DEBUG MODE (scene select, sprite test and sound test) that nothing in the game opens. The standard patch leaves it closed; the Debug Edition (below) opens it.
* **Debug Edition:** its three screens and every move name in the sprite test were checked on screen beside the original. The sound test's sounds weren't listened to, and the scene select was only tried on the first scenes.

**Changelog**

* **v1.0**: first public release (2026-12-09).
* **v1.0, Debug Edition added** (2026-12-11): a second patch that opens the game's DEBUG MODE; the standard patch is unchanged.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Wrestler names, titles and holds: English and Japanese Wikipedia, New Japan Pro-Wrestling's English site and WWE.com.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Intro story

   ![Intro story](images/02-intro.png)

3. Main menu

   ![Main menu](images/03-menu.png)

4. Wrestler select

   ![Wrestler select](images/04-wrestler-select.png)

5. Match card

   ![Match card](images/05-match-card.png)

6. A match, with the name bars

   ![A match, with the name bars](images/06-match.png)

7. Match result

   ![Match result](images/07-result.png)

8. G1 Climax table

   ![G1 Climax table](images/08-g1-table.png)

9. Time Attack ranking

   ![Time Attack ranking](images/09-ranking.png)

Debug Edition only (the original's DEBUG MODE, opened for the test by changing the game's memory, on the left):

10. The DEBUG MODE menu

   ![The DEBUG MODE menu](images/10-debug-menu.png)

11. SPRITE TEST with the move names in English

   ![SPRITE TEST with the move names in English](images/11-debug-sprite-test.png)

12. SOUND TEST

   ![SOUND TEST](images/12-debug-sound-test.png)

**Debug Edition**

The same translation, plus a way into the game's own unused DEBUG MODE: on the title screen (the animated title or PUSH START), hold **B** and press **START**. Its menu offers GOTO PROGRAM (start any of the game's scenes by number), SPRITE TEST (every wrestler and all 53 moves, with the move names in English) and SOUND TEST (play any music or sound effect by number). B on the menu goes back to the attract loop. The menu, GOTO PROGRAM and SOUND TEST were already in English in the original. Three move names are shortened to fit the 17-letter field: BACK GRAPPLE ATK and CORNER POST ATK 1 and 2. Without B held, the game plays exactly like the standard patch. It's for exploring, not for normal play.

**How to patch**

Apply the BPS file to the Japanese ROM **Shin Nihon Pro Wrestling - Toukon Retsuden (Japan).ws** (1,048,576 bytes, CRC32 `5B76F901`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result is 1,048,576 bytes.

* Standard: `shin-nihon-pro-wrestling-en-1.0.bps`; the result should be CRC32 2DA7AA33.
* Debug Edition: `shin-nihon-pro-wrestling-en-debug-1.0.bps`; the result should be CRC32 EF306E3A.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `5B76F901`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `shin-nihon-pro-wrestling-en-1.0.bps` (standard) and `shin-nihon-pro-wrestling-en-debug-1.0.bps` (Debug Edition) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/shin-nihon-pro-wrestling-v1.0).

**Known issues**

* It hasn't been played through by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Tomy, developed by TOSE.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
