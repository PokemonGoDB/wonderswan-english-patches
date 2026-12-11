# Shougi Touryuumon (WonderSwan) - AI English translation patch v1.0

**Shougi Touryuumon** (将棋登龍門, "Shogi Dragon Gate") is a shogi (Japanese chess) game for the original monochrome WonderSwan, published by Sammy in 1999. It plays full shogi against the computer with levels, handicaps, take-backs, save slots and link play, has a Hasami Shogi mini-game, a tournament mode, and an **Opening Study** mode that teaches 18 standard openings with move-by-move commentary. It was released only in Japan. This patch translates the whole game and redraws the pictures that carry lettering.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the game's text:** the 91 pages of lesson commentary (19 messages), the 18 opening explanation pages and their headings, menus and sub-menus, game and result dialogs (resign, draw, time out, repetition, promotion), the tournament screens, the endings and the staff credits (names romanised).
* **Pictures redrawn in English** in the original style: the `SHOGI TORYUMON` title logo (hand-drawn brush lettering), menu scrolls and buttons, the opening names, the `Tournament` card and `Won` stamp, and the staff-roll pictures.
* **Moves** are written as in the lesson comments: Black and White for the two sides, `+R` / `+B` for promoted rook and bishop, `*` for a drop, `+` for promotion, `=` for declined promotion.
* **The look:** English text uses a custom proportional font (16 px main-menu lettering, 14 px lesson text) drawn by a variable-width renderer, so the cartridge stays **512 KiB**.
* **Saves:** the original save layout is unchanged, so saves are interchangeable with the Japanese version. Not tested on real hardware.

**Three patches**

* **English** (`shougi-touryuumon-en-1.0.bps`): the pieces are shown as letters `K R B G S N L P` (a small `+` for promoted), matching the move comments. Play this one if you don't read kanji.
* **Kanji Pieces** (`shougi-touryuumon-en-kanji-1.0.bps`): the same translation, but the playing pieces keep the original kanji. Everything else is English.
* **Debug Edition** (`shougi-touryuumon-en-debug-1.0.bps`): the English edition that starts in the developers' own task selector (first the Swan OS pad/system/sound check, then START for a list of 21 tasks: the game, Shogi, Hasami Shogi, Logo, Title, Menu, Opening Study, Tournament, the resign screen, the staff credits and a memory viewer). The first entry plays the normal game. For testers, not for normal play.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out the cartridge's text storage, pointer tables and tile fonts, built a variable-width renderer and relocator, translated the lessons and menus, and hand-drew the English picture resources.
* The final build passed all 11 automated QA checks on both the letter and the Kanji Pieces editions: coverage (49 items, 0 untranslated), a rendering sweep (91 commentary pages and 18 explanation pages pixel-verified), a runtime Japanese detector (63,103 samples, 0 Japanese tiles; the control run on the original finds 1,461), attract/idle and endings captures, a 1,852-screen inventory on both ROMs with enlarged side-by-side alignment review, a soak (34 states x 2 seeds x 31,000 frames, 0 freezes), the repetition dialog, and 13 two-console link cases on bridged emulators (0 Japanese, 0 faults).
* A separate mechanics audit (move counter, clock, board, hands and the four save slots read the same on both ROMs) and an independent read of the English against the Japanese found no faults.
* Every decision item (piece style, move notation, castle names, openings with no standard English name, the title logo, staff-name readings, the Debug Edition, the menu hint) was answered by hand, with screenshots.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was tested via scripted routes, saved states and bridged emulators, not played by hand, on a real cable or on a flash cartridge.
* A real cable link game (link play was checked with two bridged emulators, English with English and English with Japanese) and the staff roll's music sync. The repetition dialog was reached by setting up the move history in memory, and every Kanji Pieces screen that differs from the letter edition was viewed.
* Staff kanji 正, 穂, 忠, 己/巳 are too small to confirm; the readings come from the project's term list.

**Changelog**

* **v1.0**: first public release (English, Kanji Pieces and Debug Edition).

**Sources consulted**

* Japanese text: the ROM itself. Shogi and opening terms: standard English shogi usage (move notation and opening names as used by the English shogi community). I searched for another English translation on 2026-12-09 (web search, the AI-translation patch catalog and the project's fan-translation list) and found none.

**Images** (original on the left, English on the right)

1. Title screen with the redrawn logo

   ![Title screen with the redrawn logo](images/01-title.png)

2. Main menu

   ![Main menu](images/02-main-menu.png)

3. Opening Study menu

   ![Opening Study menu](images/03-study-menu.png)

4. Lesson commentary

   ![Lesson commentary](images/04-lesson-comment.png)

5. Opening explanation page

   ![Opening explanation page](images/05-opening-explanation.png)

6. Opening page (the study screens)

   ![Opening page (the study screens)](images/06-opening-page.png)

7. Game setup

   ![Game setup](images/07-game-setup.png)

8. Shogi board

   ![Shogi board](images/08-shogi-board.png)

9. Hasami Shogi board

   ![Hasami Shogi board](images/09-hasami-board.png)

10. Promotion pop-up

   ![Promotion pop-up](images/10-promotion.png)

11. Win dialog

   ![Win dialog](images/11-win.png)

12. Staff credits

   ![Staff credits](images/12-staff-credits.png)

13-15. Debug Edition: pad check, task selector, a game task

**How to patch**

You must provide your own copy of the original Japanese game, **Shougi Touryuumon (Japan).ws**. It exists as two dumps of the same game; apply the patch that matches yours, in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/) or with any BPS patcher.

* 512 KiB dump (524,288 bytes, CRC32 `FFF1C0D6`): `shougi-touryuumon-en-1.0.bps` (English), `shougi-touryuumon-en-kanji-1.0.bps` (Kanji Pieces), `shougi-touryuumon-en-debug-1.0.bps` (Debug Edition).
* 1 MiB dump (1,048,576 bytes, CRC32 `3AD194EB`, the current No-Intro dump): the same three with `1mb` in the name, `shougi-touryuumon-1mb-en-1.0.bps`, `shougi-touryuumon-1mb-en-kanji-1.0.bps`, `shougi-touryuumon-1mb-en-debug-1.0.bps`.

Both dumps give the same English ROM, 524,288 bytes:

* **English:** CRC32 `95AA1027`
* **Kanji Pieces:** CRC32 `3B1BF908`
* **Debug Edition:** CRC32 `A5670BD8`

It's a monochrome WonderSwan game, so keep the `.ws` extension. Another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** the six patch files (English, Kanji Pieces and Debug Edition, each for the 512 KiB and the 1 MiB dump) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/shougi-touryuumon-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see above). If you find leftover Japanese or anything broken, please tell me where it happened.
* The English staff roll runs about a third longer than the Japanese one, because the English credits need more width.
* The title logo lettering is smaller than the original's, and two long lesson headings (`Bishop Exchange Climbing Silver`, `Bishop Exchange Reclining Silver`) use a thinner letter face than the other 16.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Sammy.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
