# Sangokushi II for WonderSwan (WonderSwan) - AI English translation patch v1.0

**Sangokushi II for WonderSwan** (三國志II for WonderSwan, English title on the new logo: *Romance of the Three Kingdoms II*) is Koei's 2000 WonderSwan version of its 1989 Three Kingdoms strategy game, produced by Kou Shibusawa and released only in Japan. You play one of the warlords of the late Han dynasty and try to unite China's 41 provinces. There are six starting scenarios (189 to 220), about 350 historical officers with Sangokushi V portraits, diplomacy, stratagems, hex-map battles with duels, and a biography mode that lists each officer's profile. It is for one player, and progress is kept in the cartridge's battery-backed memory. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** 939 messages (menus, orders, diplomacy, war, duels, results), 136 event lines (the strategist's proposals, disasters, governor events, the ending text) and the six scenario titles.
* **All 352 officers:** names, years of life and biographies. Names are in Koei's Pinyin spelling, family name first (Zhuge Liang, Xiahou Dun), and where the first Sangokushi on WonderSwan uses the same word, this game uses it too.
* **Pictures with Japanese lettering, redrawn in the original style:** the nine command-bar labels and the nine sub-menu strips (one rotated line of capitals each), the subtitle, the 三國志II title logo (ROMANCE OF THE / THREE / KINGDOMS), the UNIFIED and DEFEAT end pictures and the three round status marks beside names (ruler 君, governor 太 and strategist 軍 are now R, G and S).
* **Dates** read like the first game: `189Y 1M`.
* **Biography lookup:** the Japanese kana grid is an A-Z grid.
* **Lettering:** English uses a variable-width font with lower case, so officer names are no longer cut to the original's 4-cell field.
* **File size:** the patched ROM is **1 MiB, twice the original's 512 KiB**. The English text and the new renderer live in the added half. I have not tried it on real hardware.

**My choices, in short** (I answered all 18 decision items on 2026-12-08 and 2026-12-09)

* **Title:** *Romance of the Three Kingdoms II for WonderSwan*, Koei's own English name for the series, on the title screen.
* **Terms:** Strategist for 軍師, and the other terms follow the first game where the Japanese is the same (Gold, Rice, Governor, Envoy, Charm, Hire, Dismiss and so on).
* **Biographies:** translated as the game writes them, even where they differ from history or the novel (for example Cao Cao, not Cao Pi, takes the throne from the Emperor). They are Koei's own blurbs, so nothing was corrected.
* **Labels:** a few are shortened to fit the game's 8-pixel boxes (CHM for charm on the free-officer card, `Jing-19` in the map header).

**Changes from the original game**

* **Letter size:** English text is smaller than the original's 16-pixel kanji on names, biographies and the command bar, so that it fits.
* **Intro:** the reveal of the title lettering before the title screen shows the English logo in three slices that slide together, like the original's three kanji. For about five seconds the slice edges fall inside words (ROMA|NCE); the finished logo is whole.
* **Saves:** the English version keeps its name buffers in unused save memory. I have not checked whether a Japanese save carries over, so treat saves as belonging to one version.
* **No rule, number or command was changed.** The WonderSwan version already left out four commands from the computer games (strategist's advice, rumours, healing and wandering) and the new-ruler option; this patch doesn't bring them back.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated and redrew everything, built the English renderer and rebuilt the ROM.
* The final build passed 8 of the 9 automated checks:
  * the text and pointers: every reference followed, no Japanese left in the game's text except the kana readings the English version never draws;
  * 215 screens of the game captured beside the original, and checked for leftover Japanese and for misaligned English;
  * a sweep of every text draw (22,633 in the build) for lines that don't fit their box;
  * a runtime detector that logs every tile drawn, with no Japanese reaching the screen (the control run on the original finds its Japanese);
  * the attract loop, and the three endings (unification, game over, the ruler's death);
  * the ninth, a random-press soak of 2.45 million frames, flagged one freeze: after a game over the screen stays on the KOEI logo. The original does exactly the same, so it is not a fault of the patch.
* One independent review of the finished game found no fault in the build.
* The screens reached include the strategist's proposals, every turn-end disaster and governor event, the sleeper lines, duels, battles, the heir line and the clan dying out.

**What was not seen on screen** (please report anything odd)

* **No human playtest through a whole campaign.** It was checked with scripted routes and saved states in an emulator, not on real hardware.
* I know of no text the game can show that I did not see. Some lines were reached by setting game memory instead of natural play (for example the player's clan dying out and the endings).
* Sound wasn't listened to.
* **There is no credits scroll, no link-cable mode and no debug menu in the game.** I searched the ROM for each; the game's debug strings have no code that uses them.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Officer spellings: Koei's English Romance of the Three Kingdoms names, as listed on Wikipedia and the Koei wiki, and the first WonderSwan Sangokushi for the officers both games share.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Scenario list

   ![Scenario list](images/02-scenario.png)

3. Ruler card, with the difficulty question

   ![Ruler card, with the difficulty question](images/03-ruler-card.png)

4. Command screen

   ![Command screen](images/04-command.png)

5. Command sub-menu (Personnel)

   ![Command sub-menu (Personnel)](images/05-command-menu.png)

6. Officer card

   ![Officer card](images/06-officer-card.png)

7. Officer list

   ![Officer list](images/07-officer-list.png)

8. Province list

   ![Province list](images/08-province-list.png)

9. War: target and funds

   ![War: target and funds](images/09-war-funds.png)

10. Duel

   ![Duel](images/10-duel.png)

11. Battlefield

   ![Battlefield](images/11-battlefield.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Sangokushi II for WonderSwan (Japan).ws** (524,288 bytes, CRC32 `812B720D`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `sangokushi-2-en-1.0.bps`; the result is 1,048,576 bytes and should be CRC32 E5CB6F78.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `812B720D`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `sangokushi-2-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/sangokushi-2-v1.0).

**Known issues**

* It hasn't been played through a whole campaign by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* The intro's logo reveal cuts words for about five seconds (see "Changes from the original game"). Approved as it is.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Koei.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
