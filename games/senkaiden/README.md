# Senkaiden: TV Animation Senkaiden Houshin Engi Yori (WonderSwan) - AI English translation patch v1.1

**Senkaiden: TV Animation Senkaiden Houshin Engi Yori** (仙界伝 TVアニメーション 仙界伝封神演義より, "Senkaiden: from the TV animation Senkaiden Houshin Engi") is a story RPG for the monochrome WonderSwan, published by Bandai in 1999 and 2000. It is a licensed tie-in to the TV anime of Ryu Fujisaki's manga *Houshin Engi* (*Hoshin Engi* in English), and the first of two Senkaiden games (the second, *Senkaiden Ni*, is already in this collection). You play Sosho, a Doshi of Mount Kongrong who has lost his memory, in an original story told alongside Taikobo's: you walk through field maps, towns and dungeons, talk to people, collect paope blueprints and stones, and fight turn-based battles. The menus keep two running counters, Virtue and Friend, and the game has link battles between two consoles. There is no name entry: the game picks the hero's name from the birth month stored in the console. It was released only in Japan. This patch translates the whole game and redraws the pictures that carry lettering.

The sequel has its own page: [Senkaiden Ni: TV Animation Senkaiden Houshin Engi Yori (WonderSwan Color)](../senkaiden-ni/README.md).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the game's text:** the whole script, battle messages, menus, help pages, skill, item and blueprint names, the link screens and the other text tables: 4,941 English strings over 5,706 catalogued text units.
* **Pictures redrawn in English** in the original style: the title logo and its subtitle (the "PUSH START" line was already English), the door and signboard plates, the name plates, the Blueprints title plate, the status, skill and element icons (now two-letter codes), "The End" and the 15 staff-roll cards.
* **A variable-width English font** (11 pixel letters) and a new text renderer replace the game's fixed Japanese cells, so the English fits the boxes. In some places the English is smaller or plainer than the Japanese kanji it replaces because the boxes are fixed. The heart, note and star marks are kept (21 lines use them).
* **Names and wording:** names follow the official English releases: the VIZ manga and the 2018 anime (Taikobo, Supushan, Yozen, King Chu, paope), not the 1999 dub. The names they do not cover are romanised from the game's kana, given name first, and honorifics such as -san and -kun are dropped. The wording choices were put to me on a decision page with pictures, 29 items (9 decisions and 20 for information), and I answered them on 2026-12-02 (see below). Technique and paope names are translated (Smite Whip, Taboo Whip, Sky Compass, Taiji Chart ...); only a few person names keep romanised forms. The two Sennin on the door plates and menus are Taiitsu and Unchushi.
* **Hero names:** the hero is Sosho in the menus, and the link screen offers Ryo Yu, Sosho, Taika and Roki, the four names the birth month can choose.
* **Saves:** Continue recognizes the four original Japanese hero names. Keep a backup if you plan to return to the Japanese version.
* **Link play** needs the English patch on **both** consoles. An English console and a Japanese console do not link (the battle timing differs); instead of waiting for ever on "Linking...", the English console gives up after 64 failed handshakes, shows "Cannot link." and returns to the title.
* **File size:** the patched image is **4 MiB** (the original 2 MiB sits in the upper half). It runs through every check in an emulator, but I have not tried a 4 MiB image on real hardware or a flash cartridge, so I don't know whether your cartridge accepts it.

**My choices, in short** (all 29 decision items were answered by me on 2026-12-02: every recommendation approved, one in chat)

* Being taken to the Hoshindai (封神) reads "sent to the Hoshindai"; Deng Chanyu is "Sengyoku To", as in Senkaiden Ni; the 核融合 skill is "Fusion"; the 友好 counter in the START menu is "Friend"; the Search banner is the full word "ANALYZING".
* Items with hiragana names are food that Sennin and Doshi cannot eat, so English writes the ten food names in small letters (meat bun, fried chick., grand feast ...), as in Senkaiden Ni. The two puns (the peach promise and the out-of-jokes line) are English puns, and laughs are separate syllables ("Ka ka ka ka ka!", "Ha ha ha ha ha!").
* The eight Doshi ranks are written with Rank and Seat words; the three Unsho sisters are "Unsho Trio" in the name field and "the Unsho Sisters" in dialogue; the series choices from Senkaiden Ni carry over (Susu, "spirit node", Sennin capitalised).
* **Letter size:** the 11 pixel letters stay. I asked why the name sat alone on a line in the level-up box ("Sosho / levels up!"); that was the Japanese line break carried into English, and it is fixed: in 20 battle message templates the name now shares its line with the message.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and graphics, wrote the English, redrew the picture text, wrote a variable-width text renderer and a 4 MiB expansion, and rebuilt the ROM.
* The final build passed the automated run of 9 checks:
  * a static check that the catalogue reproduces the original bytes (0 problems, the rebuild is identical, 71,159 bytes changed in the upper half);
  * a rendering sweep of **3,693 strings**, 3,511 of them forced into their real boxes on the release build: **0 flagged**; 182 strings could not be forced (the same count as the build before);
  * a runtime detector over 100 saved states, 3 seeds each, 6,000 frames per run: 2,870,702 glyphs drawn and **no kana or kanji**; the same detector on the original (68 states, 2,323,236 glyphs) finds 281 distinct kana and kanji, so it can see them;
  * the attract loop (251 screens, 0 changed from the previous build) and the endings (3 routes, 70 screens, reached by test-only jumps);
  * an inventory of the screens (23 rows, 200 screens) and a measured alignment audit (228 items flagged, every one read and triaged, 0 new);
  * a soak of 100 saved states and 3,960,000 frames of random presses, which raised 2 flags, both link waits with no partner, triaged. The soak was run on the build two steps before the final one and carried over, because the later changes touched no code.
* Two independent reviewers read the English against the Japanese and a separate audit checked the mechanics of the text engine (lookups, widths, name handling, saves); the findings were fixed. A short final review of the build before the last change found no build fault. The main loop (field, talking, menus, battle) was also played through by a script on an earlier build.
* The 29 decision items were answered by me on 2026-12-02.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware, and nobody has played it to the end by hand.
* **Link play with a partner on hardware was not seen.** It was tested with two bridged emulators in all four pairings (English+English, English+Japanese, Japanese+English, Japanese+Japanese).
* Not reached by play: a battle met by walking on a world map, the world map itself, shops, inns and the medicine shop, items used in battle, partner battles, boss battles, and the game over screen. The ending and the staff roll were reached only by test-only memory pokes.
* Not seen on screen: pages 2 to 5 of one long narration (the first page was seen), the shout cut-in, and battle lines that carry picture glyphs outside a stand-in shout window. In the battle messages whose name used to sit alone on a line, only "Sosho levels up!" was seen on screen; the other 19 fit by measurement (the widest line is 139 pixels in a 144 pixel box).
* 36 inventory screens have no Japanese capture to compare with, so they were judged on absolute rules (English, aligned, no residue). The hearts band above the portrait on two choice dialogues that were put on screen by a poke was not confirmed against the original.
* No hidden developer menu or special edition was found: the ROM text was searched and 23 button combinations were tried at the title. One unused leftover message ("デバッグモード中...", "in debug mode...") sits in the battle data, but no code loads it.

**Changelog**

* **v1.1** (2026-12-14) — Continue now displays the English hero name and reading when loading a Japanese save. Tested an existing English and Japanese save and all four hero names in prepared saves. Back up the original before saving progress in English. Tested on both hardware IDs in Beetle and through startup in ares. No physical console or full playthrough was tested for this update. Codex made this update.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Names and terms: the VIZ Media English release of *Houshin Engi* (Hoshin Engi) and the 2018 English release of the anime (Funimation and Crunchyroll), with the project's own series notes shared with the sister game *Senkaiden Ni*. Where a name had no English form I romanised it from the game's kana. I searched for another English translation of this game on 2026-11-27 (the claims board and web searches): none found. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: the logo and its subtitle redrawn in English; "PUSH START" was already English

   ![Title screen: the logo and its subtitle redrawn in English; "PUSH START" was already English](images/01-title.png)

2. The opening narration: "After he took a new empress, he indulged her every whim and turned to utter misrule..."

   ![The opening narration: "After he took a new empress, he indulged her every whim and turned to utter misrule..."](images/02-prologue.png)

3. A dialogue box: "All right, got it. I'll head right over!"

   ![A dialogue box: "All right, got it. I'll head right over!"](images/03-dialogue-crane.png)

4. A villager: "Hmm, you look healthy."

   ![A villager: "Hmm, you look healthy."](images/04-dialogue-villager.png)

5. Door plates redrawn: Taiitsu and Unchushi

   ![Door plates redrawn: Taiitsu and Unchushi](images/05-door-signs.png)

6. A signboard: "Mount Kongrong: Entrance"

   ![A signboard: "Mount Kongrong: Entrance"](images/06-signboard.png)

7. The START menu: Stats, Skills, Items, Plans, Virtue, Friend

   ![The START menu: Stats, Skills, Items, Plans, Virtue, Friend](images/07-start-menu.png)

8. The stats page: Power, Tech, Speed, Guard, Mind, the Elem and Rng codes and "To next level"

   ![The stats page: Power, Tech, Speed, Guard, Mind, the Elem and Rng codes and "To next level"](images/08-stats-page.png)

9. The skill list and its Use Data page

   ![The skill list and its Use Data page](images/09-skill-list.png)

10. The item list

   ![The item list](images/10-item-list.png)

11. The Blueprints list: Name and Ore

   ![The Blueprints list: Name and Ore](images/11-blueprint-list.png)

12. The battle menu: Fight, Flee, Item (the enemies differ because the fight is random)

   ![The battle menu: Fight, Flee, Item (the enemies differ because the fight is random)](images/12-battle-command.png)

13. The level-up box: "Sosho levels up!" on one line

   ![The level-up box: "Sosho levels up!" on one line](images/13-level-up.png)

14. A battle reward: "Got Bean Bun!"

   ![A battle reward: "Got Bean Bun!"](images/14-item-drop.png)

15. The help menu: "What to learn about? Pick a topic."

   ![The help menu: "What to learn about? Pick a topic."](images/15-help-menu.png)

16. The save prompt: "Save your progress? Yes / No"

   ![The save prompt: "Save your progress? Yes / No"](images/16-save-prompt.png)

17. The link screen: "Select Character" and "Ryo Yu, Is this OK?"

   ![The link screen: "Select Character" and "Ryo Yu, Is this OK?"](images/17-link-character-select.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Senkaiden - TV Animation Senkaiden Houshin Engi Yori (Japan, WonderSwan).ws** (2,097,152 bytes, CRC32 `07A3DD46`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `senkaiden-en-1.1.bps`; the result is 4,194,304 bytes and should be CRC32 1E17B904.

It's a mono WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `07A3DD46`); another revision is refused or gives a wrong result. Remember that the result is a 4 MiB image and that I could not test it on real hardware or flash cartridges.

**Download:** `senkaiden-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/senkaiden-v1.1).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Whether a real WonderSwan flash cartridge accepts the 4 MiB image is unknown.
* The 11 pixel English capitals are bigger than the original's 9 pixel half-width letters, so LV, HP and EP are 2 pixels taller than in Japanese, and g, y and j have only 1-row descenders, which looks a little cramped. The ANALYZING banner in the Search transition is tight too: its letters have the least gap there can be (1 pixel).
* An English console and a Japanese console cannot link (see above).
* An English save may display the wrong name if you take it back to the Japanese game.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
