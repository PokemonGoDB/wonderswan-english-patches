# SD Gundam Gashapon Senki: Episode 1 (WonderSwan) - AI English translation patch v1.0

**SD Gundam Gashapon Senki: Episode 1** (SDガンダム ガシャポン戦記 Episode One) is a turn-based strategy game for the original monochrome WonderSwan, published by Bandai in 1999. Super-deformed Gundam units from four armies (Earth Federation, Zeon, Titans and Axis) fight over map stages: you build units in factories, move them across the map, and every clash plays out as a short battle scene, sometimes opened by a pilot's cut-in shout. There is also a VS mode for two players. It was released only in Japan. This patch translates the whole game.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Every word in the game:** this game has no text strings at all; every Japanese word is a small picture. All of them were redrawn in English in the style of the originals: 54 unit-name pictures (62 units), 43 weapon names, the 10 stage titles, the four army names, the title menu, army select, VS setup, the command, production and information boxes, the turn banners, the save and system boxes, the battle and result screens (VICTORY / DEFEAT with the four tallies), and the 31 pilot cut-in shouts.
* **Pilot cut-ins:** the shouts before a leader's battle (for example Haman's "YOU DARE DEFY HAMAN...?") are drawn in 12-pixel capitals, about the height of the Japanese lettering. The eight longest are one row of narrowed capitals. To give every line its own picture tiles, the patch changes one small piece of the game's code (the routine that loads a cut-in).
* **Names** follow the official English and fan-standard spellings used in my other Gundam translations: `The O`, `Hizack`, `Psycho Gundam`, `Marine Hizack`, `α Azieru` (with the α the original draws), `Gundiver`. Leader units carry their pilot's name, for example `Nu (Amuro)` and `Sazabi (Char)`.
* **Already English in the original and left alone:** the ending ("Thank you for playing"), the stage 1 title OPEN WAR and the in-battle HP / CR / TN / MV labels.
* **Saves:** nothing about saving was changed, so saves work as in the Japanese game.
* **File size:** the patched ROM is **1 MiB, the same size as the original**. I have not tried it on real hardware.

**My choices, in short** (I answered all 23 decision items between 2026-12-03 and 2026-12-04, every recommendation approved)

* **Shortened words where the picture is small:** `SEND` for the launch command (a 24-pixel cell), `IN 1 TN` for "1 turn left" in the production list, `EARTH FED.` on two rows, `FUND` on the VS setup button, and short weapon names such as `B. Naginata`, `Hyp. B. Saber`, `Scat. Beam` and `Dogosse G.`.
* **Stage titles:** for example `DEEP FOREST`, `ATMOSPHERIC ENTRY`, `BATTLE FOR BAYSIDE` and `RIDERS IN THE SKIES` (the official English title of the Zeta Gundam episode the Japanese title quotes).
* **Heat Tomahawk:** the game's own word ヒートトマホーク is kept as `Heat Tomahawk` (`H. Tomahawk` where the space is short), not changed to the more familiar Heat Hawk (ヒートホーク), which is a different word.

**Changes from the original game**

* **Text and pictures:** everything above is translated. No Japanese was left on any screen I reached; the runtime detector found none on the English build, and on the original it flags the kana everywhere, so it can see them.
* **Where English is smaller than the Japanese:** most boxes had 14 to 16-pixel kana. English uses that size where it fits (the cut-ins, the turn banners, `DIALING`); elsewhere it is smaller: stage titles of 13 to 21 letters (9 and 7 pixels), the title menu (10), army names and box labels (7), the production messages (7), and the two longest unit names in a narrower face.
* **One piece of code changed:** the pilot cut-in loader (a 5-byte call change and a short routine in free ROM). No map, unit statistic, price or save format was changed.
* **Hidden developer content (found, not changed):** a hidden DOWNLOAD row on the title menu, opened by holding Y3, Y4, A and B at power-on, starts the Mobile WonderGate download screens. They are translated, but the adapter and its service are long gone, so they stop at the first connection error. The cartridge also holds a developer routine that places a unit at the cursor; nothing in the game calls it, and the patch leaves it alone.
* **Quirks kept as shipped:** the army-information box's 8-digit funds and income numbers are drawn by the game over the end of the label (they only grow that long near the 99,999,999 cap). One WonderGate error message in the cartridge can never be shown by the game; it was translated anyway.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its pictures, drew the English, recompressed the pictures into free space of the ROM and rebuilt it.
* The final build passed the automated checks (10 of 10):
  * a static check of 2,602 Japanese picture patterns and a sweep of 55 screen templates;
  * a runtime detector over 35 saved states (20,000 frames each) with no kana or kanji drawn (the control run on the original flags its kana);
  * all 40 pilot cut-in screens, the attract loop, the endings and a soak of 2.5 million frames of random presses;
  * a measured alignment audit, and every captured screen looked at beside the original.
* One independent review of the finished game found five points; two were faults and were fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Stages 2 to 10 and the ending were reached by a test-only memory write, not by play; three attempts at a real win by capturing the enemy HQ failed.
* The cut-ins were seen through a test shortcut; in real play only Amuro onto Char was reached.
* Link and VS-cable messages and six system boxes (they need a second console or a damaged save).
* The WonderGate screens past the first error (they need the adapter).
* The production words CAN'T BUILD, CAN'T SEND and FORM, which the game never drew in any run.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Names and terms: the Gundam Wiki and the choices already made in my other Gundam translations (Gather Beat, MSVS, Emotional Jam).
* **Another English patch exists:** a patch for this game (IPS v1.0.1) is listed in the RegionallyFamous/yokoi catalog. I compared only which parts of the ROM it changes and did not use its text. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-title-menu.png)

3. Select army screen

   ![Select army screen](images/03-army-select.png)

4. Stage banner with the stage name

   ![Stage banner with the stage name](images/04-stage-banner.png)

5. Player turn banner on the map

   ![Player turn banner on the map](images/05-player-turn.png)

6. Unit command menu (move, fire)

   ![Unit command menu (move, fire)](images/06-command-menu.png)

7. Factory box with turn, funds, income and units

   ![Factory box with turn, funds, income and units](images/07-factory.png)

8. Unit information box with pilot, hit points and weapon names

   ![Unit information box with pilot, hit points and weapon names](images/08-unit-info.png)

9. Unit status screen with weapon names

   ![Unit status screen with weapon names](images/09-unit-status.png)

10. VS battle screen with both unit names

   ![VS battle screen with both unit names](images/10-battle-start.png)

11. Pilot cut-in line (Haman)

   ![Pilot cut-in line (Haman)](images/11-cutin.png)

12. Victory tally

   ![Victory tally](images/12-victory.png)

13. Result when the computer's army wins (ZEON VICTORY), with the save question

   ![Result when the computer's army wins (ZEON VICTORY), with the save question](images/13-defeat-save.png)

14. VS game army setup

   ![VS game army setup](images/14-vs-setup.png)


**How to patch**

Apply the BPS file to the Japanese ROM **SD Gundam Gashapon Senki - Episode 1 (Japan).ws** (1,048,576 bytes, CRC32 `21EB4C59`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `sd-gundam-gashapon-senki-en-1.0.bps`; the result is 1,048,576 bytes and should be CRC32 4F67814A.

It's a monochrome WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `21EB4C59`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `sd-gundam-gashapon-senki-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/sd-gundam-gashapon-senki-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Some words are shortened or drawn smaller to fit their pictures (see "My choices" and "Changes from the original game").

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
