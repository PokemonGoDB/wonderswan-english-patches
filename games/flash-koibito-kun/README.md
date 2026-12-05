# Flash Koibito-kun (WonderSwan Color) - AI English translation patch v1.0

**Flash Koibito-kun** (フラッシュ恋人クン) is an action puzzle game for the WonderSwan Color, released in Japan on 28 December 2000. It was developed by Koto, the studio Gunpei Yokoi founded after leaving Nintendo, and published by Kobunsha, the publisher of the photo weekly FLASH. Dumped out of the blue, the hero trains at the Love Dojo under a fox-masked master, then sets out with the cupid Shashamaru to win new sweethearts. Each courtship is a puzzle: you guide a stream of hearts along a path full of holes to the person you are wooing. It was released only in Japan. This patch translates the whole game.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the dialogue:** all 472 dialogue strings (1,656 pages of the two-line box), the four intro lines and the 30 ending messages.
* **Every picture text the game shows,** redrawn in English in the original's style: the title logo, the LOVE DOJO stage banners and the intro gate plaque, the shop and city signs, the DATA and profile screens, the score and result screens, the versus and continue screens, and the 32 opponent names.
* **Title logo:** `KOIBITO-KUN`, drawn as a new logo built like the original: blue slanted letters with a dark inner edge, a cream outline, a drop shadow and the winged stripes. FLASH, the heart and the pink bolt are the original's.
* **All capitals:** the game's font has no lowercase, and its capitals are the same size as the original kana, so the English is in capitals throughout.
* **Left in Japanese on purpose:** only the single decorative kanji 恋 ("love") on the fox master's forehead and on the dojo's wall hanging.
* **Saves:** nothing about saving was changed. A save made with the Japanese game continues in the English one, and the other way round (tested both ways).
* **File size:** the patched ROM is **2 MiB, the same size as the original**. I have not tried it on real hardware.

**My choices, in short** (I answered all 14 decision items on 2026-12-04, every recommendation approved, and asked for the redesigned logo)

* **Names:** the fox-masked master (仙人, "sage") is the `LOVE SAGE`. The opponents follow the Japanese readings (`SAKURA`, `AGEHA`, `SHINOBU`, `SEPTO`, `ALMA` and the rest). The modes are `IRONMAN`, `EXPERT`, `VS` and `KOIBITO`. 決定 is `OK` and 休み is `PAUSE`.
* **Speech:** two suitors are written as foreigners speaking comic broken Japanese. Their lines are softened into light broken English that doesn't mock an accent. Ageha keeps her cat-like `NYA~`.
* **Kept at the original's level:** Michiel's cheerful threats (`WANT A BEATING?`), Karen quoting `IMAGINE THERE'S NO HEAVEN` (a parody in the Japanese too), and the game's innuendo.

**Changes from the original game**

* **Text and pictures:** everything above is translated. No Japanese was left on any screen I reached apart from the 恋 kanji; the runtime detector found none on the English build, and on the original it flags the kana everywhere, so it can see them.
* **Where English is smaller than the Japanese:** the result panel's SCORE and TIME are one-line labels of 7-pixel letters (the kanji were 14), the title logo's letters are 27 pixels tall against 34, and some sign, lantern and continue-screen lettering is smaller than the kanji it replaces. I accepted these sizes.
* **The first intro line** is `LOVE DOJO! I AM / THE LOVE SAGE.`: the greeting before it didn't fit two lines of 16 letters.
* **No game code was changed** beyond what the English text and pictures need. No stage, score rule or save format was changed.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated the script, redrew the pictures in the original's style and rebuilt the ROM.
* The final build passed the automated checks (12 of 12):
  * all 502 strings drawn through the game's own text code with every letter logged (no findings);
  * a runtime detector over 936,000 frames with no kana or kanji drawn (the control run on the original flags its kana);
  * 98 screens from the screen list and 166 attract-mode screens looked at beside the original, for wording and for alignment;
  * a soak of random presses with no freezes.
* One independent review of the finished game found five points, all fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Stages 1 and 2 were cleared by play and stage 3 was started, but it couldn't be cleared, so the later stages were never seen on screen. Their dialogue was still drawn through the game's own text code, with every letter checked.
* The real ending and staff roll were not reached by play. The 30 ending messages were drawn through the game's real ending code with a test ROM.
* Game over by play (the continue screen was reached by a memory write), the link-cable PLEASE WAIT screen, and the versus TEAM / WIN / LOSE labels.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen with the new logo

   ![Title screen with the new logo](images/01-title.png)

2. Opponent select: Hibiki

   ![Opponent select: Hibiki](images/02-select.png)

3. Hibiki introduces herself

   ![Hibiki introduces herself](images/03-hibiki.png)

4. Hayato in the training dialogue

   ![Hayato in the training dialogue](images/04-hayato.png)

5. Yamato greets the player

   ![Yamato greets the player](images/05-yamato.png)

6. The fox-masked master, the Love Sage

   ![The fox-masked master, the Love Sage](images/06-love-sage.png)

7. Stage start banner

   ![Stage start banner](images/07-stage-start.png)

8. Puzzle in play

   ![Puzzle in play](images/08-puzzle.png)

9. Stage clear with score and time

   ![Stage clear with score and time](images/09-result.png)

10. City stage with the SHOP sign

   ![City stage with the SHOP sign](images/10-city-shop.png)

11. Continue or quit

   ![Continue or quit](images/11-continue.png)

12. DATA card with score and time

   ![DATA card with score and time](images/12-data-card.png)

13. Hibiki in the city

   ![Hibiki in the city](images/13-city-scene.png)

14. Graduating from Hell

   ![Graduating from Hell](images/14-hell.png)

15. The master's last words

   ![The master's last words](images/15-ending.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Flash Koibito-kun (Japan).wsc** (2,097,152 bytes, CRC32 `69D8D433`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `flash-koibito-kun-en-1.0.bps`; the result is 2,097,152 bytes and should be CRC32 1A2F155F.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `69D8D433`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `flash-koibito-kun-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/flash-koibito-kun-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Some picture lettering is smaller than the Japanese it replaces (see "Changes from the original game").

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
