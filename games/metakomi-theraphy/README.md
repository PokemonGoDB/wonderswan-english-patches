# Metakomi Therapy: Hey, Listen! (WonderSwan) - AI English translation patch v1.0

**Metakomi Therapy: Hey, Listen!** (メタコミセラピー ねぇ聞いて！) is a chat program for the WonderSwan by Media Entertainment, released only in Japan in 2000. Yuyu, a wobbly hand-drawn creature, lives in your console and wants to hear about the people in your life: who likes whom, who is related to whom, who did what. It remembers, gossips, tells fortunes, sets psychological tests and puzzles, and trades rumors with other players' Yuyus over the link cable. This patch translates the whole game into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the conversation:** about 7,300 speech bubbles and 770 answers, with the 247 chit-chat topics, the fortunes, the compatibility readings, the dream readings and the psychological tests.
* **Typing:** the on-screen keyboard has the Latin alphabet instead of kana. The words Yuyu listens for when you type an answer are now the English words you would type.
* **The menus and lists,** Yuyu's profile and the staff roll.
* **Pictures with Japanese lettering, redrawn:** the title logo and the 24 labels on the Relation Puzzle's board, such as COUPLE, RIVALS and SWORN ENEMY.
* **Lettering:** the English uses letters of different widths, so a line holds about twice as many letters as the Japanese. The patched ROM is 4 MiB; the original is 2 MiB.

**My choices, in short** (I answered all 4 decision items on 2026-12-10; the full list is in the project's DECISIONS file)

* **Yuyu's voice** is a cheerful friend's. Like the Japanese, Yuyu says its own name where most people would say "I".
* **The title** is "Metakomi Therapy: Hey, Listen!". ROM lists spell it "Theraphy"; the game's own title screen says "Meta Communication Therapy".
* **Compatibility** is the name of 相性占い, because it isn't only about love.
* **The puzzle labels** are single words or pairs in capitals. Three are looser than the rest because of the space: STUCK (a bond you can't break), ADVICE (someone you turn to) and MENTOR (master and pupil).

**Changes from the original game**

* **Names:** Yuyu asks for your first name and then your last name; the Japanese asks for the family name first.
* **Tall puzzle labels** are English words turned on their side, where the Japanese is written downward.
* **Link play with a name the other game can't show:** the original drew whatever was left in memory behind the name. The patch leaves the name blank.
* Nothing else about how the game plays was changed.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its conversations, translated everything from the Japanese, redrew the pictures and rebuilt the ROM.
* The final build passed its automated checks: a detector that looks for Japanese text during random play found none (the same test on the original finds it), an alignment check against the original, and a random-press soak of more than 8 million frames.
* Every bubble and answer in the game was drawn on screen by the test tools.
* All the typed-word answers tested lead to the same reply as in the original (146 of 146).
* The link cable was tested with two emulators joined together: English with English and English with Japanese.
* A review of the game against the Japanese was done, and its findings were fixed.

**What was not seen on screen** (please report anything odd)

* **No human playtest.** It was checked with scripted routes and saved states in an emulator, not on real hardware. Sound wasn't listened to.
* The game picks its chit-chat and fortunes at random. The tests called each one up directly instead of waiting for it.
* One Japanese picture stays: a notice for sample cartridges that the game sold in shops never shows.

**Saves and linking**

* A Japanese save isn't carried over. The game notices it and offers to start again.
* English and Japanese cartridges can link, but names and rumor mails travel as keyboard positions, so a name typed on one shows as different letters on the other.

**Hidden features** (they were in the original too)

* While Yuyu is talking, hold X1, X3, Y2, Y4 and B, then press START, to see a debug screen of what Yuyu knows about each person.
* The cartridge also holds a sound test and a screen that starts any conversation by number. Nothing in the game opens them.

**Changelog**

* **v1.0**: first public release.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Meeting Yuyu

   ![Meeting Yuyu](images/02-first-meeting.png)

3. Typing your nickname

   ![Typing your nickname](images/03-keyboard.png)

4. Main menu

   ![Main menu](images/04-menu.png)

5. Telling Yuyu something

   ![Telling Yuyu something](images/05-topics.png)

6. Let's Play

   ![Let's Play](images/06-lets-play.png)

7. Relation Puzzle (the board is dealt at random)

   ![Relation Puzzle (the board is dealt at random)](images/07-relation-puzzle.png)

8. Choosing people for a compatibility reading

   ![Choosing people for a compatibility reading](images/08-compatibility.png)

9. Psychological tests

   ![Psychological tests](images/09-psych-tests.png)

10. Secrets

   ![Secrets](images/10-secrets.png)

11. Rumor Mail

   ![Rumor Mail](images/11-rumor-mail.png)


**How to patch**

Apply the BPS file to the Japanese ROM **Metakomi Theraphy - Nee Kiite! (Japan).ws** (2,097,152 bytes, CRC32 `A3EAD689`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The file to use is `metakomi-theraphy-en-1.0.bps`; the result is 4,194,304 bytes and should be CRC32 464B7A29.

It's a WonderSwan game, so keep the .ws extension. You must provide your own copy of the original Japanese game to apply it. I could not test the result on real hardware or flash cartridges.

**Download:** `metakomi-theraphy-en-1.0.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/metakomi-theraphy-v1.0).

**Known issues**

* It hasn't been played through by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Media Entertainment.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
