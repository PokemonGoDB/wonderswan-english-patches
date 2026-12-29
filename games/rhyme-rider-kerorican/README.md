# Rhyme Rider Kerorican (WonderSwan Color) - AI English translation patch v1.2

**Rhyme Rider Kerorican** (ライムライダー ケロリカン) is a rhythm action game for the WonderSwan Color, made by NanaOn-Sha and published by Bandai in 2000. It was released only in Japan. You play Kerorican, a frog girl who skates down a sloping course and beats the Bad Groove Army by pressing the buttons in time with the music, turning their Bad Groove into Good Groove. There are four stages (the fourth stays hidden until you have cleared the first three), a speech-bubble intro and clear scene for each stage, a high-score table, and two endings that follow a staff roll. I could not find a released English patch of it.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **Everything the game says.** The game has no text engine: every word is a small picture, so the whole translation is pictures redrawn in English, in the original hand-drawn lettering style (tilted along the course's slope, blue with a white outline).
* **Menus:** the title screen (Start / How to Play), the main menu, stage select, high score, options with Clear Data and Key Config, the confirmation screen and the pause screen.
* **How to Play** tips, the **stage headings** with their enemy cards, and the **stage intro and clear slides** with all their speech bubbles.
* **In play:** the timing words (Too early, Too late, Wrong button, OK, nice!), Game Over and retry, and the Clear Bonus, Score, Time and Total screens, including "Hi-Score!".
* **Both endings** and their speech bubbles.
* **The title logo** KERORICAN is redrawn by hand in the original rainbow style, with "Rhyme Rider" above it.
* **Already English and left alone:** the boot copyright, the score digits and the staff roll.
* **The look:** where the screen allowed, English letters are the same size as the Japanese lettering. Menus come out slightly larger than the Japanese because the words are longer. A few pieces of lettering are smaller than the Japanese because the cartridge had no room to grow them: the stage heading subtitles, the Game Over bubbles and "Ciao!". The patched ROM is the same size as the original, **4 MiB**.

**My choices, in short** (all 9 decision items answered on 2026-12-11)

* **The villains** are the **Bad Groove Army** (ワルノリ軍団), numbered "Bad Groove Army No.1" and so on on the enemy cards. Their opposite, イイノリ, is **Good Groove**. The game's key word ノリ means groove or vibe, and the pair carries the story.
* **The vehicle in ending 1** (カモン、サイケロン) is **Psychelon**. The third kana is read as ケ with medium confidence; nothing else in the game spells the name.
* **The pig's Kansai dialect** in the endings is carried by plain, cheeky wording, without invented accent spellings.
* **Enemy names** keep their jokes in English: Armadillobot, Human Triangle, Mochi Burger, Pot Rice Kid Mk.2, Orca Kid, Shampoo Bomb. The しゃちほこ pun in "Orca Kid" is lost.
* **Option labels:** Clear Data (the original's RAM clear) and Key Config; the confirmation reads "Clear all data?" with Yes and No.
* **The pig's taunt** is "Next stage, you're toast!" and the timing words are written out in full (Too early, Too late). In the stage-clear bubble pair "Now my booster is / all Good Groove!" the second bubble continues one sentence, so "all" is lower case.
* **The praise word** reads "OK, nice!" (the Japanese has a last curled glyph that could not be read in any capture).
* **The title logo** is redrawn in English (the other option was to keep the Japanese logo).

**Changes from the original game**

* The title logo is redrawn in English.
* Some English words are longer than the Japanese lettering. Where that was so, the lettering was wrapped or moved rather than changed in meaning; for example the stage headings run on up to six lines along the slope.
* Nothing about how the game plays was changed, and the save code and layout were left alone.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its pictures (compressed tile streams), translated everything from the Japanese, redrew all of the lettering by hand at pixel size and rebuilt the ROM, moving the longer pictures into unused space on the cartridge.
* The final build passed its automated checks:
  * a Japanese-text detector that compares every tile drawn on screen with the original's lettering tiles during random play from saved states, with no Japanese reaching the screen. The same detector on the original finds Japanese in every run, so it does see it;
  * 247 menu, stage and slide screens and 87 ending screens captured beside the original, every one reviewed for English and alignment, and an enlarged side-by-side alignment pass;
  * 3 million frames of random play with no freeze or crash;
  * the whole idle attract loop (title, then a demo of each of the four stages, repeating every 5 minutes 54 seconds) watched on the English build over two full cycles, with no Japanese.
* One independent review of the whole game against the Japanese found no fault in the game.

**What was not seen on screen** (please report anything odd)

* **No human playtest.** It was checked with scripted button routes and saved states in an emulator, not on real hardware or a flash cartridge. Sound wasn't listened to.
* **The stage clears, bonus screens and endings were reached by setting the game's clear flag**, not by playing each stage to the end. The screens that follow are the same code and were seen, but I did not play stages 1 to 4 through for real.
* "Hi-Score!" on the bonus screen was seen with a forced record, not one made by real play.
* I did not check what "Clear Data: Yes" does to the save memory, or that your Key Config choice changes the in-game buttons.
* A save made on the Japanese version was not loaded on the English one. No save routine was knowingly changed.
* The game has no boss fights, and no link mode.

**Changelog**

* **v1.2** (2026-12-29) — The text on pages 2 and 7 of How to Play now leaves Kerorican’s face clear. The wording and rhythm timing are unchanged. Codex made this update and tested it in an emulator.
* **v1.1** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.0. Testing covered startup only, without a physical console.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself (all of it is pictures, read from the tile data).
* I found no other English translation to compare with.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Main menu

   ![Main menu](images/02-main-menu.png)

3. How to Play

   ![How to Play](images/03-how-to-play.png)

4. Stage select

   ![Stage select](images/04-stage-select.png)

5. A stage intro slide with speech bubbles

   ![A stage intro slide with speech bubbles](images/05-stage-intro-slide.png)

6. A stage heading

   ![A stage heading](images/06-stage-heading.png)

7. Timing word in play

   ![Timing word in play](images/07-judgement-word.png)

8. A speech bubble on a stage clear

   ![A speech bubble on a stage clear](images/08-speech-bubble.png)

9. Game over

   ![Game over](images/09-game-over.png)

10. Clear bonus

   ![Clear bonus](images/10-clear-bonus.png)

11. High score

   ![High score](images/11-high-score.png)

12. Key Config

   ![Key Config](images/12-key-config.png)

13. Ending

   ![Ending](images/13-ending.png)

14. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/14-monochrome-startup.png)


**A hidden trick**

There is no developer menu in this game (I searched the code and every scene), but there is an undocumented trick. On the stage select, press LEFT or RIGHT **16 times** in all, then start a stage: a sound plays at the 16th press, and the game switches to different note-timing thresholds, which look like a more forgiving timing window (read from the code, not play-tested). Press **24 times** and a small preview of the coming notes is also drawn next to Kerorican. It lasts until you switch the console off. Once more stages are open, LEFT and RIGHT also move the cursor, so press them in pairs to stay on your stage. It works the same in Japanese and English, and it shows no text.

**How to patch**

Apply the BPS file to your dump of the Japanese ROM **Rhyme Rider Kerorican (Japan).wsc** (4,194,304 bytes, CRC32 `60706555`), in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result is 4,194,304 bytes with CRC32 `D06B082B` (SHA-1 `8a25f837d21bb09d7d9f2c4b19838f651432cf67`).

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. Another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `rhyme-rider-kerorican-en-1.2.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/rhyme-rider-kerorican-v1.2)

**Known issues**

* It hasn't been played through by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* On a few heavy frames of the stage-1 timing word "Wrong button" the last letter drops out for 1/30 of a second, and the frog's bow can show wrong tiles for one frame. The original flickers in a mild form in the same places; the fix would have made the English lettering smaller than the Japanese.
* The English title menu has three lines (Start / How to / Play) where the Japanese has two.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: NanaOn-Sha, published by Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
