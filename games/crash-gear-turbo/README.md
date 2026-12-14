# Gekitou! Crash Gear Turbo - Gear Champion League (WonderSwan Color) - AI English translation patch v1.2

**Gekitou! Crash Gear Turbo - Gear Champion League** (激闘!クラッシュギアTURBO ギアチャンピオンリーグ) is a WonderSwan Color game from Wiz, licensed by Bandai, released in August 2002 only in Japan. It is based on the anime Gekitou! Crush Gear Turbo (2001-03), in which kids build and race customised fighting gears. You run a gear team through a monthly cycle: you check the schedule, train, customise your gear, buy parts, and enter tournaments (G3, G2, G1 and the World Cup), with story scenes between the matches. The battles are shown with live commentary, and you call special moves from a command strip. There are also link battles, extra and dream battles, and a trophy room. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The story:** every scene, the tutorial, and the talk before and after each tournament match. Dialogue is written "Name: text".
* **Menus and lists:** the monthly hub, the schedule and calendar, training, customise, the Parts Shop (buy, sell and tune), options, save and link messages, gear naming, the trophy room and the strategy hint cards.
* **Battles:** the commentary, result messages, the command strip and all 180 special-move names.
* **Pictures with text:** the title logo, the picture buttons, the header tabs and the staff credits. They are redrawn in the original style.
* **Names:** characters, gears, teams, stadiums, parts and moves have English names (see "Sources consulted"). Name records hold at most 15 characters, so some names are short forms.
* **Lettering:** the English uses a variable-width 8x8 font, with capitals the same height as the kana.

**My choices, in short** (I answered all 41 decision items on 2026-12-09, almost all as recommended; the full list is in the project's DECISIONS file)

* **Crush Gear, not Crash Gear:** the cartridge's ROM name says "Crash", but every English source for the anime, including its English release, writes "Crush Gear". The title logo and all the text read Crush Gear. The post title keeps "Crash" only so you can match it to the ROM's file name.
* **Special-move names, 12 letters at most:** the battle command strip holds 14 cells, and it can only draw letters and digits. About 100 of the 180 names were reworded to fit (for example ドラミングフリーズ is "Drum Freeze"). I kept the meaning and the feel over a literal match.
* **The katakana name-entry page stays Japanese (item 41):** gear naming has JP / EN page buttons and an End button. The English page works as normal. The second letter page is still katakana, so a player can still type a Japanese name. It is the only Japanese a player can reach on purpose, and it only shows if you open it. The alternative was English letters on both pages with no katakana.
* **Wording:** Carlos's "JESUS!" is now "Jeez!", other religious and strong exclamations are softened (Jiro's "くそ…" is "Dang…"), and Wang Hu speaks short, simple English without a pidgin "me".
* **Smaller items:** victory and loss banners are VICTORY! / WIN! / LOSE!, the shop and command labels are DASH / SPIN / CRUSH and HIT A, and the trophy room uses Entries and Wins. The developers' placeholder names are translated too ("Dummy", "Random 1" to "Random 5").
* **The debug menu:** shipped as a second, separate patch (see "How to patch"). It adds a title-menu button rather than replacing an existing one.

**Changes from the original game**

* **Two commentary bugs fixed:** in the original, one line after a weak hit names the attacker's gear twice, and one line at the start of a battle names the opponent twice. They now say "But [attacker's gear]'s attack isn't doing much damage! Tough one, [defender's gear]!" and "Now, how will [opponent] take the battle to [player]!?". These are the only wording fixes that change what the game says.
* **Softened language:** the religious and strong exclamations noted above.
* **Shortened commentary:** five commentary lines are shorter than the Japanese, so that long names do not run into the battle display.
* **The compare arrow on the Customize screen** no longer covers the last letter of "D-Attack".
* **Redrawn pictures:** the title logo (with "FIGHT!" for the 激闘! tag), the copyright line under the title menu (romanised), the tutorial's Schedule picture, a Parts Shop picture that only the debug menu shows, and the large lower-case "g" used by the battle strip, which was a filled blob.
* **Debug Edition only:** a fourth title-menu button, DEBUG, opens the developers' unused debug menu. Prologue, New Game and Load work as in the standard patch. The eight modes are event check (plays any story scene), still pictures, character portraits, icons, battle gear, model gear, sound check and special moves. Back up your save before using it.
* Open **DEBUG → Special Moves**. Left and Right step by one. Up and Down step by 16. Press **A** to preview and wait for the number to return. Press **Start** at the selector to go back. The numbers are hexadecimal, from 0001 to 00B4. Entries 0073 and 0074 are empty in the original and return without an animation.
* **Saves:** the save layout is unchanged. A gear name saved by the Japanese game stays as Japanese letters.
* **No credit was added in the game.** The staff credits are translated; nothing about this patch was added to them.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text, translated everything, wrote the English text renderer and the variable-width font, redrew the pictures, and rebuilt the ROM for both editions. A fresh rebuild from the translation files is byte-identical to the released ROM.
* Both editions passed all 12 groups of the automated checks:
  * the rendering sweep: 1,435 of 1,435 distinct dialogue messages (from 3,898 operations in 255 scripts) drawn on screen, none flagged, none stalled; the same sweep on the original found kana in 1,441 of 1,442;
  * a Japanese-text detector that logs every tile drawn while the game runs: 37 saved states with 2 seeds each, 446,500 frames, 0 runs showing kana. The same detector on the original fired (140 kana codes), so it does catch Japanese;
  * a soak test of 2,160,000 frames (12 saved states with 2 seeds, 90,000 frames each), 0 flags;
  * the ending and the 19 credits pages: 0 kana or Japanese picture tiles on the English side, against 989 kana and 599 Japanese picture tiles on the original;
  * 121 late-game screens and 735 further screens, none missing or black, and 384 original-and-English screen pairs audited for alignment, with the 125 regions the audit flagged all reviewed.
* Screens that normal play rarely reaches (tournaments, the ending, the unlocked options, link play between two emulators) were brought up by setting flags, money, the month or the match result in the emulator, and checked on screen beside the original. A start from power-on with no save was played to the first monthly menu.

**What was not seen on screen** (please report anything odd)

* **A game over:** none appeared after losing a World Cup or a G1 match, and the data holds no game-over picture or text.
* **Real play of the late game:** the late screens were reached with memory edits and forced match results, not by playing through. Link play was tried only between two emulators.
* **Forced onto the screen only:** the secret opponent's pre-match taunt, one placeholder hint card (it reads only "?") and a few header-tab pictures the game code never loads. That the secret opponent's visit stays off after the win is known from the code only.
* Sound and timing, and real hardware. Whether a scene played from the debug menu can change saved progress was not tested.

**Changelog**

* **v1.2** (2026-12-14) — **Debug Edition** — Fixed the freeze when pressing A in Special Moves. All 180 selections now return to the selector. **Both editions** — Fixed a separate crash during Luchao Yinqi (move 66, displayed as 0042). The English translation had redirected its graphics pointer to the wrong address. Codex made these fixes. Tested all 180 selections in sequence in Beetle, entered and exited all eight debug modes and reloaded a save. Move 66 also ran in ares and in a Standard tournament battle in Beetle with the move choice forced for testing. No physical console or full playthrough was tested for this update.
* **v1.1** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.0. Testing covered startup only, without a physical console.
* **v1.0**: first public release, in two editions (Standard and Debug Edition).

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* Names and terms: English Wikipedia's Crush Gear Turbo article and episode list, and the Anime News Network credits of the English dub (Magna Pacific / Beyond Home Entertainment). Where the dub credits spell a name differently, the dub spelling is used (Taro, Jiro, Saburo, Shiro).
* No English release or earlier English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen with the redrawn English logo

   ![Title screen with the redrawn English logo](images/01-title-screen.png)

2. A story scene: dialogue as "Name: text"

   ![A story scene: dialogue as "Name: text"](images/02-story-scene.png)

3. The schedule for January

   ![The schedule for January](images/03-schedule.png)

4. The Parts Shop, with Gifa's lines

   ![The Parts Shop, with Gifa's lines](images/04-parts-shop.png)

5. A battle with the commentary line "The battery's nearly dead!"

   ![A battle with the commentary line "The battery's nearly dead!"](images/05-battle-commentary.png)

6. A special move name in the battle strip ("Drum Freeze")

   ![A special move name in the battle strip ("Drum Freeze")](images/06-special-move.png)

7. A Strategy Hints card

   ![A Strategy Hints card](images/07-strategy-hints.png)

8. The Customize screen with the part stats: Normal Chassis, Durability 250, and the six part slots.

   ![The Customize screen with the part stats: Normal Chassis, Durability 250, and the six part slots.](images/08-customize-part-stats.png)

9. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/09-monochrome-startup.png)

10. Luchao Yinqi in a tournament battle (move selected using test inputs)

   ![Luchao Yinqi in a tournament battle (move selected using test inputs)](images/10-luchao-yinqi.png)

**How to patch**

Apply a BPS file to your Japanese ROM in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. Japanese ROM **Gekitou! Crash Gear Turbo - Gear Champion League (Japan).wsc** (CRC32 `8A8B827C`), 4,194,304 bytes. Check your ROM's CRC32 first, then use the file for the edition you want:

* Standard: `crash-gear-turbo-en-1.2.bps`
* Debug Edition: `crash-gear-turbo-en-special-1.2.bps`

The result of the Standard patch should be CRC32 07F3AC34, and the result of the Debug Edition patch should be CRC32 5D9C2EB3. Each result is 4,194,304 bytes. The Standard edition is the one most people want. The Debug Edition is the same game plus the DEBUG button on the title menu; it is a developer tool, so back up your save first.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patches only fit the dump named above; another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `crash-gear-turbo-en-1.2.bps` (Standard) and `crash-gear-turbo-en-special-1.2.bps` (Debug Edition) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/crash-gear-turbo-v1.2) (under Assets).

**Known issues**

* The second gear-naming letter page is still katakana (my decision 41).
* **Link play** — Choosing Battle almost simultaneously on both systems left one emulator on the VS screen during testing. Try confirming on one system first and waiting briefly before confirming on the other. This timing issue remains unverified on hardware.
* A gear name saved by the Japanese game shows in Japanese letters.
* A game over was never seen (see above).
* It was not tested on real hardware.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Wiz, licensed by Bandai, based on the anime by Sunrise and Nagoya TV.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
