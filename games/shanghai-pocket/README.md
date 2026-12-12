# Shanghai Pocket (WonderSwan) - AI English translation patch v1.0

**Shanghai Pocket** (上海ポケット) is a Mahjong-tile solitaire game for the original monochrome WonderSwan, published by Sunsoft in 1999. You remove pairs of free tiles from one of twelve layouts named after the zodiac animals. It has the plain Shanghai game with hints and take-backs, a 20-stage **Challenge** mode that ends in a Dan rank, the **Kong Kong** and **Gold Rush** modes (also for two players over the link cable), and a CONFIG screen. It was released only in Japan. The title screen and many in-game labels were already English; this patch translates the rest: the messages, the pause and confirm menus, the Challenge intro and rank table, and the pictures with Japanese lettering.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The game's messages:** the wait, retry, time-up, no-moves, link-error, CONTINUE / NEW GAME and save-data messages (19 strings).
* **The pause menu and its two confirm boxes** (`UNDO`, `HINT`, `RESTART`, `GIVE UP`).
* **Challenge mode:** the intro with the rank table (名人 and 初段 to 九段 become `Master` and `1st` to `9th Dan`), the stage-clear and result screens, and the large brush-lettered rank on the final screen.
* **Pictures redrawn in English** in the original style: the vertical titles on the mode-select panels (Challenge, Kong Kong, Gold Rush), the level screens, the "Choose a game" and layout prompts, and the zodiac plates on the layout screen.
* **The look:** English text uses the game's own 8x8 font and hand-lettered pictures, so the cartridge stays **512 KiB**.
* **Saves:** the save layout is unchanged, so saves are interchangeable with the Japanese version. Not tested on real hardware.

**Two patches**

* **English** (`shanghai-pocket-en-1.0.bps`): the game. Play this one.
* **Debug Edition** (`shanghai-pocket-en-debug-1.0.bps`): the English edition that starts in the developers' own scene selector (first the Swan OS pad/system/sound check screen, then START for a list of 22 entries: the game, Title, the mode and layout selectors, Shanghai, Challenge and its result screens, Kong Kong and Gold Rush, Config, a level and shape selector, the ending scenes and Game Over). The first entry plays the normal game. For testers, not for normal play.

**My choices** (the owner decisions I asked for before release)

* **Rank names:** `Master` and `1st Dan` to `9th Dan`, in capitals like the game's own lettering, rather than keeping `Meijin` and `1-dan` as romaji.
* **The Shanghai panel on the game-mode screen:** the brush kanji 上海 is kept, because it is the game's own logo (the same as on the title screen); the other three panels are redrawn in English.
* **COCK:** the original game already calls the rooster layout `COCK`, so it stays `COCK`.

**Changes from the original game**

* The English rank names are Dan ranks, so the rank table reads `Master <120` to `1st Dan 160+` with the unit (min) in the sentence above it.
* Kong Kong and Gold Rush deal their boards from the frame you press the button on. The redrawn pictures load about two frames slower than the original's, so the same button timing can deal a different board. It changes nothing else.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out the cartridge's text storage and print routine, decoded the 30 picture resources, translated the strings, and hand-drew the English picture lettering in the original style.
* The final build passed all 9 automated QA checks: static checks, a rendering sweep, a runtime Japanese detector (the control run on the original finds Japanese, the English build none), attract/idle and ending captures, a 619-screen inventory with enlarged side-by-side alignment review, and a soak test with no freezes.
* A separate mechanics audit (no string is compared or measured by the game's logic) and an independent read of the English against the Japanese (its findings were fixed or answered before release) left no open fault.
* Link play was checked on two bridged emulators, English with English and English with Japanese: the handshake, Kong Kong and Gold Rush matches with their win, lose, ranking and retry screens, and the link-error screen.
* Every decision item above was answered by hand, with screenshots.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was tested via scripted routes, saved states and bridged emulators, not played by hand, on a real cable or on a flash cartridge.
* **No real played clear.** Stage Clear, the Kong Kong and Gold Rush wins, the Challenge clear and final rank, the ending and CONTINUE / NEW GAME were reached by setting game memory on both the Japanese and the English ROM. The screens are the game's own and drawn by the same code, but the route was not a normal game.
* **Link play:** the linked win and lose boxes, rankings and retry prompts were reached by emptying two tiles on both consoles' boards (or by writing the result words), so the game's own result code decided, but nobody played the pairs out. Board death and the clock were not played out either.
* The "DONE" stamp the game has a picture for is never drawn by any code path I could find. Six pictures nothing references are unused and are left as they are; two of them still hold Japanese (a zodiac kanji strip and an old katakana pause dialog), as does one orphaned save-notice string, none of which any code path draws.

**Changelog**

* **v1.0**: first public release (English and Debug Edition).

**Sources consulted**

* Japanese text: the ROM itself. Mahjong tile and rank terms: standard English usage. I searched for another English translation on 2026-12-11 (web search and the project's fan-translation list) and found none.

**Images** (original on the left, English on the right)

1. Title screen (already English in the original, so both sides match)

   ![Title screen (already English in the original, so both sides match)](images/01-title.png)

2. Game mode panels, `Choose a game`, with the redrawn Challenge, Kong Kong and Gold Rush titles

   ![Game mode panels, `Choose a game`, with the redrawn Challenge, Kong Kong and Gold Rush titles](images/02-game-mode-menu.png)

3. Layout choice with a zodiac plate (`DRAGON`)

   ![Layout choice with a zodiac plate (`DRAGON`)](images/03-choose-a-layout.png)

4. Pause menu

   ![Pause menu](images/04-pause-menu.png)

5. Restart confirm box

   ![Restart confirm box](images/05-restart-confirm.png)

6. Give up confirm box

   ![Give up confirm box](images/06-give-up-confirm.png)

7. Time's Up box

   ![Time's Up box](images/07-time-up.png)

8. No Moves box

   ![No Moves box](images/08-no-moves.png)

9. Resume / Start Over

   ![Resume / Start Over](images/09-resume-or-start-over.png)

10. Challenge intro with the Dan rank table

   ![Challenge intro with the Dan rank table](images/10-challenge-rank-table.png)

11. Challenge stage-clear results

   ![Challenge stage-clear results](images/11-challenge-stage-clear.png)

12. Challenge ranking, `MASTER`

   ![Challenge ranking, `MASTER`](images/12-challenge-master-rank.png)

13. Kong Kong, `Try once more?`

   ![Kong Kong, `Try once more?`](images/13-kong-kong-try-once-more.png)

14. Gold Rush, round won

   ![Gold Rush, round won](images/14-gold-rush-round-won.png)

15. Debug Edition: the pad, system and sound check screen

   ![Debug Edition: the pad, system and sound check screen](images/15-debug-pad-system-sound-check.png)

16. Debug Edition: the scene selector

   ![Debug Edition: the scene selector](images/16-debug-scene-selector.png)

17. Debug Edition: the level and shape selector (`LEVEL` / `SHAPE` against レベル / カタチ)

   ![Debug Edition: the level and shape selector (`LEVEL` / `SHAPE` against レベル / カタチ)](images/17-debug-level-selector.png)


**Debug Edition**

Boot the Debug Edition as usual: the legal screen and logos run, then the developers' pad / system / sound check screen appears where the title would. Press START for the scene selector (cursor on entry 9). UP/DOWN moves, A runs an entry; the first entry plays the normal game. All 22 entries were run on the emulator with no Japanese on screen; they were opened, not played to their ends. Entry 17 does nothing (the developers left it empty), the staff entry has an empty list, and `OS.Return->BOM` halts with the system's reset message. Everything on the selector's own screens is the developers' English.

**How to patch**

You must provide your own copy of the original Japanese game, **Shanghai Pocket (Japan).ws** (524,288 bytes, CRC32 `1C489351`). Apply the patch in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/) or with any BPS patcher.

* **English:** `shanghai-pocket-en-1.0.bps`, result CRC32 `37764FBF`
* **Debug Edition:** `shanghai-pocket-en-debug-1.0.bps`, result CRC32 `6C1564AC`

Both results are 524,288 bytes. It's a monochrome WonderSwan game, so keep the `.ws` extension. Another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** the two patch files (English and Debug Edition) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/shanghai-pocket-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see above). If you find leftover Japanese or anything broken, please tell me where it happened.
* The English lettering on the Challenge rank screens (`MASTER`, `1st DAN` to `9th DAN`) and the rank table is a little smaller than the original's brush kanji (the table's capitals are 10 px against the kanji's 11 px, the `MASTER` lettering about 8 px shorter); the space around it did not allow more.
* The two consoles of a link game both show the 1P view; the Japanese original does the same. Choosing Yes at the retry prompt after a linked game can desync the consoles, also as in the original.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Sunsoft.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
