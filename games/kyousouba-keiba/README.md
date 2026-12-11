# Kyousouba Ikusei Simulation: Keiba (WonderSwan) - AI English translation patch v1.0

**Kyousouba Ikusei Simulation: Keiba** (競走馬育成シミュレーション KEIBA) is BEC's 1999 racehorse game for the WonderSwan, released only in Japan. You run a small ranch with one horse. You train it, choose its races and jockeys, climb Japan's race classes to the G1s, then retire it and breed the next one, until you have a horse good enough for the Prix de l'Arc de Triomphe in Paris. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the advice, the race commentary, every menu and message, the link screens and the credits, about 3,000 pieces of text in all.
* **All the names:** 574 race titles, the racecourses, 42 jockeys, the stallions and broodmares, and more than 1,300 ancestors in the pedigrees. Races, courses and well-known horses use their English names.
* **Name entry:** horse and ranch names are typed on an A to Z grid, because the original's grid had only katakana.
* **Pictures with Japanese lettering, redrawn:** the title's subtitle, the menu plates, the race calendar, the jockey and course plates, and the 21 G1 banners.
* **Lettering:** dialogue uses a new proportional English font close to the size of the Japanese. The patched ROM is the same size as the original, 1 MiB.

**My choices, in short** (I answered all 4 decision items on 2026-12-10; the full list is in the project's DECISIONS file)

* **Horse ages** are the game's own. Until 2001 Japan counted a horse as one year old at birth, so a horse the game calls 3 is a 2-year-old anywhere else.
* **The title screen** reads "Racehorse Training Simulation". The small katakana ケイバ (Keiba, "horse racing") under the logo is left as it was.
* **Joke names stay jokes:** the Arc's foreign jockeys have invented names (L.Tett, D.Asum), and one of the starting horses is Leggy Ferret.
* **Money** is in millions and billions of yen: 20M, 1.2B.
* **KIN and RISK** on the stallion list are the game's inbreeding marks. KIN means the two horses share a recent ancestor, and RISK means they are too closely related.

**Changes from the original game**

* **No rule, number or race was changed.**
* **Saves:** the save format is the same, but names typed in katakana on a Japanese save show as wrong letters.
* Two names on the pedigree screen are cut to 12 letters (DANCERSIMAGE, BIZENNISHIKI), and seven jockeys have short forms in the race lists, because there's no room for more.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated everything from the Japanese, built the English text renderer, redrew the pictures and rebuilt the ROM.
* The final build passed its automated checks:
  * every string drawn on screen, with no line too wide for its place;
  * a detector that looks for Japanese text during random play found none (the same test on the original finds it);
  * about 300 screens captured beside the original and looked at, the ceremonies and credits, an alignment check, and a random-press soak of 360,000 frames.
* Link play was run on two linked emulators, with one to four horses.
* A review of the whole game against the Japanese found one wrong race name, which was fixed. Later checks also corrected the two inbreeding marks on the stallion list.

**What was not seen on screen** (please report anything odd)

* **No human playtest from start to finish.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The win, G1 and Arc de Triomphe ceremonies and the credits were reached by changing the game's memory, not by winning the races.
* If the link cable comes out during a transfer, I don't know what the game shows.
* I found no debug menu or hidden extra.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Race, racecourse and racing terms: the Japan Racing Association's English pages. Horse names: English pedigree sources.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-title-menu.png)

3. Ranch screen

   ![Ranch screen](images/03-ranch-status.png)

4. Training menu

   ![Training menu](images/04-training-menu.png)

5. Pedigree

   ![Pedigree](images/05-pedigree.png)

6. A stallion's page

   ![A stallion's page](images/06-sire-card.png)

7. Race calendar

   ![Race calendar](images/07-race-grid.png)

8. Choosing a jockey

   ![Choosing a jockey](images/08-jockey-select.png)

9. Paddock

   ![Paddock](images/09-paddock.png)

10. Race card

   ![Race card](images/10-entry-list.png)

11. Race tactics

   ![Race tactics](images/11-race-tactics.png)

12. Race results

   ![Race results](images/12-results.png)

13. Choosing a broodmare

   ![Choosing a broodmare](images/13-breeding.png)

14. Choosing a stallion

   ![Choosing a stallion](images/14-stallion-list.png)

15. G1 titles won

   ![G1 titles won](images/15-g1-titles.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Kyousouba Ikusei Simulation - Keiba (Japan).ws** (1,048,576 bytes, CRC32 `ECFBCB1D`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `kyousouba-keiba-en-1.0.bps`; the result is 1,048,576 bytes and should be CRC32 34E425AD.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `ECFBCB1D`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `kyousouba-keiba-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/kyousouba-keiba-v1.0).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: BEC.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
