# SD Gundam: Emotional Jam (WonderSwan) - AI English translation patch v1.0

**SD Gundam: Emotional Jam** (SDガンダム エモーショナルジャム) is a turn-based strategy game for the monochrome WonderSwan, published by Bandai in 1999. It is a crossover of the Gundam series in the super-deformed style: you run a tactical map with units and ships from the different shows, build mobile suits and ships at your base, and see each attack play out as a short battle scene with pilot quotes. It also has a versus mode with team selection and a 2-player option, and a Continue option for saves. It was released only in Japan. This patch translates the whole game: menus, unit, ship, character and weapon names, the unit descriptions, the story narration, the staff roll, and all the battle and event dialogue, plus the text drawn in pictures (title logo strip, banners, windows).

Related Gundam pages: [Gundam SEED](../gundam-seed/README.md) and the three Kidou Senshi Gundam games [Vol. 1: Side 7](../gundam-vol1-side7/README.md), [Vol. 2: Jaburo](../gundam-vol2-jaburo/README.md) and [Vol. 3: A Baoa Qu](../gundam-vol3-a-baoa-qu/README.md); the Gundam strategy games [SD Gundam G Generation: Gather Beat](../gather-beat/README.md) and [Gather Beat 2](../gather-beat-2/README.md) are on this site too.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Names and menus:** About 1,800 names, labels and descriptions: units, ships, characters, weapons, abilities, map names, and the base, battle, map and versus menus, drawn with a proportional English font by a new text renderer.
* **The 233 unit descriptions:** read out by an old professor in the original; they keep a light, slightly old-fashioned tone in English (I chose that over plain text or strong dialect).
* **Story:** the chapter cards and the narration between maps, and the staff roll (names given name first, nicknames in quotes; one name line is left blank because two of its glyphs match no kanji).
* **Dialogue:** about 3,300 event records and 2,800 battle lines (the pilot quotes under the battle scenes), all in English.
* **Pictures redrawn in English:** the SD GUNDAM badge and the EMOTIONAL JAM strip on the title screen (the strip hand drawn to match the original katakana, with its grey drop shadow), the title menu words, the banners (ENEMY TURN and the others), versus screens, chapter cards and window headers.
* **File size:** the patched ROM is **4 MiB** (the original is 2 MiB), because the English dialogue needs about 115 KB more room than the cartridge has free. This works in the emulator I tested; I have **not** tried it on real hardware or on flash cartridges.

**My choices, in short** (I answered all 16 decision items on 2026-12-02: most recommendations approved as built, a few sent back and redone)

* **Names:** Dark Gundam and Shadow Gundam, as in my Gather Beat translation; where this game and Gather Beat spell a name differently, I kept the Gundam Wiki spelling for this game (Hizack, Psycho Gundam, Shahkti, Kampfer, Den'an-Zon). Where no official English exists, names are plain literal readings, and 73 names are shorter than their official form because the name boxes are fixed.
* **Letter size:** English capitals are 13 px, the size of the game's own Latin letters and digits (kanji are 15 px). The title menu words and the EMOTIONAL JAM strip are hand drawn to the katakana's size and finish.
* **Menus:** the base menu asks "Scrap Guntank?" (my first version was the statement "Guntank will be scrapped."); the objective window reads "Victory Destroy: ..." and "Defeat Lost: ...". Forced short forms are Main HQ, Inc and Go.
* **Dialogue:** Lord / Lady when a subordinate addresses a superior, honorifics dropped elsewhere; the Trojan Horse keeps its name.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text, wrote the English, added a variable-width text renderer, found room for the larger ROM, redrew the picture text and rebuilt the ROM.
* The final build passed the automated run of 11 checks:
  * a runtime detector over 58 saved states of the English build with no kana or kanji drawn (the same detector flags kana on the original, so it can see them), and a soak of 2,059,200 frames of random presses over 52 states with no problem flagged;
  * every screen changed by each build was compared with the original, a mechanics audit of the text engine passed, and the attract loop and the title screen were checked on screen;
  * one independent review of the build; its findings were fixed or recorded as known issues, and the whole staff roll was then played through once on screen.
* The 16 decision items were answered by me on 2026-12-02; I sent three back (the Scrap Guntank wording and, in two rounds, the title lettering) and the build changed each time.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware, and nobody has played it to the end by hand.
* Event dialogue from natural triggers, your own attack results, victory and game over in real play, the versus battle and 2-player link, name entry, and some banners in play (ALL TURNS OVER, BASE CAPTURED, LEADER DOWN, ANNIHILATED) were not seen; some windows (OK cells, the terrain-rates window) were seen only in offline renders.
* Several of the dialogue screens were reached through the game's hidden developer menu (see below) and memory writes, not by playing to that point.
* A Japanese save loaded in the English build was not tried; I expect it to load because the save holds no text, but that is reasoning, not a test.
* The ROM contains a hidden developer menu (GAME MODE, MAIN MAP, SUB MAP, BGM TEST, SE TEST, TELOP MODE, BATTLE MODE). No button combination reaches it, only a memory write, and this release has no special edition for it.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Names and terms: the Gundam Wiki and the English Wikipedia articles for the series and its characters, and the choices already made in my Gather Beat and Kidou Senshi Gundam Vol. 1 to 3 translations. I did not check an English dub script.
* **Another English patch exists:** a patch for this game (author not stated, IPS v1.0) is listed in the RegionallyFamous/yokoi catalog. I translated the game anyway and used that patch only to compare which ROM ranges it changes. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: the SD GUNDAM badge and the hand-drawn EMOTIONAL JAM strip in English, with the menu words under the logo

   ![Title screen: the SD GUNDAM badge and the hand-drawn EMOTIONAL JAM strip in English, with the menu words under the logo](images/01-title.png)

2. The Scenario menu: Load Game, New Game

   ![The Scenario menu: Load Game, New Game](images/02-title-menu.png)

3. A unit's Specs page: HP, Move, Land & Space, Cost, Build turns

   ![A unit's Specs page: HP, Move, Land & Space, Cost, Build turns](images/03-unit-specs.png)

4. The Combat page: Armor, Mobility, terrain ratings and special ability

   ![The Combat page: Armor, Mobility, terrain ratings and special ability](images/04-unit-combat.png)

5. The Weapons page: Beam Saber and Beam Rifle

   ![The Weapons page: Beam Saber and Beam Rifle](images/05-unit-weapons.png)

6. A ship's Specs page: the White Base

   ![A ship's Specs page: the White Base](images/06-ship-specs.png)

7. The pilot list: names, levels and the Pilot class

   ![The pilot list: names, levels and the Pilot class](images/07-pilot-list.png)

8. The battle command menu: Standard, Melee, Volley Fire, Area Attack

   ![The battle command menu: Standard, Melee, Volley Fire, Area Attack](images/08-battle-command.png)

9. Event dialogue: "Damn it! I'll ram this Gaw right into the Trojan Horse!!"

   ![Event dialogue: "Damn it! I'll ram this Gaw right into the Trojan Horse!!"](images/09-event-dialogue.png)

10. The ENEMY TURN banner on the map

   ![The ENEMY TURN banner on the map](images/10-enemy-turn.png)

11. The objective window: "Victory Destroy: Char Aznable", "Defeat Lost: Bright Noa"

   ![The objective window: "Victory Destroy: Char Aznable", "Defeat Lost: Bright Noa"](images/11-objective.png)

12. The base menu: "Scrap Guntank?"

   ![The base menu: "Scrap Guntank?"](images/12-scrap-prompt.png)

13. Versus mode: TEAM SELECT

   ![Versus mode: TEAM SELECT](images/13-versus-team-select.png)

14. Versus mode: GAME CONFIG (Victory: Capture Base, Turns)

   ![Versus mode: GAME CONFIG (Victory: Capture Base, Turns)](images/14-versus-config.png)

**How to patch**

Apply the BPS file to the Japanese ROM **SD Gundam - Emotional Jam (Japan).ws** (2,097,152 bytes, CRC32 `AE83F873`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `sd-gundam-emotional-jam-en-1.0.bps`; the result is 4,194,304 bytes and should be CRC32 4F912660.

It's a monochrome WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `AE83F873`, Japan, revision 3); another revision is refused or gives a wrong result. The result is a 4 MiB ROM; I could not test it on real hardware or flash cartridges.

**Download:** `sd-gundam-emotional-jam-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/sd-gundam-emotional-jam-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* The English capitals are 13 px, smaller than kanji (15 px); seven unit words are 13 px against 14-15 px katakana, and the combat page's labels sit 2 px above the game's own digits.
* In the objective window the gap after "Victory Destroy:" is 2 px and the condition column starts at different x for "Destroy:" and "Lost:".
* One name line in the staff roll (Event Coordinator) is left blank.
* The base menu's "Deploy" row is cut off at the bottom of its window, as in the original.
* A Japanese save was not tried in the English build.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
