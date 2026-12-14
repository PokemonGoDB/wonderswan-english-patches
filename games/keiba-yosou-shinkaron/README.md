# Keiba Yosou Shien Soft - Yosou Shinkaron (WonderSwan) - AI English translation patch v1.1

**Keiba Yosou Shien Soft - Yosou Shinkaron** (競馬予想支援ソフト 予想進化論) is a horse-race forecasting program from Media Entertainment, released in Japan in 1999 for the original (monochrome) WonderSwan, held upright. You keep race cards with each runner's last three races, and build a "prediction logic" (a small program made of picture blocks) that rates every horse. The cartridge has 3,618 real racehorses of the 1990s built in. There is no story and no ending. This patch puts the whole program into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to use it. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* Menus, the welcome message, the race list and race card, the race, horse and past-run forms, the logic editor and its help pages, the logic error messages, the confirmation boxes, the sample lists and the title logo.
* All 3,618 horse names built into the program.
* Short words are used where a box cannot be made wider (for example Course, Surf, Field, Weight, Body, Run1 to Run3, and Dist, Fin, Marg in the editor).
* Race classes keep the 1999 system (500, 900, 1600 and so on).
* **Lettering:** capitals and digits are the same height as the Japanese wherever the space allows.

**About the horse names**

151 names are taken from Wikidata. **The other 3,467 are our own romanised spellings made from the Japanese, not the horses' registered spellings**, and many may differ from them (about a quarter, in a small sample). 291 of them are marked doubtful in the project's name list. Every name, on the race card, in the search list and on the horse form, is drawn in narrow letters of the same height as the game's own, so that names of up to 18 letters fit the field.

**My choices, in short** (I answered all 7 decision items on 2026-12-11; the full list is in the project's DECISIONS file)

* **Horse names:** our own spellings, said openly here (item 1), in narrow letters for every name (item 2).
* **Short words:** Course, Surf, Field, Weight, Body and Run1 / Run2 / Run3 (item 3).
* **Race classes:** the 1999 prize-money system, 500 / 900 / 1600 (item 4).
* **Sample race list:** "Takamatsunomiya K." in narrow letters (item 5).
* **Title:** the logo reads Yosou Shinkaron (item 7). The list of smaller choices (item 6) was approved as built.
* **Single edition:** I looked for a hidden developer menu and found none, so there is one patch for each dump.

**Changes from the original game**

* **Horse-name keyboard:** it is now A-Z, apostrophe, period, hyphen and space, with no digits (the one built-in name with a digit, FIELD F1, is found by typing FIELD F). You can type up to 14 characters to search, but a typed name is stored with at most 12. A longer built-in name that you pick or leave unchanged is kept; if you edit it, cut it to 12 or fewer, or the program beeps and stays on the keyboard.
* **Horse-name search:** it works on the English spelling (the typed letters are matched from the start of the name), not the katakana.
* **Logic names:** the keyboard for logic names has Latin letters, digits and symbols; the kana keys are gone.
* **Saves:** saves from the Japanese game work in the patch. Horse names typed in kana are shown in romaji; logic names typed in kana stay in kana. Going back is not fully possible: a horse name typed in English shows as wrong characters if the save is taken back to the Japanese ROM. This is about the cartridge save; emulator save states made on the Japanese ROM were not tried.
* **File size:** the patched ROM is 1 MiB (the current No-Intro dump is 1 MiB, with 512 KiB of padding). The extra room holds the English horse-name table.
* **No rule, number or screen was changed.** With the same sample logics and races, the prediction results were the same on the original and the English ROM.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and its horse names, translated everything, wrote the English name display and keyboard (in 8086 assembly) and rebuilt the ROM.
* The final build was put through the full automated QA run in an emulator:
  * all 3,618 horse names were drawn on the race card and on the horse form and read back from video memory, 70 value strings and 224 picture and tile-set units were checked, and all 16 logic error boxes were shown;
  * a Japanese-text detector that logs every tile drawn during 38 scripted routes, 78 random walks and 24,000 idle frames flagged nothing (the same detector run on the original ROM finds the Japanese pictures, so it does see them);
  * the screens captured on both the original and the English ROM were read side by side by Claude, once for the English and once for alignment; the title and intro message were left idle with no input (there is no demo loop);
  * a freeze test of 20 saved states with random input, 2 million frames per ROM, flagged no freeze.
* One final review of the whole game compared the English with the Japanese; its findings were fixed.

**What was not seen on screen** (please report anything odd)

* There is no ending, staff roll or game-over screen in this program.
* Every logic error message (1 to 16) was produced by a really broken logic and seen on screen; so were the record screen with an empty or broken logic and editing the cells of a TABLE block.
* The horse search list was scrolled to the end for the A and M lists (the widest names) and after a 10-letter name, but not for every letter; every name was checked on the race card and horse form, which use the same drawing code.
* Two text items are never drawn by the game itself (the editor word for "all horses" and one help strip).
* It was checked in an emulator, not on real hardware.

**Changelog**

* **v1.1** (2026-12-14) — Fixed a save loss bug inherited from the original. Copying, moving or deleting races could cause a reset to replace saved data with samples. The race list now updates the save checksum immediately. Both source revisions now report the correct 1 MiB output size. Keep a backup. The fix cannot restore data already overwritten. Tested on both hardware IDs in Beetle and through startup in ares. No physical console or full playthrough was tested for this update. Codex made this update.
* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* Horse names: Wikidata (CC0) for 151 names; the rest are our own.
* Another English translation was searched for on 2026-12-10 and none was found (Gio's releases, the patch catalog, GitHub; romhacking.net, GBAtemp and GameFAQs could not be read). If a human translation is released, prefer that one.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-title-menu.png)

3. Welcome message

   ![Welcome message](images/03-intro-message.png)

4. Race card with the prediction marks

   ![Race card with the prediction marks](images/04-race-card.png)

5. Race data form

   ![Race data form](images/05-race-data.png)

6. Horse data form

   ![Horse data form](images/06-horse-data.png)

7. Past-run form

   ![Past-run form](images/07-past-run.png)

8. Horse-name keyboard and search list

   ![Horse-name keyboard and search list](images/08-name-search.png)

9. Logic editor

   ![Logic editor](images/09-logic-editor.png)

10. Help page

   ![Help page](images/10-help.png)

11. Sample race list

   ![Sample race list](images/11-sample-races.png)

12. Logic error message

   ![Logic error message](images/12-logic-error.png)

**How to patch**

You must provide your own copy of the original Japanese game. Apply the BPS file that matches your dump, in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS:

* 1 MiB dump (CRC32 517F962E, the current No-Intro dump): `keiba-yosou-shinkaron-en-1.1.bps`, the result should be CRC32 336641E0.
* 512 KiB dump (CRC32 945FC213, the older dump): `keiba-yosou-shinkaron-512k-en-1.1.bps`, the result should be CRC32 336641E0.

Both give the same English ROM: 1,048,576 bytes. It's a WonderSwan (mono) game, so keep the .ws extension. Another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** the two `.bps` files on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/keiba-yosou-shinkaron-v1.1) (under Assets); use the one for your dump.

**Known issues**

* In v1.1, race edits are saved immediately. If you still use v1.0, open a race and leave it before resetting or switching off after COPY, DEL or MOVE.
* On the keyboard screen, a very wide typed name loses its first letters from view (the end stays visible).
* A horse name typed in kana on the Japanese game that is nine of the widest characters loses one pixel column.
* The help text for the & item says it mixes the values, a literal translation; what the item computes is not known.
* It was not tested on real hardware.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Media Entertainment.

**A Note On My Justifications for AI Use**


I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
