# Mobile Suit Gundam MSVS (WonderSwan) - AI English translation patch v1.0

**Mobile Suit Gundam MSVS** (機動戦士ガンダム MSVS, *Kidou Senshi Gundam MSVS*, "MS Versus") is a mobile-suit battle game for the original monochrome WonderSwan, published by Bandai in 1999 and played with the console held vertically. In COM mode you take a pilot through 24 stages, each with a situation text, a briefing and a battle; between missions you tune, remodel, buy and sell suits in the MS Dock and enlist new pilots in the Standby Room. There is also a VS mode for two linked consoles. It was released only in Japan. This patch translates the whole game.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** about 1,890 pieces of text: 1,152 battle messages, 232 lines of situation and briefing text, the mobile suit, weapon, pilot, area and special-attack names, the staff roll and the result texts.
* **Pictures redrawn in English:** 97 words that the original draws as pictures, redrawn by hand in the original's style. They include the title menu, the MS Dock buttons, screen headers, ranks, careers, personalities, the battle command bar and both RESULTS layouts. The title screen's エムエスバーサス now reads MS VERSUS.
* **A new text renderer:** the original font is fixed pitch, which would allow only 16 letters on a battle line. The patch adds a variable-width renderer that spaces the game's own Latin letters by their real width, about 20 letters to a line. The English letters are the same size as the kana.
* **Names:** names follow the official English spellings and the ones our other released Gundam patches already print, for example Kampfer (the game's font has no ä), Confeito and "the Red Comet".
* **Already English in the original and left alone:** the AE boot sequence, OPTION, SOUND TEST and the endings.
* **Saves:** the patch does not move or resize any save data. I expect a Japanese save to load in the English build, but I did not try it.
* **File size:** the patched ROM is **2 MiB, the same size as the original**, so it needs nothing special from a cartridge. I have not tried it on real hardware.

**My choices, in short** (I answered all 11 decision items on 2026-12-03, every recommendation approved)

* **Menu words:** MSドック is MS DOCK (the game's own word, which also names the Dock Points currency), モデルチェンジ is REMODEL (MODEL CHANGE does not fit the button), カスタム is TUNE and スタンバイルーム is STANDBY.
* **Shortened words:** some picture words are drawn in a narrower hand-drawn face because the full word did not fit its button (COM MODE, VS MODE, MS DOCK, STANDBY, OPTIONS, SITUATION, SINGLE). Wherever it fits, the lettering uses the game's own full-width capitals. Eleven weapon names are shortened to fit the dock's setup line, for example Defl. Beam Rifle and 12.7mm Mach. Gun. RETRY? stands in for CONTINUE?, which does not fit.
* **Name entry** opens on the A-Z page; the hiragana and katakana pages are still there (HIRA and KATA buttons), so names typed by Japanese players and their saves keep working.
* **Stage 5:** the original's situation text repeats its first sentence ("Before re-entry"); the fourth line now reads "With re-entry near," so it doesn't look like a typo.
* **Second RESULTS layout** (judge or time-up result): ME and FOE for 自機 and 敵機, and REPAIR COST.
* **Kept as printed:** the staff roll's own English typos ("Programer", "Lets Try Again.", "your playing.").

**Changes from the original game**

* **Text and pictures:** everything above is translated. No Japanese was left on any screen I reached; the runtime detector found nothing on the English build, and it does flag the kana on the original, so it can see them.
* **Where English stays smaller or shorter than the Japanese:** picture labels are 9 pixels tall where the kanji are 10 to 11, and some use the narrower face. A few mobile suit type lines end 4 to 8 pixels short of the Japanese right edge, because the record has a fixed length.
* **A hidden developer menu is still in the game:** ENDING TEST, STAGE SELECT (1 to 24) and GRAPHICS TEST appear in the OPTION menu once a byte in the save memory is set. By the game's code, ENDING TEST appears after stage 22 has been won, and STAGE SELECT as well if you hold UP and Y-down at power-on. I checked each step on its own but did not play through to stage 22 to see it. These entries were already in English, and the patch leaves them as they are.
* **Quirks kept as shipped:** there is no game-over screen (answering NO at the continue prompt returns to the title). The second RESULTS layout is not reached in the single-player campaign, so I saw it only with a test poke.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, wrote the English, added the variable-width renderer in free space of the ROM, redrew the picture words and rebuilt the ROM.
* The final build passed the automated checks:
  * a runtime detector over saved states of the English build with no kana or kanji drawn (the control run on the original flags its kana);
  * a soak of 10.4 million frames of random presses from 58 saved states, with nothing flagged;
  * the attract loop, the endings and the screen inventory;
  * all 466 captured screens looked at one by one for English and for alignment.
* One independent review of the finished game found one real fault (two labels sharing tiles), fixed in the final build.
* The 11 decision items were answered by me on 2026-12-03.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware, and nobody has played it to the end by hand.
* Battles and results of stages 3 to 24 beyond their situation and briefing texts; an extra stage at index 0x18; the endings were reached by a test-only poke, not by play.
* VS mode and the trade screen beyond the link-error ALERT (I did not test two linked consoles).
* PROMOTION values other than NONE and PFC; status pages 2 to 5 with values other than a fresh pilot's; what the ME and FOE counters of the second RESULTS layout count.
* A Japanese save loaded in the English build was not tried.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Names and terms: the Gundam Wiki and the choices already made in my other Gundam translations (Gather Beat, Kidou Senshi Gundam Vol. 1 to 3, Emotional Jam).
* **Another English patch exists:** a patch for this game (author not stated, IPS v1.0) is listed in the RegionallyFamous/yokoi catalog. I translated the game anyway and did not use it. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: エムエスバーサス under the logo becomes MS VERSUS (the logo was already English)

   ![Title screen: エムエスバーサス under the logo becomes MS VERSUS (the logo was already English)](images/01-title.png)

2. The title menu: COM MODE, VS MODE, MS DOCK, STANDBY, OPTIONS

   ![The title menu: COM MODE, VS MODE, MS DOCK, STANDBY, OPTIONS](images/02-title-menu.png)

3. The MS Dock: SETUP, TUNE, REMODEL, BUY, SELL

   ![The MS Dock: SETUP, TUNE, REMODEL, BUY, SELL](images/03-ms-dock.png)

4. Choosing a mobile suit (this screen was already in English)

   ![Choosing a mobile suit (this screen was already in English)](images/04-party-select.png)

5. The COM mode menu: SITUATION, SINGLE

   ![The COM mode menu: SITUATION, SINGLE](images/05-com-menu.png)

6. Stage 1's situation text: "To gather intel, the mobile suit Zaku has got into the colony."

   ![Stage 1's situation text: "To gather intel, the mobile suit Zaku has got into the colony."](images/06-situation.png)

7. Stage 1's map, goal and pilot: Denim, rank SGM

   ![Stage 1's map, goal and pilot: Denim, rank SGM](images/07-briefing.png)

8. A battle: BREAK NOW and the command bar

   ![A battle: BREAK NOW and the command bar](images/08-battle.png)

9. The RESULTS screen: attack rating, kills, grade, damage, total and promotion

   ![The RESULTS screen: attack rating, kills, grade, damage, total and promotion](images/09-results.png)

10. Name entry, opening on the A-Z page

   ![Name entry, opening on the A-Z page](images/10-name-entry.png)

11. A new pilot's record in the Standby Room: rank, missions, age, type and attack ratings

   ![A new pilot's record in the Standby Room: rank, missions, age, type and attack ratings](images/11-registered.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Mobile Suit Gundam MSVS (Japan).ws** (2,097,152 bytes, CRC32 `53B9FEF8`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `gundam-msvs-en-1.0.bps`; the result is 2,097,152 bytes and should be CRC32 1774174A.

It's a monochrome WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `53B9FEF8`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `gundam-msvs-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/gundam-msvs-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Some picture words are shortened or drawn in a narrower face to fit their buttons (see "My choices").
* A Japanese save was not tried in the English build.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
