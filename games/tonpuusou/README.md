# Tonpuusou (WonderSwan Color) - AI English translation patch v1.0

**Tonpuusou** (東風荘) is a riichi mahjong game from Bandai, released in Japan on 28 June 2001. It brings the well known Japanese online mahjong service of the same name to a handheld, with the computer playing the other seats. There are three tables: **Tong-Pu-Sou 1** is a short East-only game, **2** plays the East and South rounds, and **3** is three-player mahjong. You can play or just watch the computer players. It's a full game without any network: only its rating exchange and the national yakuman ranking used Bandai's Mobile WonderGate. This patch translates the whole game into English, and it fixes the freeze that made it look unplayable in many emulators.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The match:** the call buttons (Riichi, Tsumo, Ron, Chii, Pon, Kan, Pass), the wind markers, all 73 names of hands, limits and draws, and the score and result screens.
* **Menus and records:** mode select, options, your records and yakuman counts.
* **The help pages** on what a Rating is, and the **Author's Ramblings**, the pages in which the author of the PC service answers questions about it.
* **The staff credits.** The job titles were already in English; the names are now in English letters.
* **Everything online:** the phone and login screens, the rating download and upload, the yakuman ranking and 30 network error messages.
* **Pictures with text** are redrawn, including the brush title logo. The kanji on the mahjong tiles stay, as on real tiles.
* Leftover text and pictures that the game never shows are translated too.

**Two patches**

* **Standard** (`tonpuusou-en-1.0.bps`): the game as it was released, in English.
* **Unlocked** (`tonpuusou-en-unlocked-1.0.bps`): the same, with the Author's Ramblings and the staff credits open from the start. To see them, choose Options, Your Records, Author's Ramblings; the credits follow the last page. In the original the pages open only after 100 ranked games over the WonderGate, and the credits also need a recorded yakuman. Your records are not changed.

**My choices, in short**

* **Tong-Pu-Sou** in the game, because the game's own credits spell it that way. The release keeps the name Tonpuusou, which is how the ROM is listed.
* **Mahjong words:** Riichi, Tsumo, Ron, Dora, Chii, Pon, Kan, han, fu and Mangan stay as English-speaking players use them. Most hand names are in English, after the European Mahjong Association's rules.
* **Full-size letters:** the hand names are as tall as the Japanese, so some are short forms (listed below).
* **Rating**, not "Rate", for the player's strength number.

**Short hand names**

| In the game | Japanese | Full name |
|---|---|---|
| Closed Tsumo | 門前清模和 | Fully Concealed Hand |
| Pure Double | 一盃口 | Pure Double Sequence |
| Twice Pure | 二盃口 | Twice Pure Double Sequence |
| Mixed Triple | 三色同順 | Mixed Triple Sequence |
| Half Outside | 全帯 | Half Outside Hand |
| Full Outside | 純全帯 | Full Outside Hand |
| Honroutou | 混老頭 | All Terminals and Honors |
| Sanankou | 三暗刻 | Three Concealed Triplets |
| Shousangen | 小三元 | Little Three Dragons |
| Suuankou | 四暗刻 | Four Concealed Triplets |
| Suuankou Tanki | 四暗刻単騎 | Four Concealed Triplets, single wait |
| Pure Nine Gates | 九蓮9面待ち | Nine Gates, nine-sided wait |
| 13-Wait Orphans | 国士13面待ち | Thirteen Orphans, thirteen-sided wait |
| Nine Terminals | 九種倒牌 | Nine Terminals and Honors |

**Changes from the original game**

* **It no longer freezes in emulators.** In Mednafen, RetroArch's Beetle Cygne, BizHawk and MAME the original stops at the first menu choice. It waits for a voice clip that is timed by a hardware timer, and those emulators don't run that timer the way the console does. The patch sets the timer in the usual way. Play is otherwise the same.
* **100 and 110 fu are shown correctly.** The original had no picture for them and drew the wrong symbols.
* The counter word 回 after yakuman totals is gone, and the round marker reads E1 for East 1 and S1 for South 1.

**Playing online**

Bandai's WonderGate service closed long ago. [Swan Revival](https://swanrevival.com/)'s server answers both of the game's online features: the rating for Ranking Battle and the national yakuman ranking. I tested the standard patch against a private copy of that server, never the live one.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out the game's text and picture formats, wrote the English, redrew the lettering and rebuilt the ROM. The ROM stays 1 MiB.
* The final build passed all 10 automated checks. They include 208 screens played on both the Japanese and the English game and compared, random-button walks that look for leftover Japanese (none found; the same walks on the original do find it), 15 minutes of the idle title loop, and a long soak run without a freeze.
* Whole matches in all three formats were run on both games with the same button presses, and their score and result screens compared.
* A separate read-only Claude reviewer read the English against the Japanese. Everything it found was fixed.
* I answered 14 decision items, on names, terms and lettering, with pictures of the options.

**What was not seen on screen** (please report anything odd)

* **It was not tested on a real WonderSwan.** That includes the freeze fix, which was checked in emulators only.
* **No person has played it from start to finish.** Some rare hands, draws and scores were set in memory to reach their names, and 100 and 110 fu were shown the same way.
* **"Rating update failed. Retry?"** never appeared. Error 599 showed instead.
* **Online totals over 999** could not be shown, because the server and the cartridge stop there.
* **The Unlocked patch was not taken online.**
* Text and pictures the game never shows were checked in the ROM only.

**Changelog**

* **v1.0**: first public release (Standard and Unlocked).

**Sources consulted**

* Japanese text: the ROM itself. Mahjong terms: the European Mahjong Association's Riichi Rules and the project's shared mahjong word list.
* Release date and the game's three formats: Bandai's WonderGate software page and the game's 2001 promotional site (both archived).
* I searched for another English translation on 2026-12-15 and found none. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen, with the logo redrawn in the original's brush style

   ![Title screen, with the logo redrawn in the original's brush style](images/01-title.png)

2. Mode select

   ![Mode select](images/02-main-menu.png)

3. A match: the call buttons Riichi, Tsumo and Pass

   ![A match: the call buttons Riichi, Tsumo and Pass](images/03-call-buttons.png)

4. Payments after a hand

   ![Payments after a hand](images/04-payments.png)

5. Results of a four-player match

   ![Results of a four-player match](images/05-results.png)

6. Results of a three-player match (Tong-Pu-Sou 3)

   ![Results of a three-player match (Tong-Pu-Sou 3)](images/06-three-player.png)

7. The three tables of Ranking Battle

   ![The three tables of Ranking Battle](images/07-ranking-battle.png)

8. Options

   ![Options](images/08-options.png)

9. Help: What's a Rating?

   ![Help: What's a Rating?](images/09-rating-help.png)

10. Author's Ramblings

   ![Author's Ramblings](images/10-author-pages.png)

11. Rating downloaded over the WonderGate

   ![Rating downloaded over the WonderGate](images/11-rating-download.png)

12. National yakuman ranking, filled with test names

   ![National yakuman ranking, filled with test names](images/12-yakuman-ranking.png)

13. Staff credits

   ![Staff credits](images/13-credits.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Tonpuusou (Japan).wsc** (1,048,576 bytes, CRC32 `47659B2C`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS.

* Standard: `tonpuusou-en-1.0.bps`; the result should be CRC32 `B7BD8C9C` (1,048,576 bytes).
* Unlocked: `tonpuusou-en-unlocked-1.0.bps`; the result should be CRC32 `653B50CD` (1,048,576 bytes).

Keep the .wsc extension. The game also runs on the original black-and-white WonderSwan. You must provide your own copy of the original Japanese game. The patch only fits this dump; another revision is refused or gives a wrong result.

**Download:** `tonpuusou-en-1.0.bps`, `tonpuusou-en-unlocked-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/tonpuusou-v1.0).

**Known issues**

* Some staff names could be read in more than one way, and no source confirms them. The least certain are Katsunori Azuma, Hiroshi Yamamoto, Kumi Hosaka, Katsuma Otoshi, Toru Konno, Yasunobu Okubo and Masao Yamamoto.
* As in the original, help text runs over the character art, and there is a thin strip beside the count box in the online ranking.
* The save format is unchanged, but save states made on the Japanese ROM keep Japanese pictures until the screen is redrawn. Start from power-on.

**Technical notes (for the curious)**

* The game has no developer menu or stage select (I searched for one).
* The voice driver sets the horizontal-blank timer to reload at 1 without setting its enable bit. The console still fires it on every line; the emulators above did not.
* Each patch, applied to the original, gives the tested build byte for byte (checked with two separate patchers).

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
