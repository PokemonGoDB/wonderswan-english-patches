# Digimon Adventure: Campaign Limited Version (WonderSwan) - AI English translation patch v1.0

**Digimon Adventure: Campaign Limited Version** (デジモンアドベンチャー カソードテイマー キャンペーンげんていばん) is a Bandai WonderSwan game that was never sold in shops: it is a prize cartridge from the "Digimon Adventure 2000" campaign. It is the Cathode Tamer game (January 2000, the Digimon Adventure partner-raising RPG for the monochrome WonderSwan: you start in Gennai's house, raise a partner such as Agumon, fight on grids and collect Digimon and Variables) with a few changes: a new game starts with every Digimon and Variable already marked as obtained, three small program fixes from Anode Tamer, and one changed rumour line. This patch translates the whole cartridge into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**Credit: this patch is built on Gio's work.** The English text, the proportional-letter display code and the menu pictures start from **Gio (mariovirgili)'s Cathode Tamer English patch v0.9.4** (https://github.com/mariovirgili/WonderSwanColor-AI_Translation/releases/tag/DigimonCathodeTamer_0.9), used with his permission. This patch ports his work to the Campaign Limited Version, checks every one of its 1,997 text slots against the Japanese (about 235 lines changed), redraws the title and V.S. PORTABLE logos, and adds the Campaign's one new line. Please play his Cathode Tamer patch too.

**What's translated**

* **All the text:** story and Digimon House dialogue, menus, Digimon names, attack, Variable and item names and descriptions, battle messages, the Analyzer, the help signs, the staff credits and name entry.
* **The V.S. PORTABLE mini-game** (the TV on the mountain path): all its screens are English (menus, species list, "Press A to link up", "Linking...", "Link done!", WIN!!, LOSE and the link error screens). I have no physical device, so the link exchange itself was checked by playing the device's side from a script on the emulator (`games/digimon-adventure-campaign/qa/dac19/exchange.md`): Link done!, WIN!!, LOSE and the link error screens were all reached. No physical device was tried.
* **Pictures with Japanese lettering, redrawn in the original style:** the title logo (the subtitle reads CAMPAIGN LIMITED VERSION), the V.S. PORTABLE logo, the room signs, the Digimon House sign (made wider so it reads "Digimon House"), and the menu buttons and tabs.
* **Names:** the English dub names where the text fits (Tai, Matt, Izzy, Joe, T.K., Kari, Biyomon, Gatomon and the Digimon and attacks); the term list is `games/digimon-adventure-campaign/notes/termbase.md`.
* **File size:** the patched ROM is the same size as the original, 2 MiB. I have not tried it on real hardware.

**My choices, in short** (I answered all 17 decision items; the full list is in the project's DECISIONS file)

* **Title screen:** the subtitle is the edition's name, CAMPAIGN LIMITED VERSION, on one line in the same letters as the CATHODE TAMER logo. It reaches the monsters on both sides and hides a few dark pixels of their upper edges; no face is covered.
* **Credit:** Gio is credited here, in the patch's information file and on the project's site, not inside the game (the patch adds no lines to the staff credits).
* **Lettering:** letters are 9 rows tall in dialogue, signs, menu buttons and result tabs, to match the Japanese kana as closely as the boxes allow.
* **Shortened names:** twelve long Digimon names are cut to 10 letters on the status page and the grid panel, 26 Variable names are abbreviated in the Variable list, and item names stay at 10 characters. Long names show in full where there is room (the Analyzer, descriptions).
* **No special edition:** the game contains a hidden scene viewer (a blank white screen) left by its makers. It plays story scenes with no player name and can write a broken game over your save, so no patch opens it.

**Changes from the original game**

* **Letters:** the English uses a proportional font in dialogue and a fixed 8-pixel font in the battle windows; a few narrow boxes break long words.
* **Default name:** the default player name is "Ryo".
* **No rule, number or screen was changed.** The save layout is the original's. A save made on the Japanese version was not tested on the English one.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the Campaign ROM differs from Cathode Tamer, moved Gio's work onto it, checked and rewrote every line against the Japanese, and redrew the pictures.
* The final build passed the automated checks: all 1,997 text slots within their limits, a sweep of every slot drawn in its real box (0 flagged), a Japanese-text detector over 87 saved states (no Japanese reaches the screen; the control run on the original finds its Japanese), the title screen idle in English, a 3,360,000-frame random-button soak with no freeze, and a measured alignment audit of every captured screen against the original.
* One independent review compared the English with the Japanese; its findings were fixed and checked.

**What was not seen on screen** (please report anything odd)

* A physical virtual-pet device (the link exchange was only played against a scripted device on the emulator).
* The stage-5 four-round ANALYZE exchange (it draws the same two strings as the rounds I did see).
* Trading on real cartridges over a link cable. It was checked between two linked emulators instead (the English game with the Japanese game, both ways: trades, cancels, a cut cable and link errors).
* With a save made by the Japanese game (it loads and plays in English): the player's kana name inside one of Gennai's lines.
* Real hardware and sound: it was checked in an emulator with scripted routes and saved states, and sound wasn't listened to.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself. English base: Gio's Cathode Tamer patch (used with permission); Digimon names from the English dub.
* Differences between the Campaign, Cathode Tamer and Anode Tamer ROMs: `games/digimon-adventure-campaign/DIFFERENCES.md`.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Name entry (default name Ryo)

   ![Name entry (default name Ryo)](images/02-name-entry.png)

3. Opening story dialogue

   ![Opening story dialogue](images/03-opening-story.png)

4. Dialogue with Agumon in the field

   ![Dialogue with Agumon in the field](images/04-field-agumon.png)

5. Battle menu (Move / Battle / Quit)

   ![Battle menu (Move / Battle / Quit)](images/05-battle-menu.png)

6. Battle won (WIN!!)

   ![Battle won (WIN!!)](images/06-battle-win.png)

7. Gennai Home with its sign and a full dialogue line

   ![Gennai Home with its sign and a full dialogue line](images/07-gennai-home.png)

8. V.S. PORTABLE: "Link done!"

   ![V.S. PORTABLE: "Link done!"](images/08-vs-portable-link-done.png)

**How to patch**

Apply the BPS file to your Japanese ROM in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. Check your ROM first: Japanese ROM **Digimon Adventure Campaign Limited Version.ws** (CRC32 `7E03E8DA`, 2,097,152 bytes). The cartridge is not in the No-Intro list, so your file may be named differently; the CRC32 is what counts.

* Standard: `digimon-adventure-campaign-en-1.0.bps`

The result is 2,097,152 bytes and its CRC32 should be `BEB4E773`. It's a monochrome WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. I could not test the result on real hardware or flash cartridges.

**Download:** `digimon-adventure-campaign-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/digimon-adventure-campaign-v1.0) (under Assets).

**Credits:** Based on the Cathode Tamer English translation and display code by Gio (mariovirgili), https://github.com/mariovirgili/WonderSwanColor-AI_Translation/releases/tag/DigimonCathodeTamer_0.9 (used with permission). Revision, port to the Campaign Limited Version and logo art: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bandai.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
