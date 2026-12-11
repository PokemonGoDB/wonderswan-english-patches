# Trump Collection (WonderSwan) - AI English translation patch v1.0

**Trump Collection** (トランプコレクション ボトムアップ的トランプ生活) is Bottom Up's first set of card games for the WonderSwan, released only in Japan in 1999. "Trump" is the Japanese word for playing cards. You've just bought your dream house and there's nothing in it, so you enter a card tournament and win the furniture: Daifugo, Page One, poker and blackjack against more than twenty opponents, for 53 prizes. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the opening story, the menus, the tournament chairman's lines, the names of all 53 prizes, the opponents' names, the endings and the credits.
* **Pictures with Japanese lettering, redrawn:** almost everything in this game is a picture, so that means the title logo, the tournament sign, the menus, the rule screens, the control help, the Daifugo rank plates and the words that pop up in play (START!, REVOLUTION, LUCKY!).
* **Lettering:** the game's own letters had no lowercase, so I added a set for the story, the chairman and the prize names. The patched ROM is the same size as the original, 512 KiB.

**My choices, in short** (I answered all 7 decision items on 2026-12-10; the full list is in the project's DECISIONS file)

* **The title logo** is drawn to match the one in our Trump Collection 2 patch.
* **"Trump" stays** in the title and the story, as in the logo the game already had in English. The menu command that takes you to the games reads CARDS.
* **Joke prize names are plain.** Several prizes are puns or spoofs, such as a down quilt that moos and a Tamagotchi spoof. They have clear English names instead (Down futon, Potechi).
* **The programmer's name** is Ko Ohira, the reading Trump Collection 2 gives. This game prints it only in kanji.
* **The opponents** keep their names without honorifics.

**Changes from the original game**

* **No rule or number was changed.**
* Some wording is shortened to fit, such as MAMA: +100 EXP for Bunny Mama's gift.
* Some picture lettering is a little smaller or thinner than the Japanese, because the English words are longer.

**Unlock code**

* This one is in the original game too. On the list of card games, point at Daifugo and hold **START, A and right** together until the opponent screen appears. Every opponent is then available.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated everything from the Japanese, redrew the pictures and rebuilt the ROM.
* The final build passed its automated checks:
  * 763 screens captured beside the original, from the opening to the credits, and looked at;
  * a detector that looks for Japanese text during random play and the opening demo found none (the same test on the original finds it);
  * an alignment check, and a random-press soak of almost 3 million frames.
* A review of the whole game against the Japanese was done, and its findings were fixed.

**What was not tested** (please report anything odd)

* **No human playtest from start to finish.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The last prize needs 18,000 EXP. It, the endings and the credits were reached by changing the game's memory, and so was the DRAW 8 pop-up in Page One.
* Saving was tested in an emulator only, with a workaround for how that emulator stores saves. A save made with the patch holds the same data as one from the Japanese version, but I haven't tried moving one across.
* I found no debug menu.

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

3. Opening story

   ![Opening story](images/03-intro-story.png)

4. Choosing a game

   ![Choosing a game](images/04-game-list.png)

5. Choosing an opponent

   ![Choosing an opponent](images/05-select-opponent.png)

6. Choosing a character

   ![Choosing a character](images/06-select-character.png)

7. Daifugo

   ![Daifugo](images/07-daifugo-start.png)

8. Options

   ![Options](images/08-options.png)

9. Daifugo rules

   ![Daifugo rules](images/09-daifugo-rules.png)

10. A new prize

   ![A new prize](images/10-item.png)

11. Save prompt

   ![Save prompt](images/11-save-prompt.png)

12. Blackjack

   ![Blackjack](images/12-blackjack-play.png)

13. Credits

   ![Credits](images/13-credits.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Trump Collection - Bottom-Up Teki Trump Seikatsu (Japan).ws** (524,288 bytes, CRC32 `07A3B862`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `trump-collection-en-1.0.bps`; the result is 524,288 bytes and should be CRC32 6D57346C.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `07A3B862`). ROM lists also name a "Rev 1" dump (CRC32 `C283EC5F`), and the patch won't apply to that one. I could not test the result on real hardware or flash cartridges.

**Download:** `trump-collection-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/trump-collection-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not tested"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bottom Up.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
