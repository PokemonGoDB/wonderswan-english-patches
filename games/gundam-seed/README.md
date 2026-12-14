# Kidou Senshi Gundam SEED (WonderSwan Color) - AI English translation patch v1.1

**Mobile Suit Gundam SEED** (機動戦士ガンダムSEED, *Kidou Senshi Gundam SEED*) is a 2D lock-on shooter for the WonderSwan Color, published by Bandai in 2003. It is a tie-in to the TV anime *Mobile Suit Gundam SEED*: you fly Kira Yamato's Strike Gundam through eight stages, lining a cursor up on the enemy and pressing a button to lock on, and the story is told in typed dialogue boxes with character portraits. The game also has a bonus game mode. It was released only in Japan. This patch translates the whole story and the staff roll and redraws the title logo; the menus and the HUD were already in English in the original.

The three earlier Gundam games have their own pages: [Vol. 1: Side 7](../gundam-vol1-side7/README.md), [Vol. 2: Jaburo](../gundam-vol2-jaburo/README.md) and [Vol. 3: A Baoa Qu](../gundam-vol3-a-baoa-qu/README.md).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the story text:** 449 messages (narration with and without portraits, stage events and the staff roll), written in English and drawn with a proportional font by a new text renderer, about 35 characters per narration line where the Japanese fits 12.
* **Pictures redrawn in English:** the title logo (MOBILE SUIT / GUNDAM in the original's chrome style, version D, which I picked on 2026-12-02) and the copyright line under PRESS START (now SOTSU AGENCY, SUNRISE, MBS and BANDAI 2003). The eight stage cards are translated too: Heliopolis, Phase Shift Down, Awakening, Atmospheric Entry, Desert Tiger, Crimson Sea, Showdown and Land of Alaska.
* **Names and wording:** names follow the official English spellings (Kira Yamato, Athrun Zala, Strike, Aegis, Archangel, ZAFT). The Japanese 地球軍 is "Earth Forces", the term the English Wikipedia article for the series uses. I did not check an English dub script.
* **Staff roll:** names are given name first. Fourteen readings agree with the credits of our other released Bandai games (the three Kidou Senshi Gundam Vol. 1 to 3 games and others); seven names have no confirmed reading and use the most common reading of the kanji (Takamitsu Abe, Takeshi Aoki, Junichi Ito, Shinichi Kadokawa, Chihiro Omiya, Keiji Shimomura, Atsuhiko Suzaki). Aoki is the least sure.
* **Saves:** the save layout is unchanged. I expect a Japanese save to load in the English build, but I reasoned that from the save ranges and did not try it.
* **File size:** the patched ROM is **4 MiB, the same size as the original**, so it needs nothing special from a cartridge. I have not tried it on real hardware.

**My choices, in short** (I answered all 6 decision items on 2026-12-02: every recommendation approved, the logo in a second round)

* **Letters:** a slim 1 pixel English font with 11 pixel capitals and 8 pixel lowercase, as close to the weight of the Japanese as fits; descenders are 2 rows deep. The game's own digits and cursor arrow are kept.
* **Title logo:** the first versions were too plain, so I sent the logo back; version D has a bold MOBILE SUIT on a wider plate and an upright GUNDAM in light chrome in front of the original's S.
* **Stage titles:** only "Phase Shift Down" is an official episode title; the others are the Japanese card titles translated plainly. Desert Tiger is the series' English name for Waltfeld.
* **Lines:** Kira's これだけか！ is "That's all!?" and Yzak's 手こずらせて！ is "You've been a real pain!", rougher than the plainest reading because Yzak is aggressive.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text, wrote the English, added a variable-width text renderer in free space of the ROM, redrew the picture text and rebuilt the ROM.
* The final build passed the automated run of 12 checks:
  * all 449 messages run through the game's real reader and drawn in their real boxes: the narration keeps at least 23 pixels to spare and the portrait lines at least 25;
  * a runtime detector over saved states of the English build with no kana or kanji drawn (the same detector flags the kana on the original, so it can see them), and a soak of 2.34 million frames of random presses;
  * the screens changed by each build were looked at one by one, and a mechanics audit of the text engine (lookups, widths, saves) passed;
  * an independent review of all 449 lines against the Japanese found 11 problems, all fixed; one short final review of the build found nothing more.
* Stages 1 to 3 were played on the English build by script, stages 2 and 3 with HP and energy set by test-only memory pokes.
* The 6 decision items were answered by me on 2026-12-02.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware, and nobody has played it to the end by hand.
* Stages 2 and 3 were won only with test-only pokes; stages 4 to 8 were not played. The ending, the staff roll and its end, and the completion-save prompt were reached by a test-only poke of the game mode.
* Stock points earned by play, the BONUS GAME modes played through (the menus and the first battle were seen by poke) and some of its sub-menus (their tiles show no kana), the rotated pause view (SELECT) and the effect of the Y4 button were not seen.
* Link cable: no serial-port code was found in the game, so I think it has no link mode, but I did not test it.
* The clear-data prompts cannot be reached in play: the script that shows them is not called from anywhere, so I saw them only by poke. The save-erase prompt was seen by holding Y1 to Y4 at power-on.
* A Japanese save loaded in the English build was not tried.
* No hidden developer menu or special edition was found (the ROM text was searched; see the game page notes).

**Changelog**

* **v1.1** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.0. Testing covered startup only, without a physical console.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* Names and terms: the English Wikipedia articles for the series and its characters and the Gundam Wiki; the staff roll readings come from the credits of our other released games where the same people appear. I searched for another English translation of this game on 2026-11-28: none found. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: the logo redrawn in English (MOBILE SUIT GUNDAM) and the copyright line translated

   ![Title screen: the logo redrawn in English (MOBILE SUIT GUNDAM) and the copyright line translated](images/01-title.png)

2. The title menu: NEW GAME (the menu was already English)

   ![The title menu: NEW GAME (the menu was already English)](images/02-title-menu.png)

3. Opening narration: "Having driven off Le Creuset's team again, Kira"

   ![Opening narration: "Having driven off Le Creuset's team again, Kira"](images/03-narration.png)

4. Dialogue on the ship: "And this ship has no mobile suit but that one,"

   ![Dialogue on the ship: "And this ship has no mobile suit but that one,"](images/04-ship-dialogue.png)

5. A pilot's line in battle: "You'll pay for earlier!"

   ![A pilot's line in battle: "You'll pay for earlier!"](images/05-pilot-dialogue.png)

6. The lock-on tutorial: "Line up the cursor with the target and press the A button!"

   ![The lock-on tutorial: "Line up the cursor with the target and press the A button!"](images/06-lock-on-tutorial.png)

7. A stage 1 battle (the HUD was already English)

   ![A stage 1 battle (the HUD was already English)](images/07-battle.png)

8. The results screen: stage score, total score and stock points (already English)

   ![The results screen: stage score, total score and stock points (already English)](images/08-results.png)

9. The results menu: Q.S. Customize, Save, Next Stage (already English)

   ![The results menu: Q.S. Customize, Save, Next Stage (already English)](images/09-results-menu.png)

10. Stage 2 dialogue: "Fire the Lohengrin!"

   ![Stage 2 dialogue: "Fire the Lohengrin!"](images/10-stage2-dialogue.png)

11. The pause screen

   ![The pause screen](images/11-pause.png)

12. The EXTRA GAME screen (already English)

   ![The EXTRA GAME screen (already English)](images/12-bonus-game.png)

13. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/13-monochrome-startup.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Kidou Senshi Gundam Seed (Japan).wsc** (4,194,304 bytes, CRC32 `BCE15137`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `gundam-seed-en-1.1.bps`; the result is 4,194,304 bytes and should be CRC32 53E2A397.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `BCE15137`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `gundam-seed-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/gundam-seed-v1.1).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* The 11 pixel English capitals are about as tall as the Japanese characters, but the lowercase letters are 3 to 5 pixels shorter than the kana, and the 2-row descenders of g, j, p, q and y are one row shorter than the font's own, because a third row would sit on the screen's last row.
* The staff roll readings of seven names are guesses at the most common reading (see above).
* A Japanese save was not tried in the English build.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
