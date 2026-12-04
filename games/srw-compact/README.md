# Super Robot Taisen Compact (WonderSwan) - AI English translation patch v1.0

**Super Robot Taisen Compact** (スーパーロボット大戦コンパクト) is the original, monochrome WonderSwan game from Banpresto (1999): a turn-based strategy RPG that crosses over mecha anime. Mazinger Z and Great Mazinger, Getter Robo, Brave Raideen, Daimos, Daitarn 3, Dancouga, several Gundam series (the One Year War, Zeta, ZZ, Char's Counterattack, F91, Wing Endless Waltz), Aura Battler Dunbine and Heavy Metal L-Gaim all appear. You move units on a map, fight with battle animations and spoken quotes, and between stages use the intermission menus to upgrade units and pick the next map. This patch translates all the text the game shows into English. (The colour remake, *Super Robot Taisen Compact for WonderSwan Color*, has its own patch here; see "Compared with the WonderSwan Color version" below.)

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Everything the player reads:** the opening text crawl, the story dialogue, the battle quotes and attack shouts, every menu, list and status page, the title menu, the stage title cards and the battle banners, the HUD marks, the endings and the staff roll. The game's text catalogue holds 7,835 distinct text strings (12,480 places that use them); 7,489 of them contain Japanese text and all of those are translated.
* **Names and terms:** pilots, robots, attacks and terms follow the names used by the colour version's patch, which follow official English and fan-standard names (Akurasu, the Super Robot Wars Wiki and the series' English releases), and a few new names for this game's own lines are listed in the decision sheet. Honorifics are dropped. The game's own story is kept as it tells it, even where it differs from the series.
* **Letter size:** story text, battle quotes, the opening crawl, the unit command menu, the phase menu, the terrain box, the intermission pop-ups and the save/load confirm boxes are drawn in a 12 px face, the size of the original's kana. A smaller 9 px face is used where a label would not fit its field in the larger one (status pages, weapon lists, spirit grid, result boxes), so some screens mix both sizes. `games/srw-compact/qa/font-size.json` lists every kind of text with the original's and the English size and the reason wherever English is smaller.
* **Short forms where text had to fit:** some long unit, pilot, weapon and terrain names are shortened in the lists and panels that have a fixed width (for example `M. Beast Genova M9`, `Mecha Zonnekaiser`, `Deathscythe Hell C.`, `Twin B. Trident`); the full names are in the story text. Three menu words differ from the colour game to fit the box: `Burrow` (the underground command), `Spirit Scan` and `Special Bonus`.
* **The spirit grid** (Spirit Scan) is regrouped by name width so that all 30 spirit names show in full; the original's grid is five equal 4-kana fields.
* **Money** is called `Funds` everywhere in this version.
* **Pictures with text** (the title logo and the START / LOAD / CONTINUE words, the 66 stage-card title strips, the nine battle banners, the licence page and the HUD marks) were redrawn in English by hand-drawn lettering in the original style, for two ink colours.
* **Saves:** records are ids only (no text), so the save list, LOAD and CONTINUE work as in the original.
* **Letters the font does not have:** the cartridge font has no Greek letters or Roman numerals, so `Nu Gundam`, `Alpha Azieru` and `Frontier I` are spelled out.

**Compared with the WonderSwan Color version**

This game is the original of the colour remake, and the two share most of their script. Counted on the Japanese text (spacing and line breaks ignored):

* **Shared:** 6,924 of the 7,489 texts here (92 %) are word for word the same Japanese as a text in the colour version. They use the colour patch's English, re-wrapped for this game's narrower boxes (final check: 6,869 of those 6,924 are unchanged in the final script; 55 were edited for this game's boxes or after review).
* **New in this game:** 564 texts (8 %) are only in this game and were translated new: 170 story messages, 347 battle quotes, 6 opening-crawl lines and 41 menu, name and help strings. They are spread through shared scenes, not whole scenes of their own. 125 of them are lines the colour version gives to a different speaker (for example Milliardo's quotes, which the colour version gives to Zechs).
* **Opening:** this game opens with the Meganoid Rebellion a year before; the colour remake's first scene is Baron Ashura's advance on Jaburo.
* **No name entry:** there are no hero or pilot name tokens in the text, which the colour version uses.
* **Presentation:** monochrome, a narrower text box (176 px for messages and quotes, 160 px for the crawl) and an older version of the engine.
* **Stage cards, banners and the title** are the same pictures as the colour game's, redrawn for two colours of ink.
* **Hidden bonus window:** the "Special Bonus" window opens only after a unit's 50th upgrade (all five stats at their limit).
* **Developer modes:** the cartridge hides three developer modes (battle parameters, a portrait and sprite viewer, a map memory dump), reachable only by writing to memory. The Debug edition (below) opens the first two from the title menu.
* **Unreleased text:** an English fan patch for this game was listed as in progress (gametranslate.us, 2026-12-03, no release). Nothing was taken from it.

**Editions** (apply either patch, not both)

| Patch | What it is |
| --- | --- |
| `srw-compact-en-1.0.bps` | The standard English translation. |
| `srw-compact-en-debug-1.0.bps` | The same translation plus a `DEBUG` entry under LOAD on the title menu: Battle Test (the developers' battle parameter screen; START plays a battle) and Viewer (portraits and unit sprites), with English labels. Map debug is not offered. Save states from the standard patch do not carry over to it. |

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out the game's text format, carried over the colour version's English where the Japanese is the same, translated the rest, and rebuilt the ROM with an English font (two faces) and a variable-width text renderer added to the cartridge, so lines and names fit the original boxes. The ROM stays 2 MiB.
* The final build (`en26`; its cartridge checksum is recomputed) went through a full automated run of 12 checks, all passing (the alignment check reports rows for the staff-roll cards and the regrouped spirit grid, which were reviewed by eye and by measurement instead):
  * every Japanese-looking run in the original ROM is translated or a reviewed exclusion (map data and number tables), and the English passes the width rules;
  * 6,330 story messages and battle quotes were drawn by the game in the real dialogue box with the widest player names, every letter logged: no Japanese, nothing past the edge, no box with too many lines;
  * random-button walks from 91 saved states (7.5 million frames, 4.6 million letters drawn) found no Japanese on the English build except in one state, the empty Continue screen, where a random walk makes the game read program code as text and draw garbage (the original draws the same garbage; reviewed, listed in `games/srw-compact/qa/detect-known.json`); the same walks on the original flagged 13,846 times, so the check can see it;
  * the five ending states were played to the credits (337 English screens, none flagged);
  * 33 of the 35 screens of the screen inventory were captured on both ROMs and read; the other two have a written reason;
  * a soak test of 4.3 million frames from 54 saved states raised no flags.
* The English was read against the Japanese by an independent read-only Claude reviewer, and the captured screens were read beside the originals in every test round (a measured alignment pass and a font-size audit are in `games/srw-compact/qa/`).
* Every decision that was mine to make is on a decision page (items with pictures, options and a recommendation); this release is built with the recommendations.

**What was not seen on screen** (please report anything odd)

* **Nobody has played the whole game.** Later stages, the endings and the credits were checked by the automated tour from saved states and by forcing the ending with a memory write.
* **Not seen on screen:** the nine battle banners in a real battle (the pictures were checked as graphics and the title cards by the first stage), 28 of the 29 stage cards live (checked as rendered pictures), the title menu cursor on CONTINUE, the "Sortie?" box, three weapon names at their widest, and several of the two-line battle quotes of pilots that no saved battle has.
* **What the checks cannot see:** the detector does not see kana drawn with codes the English font reuses, nor text drawn as pictures outside the pictures that were listed; those screens were checked by screenshot.
* Tested in an emulator only, not on a real WonderSwan, and not played start to finish by a person.

**How to patch**

Apply one BPS file to the Japanese ROM **Super Robot Taisen Compact (Japan).ws** (2,097,152 bytes, CRC32 `7021D54F`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result is 2,097,152 bytes:

* Standard: `srw-compact-en-1.0.bps`; the result should be CRC32 DD2BA948.
* Debug edition: `srw-compact-en-debug-1.0.bps`; the result should be CRC32 5AB238BC.

It's a monochrome WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `7021D54F`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `srw-compact-en-1.0.bps`, `srw-compact-en-debug-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/srw-compact-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Several unit, pilot, weapon and terrain names are short forms in lists and the battle panel (see above); some labels, tabs and rows use the smaller 9 px face next to 12 px ones.
* In the battle-response menu the word `Counter` is 39 px wide in a 40 px box, so its last letter touches the box edge.
* Numbers in the 9 px face (status pages, lists, panels, `Mk 2`, `L2`) are drawn 9 px tall like the capitals beside them, not at the original game's 12 px; the dialogue and the 12 px menus keep 12 px digits. The HP/EN gauge numbers are pictures and keep their original look.
* A few labels (`EVD`, `DEF`, `MEL`, `SHT`, `REA`, `SKL`) are short forms, and the skill `Holy Warrior` is `Holy Warr.` on the ability page so its level mark (`L2`) does not touch it.
* Save states made in an emulator on the Japanese ROM do not carry over to the patched ROM.
* Debug edition: two glyphs of the developers' own value marks stay as they were (a dash and an arrow), and the map debug screen is not offered.

**Technical notes (for the curious)**

* The game keeps its text in message banks, battle quote banks, a name and menu pool and a crawl table; the patch replaces the text and the fonts and adds code in unused ROM space (`games/srw-compact/TEXT-FORMAT.md` has the encoding, tables, renderer and checks).
* The patch was checked by applying it to the original ROM and comparing with the tested build byte for byte.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**Changelog**

* **v1.0**: first release.

**Images** (original on the left, English on the right)

1. Title screen after the fade-in (PUSH START; logo redrawn in English)

   ![Title screen after the fade-in (PUSH START; logo redrawn in English)](images/01-title.png)

2. Title menu START / LOAD / CONTINUE

   ![Title menu START / LOAD / CONTINUE](images/02-title-menu.png)

3. Opening text crawl

   ![Opening text crawl](images/03-opening-crawl.png)

4. Story dialogue with portraits

   ![Story dialogue with portraits](images/04-story-dialogue.png)

5. Map with the phase menu and the Turns / Funds box

   ![Map with the phase menu and the Turns / Funds box](images/05-map-phase-menu.png)

6. Map with the unit command menu

   ![Map with the unit command menu](images/06-unit-command-menu.png)

7. Weapon list

   ![Weapon list](images/07-weapon-list.png)

8. Battle animation with a quote

   ![Battle animation with a quote](images/08-battle-quote.png)

9. Map with the battle result box (funds and experience)

   ![Map with the battle result box (funds and experience)](images/09-battle-result.png)

10. Pilot status page

   ![Pilot status page](images/10-unit-status.png)

11. Intermission menu

   ![Intermission menu](images/11-intermission-menu.png)

12. Chapter title card

   ![Chapter title card](images/12-stage-card.png)

13. Spirit Scan grid

   ![Spirit Scan grid](images/13-spirit-grid.png)

14. Ending: staff roll

   ![Ending: staff roll](images/14-ending-staff.png)

15. Level-up box on the map

   ![Level-up box on the map](images/15-level-up.png)

16. Load screen with a saved game

   ![Load screen with a saved game](images/16-load-screen.png)

17. Debug edition: title menu with the new Debug entry (cursor on it); the original has Start / Load / Continue only

   ![Debug edition: title menu with the new Debug entry (cursor on it); the original has Start / Load / Continue only](images/17-debug-title-menu-debug.png)

18. Debug edition: the Debug menu (Battle Test, Viewer); the original has none, left is its developer Battle Test forced by RAM pokes

   ![Debug edition: the Debug menu (Battle Test, Viewer); the original has none, left is its developer Battle Test forced by RAM pokes](images/18-debug-debug-menu.png)

19. Debug edition: Battle Test with English labels beside the original Japanese labels

   ![Debug edition: Battle Test with English labels beside the original Japanese labels](images/19-debug-battle-test.png)

20. Debug edition: Viewer (face and graphics browser); left is the original forced into the same mode

   ![Debug edition: Viewer (face and graphics browser); left is the original forced into the same mode](images/20-debug-viewer.png)


**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
