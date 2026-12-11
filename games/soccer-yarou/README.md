# Soccer Yarou! - Challenge the World (WonderSwan) - AI English translation patch v1.0

**Soccer Yarou! - Challenge the World** (サッカーやろう! Challenge the World, "Let's Play Soccer!") is a football game for the original monochrome WonderSwan, made by Coconuts Japan Entertainment and licensed by Bandai in 1999. It was released only in Japan. You pick one of 32 national teams and play friendly matches (Exhibition), the World League (a group stage and then knockout rounds, with a password to continue), or PK Battle, a penalty-shootout streak where you set your kicking order and try to win as many in a row as you can. Every team has 16 players, 512 in all, each with a name and four rating boxes. I could find no other English translation of it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Menus and prompts:** the game select, the World League and PK Battle menus, team select and its stat labels, the coin toss, the pause menu, the formation and substitution screens, the match result and replay prompts, the knockout save prompt, the password screens and the game over screen.
* **Names:** all 32 team names and all 512 player names, spelled the way the katakana reads (they are invented names, many of them winks at real players), plus the player cards' status lines (Yellow, Suspended).
* **Pictures with Japanese lettering, redrawn in the original style:** the SOCCER YAROU! title logo, the screen headers and plates (LEAGUE TABLE, MATCH RESULT, PK BATTLE and the knockout bracket labels), the league table's column heads and the PK order and streak screens.
* **The match HUD:** the injury-time label and the name tag use English letters.
* **The staff roll** is in English letters.
* **The look:** English capitals are the same height as the original's lettering on the menus, the result banner and the prompts. A few pictures are a little smaller than the Japanese because their frames could not grow: the screen headings by 1 px, the bracket's round plates by 2 px, and the SEMI-FINAL / FINAL plate is set on two lines. Where a name did not fit its box (for example a team of more than 7 letters), the name is shortened, not the letters. The patched ROM is the same size as the original, **512 KiB**.

**My choices, in short** (all 14 decision items answered on 2026-12-11)

* **Player names** are spelled as the katakana says, in the national spelling where it is plain (Kim, Lee, Van), at most 8 letters. Invented names are not turned into real players. "Horisima" and "Naramasi" drop the "h" to fit.
* **Team names** use the country name where it fits in 7 letters and otherwise its first six letters and a full stop (Scotla., Camero., Paragu., Bulgar., Colomb., Argent., Yugosl.).
* **The title** is SOCCER YAROU!, drawn in the style of the original logo: that is the name the game is known by.
* **Player card status** reads Yellow and Suspended (the longer "Yellow Card" does not fit).
* **The fourth rating box** is labelled SKL. It does not show a grade like SPD, ATK and DEF but a picture of the player's speciality, or nothing.
* **Short labels:** INJURY (for the added time at the end of a half), 1ST / 2ND (PK kick order), RESUME / QUIT MATCH, WIN STREAK, W L D GD PTS in the league table, EXHIBITION on the game select (its bar is made wider).

**Changes from the original game**

* **Password grid:** the first page of the grid stays the original's hiragana and katakana, which now work as plain symbols. A password needs 256 different characters, and a second Latin page alone can't supply them. Page 2 was already letters and digits. The page switch button reads ABC on the first page and KANA on the second, next to BACK, NEXT and END. The password code itself is unchanged.
* **The title logo** is redrawn in English.
* **Long names** are shortened as described above (team names 7 letters, player names 8).
* Nothing about how the game plays was changed.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its names and pictures, translated everything from the Japanese, redrew the lettering and rebuilt the ROM.
* The final build passed its automated checks:
  * the text: all 579 name fields (32 teams, 512 players, 32 team codes and the status lines) decoded back out of the finished ROM, none blank, none in kana, none wider than their box;
  * a Japanese-text detector that compares every tile drawn on screen with the original kana during random play (about 930,000 frames and 12,400 random presses), with no Japanese reaching the screen outside the password grid's first page, which is kept on purpose. The same detector on the original ROM finds Japanese in 75 of its 79 runs, so it does see it;
  * 1,223 captured screens, every one reviewed beside the original for English and for alignment, and an enlarged side-by-side alignment pass;
  * 2.2 million frames of random play from 12 saved states, with no freeze the original does not also have;
  * idling at the title, the champion screen and the whole staff roll, seen from power-on on the English build.
* One independent review of the whole game against the Japanese found two inaccurate release notes (now fixed) and no fault in the game.

**What was not seen on screen** (please report anything odd)

* **No human playtest.** It was checked with scripted button routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The final's score and clock were set directly to reach the ending, so the champion screen, CONGRATULATION and the staff roll were seen, but not after a match I actually won. The result of each later knockout round is drawn by the same code as the screens I did see.
* The lose screen after a PK Battle was reached by play at streaks 0 and 1; larger streaks (7, 12 and 99) were forced.
* **No link mode exists** in the game, so there are no link screens.
* I looked for a hidden developer menu by scanning the ROM for debug or test text and by pressing random buttons from power-on (48 walks of 40 presses, 136 different screens, all of them screens of the normal game). I found none, but this was not an exhaustive search.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Game select

   ![Game select](images/02-game-select.png)

3. Choosing your team

   ![Choosing your team](images/03-team-select.png)

4. The coin toss

   ![The coin toss](images/04-coin-toss.png)

5. Pause menu in a match

   ![Pause menu in a match](images/05-pause.png)

6. Match result

   ![Match result](images/06-match-result.png)

7. World League menu

   ![World League menu](images/07-world-league.png)

8. Entering a password

   ![Entering a password](images/08-password.png)

9. League table

   ![League table](images/09-league-table.png)

10. Knockout bracket

   ![Knockout bracket](images/10-bracket.png)

11. PK Battle: setting the kicking order

   ![PK Battle: setting the kicking order](images/11-pk-order.png)

12. PK Battle: win streak

   ![PK Battle: win streak](images/12-pk-streak.png)

13. Game over after a lost PK Battle

   ![Game over after a lost PK Battle](images/13-game-over.png)

14. Staff roll

   ![Staff roll](images/14-staff-roll.png)


**How to patch**

Apply the BPS file that matches your dump of the Japanese ROM **Soccer Yarou! - Challenge the World (Japan).ws**, in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. There are two dumps of the same game:

* 512 KiB dump (524,288 bytes, CRC32 `D7438E58`): `soccer-yarou-en-1.0.bps`.
* 1 MiB dump (1,048,576 bytes, CRC32 `1263DA65`, the current No-Intro dump): `soccer-yarou-1mb-en-1.0.bps`.

Both give the same English ROM: 524,288 bytes, CRC32 8EB57F49.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. Another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `soccer-yarou-en-1.0.bps` (512 KiB dump) and `soccer-yarou-1mb-en-1.0.bps` (1 MiB dump) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/soccer-yarou-v1.0)

**Known issues**

* It hasn't been played through by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* The cartridge has no save memory: progress between sessions is kept by a password, which the game can also store in the console's own memory, as in the Japanese version. I did not type a password from a Japanese game into the English one, though the password code is unchanged.
* The first page of the password grid is still the original's hiragana and katakana (see "Changes from the original game").
* The ending's "Total ... Goals" line overlaps the trophy frame; that is the original's own picture and looks the same in Japanese.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Coconuts Japan Entertainment, licensed by Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
