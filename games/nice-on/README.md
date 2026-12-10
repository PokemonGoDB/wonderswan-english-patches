# Nice On (WonderSwan) - AI English translation patch v1.0

**Nice On** (ナイスオン) is Sammy's 1999 golf game for the WonderSwan, released only in Japan. It has 18 holes and five ways to play them. Besides ordinary stroke and match play, there is Client Play, where you entertain an important client who keeps ordering you to play badly; Penalty Play, where the winner of a contest takes something away from the loser; Team Play; and Ghost Play, where you play against your own saved holes. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Everything, and all of it is pictures.** The game has no text or font of its own: every Japanese word is drawn as art, so every English word is redrawn to match.
* **Menus and screens:** all the menus, the player and team screens, the hole information, the scorecards, the caddy's boxes, the link screens and the Ghost Play save question.
* **Client Play:** the client's lines, all 20 orders and the order results.
* **The title logo**, redrawn as NICE ON in the same bouncing brush style.
* The shot results (such as BIRDIE), the number displays and the staff roll were already in English.
* **File size:** the patched ROM is the same size as the original, 1 MiB. I have not tried it on real hardware.

**My choices, in short** (I answered all 12 decision items on 2026-12-09; the full list is in the project's DECISIONS file)

* **Client Play** is 接待 (settai), the Japanese custom of entertaining a business client, here over a round of golf.
* **The six golfers** are jokes on real players and keep the names as the Japanese spells them: Tiger Kids, Kuregure Moman, Chuck Nicola, Dumbo Ozaki, Itao Ooki and Shigeki Haruyama.
* **"Let's do business!"** is what a happy client says at the end. The Japanese says they will do business with your company.
* **On the hole screen,** the distance left is "TO GO" and the stroke count is "1 Shot", "2 Shot" and so on, because there's no room for longer words.

**Changes from the original game**

* **Nothing in how the game plays was changed.** Only the pictures are different, and saves work as before.
* **You can link with a Japanese copy:** each console shows its own language.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its pictures, translated every one from the Japanese, redrew them in the original style and rebuilt the ROM.
* The final build passed its automated checks:
  * every redrawn screen matches what was built, with no line too wide for its place;
  * a detector that looks for the original's Japanese lettering during random play found none (the same test on the original finds it);
  * 241 screens captured and compared with the original, the staff roll, an alignment check, and a random-press soak of about 10 hours of game time.
* Link play was tested on two linked emulators: English with English, and English with Japanese.
* An independent review of the whole game found no faults, and later changes were checked on enlarged pictures beside the original.

**What was not seen on screen** (please report anything odd)

* **No human playtest from start to finish.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* Some holes and screens were forced to appear instead of being reached by playing. That includes the "Is this OK?" boxes, which the game never showed in any mode I tried.
* Not every link mode was played to its end between an English and a Japanese copy.
* If the link cable comes out, the waiting console simply stays where it is. That's what the original's code does too.
* I found no debug menu or hidden extra.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Mode menu

   ![Mode menu](images/02-mode-menu.png)

3. Normal Play menu

   ![Normal Play menu](images/03-normal-menu.png)

4. Client Play menu

   ![Client Play menu](images/04-client-menu.png)

5. The client's greeting

   ![The client's greeting](images/05-greeting.png)

6. One of the client's orders

   ![One of the client's orders](images/06-client-order.png)

7. On the tee

   ![On the tee](images/07-hole-hud.png)

8. Hole information

   ![Hole information](images/08-course-info.png)

9. Scorecard

   ![Scorecard](images/09-scorecard.png)

10. Penalty Play: choosing a condition

   ![Penalty Play: choosing a condition](images/10-caddy-conditions.png)

11. A good shot in a two-player round

   ![A good shot in a two-player round](images/11-speech-bubble.png)

12. Saving a hole for Ghost Play

   ![Saving a hole for Ghost Play](images/12-ghost-prompt.png)

13. Link mode

   ![Link mode](images/13-link-mode.png)

14. Choosing an opponent

   ![Choosing an opponent](images/14-opponent-select.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Nice On (Japan).ws** (1,048,576 bytes, CRC32 `B5DBCF12`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `nice-on-en-1.0.bps`; the result is 1,048,576 bytes and should be CRC32 19CB8669.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `B5DBCF12`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `nice-on-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/nice-on-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Sammy.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
