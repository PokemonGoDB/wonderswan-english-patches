# Taikyoku Igo: Heisei Kiin (WonderSwan) - AI English translation patch v1.0

**Taikyoku Igo: Heisei Kiin** (対局囲碁 平成棋院, "Match Go: Heisei Kiin") is a Go game for the monochrome WonderSwan from 1999. The title screen reads "(C) KenChen / SUCCESS MGI-Ver2, LICENSED BY BANDAI", and the thinking engine is credited to Dr. Ken Chen. You play Go against the computer on a 9x9 or 13x13 board, with a choice of colour, four levels, komi and handicap, and you can ask for a hint, an estimate of the territory, or take a move back. The game also has a 2-player mode over the link cable and a Go course (BASICS) of an introduction and eight chapters that teaches the rules page by page, with diagrams. It was released only in Japan. This patch translates the whole game and redraws every picture that carries lettering.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The whole Go course:** the introduction (7 pages) and the eight chapters (103 pages), retyped in English by a new variable-width text renderer that I wrote for the cartridge. The English has the same 103 chapter pages as the Japanese, but the page breaks fall in different places: chapters 1, 2 and 6 have the same page counts, chapter 3 has one more page, chapters 5 and 7 two more, chapter 4 one fewer and chapter 8 four fewer.
* **Every text picture redrawn in English** in the style of the Japanese ones: the title logo, the mode menus, the settings rows and their values, the board panels, the turn and result messages, the function menu and its dialogs, the chapter list and headings, the end-of-game banners and the `LINK ERROR` screen. Go terms are the standard English ones (atari, ko, liberty, territory, seki, the opening, the middle game, the endgame).
* **Fonts:** the lesson text is a 12 pixel face (the original kana and kanji are 14 pixels) so that the English fits the 200 pixel box; labels are 10 to 14 pixels depending on the space. In some places the English is plainer than the Japanese because the pictures are fixed in size.
* **Saves:** saves are interchangeable with the Japanese version (no save byte is changed).
* **Link play:** I tested it with two bridged emulators: English with English, English with Japanese and Japanese with English all played a game (no bytes dropped), and the `LINK ERROR / PLEASE RESTART THE CONSOLE` screens appear when the cable is cut. Only the console that sends shows the error; the receiving one waits and shows nothing new.
* **Boot fix:** the original ROM counts on the console's boot ROM to turn the V-blank timer on. Emulators that start without a boot ROM stay on a white screen, with the Japanese ROM too. The patch includes a 6-byte change at file offset 009F that does this itself. It cannot change anything on a console that has already done it. Real hardware is untested.
* **File size:** unchanged, 512 KB (524,288 bytes).

**My choices, in short** (the 8 decision items were all answered by me on 2026-12-02; every recommendation was approved, and two of them changed after I looked at the pictures)

* The function menu says UNDO and ESTIMATE, not the Japanese words (matta, jiai bunseki).
* The prisoners counter (揚浜) is `PRIS.`; `CAPT.` is 2 pixels too wide in two places and `AGEHAMA` does not fit.
* After HINT the message says `THINKING` and after ESTIMATE it says `COUNTING` (my pick: both full words, in smaller narrow letters).
* The score label is `PT`. I found it too big next to its number on the big margin line, so it is now drawn at the height of the digits (12 pixels; the original's 目差 is taller than its digits).
* The redrawn art keeps the original's size: the title logo is a condensed serif face where the original has brush lettering (a brush-lettering logo was offered on the decision page and not chosen).
* The chapter titles are `BOARD AND STONES`, `AIM OF GO`, `CAPTURING STONES`, `BEWARE ATARI`, `ILLEGAL MOVES`, `ABOUT KO`, `LIFE AND DEATH` and `LET'S PLAY` in the list, with shorter forms in the page headings. The course is `BASICS` in the menu and `BASIC COURSE` in the page headings.
* In chapter 7 the Japanese calls the living space of a group a "room" (部屋); I kept "rooms" and did not change it to the usual term "eyes". The soldier metaphor of the Japanese (stones as soldiers, taken prisoner) is kept throughout, and the pun on こう / コウ in chapter 6 is not reproduced.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, wrote the English, redrew about 125 text pictures in nine picture packs, wrote the variable-width renderer, and rebuilt the ROM.
* The final build (tig17) passed the automated run of 9 checks (1 more is not applicable: the game has no ending or staff roll):
  * a static check that the rebuilt text fits (every line within 208 pixels, 3 lines per chapter page and 6 per introduction page, the free ROM used is unused by the game);
  * a control sweep on the Japanese ROM, where the lesson text routines draw Japanese glyphs 4,914 times (introduction) and 3,666 times (chapters), and the same sweep on the English build over every lesson page: **0 and 0** Japanese glyph draws;
  * a seeded random walk from power-on (48 walks of 60 presses, 118 distinct screens, put on sheets);
  * the idle attract loop over 36,000 frames: 2 distinct screens in a cycle of 480 frames, the same on the English build and the original;
  * an inventory of 176 screens, each shown beside the original, and a measured alignment audit (1,298 regions, 358 flagged rows, read and triaged in the reviews);
  * a soak of 11 saved states with 21 random seeds each, **3,187,800 frames** of random presses: 0 flags (one state, the function menu, ends on the game-over screen under random presses and is reported as insensitive; it stalls the same way on the original).
* Every one of the 176 screens has a separate verdict for its English and for its alignment, written after looking at the pixels. The tig17 build differs from the previous one (tig16) in two pictures only, the HINT / ESTIMATE messages and the PT label, and the 15 screens that changed were looked at again.
* A final independent review of the previous build (tig16) read the whole release against the checklist and found no problem in the build; its one fault, a claim in my release notes about the title blink that the log did not support, was fixed in the notes.
* The main loop was also played on an earlier build: games played to the end (passes, a win on 9x9 and on 13x13, QUIT), hint, estimate, undo and a 9-stone handicap.
* The 8 decision items were answered by me on 2026-12-02.

**What was not seen on screen** (please report anything odd)

* **Real hardware:** nothing was tried on a WonderSwan or a flash cartridge; the boot fix is argued from emulator behaviour. **Nobody has played the game by hand from start to finish**; it was checked with scripted routes and saved states in an emulator.
* Link play with a partner on real consoles was not seen; the link screens were captured on an earlier build (tig15). The final build differs from it by one plate heading and the two pictures above, which do not appear on the link screens.
* Not seen on screen: `PLEASE WAIT` on the link screen (it never appeared), `THAT'S KO` (shown only by a forced test ROM on an earlier build; no ko arose in play), `ILLEGAL` and `RESIGN AT` (the game never draws them; checked on the picture sheets only). A drawn game cannot be reached (the game has no draw banner), 19x19 is not offered, and the game has no 2-player mode on one console.
* Not run: the held-A check and the A-skip timing of the lesson text. The lesson text types at the original's pace on most pages (below twice the original's variation on all but five pages, worst 2.67 times on chapter 3 page 6); six picture groups appear 38 to 138 frames earlier than in the original, on pages whose page break differs.
* No hidden developer menu was found, but the search was not exhaustive: two seeded random crawls (80 and 33 distinct screens, all ordinary menus, settings, lesson pages and boards), and key combinations held at power-on and at the title (A+B, B+START, Y1+Y3, X1+A, Y1+B, X3+START) changed nothing.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Go terms: the Japanese Rules of Go (1989, Nihon Ki-in and Kansai Ki-in), English text; the Nihon Ki-in "How to play" pages in English; the Wikipedia article on the Go opening; and the British Go Association's comparison of rules. Sensei's Library refused the fetcher (HTTP 403), so I could not quote it.
* I searched for another English translation of this game on 2026-11-28 (the claims board and four web searches under the English and Japanese titles, including the usual ROM and translation sites): **none found.** If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: the logo redrawn in English ("TAIKYOKU IGO / HEISEI KIIN"); "PRESS START BUTTON" and the copyright lines were already English

   ![Title screen: the logo redrawn in English ("TAIKYOKU IGO / HEISEI KIIN"); "PRESS START BUTTON" and the copyright lines were already English](images/01-title.png)

2. The mode menu: MATCH GAME and BASICS (the Go course)

   ![The mode menu: MATCH GAME and BASICS (the Go course)](images/02-mode-menu.png)

3. GAME SETTINGS: BLACK, LEVEL, BOARD, HANDICAP, with DONE and BACK

   ![GAME SETTINGS: BLACK, LEVEL, BOARD, HANDICAP, with DONE and BACK](images/03-settings.png)

4. A 9x9 board with the message "CAN'T PLAY HERE" and the two side panels (PRIS. is the prisoners counter)

   ![A 9x9 board with the message "CAN'T PLAY HERE" and the two side panels (PRIS. is the prisoners counter)](images/04-board.png)

5. The function menu: UNDO, PASS, HINT, ESTIMATE, SETTINGS, SAVE+QUIT, QUIT, TITLE

   ![The function menu: UNDO, PASS, HINT, ESTIMATE, SETTINGS, SAVE+QUIT, QUIT, TITLE](images/05-function-menu.png)

6. The "I PASS" message

   ![The "I PASS" message](images/06-pass-message.png)

7. The result of ESTIMATE: territory shaded, margin 5.5PT

   ![The result of ESTIMATE: territory shaded, margin 5.5PT](images/07-estimate.png)

8. A page of the Go course: "BASIC COURSE", chapter 5 "ILLEGAL MOVES", with its diagram

   ![A page of the Go course: "BASIC COURSE", chapter 5 "ILLEGAL MOVES", with its diagram](images/08-lesson-page.png)

9. "SAVE AND QUIT?" with YES and NO

   !["SAVE AND QUIT?" with YES and NO](images/09-save-prompt.png)

10. The end of a game: "1P LOSES" and the final margin 79.5PT

   ![The end of a game: "1P LOSES" and the final margin 79.5PT](images/10-end-banner.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Taikyoku Igo - Heisei Kiin (Japan, WonderSwan).ws** (524,288 bytes, CRC32 `9597F37F`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `taikyoku-igo-heisei-kiin-en-1.0.bps`; the result is 524,288 bytes and should be CRC32 24A4E1A6.

It's a mono WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `9597F37F`); another revision is refused or gives a wrong result. I could not test it on real hardware or flash cartridges.

**Download:** `taikyoku-igo-heisei-kiin-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/taikyoku-igo-heisei-kiin-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Real hardware is untested, including the 6-byte boot fix.
* The title logo is a condensed serif face; the original has brush lettering.
* The lesson text is a 12 pixel face against the original's 14 pixels, and the page breaks differ from the Japanese (see above).
* The `PT` label on the big margin line is smaller than the original's 目差, on purpose.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
