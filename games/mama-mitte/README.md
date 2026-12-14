# mama Mitte (WonderSwan Color) - AI English translation patch v1.1

**mama Mitte** (ママミッテ) is a WonderSwan Color health and baby-care program from Tanita, licensed by Bandai, released only in Japan. It was sold as a set with a Tanita body-fat scale and a special SwanCrystal: you hold the console over the scale and your weight and body fat are sent to it by infrared. The program is meant for a woman before, during and after pregnancy, and for her family. It has a weighing mode, a birth and childcare encyclopedia of 459 articles, measurement data with graphs, exercises, a calendar of family events and customs, user settings, mini-games, and a toy box room that you fill with points from daily weighing. There is no story. This patch translates the whole program into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

## mama Mitte Emulator edition

Choose the Emulator patch that matches your Japanese program revision (A or D). Apply it directly to that clean program. Use a WonderSwan Color or SwanCrystal emulator with 32 KiB SRAM and a cartridge clock. Start a fresh save for this edition, keep its SRAM and clock files together, and check the date on first use. The test build of Beetle seeds the clock from the computer, and ares initially showed January 1, 2002. Clock behavior depends on the emulator.

This edition fixes a hang at Set Clock, keeps user profiles across restarts and restores the menu after registration. It also fixes a blank startup on the tested ares SwanCrystal profile. The original Standard and Original Console Check editions are unchanged. The Emulator edition replaces the flash save protocol and is intended for emulation only. No readings are simulated. The tested emulators lack the Tanita infrared scale link. If you try to measure, use Quit on the device error screen to return to the menu.

**What's translated**

* **Everything with text:** all menus, the encyclopedia, tips, exercises, messages, the calendar, the graphs and the picture labels.
* **Pictures with text:** the banners, buttons, guide legends, name-entry grids, fetal-size glyphs, the start-up screen and the name on the Oshichiya naming paper (ゆか is now "Yuka"). All are redrawn in the original style.
* **Names:** player and child names are typed on a Latin letter grid, up to 6 letters for you and 4 for others. Name entry opens on the English grid; the kana grids are still one key away.
* **Lettering:** the English letters are the same height as the Japanese. Narrow columns use short forms (Fat %, Target wt, Pre-preg wt); prompts and articles use full words.
* **File size:** the patched ROM is 2 MiB; the original is 1 MiB. The English text and a new variable-width font sit in the added half. I have not tried it on real hardware.

**My choices, in short** (I answered all 5 decision items on 2026-12-10 and 2026-12-11; the full list is in the project's DECISIONS file)

* **Old medical advice:** the encyclopedia was written around 2000, and some of its advice is out of date. The articles are translated as written, and 31 of them get one extra last page with a Translator Note (see below).
* **Body-fat rating:** Underfat / Healthy / Overfat / Obese, the words Tanita prints on its English scales.
* **お食い初め (Okuizome):** called "First Meal Ceremony" everywhere, with the word Okuizome given once in its own article. Setsubun, Tanabata, Shichi-Go-San and Oshichiya keep their Japanese names.
* **Smaller items:** the exercise classes use the association's own English names (Maternitybics, Afterbics, Babybics, "Japan Maternitybics Assn."). The modes are Maternity / Postpartum / Child / Family, and ママ is "Mom". Temperatures are written "36.5 C", because the font has no degree sign. "Hemorrhoids" is used everywhere, with "Piles" only where a title box is too narrow. Warning boxes say "Be careful!". Credits use Western name order (Dr. Masao Nakabayashi).
* **The console check** is skipped by Standard and Emulator. Original Console Check keeps the requirement for a special SwanCrystal.

**Changes from the original game**

* **Console check skipped (Standard and Emulator):** the original cartridge refuses to start on a normal WonderSwan Color. At power-on it checks two words in the console's internal EEPROM, which only the special "mama Mitte SwanCrystal" (ママミッテ用スワンクリスタル) carries. If they are missing, it shows a screen asking for that console and halts. The Standard edition skips both checks (7 bytes differ from the other edition, including the checksum), so it runs on a normal console or in an emulator. The Original Console Check edition keeps both checks. On a normal console it shows the warning in English ("This cartridge is software only for "mama Mitte". Please start it with the "SwanCrystal for mama Mitte".") and stops, just like the Japanese game.
* **Translator Notes:** 31 encyclopedia articles with out-of-date advice now end with one extra page: "Translator Note: This advice is from about the year 2000. Please ask your doctor about current guidance." They cover caffeine, weight gain, toxemia, when to start exercising, formula and weaning, vaccinations, and first aid. The articles' own text is unchanged. Short tips cannot take an extra page, so they are not marked.
* **The medical wording is translated accurately**, numbers included. Old terms are kept as the game uses them ("toxemia of pregnancy", not today's "preeclampsia"). Nothing was changed silently: the two changes above are the only things added to or removed from the game.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text, translated everything, wrote the English text renderer and redrew the pictures, then rebuilt the ROM for both revisions.
* The final build passed the automated checks:
  * the text: 2,546 strings read back out of the finished ROM and compared with the English, none still Japanese;
  * pictures: every menu and screen route captured beside the original and reviewed;
  * a Japanese-text detector that logs every tile drawn while the program runs, plus the idle screens;
  * a 2.88 million frame soak test from 16 saved states. Its only 2 flags were the scale's "Connecting" retry loop, which the original has too.
* Screens that normal play rarely reaches (calendar events, Rev D screens, the Translator Notes on both revisions) were brought up by setting the date or memory in the emulator and checked on screen. The Oshichiya name on the naming paper was found and redrawn this way.
* One final review of the whole game compared the English with the Japanese and found two faults, both fixed: one text box where the angel picture covered the start of two lines, and the start-up warning picture, which was still in Japanese.

**What was not seen on screen** (please report anything odd)

* Sound, precise timing and physical hardware remain unverified. The original flash protocol needs special hardware support. Profile saving and reloading were tested in the Emulator edition.
* Names typed in Japanese kana by a player: only Latin names were tested. Kana names show as typed.
* Some things exist in the ROM but the program never shows them (checked in the code): the Minor Ailments banner, two other banners, one calendar bubble (its twin, with the same text, was seen) and the mini-game title "Eye Drops from Upstairs".

**Changelog**

* **v1.1** (2026-12-14) — Added separate Emulator patches for Rev A and Rev D. They fix the Set Clock hang and let you save profiles using 32 KiB SRAM and a cartridge clock. The four hardware patches are unchanged. Codex made this update. Tested with Beetle and ares, including ares in SwanCrystal mode. No physical device test.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself (both revisions).
* Terms: Tanita's English scale words for the body-fat rating, and the Maternitybics association's own English logo on the game's Supervised by screen.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Startup on a normal console and the Emulator edition title

   ![Title screen](images/00-title.png)

2. Main menu

   ![Main menu](images/01-main-menu.png)

3. Calendar: the First Meal Ceremony

   ![Calendar: the First Meal Ceremony](images/02-calendar-event.png)

4. Calendar: the Oshichiya naming paper (the test save has no child name, so the name in the message is blank in both)

   ![Calendar: the Oshichiya naming paper (the test save has no child name, so the name in the message is blank in both)](images/03-oshichiya-name.png)

5. Encyclopedia: an article

   ![Encyclopedia: an article](images/04-encyclopedia-article.png)

6. Guest weighing: the result

   ![Guest weighing: the result](images/05-guest-weighing.png)

7. Pregnancy weight-gain graph after weighing

   ![Pregnancy weight-gain graph after weighing](images/06-weight-gain-graph.png)

8. Advice after weighing

   ![Advice after weighing](images/07-weighing-advice.png)

9. Starting on a normal WonderSwan Color without the special SwanCrystal: the original (left) stops at its Japanese warning; the Standard edition reaches the title

   ![Starting on a normal WonderSwan Color without the special SwanCrystal: the original (left) stops at its Japanese warning; the Standard edition reaches the title](images/08-normal-console-start.png)

**How to patch**

Apply a BPS file to your Japanese ROM in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. There are two ROM revisions, and each one has its own patches: Rev A is **mama Mitte (Japan) (Program).wsc** and Rev D is **mama Mitte (Japan) (Rev D) (Program).wsc**, both 1,048,576 bytes. Check your ROM's CRC32 first, then use the line for it:

* Rev A (CRC32 F366172E): `mama-mitte-en-1.0.bps`, the result should be CRC32 A0BB601D. Original Console Check: `mama-mitte-console-check-en-1.0.bps`, result 2D1450CD. **Emulator** `mama-mitte-emulator-en-1.1.bps` → `595E131D`.
* Rev D (CRC32 867A8A3F): `mama-mitte-rev-d-en-1.0.bps`, the result should be CRC32 0AD9955B. Original Console Check: `mama-mitte-rev-d-console-check-en-1.0.bps`, result 2B7AFCBE. **Emulator** `mama-mitte-rev-d-emulator-en-1.1.bps` → `FAD93D11`.

For emulation, use the dedicated 1.1 file for your revision. Standard 1.0 and Original Console Check 1.0 use cartridge flash and may hang when you confirm the clock in an emulator. Original Console Check also requires the special console. Each output is 2,097,152 bytes.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. Each patch only fits the dump named above; the other revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** the six `.bps` files on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/mama-mitte-v1.1).

**Known issues**

* The impedance unit symbol (Omega) is the original glyph.
* Names typed in Japanese in a saved record show as they were typed.
* The scale's infrared link could not be tested with a real scale; weighing was tested in the emulator with a simulated scale.
* It was not tested on real hardware.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original program: Tanita, licensed by Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
