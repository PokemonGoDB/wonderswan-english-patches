# Slither Link (WonderSwan) - AI English translation patch v1.0

**Slither Link** (スリザーリンク, "Surizaa Rinku") is a pencil-and-paper logic puzzle for the monochrome WonderSwan, published by Bandai in 2000 and made with Nikoli, the Japanese puzzle publisher (the title screen reads "©nikoli 2000 ©BANDAI 2000"; Tomcat System is credited for the programming). It is the Nikoli puzzle *Slitherlink*: you join the dots with lines to make one closed loop, and each number tells you how many of that square's four sides the loop uses. You play stages in six STEPs (easy STEP 1-3, normal STEP 4-6), there is a hint-number prompt at the start of a puzzle, and Free mode makes new puzzles for you once you have cleared the easy stages. The game is played with the console held upright. It was released only in Japan.

The game has no text strings at all: every word is a picture (tiles and maps) stored in the ROM, so this patch is a redraw. Every menu, the rules, controls and theory pages, the worked example, the stage and clear screens, the options and record boxes, the dialogs and the staff credits are drawn again in English, including the SLITHER LINK title logo, the CLEAR!! burst and the free-mode wallpaper. The puzzles and the rules are unchanged.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Everything the game shows:** the title logo, the main menu (Guide, Stage, Free, Options), the three rules and the list of rules, the controls pages (7 pages), the theory pages (5 pages), the worked example, the stage list, the stage intro with the level names, the hint prompts and dialogs (hint number, hint column, Continue / Give up, trial lines, Clear data?), the stage, easy-stage, step and free-mode clear screens, the options with the record boxes, the free-mode waiting screen and the 16 staff-credit pages.
* **All of it was redrawn, in the original's style:** the English letters are drawn as pictures in the same tiles and maps the Japanese used, so the screens look like the original. The title logo, the CLEAR!! burst, the "Making a puzzle!" screen, the banners (RULES, CONTROLS, THEORY, EXAMPLE) and the level names are hand-drawn lettering. Rules page 1 uses the original's own circled numbers (the three glyphs are cut from the original's picture tiles, so they are pixel-identical to the Japanese ones).
* **The puzzles, the rules and the saves are untouched.** The patched image is the same size as the original (512 KiB) and the save memory holds no text, so saves are interchangeable with the Japanese version.
* **Names and terms:** the game's own romanisation, "Slither Link" (the Nikoli puzzle is usually written Slitherlink). The main-menu item 遊び方 ("how to play") is **Guide**. The four levels are **Novice / Medium / Expert / Master** and the two kinds of stage are **easy** and **normal**, as on the stage list. Staff names are in western order (given name first) with plain Hepburn readings; company names follow the Latin letters the Japanese sources use (Tomcat System, Caramel Mama, Beat Maniac, Studio Stat, Nikoli, BANDAI).
* **My choices, in short:** the wording and art choices were put to me on a decision page with pictures, 12 items, and I approved all of them as built: Novice / Medium / Expert / Master (rather than Easy / Normal / Hard / Master, which would share words with the two kinds of stage); "Well done!" on clears and "Correct!" on the free-mode clear, as the original differs the same way; the hand-drawn title logo, wait screen and CLEAR!! burst (each shown in several versions; I chose the one that is built); Guide rather than How To; Continue / Give up for the puzzle dialog; "Trial lines: Confirm / Erase" for the trial-line dialog. The rules page was a second round: I asked for each numbered rule to start its own line and whether the original's circled numbers could be used; they could, and they are in. I also approved the notes on name order and readings, on the places where English capitals are smaller than the Japanese kana, and on layout departures (line pitch, margins, dialog positions).

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its pictures (uncompressed 2-bit tiles and maps, with no text table and no font), wrote the English, drew every letter, wrote the builder that places the redrawn art into the ROM's own tile blocks, and rebuilt the ROM. The game reads no text at run time (it only shows pictures), so there is no text engine to add.
* The final build (slk-1.19) passed a full automated run of 9 checks (7 pass, 2 not applicable because the game has no font engine to sweep and no endings to list, 0 failed): a static check of 115 changed entries (64,789 bytes differ from the original), an inventory of 83 screens, a runtime detector over 72 screens that found only frames, art, digits and Latin lines unchanged (8,558 identical ink cells, against 12,534 when the original is compared with itself, so it does see untouched Japanese), the attract loop (4 distinct screens on both ROMs), a measured alignment audit over 42 side-by-side sheets, and a soak of 15 saved states with 7 random seeds of 20,000 frames each (2,079,000 frames, 0 flags; a planted freeze was caught by the same soak). All 83 screens are in a ledger: 82 were unchanged from the previous passed build and the last change (rules page 1) was reviewed for English and alignment.
* Independent reviewers read the screens against the original in nine full rounds. Every finding was fixed (for example the stage-intro level names, the clear-screen layout, the credit pages' line spacing and the hint-digit style) and the build was rebuilt each time; a short final review of the last art found no fault. Several earlier builds were also rebuilt in a clean checkout by a reviewer and matched byte for byte; the final slk-1.19 was rebuilt a second time with the project's build script and is byte-identical to the test ROM I approved for the rules page.
* It was checked that applying the patch to the original gives exactly the ROM that was tested (SHA-256 `1305e00c...2108`, CRC32 `EE3020DB`).
* The 12 decision items were answered by me on 2026-12-01 (items 1-8 and 10-12) and 2026-12-02 (item 9, the circled numbers).

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** The game was checked with scripted routes in an emulator, not on real hardware or a flash cartridge. Real key presses were used to draw lines and crosses in a puzzle, but nobody has solved a puzzle by hand to the end on this build.
* The clear screens (stage, easy-stage, step and free-mode) were reached with a test-only poke that writes the solution into the game's memory, not by solving the puzzle. The credits were reached the same way (a poke that marks the last stage done).
* A puzzle that Free mode generated was not played; free mode was reached with a test-only poke.
* A real record write to the save memory was not seen: the records screen and the stage intro with saved levels were checked with test-written save bytes, not with a record from played games. The clear count and the 9:59:59 time were seen in the records box, but not on a CLEAR screen.
* Not checked: real WonderSwan hardware and flash cartridges.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself (the text is picture art, read from the screens and tiles).
* Names and terms: the game's own screens and the project's notes. Staff names were read from the credit pictures; the Nikoli staff member 安福良直 is checked in English sources (Kyoto University, Wikipedia "Maki Kaji") as Yoshinao Anpuku, and the other names use the usual readings. Several given names have another possible reading (for example 良一, 真理, 正登), so a credit may be spelled differently from the person's own spelling. I searched for another English translation of the WonderSwan game on 2026-11-28 (web searches, cdromance, retrogametalk, gametranslate.us, GitHub, romhacking.net, the claims board): none found (the only English Slitherlink patch is for the unrelated Nintendo DS *Puzzle Series Vol. 5: Slither Link*). If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: the SLITHER LINK logo is redrawn; PUSH START and the copyright lines were already Latin letters

   ![Title screen: the SLITHER LINK logo is redrawn; PUSH START and the copyright lines were already Latin letters](images/01-title-screen.png)

2. Main menu: Guide, Stage, Free (greyed out at first), Options

   ![Main menu: Guide, Stage, Free (greyed out at first), Options](images/02-main-menu.png)

3. Rules page 1: the three rules, each on its own line with the original's own circled numbers

   ![Rules page 1: the three rules, each on its own line with the original's own circled numbers](images/03-rules-page-1.png)

4. Controls page: the button that opens the give-up window

   ![Controls page: the button that opens the give-up window](images/04-controls.png)

5. Theory page: "A few theories", with the diagonal 3-3 figure

   ![Theory page: "A few theories", with the diagonal 3-3 figure](images/05-theory.png)

6. Stage list: easy STEP 1-3 and normal STEP 4-6

   ![Stage list: easy STEP 1-3 and normal STEP 4-6](images/06-stage-list.png)

7. Stage intro: STEP 1, STAGE 01

   ![Stage intro: STEP 1, STAGE 01](images/07-stage-intro.png)

8. A puzzle with the hint prompt: "Choose the hint number"

   ![A puzzle with the hint prompt: "Choose the hint number"](images/08-puzzle-hint.png)

9. Options: BGM, Clear Data, Records (stage number and level, free-mode clears, best time)

   ![Options: BGM, Clear Data, Records (stage number and level, free-mode clears, best time)](images/09-options.png)

10. Stage clear: "Well done!", the clear time and the level (MASTER), with the redrawn CLEAR!! burst

   ![Stage clear: "Well done!", the clear time and the level (MASTER), with the redrawn CLEAR!! burst](images/10-stage-clear.png)

11. Free mode while a puzzle is made: "Making a puzzle! Please wait." on the FREE MODE wallpaper

   ![Free mode while a puzzle is made: "Making a puzzle! Please wait." on the FREE MODE wallpaper](images/11-free-mode-wait.png)

12. Worked example: lines never cross, branch or come to a dead end, so these spots get an X

   ![Worked example: lines never cross, branch or come to a dead end, so these spots get an X](images/12-worked-example.png)

13. Staff credits, one page: Direction, Tomcat System

   ![Staff credits, one page: Direction, Tomcat System](images/13-credits.png)

14. Step clear: "Solved STEP 4. That means you can play STEP 5 now."

   ![Step clear: "Solved STEP 4. That means you can play STEP 5 now."](images/14-step-clear.png)

15. Staff credits, a four-name page: Puzzle Creation, Nikoli

   ![Staff credits, a four-name page: Puzzle Creation, Nikoli](images/15-credits-four-names.png)

16. Easy stages cleared: "You can now play Normal stages and Free mode."

   ![Easy stages cleared: "You can now play Normal stages and Free mode."](images/16-easy-clear.png)

17. Free-mode clear: "Correct!", the clear time and "Go to next puzzle? Yes / No"

   ![Free-mode clear: "Correct!", the clear time and "Go to next puzzle? Yes / No"](images/17-free-clear.png)

18. The puzzle dialog: Continue / Give up

   ![The puzzle dialog: Continue / Give up](images/18-continue-give-up.png)

19. Rules page 2: the list "Drawing basics" (No crossing lines, No branching lines, No two loops, No 2 lines around a 1)

   ![Rules page 2: the list "Drawing basics" (No crossing lines, No branching lines, No two loops, No 2 lines around a 1)](images/19-rules-list.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Slither Link (Japan).ws** (524,288 bytes, CRC32 `F00A0330`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result is 524,288 bytes, the same size as the original, and should have CRC32 `EE3020DB`:

* `slither-link-en-1.0.bps`; the result should be CRC32 EE3020DB.

It's a mono WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `F00A0330`); another revision is refused or gives a wrong result. One database lists a 1 MB "Slither Link (Japan)" file with another CRC32 (`352A570D`); I did not download or examine it, so that file is not supported.

**Download:** `slither-link-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/slither-link-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* I have not tried the patch on real hardware or a flash cartridge (the image is the same size as the original, so it should fit where the original does).
* In some places the English lettering is smaller than the Japanese (the options labels, the credit pages, the free-mode wallpaper word and the CLEAR!! letters); the credit pages use 8-9 px capitals against about 11 px kanji, at a tighter line pitch.
* Some staff names may be spelled differently from the person's own spelling: a given name can have several possible readings and the credits give none.
* A save state made on the Japanese ROM and loaded on the English build keeps some Japanese tiles until the game redraws them. A fresh start shows English.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
