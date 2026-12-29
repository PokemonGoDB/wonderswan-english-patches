# Kidou Senshi Gundam Vol. 2: Jaburo (WonderSwan Color) - English translation v1.3 and Japanese WonderGate patches v1.0

**Kidou Senshi Gundam Vol. 2: Jaburo** (機動戦士ガンダム Vol.2 〜JABURO〜, "Mobile Suit Gundam Vol. 2: Jaburo") is Bandai's 2001 game for the WonderSwan Color, released only in Japan, and the second of three cartridges that retell the 1979 anime *Mobile Suit Gundam*. It covers episodes 13-30: Amuro's reunion with his mother, Ramba Ral and the Black Tri-Stars, the battle of Odessa and the attack on the Federation's headquarters at Jaburo. Each episode is told in story scenes, with mobile-suit battles in between; a new game can carry over Amuro's skill from Vol. 1.

Vol. 1, Vol. 2 and Vol. 3 each have their own patches and their own page.

Want to play in Japanese? The **Episode 30 fix** lets you earn Wonder Gate by finishing the game. To see the menu right away, choose **WonderGate** for the original connection sequence or **Stories Unlocked** for offline play. Both instant-access editions come in English and Japanese. The standard English patch remains at v1.2.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* The whole script: every story scene and narration, the battle chatter and radio calls, the battle report comments, the tips, the game-over lines, the ending and the staff credits.
* Every menu and prompt: the map and destination prompts, the event lists, saving, quitting and continuing.
* Everything drawn as a picture: the title logo (MOBILE SUIT GUNDAM), the episode title cards, the battle report panel, the carry-over panel and the bonus-mode panel.
* WonderGate: Sayla's side-story downloads, the phone keypad (OK / CANCEL / DEFAULT) and the side stories themselves (Sayla's and Kai's Memories).

**WonderGate edition**

With `gundam-vol2-jaburo-en-wondergate-1.3.bps`, **Wonder Gate** appears on the title screen from the start. You’ll see Sayla’s introduction and the original phone keypad. Select a story, answer **Yes** to “Download it?” and confirm the call with a compatible adapter emulator such as [RevivalGate](https://retroretold.com/revival-gate/play/). Bandai’s service has closed. The setup guide covers Swan Revival Link and other ways to emulate the adapter. Both stories are on the cartridge. In testing, the game dialled `##` and hung up without transferring any story data.

**Stories Unlocked edition**

With `gundam-vol2-jaburo-en-unlocked-1.3.bps`, choose **Wonder Gate** on the title screen to go straight to the story list. Highlight **Sayla’s Memories** or **Kai’s Memories** and press **A** to play. Press **B** at the list to return to the title. You can play either story as often as you like, even on a fresh game with no adapter or internet connection.

**Playing in Japanese**

All three Japanese patches keep the original script, menus, title logo and artwork. Choose one.

* **Episode 30 fix** (`gundam-vol2-jaburo-ja-episode30-1.0.bps`). Clear Episode 30 with the patch applied and save when prompted. Wonder Gate will appear under Load. The game looks for both your cartridge save and a record in the WonderSwan’s internal EEPROM. Keep both if you change emulators. Applying this patch alone won’t update an old save.
* **WonderGate** (`gundam-vol2-jaburo-ja-wondergate-1.0.bps`). Wonder Gate appears on the title screen right away. This and the Episode 30 fix keep the original call sequence. Use an adapter emulator such as [RevivalGate](https://retroretold.com/revival-gate/play/) to unlock each story. Bandai’s service has closed.
* **Stories Unlocked** (`gundam-vol2-jaburo-ja-unlocked-1.0.bps`). Choose Wonder Gate to go straight to 「セイラの回想」 or 「カイの回想」. Press A to play or B to go back. No adapter, connection or previous save needed.

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the original Japanese script and programmed the English text and graphics changes. The game's text engine draws English with a variable-width font, with the letters, the page breaks and the colours added to the engine; the English text is moved to free space and every reference to it is rewritten. Every picture with words in it was redrawn in the original's lettering.
* Five separate Claude reviewers checked the three games against the Japanese, packet by packet. Their findings were verified and fixed.
* On screen: every page of every story message was drawn in the game's own box, and every one of the 7,304 English rows was compared pixel for pixel with what it should look like (anything cut short, drawn over or missing would show). Random walks through menus, battles and the map looked for leftover Japanese, with sample screenshots checked by eye. The attract loop, the ending and the staff credits were seen on screen, every graphics resource was examined for lettering, and the screens were compared side by side with the original for alignment.
* Both stories ran through to the title in each special edition in an emulator. The WonderGate edition used an emulated adapter. Stories Unlocked also worked without an adapter and issued no adapter commands with one attached.
* The judgement calls (official English names, ranks and forms of address, catchphrases, the title cards, the logo) were listed with the Japanese and the options, and I decided all 30 by hand (for the three volumes together).
* English patches for these games already exist elsewhere. This is an independent translation: those patches were used only to compare which parts of the ROM they change, to make sure no text had been missed. Their English wasn't read or used.

**Things to know**

* The title logo is redrawn in English (my call, after 1.0): MOBILE SUIT over GUNDAM, in the original logo's colours, outline and slant.
* The carry-over reads the previous volume's data the same way as the original.
* The two instant-access options leave campaign progress and the separate Bonus menu alone in both languages.

**Changelog**

* **Japanese v1.0** (2026-12-29) — Codex added the Episode 30 fix and Japanese versions of both instant-access editions. The fix changes one instruction and the checksum. It keeps the existing check for Episode 30 and accepts a progress counter of 30 or higher.
* **v1.3** (2026-12-29) — Codex added two optional editions, WonderGate and Stories Unlocked. Both make the side stories accessible from the title screen. The standard patch remains at v1.2.
* **v1.2** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. Fixed the delay routine so the warning can blink without corrupting the display. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.1. Testing covered startup only, without a physical console.
* **v1.1**: the title logo in English; the staff roll and every character's game-over lines checked on screen.
* **v1.0**: first release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* Names: Bandai's official English spellings (its English Gundam Card Game database), and the English dub's episode titles for the title cards. A few minor characters have no official English spelling; theirs are ours.
* [Bandai’s pre-release notice](https://web.archive.org/web/20010810022921/http://www.swan.channel.or.jp/swan/software/line_up/gundamvol2/index.html) withdrew WonderGate support. In an emulator test of the Japanese game’s ending, the progress counter skipped from 29 to 31. The unlock check expected 30, so saving after Episode 30 left Wonder Gate hidden.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/00-title.png)

2. The opening

   ![The opening](images/01-opening.png)

3. Matilda welcomes you aboard

   ![Matilda welcomes you aboard](images/02-matilda.png)

4. Carrying over your skill from Vol. 1

   ![Carrying over your skill from Vol. 1](images/03-carry-over.png)

5. WonderGate: Sayla on the monitor

   ![WonderGate: Sayla on the monitor](images/04-wondergate.png)

6. Choosing a side story

   ![Choosing a side story](images/05-side-story-list.png)

7. The WonderGate keypad

   ![The WonderGate keypad](images/06-keypad.png)

8. A side story: Sayla's Memories

   ![A side story: Sayla's Memories](images/07-side-story.png)

9. Sayla's Memories: Casval

   ![Sayla's Memories: Casval](images/08-side-story-casval.png)

10. Opening narration of the next episode: "U.C. 0079, October..."

   ![Opening narration of the next episode: "U.C. 0079, October..."](images/09-narration-uc0079-october.png)

11. Narration over White Base: the Zeon forces and the resources shipped to space

   ![Narration over White Base: the Zeon forces and the resources shipped to space](images/10-narration-zeon-mining.png)

12. Narration in the Gundam hangar: the lack of spare parts

   ![Narration in the Gundam hangar: the lack of spare parts](images/11-narration-gundam-hangar.png)

13. Amuro asks what "salt" means: the crew has run out

   ![Amuro asks what "salt" means: the crew has run out](images/12-amuro-salt.png)

14. Bright on the bridge asks why nobody noticed the missing salt

   ![Bright on the bridge asks why nobody noticed the missing salt](images/13-bridge-nobody-noticed.png)

15. Tamura explains the storeroom took a direct hit

   ![Tamura explains the storeroom took a direct hit](images/14-tamura-storeroom.png)

16. Mirai finds a salt lake on the map

   ![Mirai finds a salt lake on the map](images/15-mirai-lake-kan.png)

17. Episode 16 title card

   ![Episode 16 title card](images/16-episode-16-card.png)

18. Uragan reports the Trojan Horse has changed course

   ![Uragan reports the Trojan Horse has changed course](images/17-uragan-trojan-horse.png)

19. M'Quve on keeping his mines secret

   ![M'Quve on keeping his mines secret](images/18-mquve-mines.png)

20. Kikka learns the lake has disappeared

   ![Kikka learns the lake has disappeared](images/19-kikka-lake-vanished.png)

21. Sayla: "Just one... enemy?"

   ![Sayla: "Just one... enemy?"](images/20-sayla-one-enemy.png)

22. Bright asks for the unknown unit's speed, altitude and mass

   ![Bright asks for the unknown unit's speed, altitude and mass](images/21-bright-unknown-unit.png)

23. Hamon speaks to Ramba Ral

   ![Hamon speaks to Ramba Ral](images/22-hamon-ramba-ral.png)

24. The Gundam is launched from the catapult

   ![The Gundam is launched from the catapult](images/23-sayla-launch.png)

25. Battle radar: Ramba Ral spots the white one

   ![Battle radar: Ramba Ral spots the white one](images/24-ramba-ral-radar.png)

26. Bright orders the enemies around the Gundam driven off

   ![Bright orders the enemies around the Gundam driven off](images/25-bright-support-order.png)

27. Fraw offers to go over the manual: a Yes/No choice

   ![Fraw offers to go over the manual: a Yes/No choice](images/26-fraw-manual-choice.png)

28. Controls help: moving and turning

   ![Controls help: moving and turning](images/27-controls-help.png)

29. Fraw tips the player: the ACT gauge speed is a hint

   ![Fraw tips the player: the ACT gauge speed is a hint](images/28-act-gauge-hint.png)

30. Battle radar screen with enemy contact

   ![Battle radar screen with enemy contact](images/29-battle-radar-hud.png)

31. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/30-monochrome-startup.png)

32. The Wonder Gate title option in both special editions

   ![The Wonder Gate title option in both special editions](images/31-special-editions.png)

33. Kai remembers Miharu in Stories Unlocked

   ![Kai remembers Miharu in Stories Unlocked](images/32-kai-memories.png)

**How to patch**

Apply **one** of the six patches to the Japanese ROM "Kidou Senshi Gundam Vol. 2 - Jaburo (Japan)" (CRC32 39A1391A) with the [Retro Retold patcher](https://retroretold.com/patcher/), Floating IPS, beat or ROM Patcher JS. Start with your own clean Japanese copy each time. Keep the .wsc extension on the 8 MiB result.

* Standard: `gundam-vol2-jaburo-en-1.2.bps`, result CRC32 4B4949D0 (SHA-1 826fc99841a0a19d44330c890831916628b84346).
* WonderGate edition: `gundam-vol2-jaburo-en-wondergate-1.3.bps`, result CRC32 886B37B6 (SHA-1 0e3837c35579908eef8b6d3a694a1e8c2cb0f50e).
* Stories Unlocked edition: `gundam-vol2-jaburo-en-unlocked-1.3.bps`, result CRC32 AA42AE4F (SHA-1 d5b2408ca6ce933561bdeabf7051b67437ed048f).
* Episode 30 fix (Japanese text): `gundam-vol2-jaburo-ja-episode30-1.0.bps`, result CRC32 86C02EE5 (SHA-1 24b639da0823e9648dff552085b9605cbfde81c9).
* WonderGate edition (Japanese text): `gundam-vol2-jaburo-ja-wondergate-1.0.bps`, result CRC32 B1302E67 (SHA-1 ef7d6a487d95b6ad3d7fbde4d3581d92a0f1a24d).
* Stories Unlocked edition (Japanese text): `gundam-vol2-jaburo-ja-unlocked-1.0.bps`, result CRC32 D62F884E (SHA-1 50a1f03f33f4a51d94f61764da8e9fdf127d3295).

**Download:** `gundam-vol2-jaburo-en-1.2.bps`, `gundam-vol2-jaburo-en-wondergate-1.3.bps`, `gundam-vol2-jaburo-en-unlocked-1.3.bps`, `gundam-vol2-jaburo-ja-episode30-1.0.bps`, `gundam-vol2-jaburo-ja-wondergate-1.0.bps`, `gundam-vol2-jaburo-ja-unlocked-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/gundam-vol2-jaburo-v1.3).

**Known issues**

* Testing for v1.3 covered startup, title menus, both side stories and returning to the main game in an emulator. Physical hardware and a complete playthrough of the campaign remain untested.
* The Japanese patches were tested in an emulator. We checked saving and resetting from prepared end-of-episode states and played both stories to the end in both instant-access editions.
* If you find untranslated text in an English edition or anything broken, please tell me where it happened.

**Technical notes (for the curious)**

* The game's dialogue renderer was extended to draw English letters with variable widths. Two English letters share one of the game's two-byte text units, and frequent words are stored once and referenced by code, so the English fits in the free space without growing the ROM.
* Where the English needs more rows than the Japanese page, the text continues on an added page with its own wait, which the game's scripts never mistake for the end of a message.
* The episode title cards and the labelled panels are pictures. Each was redrawn and cut back into the game's own tiles, within the number of tiles the original reserves.
* The WonderGate keypad buttons and the battle report, carry-over and bonus panels are sprites or delta-coded tiles; they were decoded, redrawn and encoded back in place.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
