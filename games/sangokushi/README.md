# Sangokushi for WonderSwan (WonderSwan) - AI English translation patch v1.1

**Sangokushi for WonderSwan** (三國志 for WonderSwan, English title on the new logo: *Romance of the Three Kingdoms*) is Koei's 1999 WonderSwan version of its Three Kingdoms strategy game, released only in Japan. You play one of the warlords of the late Han dynasty and try to unite China. There are two scenarios (Dong Zhuo's Tyranny, 190, and Liu Bei Bides His Time, 200), provinces, officers, diplomacy and envoys, hex-map battles, and a link mode for two players. This patch translates the whole game into English. For the sequel, see the [Sangokushi II page](../sangokushi-2/README.md).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the menus, command bar, province, officer, ruler and item names, every event, battle and prisoner message, the scenario list, the endings and the game-over screens, and the intro.
* **Pictures with Japanese lettering, redrawn in the original style:** the title logo (ROMANCE OF THE / THREE / KINGDOMS) and plate, the end-of-play picture, the Save/Load/Speed menu, the Envoy icon and the five boxed status marks (ruler, governor, free officer, envoy, ally).
* **Names:** 198 officers in Pinyin, family name first, following Koei's English spellings.
* **Lettering:** English uses a variable-width font with lower case, and the game's text buffers were enlarged so the full wording fits, even with long names. A few date and readout lines stay short because a screen field limits them.
* **File size:** the patched ROM is the same size as the original, 512 KiB. I have not tried it on real hardware.

**My choices, in short** (I answered all 17 decision items on 2026-12-08 and 2026-12-09; the full list is in the project's DECISIONS file)

* **Title:** *Romance of the Three Kingdoms* on the title screen, Koei's own English name for the series.
* **Title logo:** the three sliding kanji of the logo are blanked, so the English logo is whole.
* **Wording:** natural English, with the original's short forms kept only where a screen field forces them.

**Changes from the original game**

* **Letter size:** English text is smaller than the original's 16-pixel kanji, so that it fits.
* **Saves:** saves hold numbers only and are interchangeable with the Japanese version.
* **No rule, number or command was changed.**

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated and redrew everything, built the English renderer and rebuilt the ROM.
* The final build passed all 9 automated checks:
  * the text and pointers: every text unit handled, no Japanese left in the text regions;
  * a sweep of every text draw from 58 saved states, two layouts and 9 button scripts, with no flags;
  * a runtime detector that logs every tile drawn, with no Japanese reaching the screen (the control run on the original finds its Japanese);
  * 24,000 idle frames of the attract loop, the three endings, 52 screen routes, an alignment check and a random-press soak against the original.
* The changed screens were looked at on side-by-side sheets, and one independent review of the finished game found two faults, both fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest through a whole campaign.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* Three functions' lines (messages 0308, 0310 and 0311) were seen only through test ROMs, not in natural play.
* Link play between two players (battles, retreats and duel challenges) was tested on two linked emulators, mostly from edited saves, not on two real consoles.
* Some lines were reached by forcing the situation: edited saves, test ROMs that set the computer player's choice, and setting game memory for the endings, game over and victory.
* The line "Both sides fought to a draw." only appears in battles between computer players; it was seen on a test ROM, not in natural play. Descriptions of the Game Boy original that mention a Guan Yu event, a five-on-five team battle or fighting generals in empty provinces do not apply to this ROM: I found none of these in its code.
* There is no debug menu or special edition: I searched the ROM and tried power-on button combinations.

**Changelog**

* **v1.1** (2026-12-14) — Corrected the cartridge checksum. Only the final two bytes changed. Game code, text and save format are unchanged. Tested on both hardware IDs in Beetle and through startup in ares. All 400 screen samples over 12,000 frames per patch matched v1.0. No physical console or full playthrough was tested for this update. Codex made this update.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Officer spellings: Koei's English Romance of the Three Kingdoms names.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Scenario list

   ![Scenario list](images/02-scenarios.png)

3. Ruler card, with the difficulty question

   ![Ruler card, with the difficulty question](images/03-ruler-profile.png)

4. Command screen

   ![Command screen](images/04-command-menu.png)

5. Officer list

   ![Officer list](images/05-officer-list.png)

6. Order confirmation

   ![Order confirmation](images/06-order-confirm.png)

7. Envoy

   ![Envoy](images/07-envoy.png)

8. Battle: officer card

   ![Battle: officer card](images/08-battle-officer-card.png)

9. Battle menu

   ![Battle menu](images/09-battle-menu.png)

10. Victory

   ![Victory](images/10-victory.png)

11. Fortune teller

   ![Fortune teller](images/11-fortune-teller.png)

12. Clan falls

   ![Clan falls](images/12-clan-falls.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Sangokushi for WonderSwan (Japan).ws** (524,288 bytes, CRC32 `E385EE88`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `sangokushi-en-1.1.bps`; the result is 524,288 bytes and should be CRC32 76F4D83C.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `E385EE88`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `sangokushi-en-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/sangokushi-v1.1).

**Known issues**

* It hasn't been played through a whole campaign by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Koei.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
