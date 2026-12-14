# XI Little (WonderSwan Color) - AI English translation patch v1.1

**XI Little** (XI[sai]リトル) is a 2001 dice puzzle for the WonderSwan Color from Sony Computer Entertainment and Bandai, released only in Japan. It is the handheld entry in the series sold in English as Devil Dice (PlayStation): a small devil walks on and rolls large dice, groups of matching dice sink and vanish, and adding to a sinking group makes a chain. The modes are Trial, Battle, Dance and Puzzle, and there is no story. Most of the game was already in English. This patch translates what was left: the whole in-game manual, the 1 or 2 player choice, the colour names, the battery warning, and the password keyboard.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **The in-game manual:** every page, covering the rules, the game modes, the techniques, the guide to the dice (normal, wood, ice, stone and iron) and the guide to the buttons.
* **Menus and prompts:** the 1 Player / 2 Players choice, the five player colour names with their OK and Cancel labels, the Cancel label while waiting for a link partner, and the low-battery warning.
* **The password keyboard:** the 46 hiragana keys now show English letters and symbols (see "Typing a password from the Japanese game" below). The passwords themselves are unchanged.
* **Lettering:** English capitals are 7 pixels tall, the same height as the Japanese kana, with the same line thickness and shadow. Where English needed more room, I made the text box taller instead of making the letters smaller.
* **Voices:** the 58 spoken clips are left in Japanese.
* **File size:** the patched ROM is 4 MiB; the original is 2 MiB. I have not tried it on real hardware.

**My choices, in short** (I answered all 5 decision items on 2026-12-10; the full list is in the project's DECISIONS file)

* **Password keyboard:** English letters and symbols on the keys, with a conversion table (below) so a password written in Japanese can still be typed. Some letters are left out on purpose (c, o, s, u, v, w, x and z look like their capitals, and O, l, g and q are easy to mistake for other characters), so a password copied by hand cannot be misread.
* **The dots on a die:** called the "number" (the first scoring page of the manual says 数字, number), not "pips". It applies to all 10 manual pages that mention it.
* **Single edition:** I looked for a hidden developer menu by trying button combinations and found none, so there is one patch only.

**Changes from the original game**

* **Password keyboard:** the keys show Latin letters instead of hiragana. The same key position gives the same password as before.
* **Manual boxes:** on 24 pages the bottom edge of the text box sits lower than in the original, to give the English more lines.
* **No rule, number or screen was changed.** A save made on the Japanese game loaded in the English one and the reverse in emulator tests (name, colour and the Endless ranking checked); the save format is unchanged.

**Typing a password from the Japanese game**

The PASSWORD screen (OPTION, then LINK, then PASSWORD) takes 48 characters. A correct one starts a timed trial game or a puzzle stage. To type a password written in Japanese, press the English key shown under each hiragana in the table. The digits and the symbols after the hiragana keys are the same as before. "Key" is the key's place on the keyboard, counted along the rows from the top left (16 keys per row).

| Key | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Japanese | あ | い | う | え | お | か | き | く | け | こ | さ | し |
| English | `A` | `B` | `C` | `D` | `E` | `F` | `G` | `H` | `I` | `J` | `K` | `L` |

| Key | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Japanese | す | せ | そ | た | ち | つ | て | と | な | に | ぬ | ね |
| English | `M` | `N` | `P` | `Q` | `R` | `S` | `T` | `U` | `V` | `W` | `X` | `Y` |

| Key | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Japanese | の | は | ひ | ふ | へ | ほ | ま | み | む | め | も | や |
| English | `Z` | `a` | `b` | `d` | `e` | `f` | `^` | `h` | `i` | `>` | `m` | `n` |

| Key | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 |
|---|---|---|---|---|---|---|---|---|---|---|
| Japanese | ゆ | よ | ら | り | る | れ | ろ | わ | を | ん |
| English | `~` | `r` | `t` | `y` | `@` | `[` | `]` | `/` | `:` | `<` |

For example, `にて9ぬ てみ9` is typed as `WT9X Th9`. I checked it on screen: a 48-character password made on the original, typed on the English version by its English letters, was accepted (the NAME? entry screen came up), the same as on the original, and both fields showed the same keys. After a game started this way, a second screen shows a 20-character result code; I think it is for reporting a score, but I have not confirmed that, and it is not meant to be typed back.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text, translated everything, wrote the English text renderer and rebuilt the ROM.
* The final build passed all 14 automated checks:
  * the text: all 67 translated screens and 2,548 text cells decoded back out of the finished ROM and compared with the English, none still Japanese;
  * pictures: every translated screen drawn beside the original, plus 470 captured screens (menus, manual pages, battery, link and password screens), all reviewed;
  * a Japanese-text detector that logs every tile drawn during random play, with no Japanese reaching the screen (the same detector run on the original ROM finds 105 different Japanese glyphs, so it does see them);
  * the screen when idle at the title, the staff roll and the other end screens that exist, a text alignment check, and a 2.7 million frame soak test with no flags;
  * link play with two emulated consoles.
* One final review of the whole game compared the English with the Japanese and found one fault (a screen listed as not seen that does appear), which is fixed.

**What was not seen on screen** (please report anything odd)

* Three screens do not exist in the game: a message for an accepted password (a valid password starts the game directly), a final match result screen, and an ending (the staff roll is reached only from the manual's CREDIT page, and I saw it).
* CRUSHED GAME DATA and Endless level 99 were reached by editing save data, and NETWORK ERROR by breaking the emulated link.
* It was checked in an emulator, not on real hardware; link play used two bridged emulators.
* There is no debug menu or special edition: I searched for one with buttons only.

**Changelog**

* **v1.1** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.0. Testing covered startup only, without a physical console.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* Terms: the XI / Devil Dice series for the dice vocabulary.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen (already English in the original, so both halves match)

   ![Title screen (already English in the original, so both halves match)](images/01-title.png)

2. Choosing 1 or 2 players

   ![Choosing 1 or 2 players](images/02-players.png)

3. Manual: scoring

   ![Manual: scoring](images/03-manual-score.png)

4. Manual: the field-change gauge

   ![Manual: the field-change gauge](images/04-manual-dance.png)

5. Manual: the dice

   ![Manual: the dice](images/05-dice-guide.png)

6. Manual: the buttons

   ![Manual: the buttons](images/06-key-guide.png)

7. Choosing a player colour

   ![Choosing a player colour](images/07-color-select.png)

8. The password keyboard

   ![The password keyboard](images/08-password.png)

9. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/09-monochrome-startup.png)

**How to patch**

Apply the BPS file to the Japanese ROM **XI Little (Japan).wsc** (2,097,152 bytes, CRC32 `25E2BA75`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `xi-little-en-1.1.bps`; the result is 4,194,304 bytes and should be CRC32 D4B5AB3D.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `25E2BA75`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `xi-little-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/xi-little-v1.1).

**Known issues**

* The 58 voice clips are still Japanese.
* The manual pages change with one frame of tearing; the original does the same.
* It was not tested on real hardware.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Sony Computer Entertainment and Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
