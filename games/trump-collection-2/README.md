# Trump Collection 2 (WonderSwan) - AI English translation patch v1.0

**Trump Collection 2** (トランプコレクション2 ボトムアップ的世界一周の旅) is Bottom Up's second set of card games for the WonderSwan, released only in Japan in 2000. "Trump" is the Japanese word for playing cards. Camlin enters a card tournament and travels through ten countries, playing Dobon, Sevens, Memory and Speed and collecting 50 souvenirs on the way. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the opening story, the menus and speech bubbles, the prize dialogue, the opponents' names and the credits.
* **The item guide:** the names and descriptions of all 50 souvenirs.
* **Pictures with Japanese lettering, redrawn:** the title logo, the tournament poster, the menus, the rule options, the control help for Speed, and the words that fly across the table in play (PASS!, REVERSE, 1 LEFT!!).
* **Lettering:** the guide and the bubbles fit their original boxes. The patched ROM is the same size as the original, 512 KiB.

**My choices, in short** (I answered all 3 decision items on 2026-12-10; the full list is in the project's DECISIONS file)

* **The title logo** uses upright letters. The Japanese logo is slightly slanted.
* **"Trump" stays** in the title and the story, as in the logo the game already had in English.
* **Memory** is the name of the pairs game, because "Concentration" doesn't fit the menus.
* **The ending keeps its own English.** The last page was already in English in the Japanese game, odd grammar and all ("AND BECOMED TRUMP MASTER!"), so I left it exactly as it was.
* **The opponents** keep their names without honorifics. Four souvenirs have short names because the full ones don't fit: Paris Arch (the Arc de Triomphe), St Peter's, Banquet and Kung Fu.

**Changes from the original game**

* **No rule or number was changed.**
* The credits' "EXECTIVE PRODUCER" is corrected to EXECUTIVE.
* Some picture lettering is a little smaller or thinner than the Japanese, because the English words are longer.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated everything from the Japanese, redrew the pictures and rebuilt the ROM.
* The final build passed its automated checks:
  * all 50 item descriptions drawn in the guide and compared with how they should look;
  * a detector that looks for Japanese text during random play found none (the same test on the original finds it);
  * every screen captured beside the original and looked at, the opening demo, the ending and credits, an alignment check, and a random-press soak of almost 12 million frames.
* A review of the whole game against the Japanese was done, and its findings were fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest from start to finish.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The ending takes about 1,200 wins at Speed. It and the credits were reached by changing the game's memory.
* The DOBON BONUS call-out is in the game, but I never saw the game use it. It was checked only by forcing it on screen.
* Saving was tested in an emulator only, with a workaround for how that emulator stores saves. I haven't tested whether saves carry over from the Japanese version.
* I found no debug menu. One hidden combination exists: holding Y1, Y2, Y3 and Y4 together in Speed deals the cards again.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-title-menu.png)

3. Choosing a game

   ![Choosing a game](images/03-game-list.png)

4. World Tour menu

   ![World Tour menu](images/04-hub.png)

5. Choosing an opponent

   ![Choosing an opponent](images/05-opponent.png)

6. Dobon

   ![Dobon](images/06-dobon.png)

7. Item guide

   ![Item guide](images/07-item-guide.png)

8. A new souvenir

   ![A new souvenir](images/08-prize-page.png)

9. Sevens rule options

   ![Sevens rule options](images/09-options.png)

10. Save prompt

   ![Save prompt](images/10-save-prompt.png)

11. Credits

   ![Credits](images/11-credits.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Trump Collection 2 - Bottom-Up Teki Sekaiisshuu no Tabi (Japan).ws** (524,288 bytes, CRC32 `A18AA7AF`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `trump-collection-2-en-1.0.bps`; the result is 524,288 bytes and should be CRC32 80D16744.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `A18AA7AF`). ROM lists also name a "Rev 1" dump (CRC32 `64AAF392`), and the patch won't apply to that one. I could not test the result on real hardware or flash cartridges.

**Download:** `trump-collection-2-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/trump-collection-2-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bottom Up.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
