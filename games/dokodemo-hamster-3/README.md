# Dokodemo Hamster 3 - Odekake Saffron (WonderSwan Color) - AI English translation patch v1.0

**Dokodemo Hamster 3: Odekake Saffron** (どこでもハムスター3 おでかけサフラン) is Bec's December 2000 virtual pet for the WonderSwan Color, released only in Japan. A baby hamster lives with you in real time. You name it, feed it, teach it words, draw pictures and decorate its room, and this time you can take it out to the forests to meet its friends. There are three mini-games and a hamster shrine that tells your fortune. This patch translates the whole game into English. For the first WonderSwan game, see the [Dokodemo Hamster page](../dokodemo-hamster/README.md).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** everything your hamster and its friends say, the menus, the dictionary of words your hamster knows, the fortunes, the three mini-games, the drawing program, the link cable messages and the closing credits.
* **Pictures with Japanese lettering, redrawn in the original style:** the title logo, the banners (GAME START!, CLEAR!, TIME UP! and so on), the shrine, the map and race signs, and the fortune labels.
* **Names and taught words up to 12 letters:** you type them on an English letter grid, with capitals, small letters, numbers and symbols.
* **Text the game never shows:** about 600 lines on the cartridge, including a set of holiday greetings, are never read by the game as far as I could find. They're translated anyway.
* **File size:** the patched ROM is the same size as the original, 2 MiB. I have not tried it on real hardware.

**My choices, in short** (I answered all the decision items on 2026-12-09; the full list is in the project's DECISIONS file)

* **Baby talk:** the hamster's でちゅ (dechu) becomes a light "chu", in about one sentence in two or three.
* **The hamster children's names** stay as they sound in Japanese (Kyabe, Chiko, Kyuri, Rin, Kurumi, Gookie and so on). Two of them end their sentences with a catchphrase, so Caro says ", 'kay" and Nibo says ", y'know", but less often than in Japanese.
* **Holidays** use their usual English names. Setsubun and Tanabata keep their Japanese names, because the lines explain them.
* **Two softened lines:** the hamster's scolding when you teach it a body part says "naughty" where the Japanese is closer to "pervert", and one character profile reads "Not nice!" for a similar word.

**Changes from the original game**

* **Longer names:** 12 letters, kept in the same save space as the original's names.
* **Answer menus** drop the dot before each choice, so that long words fit.
* **Saves:** a Japanese save loads, but it keeps the Japanese words and names already in it. I recommend starting a new game.
* **Linking with a Japanese copy:** pictures can be sent both ways, but an English picture's title shows as scrambled letters on the Japanese copy. The picture itself loads fine.
* **No rule or number was changed.**

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated everything from the Japanese, built an English text renderer, redrew the pictures and rebuilt the ROM.
* The final build passed its automated checks:
  * the text and pointers: 1,029 text units and every reference to them;
  * a test that draws 1,314 pieces of text and measures every letter, with nothing cut off;
  * a detector that logs every letter drawn during play, about 530,000 of them, which found no Japanese (the same test on the original finds it);
  * the attract loop, 116 screens captured and compared with the original, an alignment check, and a random-press soak from nine points in the game.
* Link play was tested on two linked emulators: English with English, English with Japanese in both directions, pulled cables, and cancelling part-way.
* Independent reviews read the English against the Japanese and the finished game against the original; every fault they found was fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest from start to finish.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The lines the game never shows could not be seen in play.
* The start sign in the hamster race is mostly hidden behind the wheel, in the original too; its lettering was checked in the game's memory.
* I didn't look at days past 9,999, the list of pictures on the receiving console after a cancelled transfer, or the message for a completely full dictionary.
* I found no ending, debug menu or hidden extra.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* The hamster's voice and the series' terms follow the [Dokodemo Hamster patch](../dokodemo-hamster/README.md).
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. First greeting

   ![First greeting](images/02-greeting.png)

3. Name entry

   ![Name entry](images/03-name-grid.png)

4. The hamster's room

   ![The hamster's room](images/04-room.png)

5. Talk menu

   ![Talk menu](images/05-talk.png)

6. Food menu

   ![Food menu](images/06-food.png)

7. Status screen

   ![Status screen](images/07-status.png)

8. Drawing

   ![Drawing](images/08-draw.png)

9. Going out: the East Forest

   ![Going out: the East Forest](images/09-map.png)

10. Ham Puzzle

   ![Ham Puzzle](images/10-game-start-banner.png)

11. The hamster shrine

   ![The hamster shrine](images/11-shrine.png)

12. Puzzle instructions

   ![Puzzle instructions](images/12-puzzle.png)

13. Turning the game off

   ![Turning the game off](images/13-power-off.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Dokodemo Hamster 3 - Odekake Saffron (Japan).wsc** (2,097,152 bytes, CRC32 `93E19F13`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `dokodemo-hamster-3-en-1.0.bps`; the result is 2,097,152 bytes and should be CRC32 E8E7E7C8.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `93E19F13`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `dokodemo-hamster-3-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/dokodemo-hamster-3-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bec.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
