# WonderSwan Handy Sonar (WonderSwan) - AI English translation patch v1.0

**WonderSwan Handy Sonar** (ワンダースワンハンディーソナー) is Bandai's 1999 cartridge for a pocket fishing sonar, released only in Japan. With the sonar unit attached, the WonderSwan becomes a fish finder that shows depth, the bottom and fish echoes, in landscape or held upright. The cartridge also holds a fish guide with 120 fish pages, searchable by name, by water or by silhouette, and a tide table for ports all around Japan. This patch translates the whole cartridge into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the 120 fish pages (name, season, fishing spots and the body text), name search, water search (sea and fresh water, with the place lists), silhouette search, the tide table (regions, ports, the warning screen, date entry and the High/Low results) and the menus.
* **Pictures with Japanese lettering, redrawn in the original style:** the title line and banner, the main menu (Fish Finder, Fish Guide, Tide Table), the region and port headings and names, and the sonar button bar (DPTH, AU/TO, MAG, STOP, SPD, BED, FISH MARK, EXIT) in both the landscape and the upright layout.
* **Fish names:** the usual English name where one exists; Japanese names (Iwana char, Amago, Yamame, Herabuna, Tanago and others) where English has no single name for the fish.
* **Lettering:** the fish text uses a new proportional English font so the full text fits on each page. The fish drawings, the digits and the sonar echo graphics are unchanged.
* **File size:** the patched ROM is the same size as the original, 1 MiB. I have not tried it on real hardware.

**My choices, in short** (I answered all 17 decision items on 2026-12-10; the full list is in the project's DECISIONS file)

* **Title screen:** the small line reads "Portable Fish Finder", and the banner reads WONDERSWAN HANDY SONAR.
* **Name search:** one cell per letter A to Z instead of the original's nine kana groups. Letters with no fish (Q, U, V, X, Z) are greyed out, and the name lists are in alphabetical order.
* **Sonar labels:** short forms that fit the small buttons. AU/TO is split over two lines like the original's オート, and BED (the sea bed) is written sideways to keep the whole word.
* **Tide table:** the date is written year first, with High and Low for the two tides. The warning names the Japan Coast Guard, whose tide tables the original tells you to use.

**Changes from the original game**

* **Letter size:** the fish text is in a smaller proportional font than the original's kana, so that the English fits.
* **Headings:** the region and fish-page headings are centred; the original left-aligned them.
* **Small timing differences:** the fish page body finishes drawing 3 frames later than the original, and closing the Water or Shape search menu shows a plain grey frame for about 4 frames.
* **No rule, number or screen was changed.** The game saves nothing, so there are no saves to carry over.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated and redrew everything, built the English text renderer and rebuilt the ROM.
* The final build passed all 8 automated checks that apply (the game has no ending):
  * the text: 605 dictionary strings and 360 source strings with no Japanese left, and a fresh build from the original equal to the release byte for byte;
  * a sweep of 992 text boxes drawn on screen, every flag looked at;
  * a Japanese-text detector that logs every tile drawn, run over 97 random walks (629,662 frames) with no Japanese reaching the screen (the control run on the original finds its Japanese);
  * the attract loop seen idle in English, and 193 inventory screens reviewed for English and alignment.
* The tide table gives the same times as the original: 60 of 60 tide results, from 1998 to 2050, match the original digit for digit, and every letter and water list opens the right fish.
* One final review compared the fish texts with the Japanese and found three faults, all fixed.

**What was not seen on screen** (please report anything odd)

* **The sonar with a real sonar unit.** The unit cannot be attached to an emulator, so the sonar screen was checked with depth and echo values fed into memory. Without the unit the game draws no error message.
* It was checked in an emulator with scripted routes and saved states, not on real hardware. Sound wasn't listened to.
* Eight wide fish pages and 20 fish that are in no list were opened only by setting memory; the 20 cannot be reached with the buttons in the original either.
* The date entry at the very first and last years was checked only through the tide results.
* Of the 120 fish texts, the final review read 34 again against the Japanese; the rest were checked when they were translated.
* There is no debug menu or special edition: I searched for one.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Fish names: common English names, with the Japanese name where no single English one exists.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-main-menu.png)

3. A fish page

   ![A fish page](images/03-fish-page.png)

4. Name search: the A to Z grid

   ![Name search: the A to Z grid](images/04-name-search-grid.png)

5. Name list

   ![Name list](images/05-name-list.png)

6. Water search

   ![Water search](images/06-water-quality-menu.png)

7. Silhouette search

   ![Silhouette search](images/07-silhouette-search.png)

8. Tide table: region list

   ![Tide table: region list](images/08-tide-region-list.png)

9. Tide table: port list

   ![Tide table: port list](images/09-port-list.png)

10. Tide table warning

   ![Tide table warning](images/10-tide-disclaimer.png)

11. Tide result

   ![Tide result](images/11-tide-result.png)

12. Sonar screen with the button bar

   ![Sonar screen with the button bar](images/12-sonar-screen.png)

**How to patch**

Apply the BPS file to the Japanese ROM **WonderSwan Handy Sonar (Japan).ws** (1,048,576 bytes, CRC32 `2AB9852D`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `handy-sonar-en-1.0.bps`; the result is 1,048,576 bytes and should be CRC32 EC6DAC77.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `2AB9852D`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `handy-sonar-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/handy-sonar-v1.0).

**Known issues**

* The sonar itself has not been used with a real sonar unit (see "What was not seen on screen"). If you have one and find leftover Japanese or anything broken, please tell me where it happened.
* The bottom row of the name and place lists has no room for the tails of g, p and y; they are cut by the frame, as the original's frame cuts its own letters.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
