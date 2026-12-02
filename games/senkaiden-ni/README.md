# Senkaiden Ni: TV Animation Senkaiden Houshin Engi Yori (WonderSwan Color) - AI English translation patch v1.1

**Senkaiden Ni: TV Animation Senkaiden Houshin Engi Yori** (仙界伝 弐 TVアニメーション 仙界伝封神演義より, "Senkaiden 2: from the TV animation Senkaiden Houshin Engi") is a story RPG for the WonderSwan Color, published by Bandai in 2000. It is a tie-in to the TV anime of Ryu Fujisaki's manga *Houshin Engi* (*Hoshin Engi* in English). You play Tensho Ko (Huang Tianxiang), the youngest son of Hiko Ko, in the time after the manga's Hoshin Project: you walk through towns and fields, talk to people, buy food and gear in shops, and fight turn-based battles with a party that includes your talking sword Hito. Dakki, the villain of the manga, comes back with a new plan, and the story follows the hero's party against her. There is no name entry: the game picks your companion's name from the birth month stored in the console. It was released only in Japan. This patch translates the whole game and redraws the pictures that carry lettering.

The first game has its own page: [Senkaiden: TV Animation Senkaiden Houshin Engi Yori (WonderSwan)](../senkaiden/README.md).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the game's text:** the whole script (5,883 script messages, 4,768 distinct English lines), battle messages, menus, shops, skill, item and character names, song names, the book entries and the other text tables (3,220 strings).
* **Pictures redrawn in English** in the original style: the title logo with its subtitle ("From the TV animation Senkaiden Houshin Engi"), the movie captions, the name banners, the place cards, the skill and status icons (now two-letter codes), the staff roll, the "SCANNING" banner of the Search skill, the weapon-upgrade badges (1 to 4), the link-play signs and the battle-mode stage cards.
* **The look:** the English is drawn with the game's own small 8x12 half-width letters (capitals are 9 pixels wide, lowercase 6), 24 letters to a line, so the layout stays close to the Japanese. In some places the English is smaller or plainer than the Japanese kanji it replaces because the boxes are fixed.
* **Names and wording:** names follow the VIZ English manga (Taikobo, Dakki, Taiitsu and the rest), and the names VIZ does not cover are romanised from the game's kana. I was shown 27 decision items with pictures and approved them; the main ones: the villain's title is "the Signpost of History"; the crow enemy is "Peeper Crow"; the sword is "Hito" (the object is "flying knife"); the two Yin princes are "Yin Jiao" and "Yin Hong"; the Ten Tenkun are joined Hepburn (Chotenkun, Entenkun ...); the characters who address Taikobo call him "Susu"; 霊穴 is a "spirit node"; "Sennin" is capitalised as a noun. **Technique and paope names are translated** (Myriad Flash, Smite Whip, Taboo Whip, Soul Banner, Unity Blast ...); only the sword (Hito) and a few person names keep romanised forms. The food shop writes its three meat dishes in lower case on purpose (meat bun, fried chick., grand feast) so the hint "meat is written in small letters" stays true. The shop currency is shown as "G" (the original draws 文).
* **Saves:** the patch keeps the game's save layout as in the Japanese version.
* **File size:** the patched image is the same 4 MiB as the original. I have not tried it on real hardware or a flash cartridge.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text (plain Shift-JIS in a script of bytecode, with the script spread over several banks), wrote the English, redrew the picture text and rebuilt the ROM with a builder that relocates the text where the English needs more room.
* The final build passed a full automated run of 9 checks: a static check that the catalogue reproduces the original bytes, a rendering sweep of every distinct English script message in its real window (default and widest player names; no overflow, no missing glyphs), a runtime detector over 68 saved states and random walks that found no Japanese text on the English build (its only hits are 3 strings of table data; the same detector finds 59,237 Japanese draws in 162 strings on the original), the attract loop, the staff roll, an inventory of the screens, a measured alignment audit of 39 screen pairs and 16 staff-roll pages, and a soak of 27 saved states and 2.43 million frames of random presses with no freeze. Every captured screen of the final build was reviewed for English and alignment (195 in the last review round).
* Seven independent reviewers read every English line of the script and the other tables against the Japanese; about 56 findings were fixed. A later pre-release read found technique names still romanised in a dozen lines; they were fixed and the whole run repeated.
* The 27 decision items were answered by me, 25 on 2026-11-28 and the last two (including Peeper Crow) on 2026-12-02.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and states in an emulator, not on real hardware, and nobody has played it to the end by hand.
* The real ending was not reached by play: the staff roll was reached by a test-only jump. Not seen at all: game over screens, a successful escape from battle, status-effect and EP-heal battle messages, link play with two units (the link screens are in English but were only seen with one unit set up by test, never in a real two-player game), the sell list with owned items, books with entries, the barracks (兵の詰め所) and the south forest, the reward box after a collapse, and the enemies "Yo Kai" and "Kyu Ko" (written split, one of the decision items).
* The class icon beside "LV:" was a single kanji (天) that the game does not explain; it is drawn "Hv" (Heaven) as a best reading, and its meaning is not proven. The status-code row (Bd, Sn, Sk, Cf, Pa, Bg) was not seen; the "Al" icon is a guess at the meaning of its kanji; and "Fe" and "Hv" were seen on the icon sheet but not in a real game situation.
* No hidden developer menu was found (ROM text searched; the sound test is an ordinary feature, reached by talking to the bell-ringing character). A scan of key combinations at power-on was not completed.

**Changelog**

* **v1.1**: fixes after the first release.
  * Battle: the list that names who a technique goes to is widened, so Tensho Ko, Ran'ei Ko and Raishinshi show in full, one per row. The battle start banner (VS. and the enemy names) now goes on two rows with the original indent and no longer breaks a word. The Search skill banner, which was still Japanese in 1.0, now reads SCANNING.
  * Menus: the status bar reads "LV up in"; the weapon-upgrade screen shows the numbers 1 to 4 in its badges (they were kanji); the staff roll uses one face per role on every page and writes K. Maruyama and D. Nakayama as initials in its pictures, as the rest of the roll does.
  * Link play: the character select title, the link sign, the co-op level plate and bars and the ERROR sign are in English. The battle-mode stage cards (Test of Skill to Showdown at Horai Island) are English and no longer garble the LEVEL header.
  * Layout: the upgrade box fits Raishinshi; item names no longer leave a space before the exclamation mark; the status row shows its dots centred; the staff-roll logo, save prompt and main menu are centred as in the original; two opening-movie captions are corrected.
  * Names and wording: the soul-housing paope is called Spirit Pearl; Violet Robe, Revival Orb, Lightning! and Hoshin are written the same way everywhere; the Hundred Spirit Flag has that name in all story text; Raishinshi's kick is Thunder Kick in its battle cries as in the skill list; the crow enemies are Peeper Crow (was Peeping Crow) and Rover Crow (was Wander Crow), the name the sister game Senkaiden uses.
  * The ROM footer checksum is now correct. The English script is otherwise the same as 1.0.
* **v1.0** (2026-11-28): first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* Names and terms: the VIZ Media English release of *Houshin Engi* (Hoshin Engi) and its official product copy, the English Wikipedia character list (which follows VIZ), and for the TV anime the English dub casts and episode titles recorded on Anime News Network and the dubbing wiki, with the project's own series notes shared with the sister game *Senkaiden*. Where a name had no English form I romanised it from the game's kana. I searched for another English translation of this game on 2026-11-27 (web searches in English and Japanese, cdromance, retrogametalk, gametranslate.us, the claims board): none found. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: the logo and its subtitle redrawn in English; "PUSH START" was already English

   ![Title screen: the logo and its subtitle redrawn in English; "PUSH START" was already English](images/01-title.png)

2. A place card in the town: "The Town of Hoyu"

   ![A place card in the town: "The Town of Hoyu"](images/02-town-card.png)

3. The food shop's greeting: "Welcome! This is the food shop. Will you buy something?"

   ![The food shop's greeting: "Welcome! This is the food shop. Will you buy something?"](images/03-food-shop-greeting.png)

4. The food shop's buy list: Item and Price, the dishes, "HP +1000, natural Doshi only" and the Money panel

   ![The food shop's buy list: Item and Price, the dishes, "HP +1000, natural Doshi only" and the Money panel](images/04-food-shop-buy-list.png)

5. The battle menu (Fight, Run, Team) with the Level, HP and EP panel (the two sides are different moments: the original picture shows its skill and item menu)

   ![The battle menu (Fight, Run, Team) with the Level, HP and EP panel (the two sides are different moments: the original picture shows its skill and item menu)](images/05-battle-menu.png)

6. New in 1.1: the list that names who a technique goes to is widened, so Tensho Ko, Ran'ei Ko and Raishinshi each fit on one row

   ![New in 1.1: the list that names who a technique goes to is widened, so Tensho Ko, Ran'ei Ko and Raishinshi each fit on one row](images/06-battle-target-list.png)

7. A battle message: "Tensho Ko gained EXP: 55"

   ![A battle message: "Tensho Ko gained EXP: 55"](images/07-battle-message.png)

8. English only, new in 1.1: the battle start banner on two rows, "VS. Kinko Seibo / Shadow", with no word broken

   ![English only, new in 1.1: the battle start banner on two rows, "VS. Kinko Seibo / Shadow", with no word broken](images/08-vs-banner-two-rows.png)

9. The staff roll (page 2): the headings are English and the pictures write the names as initials, "K. Maruyama" in 1.1

   ![The staff roll (page 2): the headings are English and the pictures write the names as initials, "K. Maruyama" in 1.1](images/09-staff-roll.png)

10. English only: a story scene in a throne room, "Hey, I was waiting. You can guess it's work."

   ![English only: a story scene in a throne room, "Hey, I was waiting. You can guess it's work."](images/10-throne-room.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Senkaiden Ni - TV Animation Senkaiden Houshin Engi Yori (Japan).wsc** (4,194,304 bytes, CRC32 `9F35D00F`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `senkaiden-ni-en-1.1.bps`; the result is 4,194,304 bytes and should be CRC32 DA2DC4B5.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `9F35D00F`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `senkaiden-ni-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/senkaiden-ni-v1.1).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* 115 technique names are 12 letters long, so on the battle skill list the last letter touches the Gd/Wi type icon (88 of them already touched it in Japanese). Item-list rows touch the frame and the hand cursor sits over the first letters, as in the original.
* The staff roll shows 7 names as an initial plus surname (Y. Hamada, M. Machida, Y. Nakano, H. Ushima, M. Iwamoto, K. Maruyama, D. Nakayama), and the 13 hidden staff messages name only the role, because the game gives no readings for the people's names.
* Saves from 1.0 keep working on 1.1 (the save layout is unchanged). A save state made on the Japanese ROM and loaded on the English build keeps some Japanese tiles until the game redraws them. A fresh game shows English.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
