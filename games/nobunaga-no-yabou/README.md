# Nobunaga's Ambition for WonderSwan (WonderSwan) - AI English translation patch v1.1

**Nobunaga no Yabou for WonderSwan** (信長の野望 for WonderSwan) is Koei's historical strategy game for the WonderSwan, released in Japan in 1999 under licence from Bandai. It is the WonderSwan version of *Nobunaga's Ambition*, built on the same simple design as Koei's Game Boy version. You rule one clan in Sengoku-era Japan and, season by season, run your fiefs, raise and train troops, trade rice, deal with rival daimyo and fight battles on a hex map until you unify the country. The WonderSwan version adds family treasures and two dated scenarios. It was released only in Japan. This patch translates the whole game.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the game's text:** every menu and sub-menu, the command bar, the province and officer cards, the battle screens, the treasure list, the scenario and level screens, and all event, report and result messages. That's 782 text units, with no Japanese left in any of them.
* **Names and terms from Koei's own English release:** game terms follow Koei's English manual for *Nobunaga's Ambition* on Game Boy (Fief, Samurai, Vassal, Ronin, Daimyo; View, Military, Trade, Develop, Diplomacy, Personnel, Rest; Bribe, Flee; Behead, Hire, Free). The 100 officers are in Hepburn, family name first, without macrons (Oda Nobunaga, Hojo Ujiyasu).
* **Pictures:** the title logo is redrawn as `NOBUNAGA'S AMBITION` in Copperplate capitals, with the original's white fill, black outline and grey shadow, on the original's "for WonderSwan" plate. The intro logo, the THE END mark and the game-over verse are redrawn in English too.
* **Treasures:** the 32 treasure names have an English name line (Hirakumo Kettle, Tale of the Heike) and keep the Japanese name in Hepburn on the second line.
* **File size:** the patched ROM is **512 KiB, the same size as the original**. I have not tried it on real hardware.

**My choices, in short** (I answered all 26 decision items on 2026-12-05)

* **Title:** the patch uses Koei's official English series name, *Nobunaga's Ambition*. The logo took a few rounds: I turned down the first designs as too cartoony and picked Copperplate capitals from a set of mock-ups.
* **Voice:** retainers report to you in short, plain, slightly formal lines (`The Takeda are attacking, my lord!`). System text is neutral.
* **Words the Game Boy manual doesn't cover:** vault, Commander, rebel army, Rice for provisions, Land Value.
* **Game-over verse:** the Atsumori lines (`Human life lasts fifty years...`) are translated faithfully and redrawn as English lines in the same picture, keeping the Noh mask.

**Changes from the original game**

* **Logos and end mark:** the title and intro logos and the 終 mark are redrawn in English (`THE END`). The "for WonderSwan" oval and the title picture's frame are the original's.
* **Level screen:** `LEVEL` sits directly above `NORMAL`.
* **Menus:** the command bar and sub-menus are a grid of fixed cells with one English word in each, in place of the original's kanji pairs.
* **Shortened text:** the game builds many messages into fixed-size buffers without checking their length, and a longer English line crashed the game in testing. Those messages are kept short (`Men (1-%d)`, `%d Gold.`). The officer profile's stat labels are four-letter abbreviations (CHRM, AMBI, HLTH), as the original's field is four cells wide. Long names are split with a hyphen in the narrow map column (`Toku-` / `gawa`), and an officer list shows an initial for a given name that doesn't fit (`Yamamoto K.`).
* **Smaller lettering:** the English uses 7-pixel capitals, the same height as the original's kana. Where the original used 16-pixel kanji, the English is smaller.
* **No game code was changed** beyond what the English text and pictures need. No rule, number or save format was changed.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, added a variable-width text renderer, translated the text, redrew the pictures and rebuilt the ROM.
* The final build passed the automated checks (11 of 11):
  * all 703 translated strings checked against their length limits, with no Japanese left;
  * every text draw logged (71,169 draws, no findings);
  * a runtime detector over 3.2 million frames with no kana or kanji drawn (the control run on the original flags its kana);
  * the attract loop and the endings with no findings;
  * 308 screens compared with the original for alignment;
  * a soak of random presses over 4 million frames with no freezes.
* One independent review of the finished game found one point, which was fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was checked with scripted routes and saved states in an emulator, not on real hardware.
* **The endings were reached through a patched entry point, not by unifying Japan in play.**
* Plague after a battle, an officer choosing death, a successful hire of a captured officer, and some season-event headings in natural play (the headings were seen by forcing the events).
* 2 PLAY link mode beyond its "not ready" message: it was **not run against a second WonderSwan**.
* Save contents: the patch doesn't touch the save layout, but I haven't tested whether a Japanese save carries over.

**Changelog**

* **v1.1** (2026-12-14) — Corrected the cartridge checksum. Only the final two bytes changed. Game code, text and save format are unchanged. Tested on both hardware IDs in Beetle and through startup in ares. All 400 screen samples over 12,000 frames per patch matched v1.0. No physical console or full playthrough was tested for this update. Codex made this update.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Terms: Koei's English manual for *Nobunaga's Ambition* (Game Boy version), whose commands match this game's.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen with the new logo

   ![Title screen with the new logo](images/01-title.png)

2. Scenario list

   ![Scenario list](images/02-scenario-list.png)

3. Choosing a daimyo

   ![Choosing a daimyo](images/03-choose-daimyo.png)

4. Province card and command bar (Takeda)

   ![Province card and command bar (Takeda)](images/04-province-card.png)

5. Military menu

   ![Military menu](images/05-military-menu.png)

6. Trade menu

   ![Trade menu](images/06-trade-menu.png)

7. Choosing commanders before a battle

   ![Choosing commanders before a battle](images/07-commander-list.png)

8. Battle on the hex map

   ![Battle on the hex map](images/08-battle.png)

9. Treasure list with the sell line

   ![Treasure list with the sell line](images/09-treasure-list.png)

10. Officer profile: Behead, Hire or Free

   ![Officer profile: Behead, Hire or Free](images/10-officer-profile.png)

11. Victory message

   ![Victory message](images/11-victory-message.png)

12. Game-over verse

   ![Game-over verse](images/12-game-over-verse.png)

13. THE END

   ![THE END](images/13-ending-the-end.png)

14. Intro logo

   ![Intro logo](images/14-intro-logo.png)

15. Level select: Easy, Normal, Hard

   ![Level select: Easy, Normal, Hard](images/15-level-select.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Nobunaga no Yabou for WonderSwan (Japan).ws** (524,288 bytes, CRC32 `C1734309`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `nobunaga-no-yabou-en-1.1.bps`; the result is 524,288 bytes and should be CRC32 CAC476A1.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `C1734309`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `nobunaga-no-yabou-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/nobunaga-no-yabou-v1.1).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Some messages and labels are shorter than a literal translation would be, because of the game's fixed text buffers (see "Changes from the original game").

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
