# Nazo Ou Pocket (WonderSwan) - AI English translation patch v1.1

**Nazo Ou Pocket** (謎王 pocket) is Bandai Visual's 1999 quiz game for the monochrome WonderSwan, released only in Japan. It has two modes. The story mode (王国侵入, Kingdom Invasion on the English menu) is a quiz adventure in the Riddle Kingdom: you walk the map, meet sages and gate guards, and fight quiz bouts at the gates, collecting items such as the life item, the Proof and the Seal. The quiz-only mode (クイズ独房) is called Quiz Cell here. The game holds 5,000 questions in 15 pools and six question types. This patch translates the whole game into English, in two editions (see below).

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the text:** the 5,000 questions and their 14,700 answer choices, every story line (the sages, guards and the Riddle King), the menus, rules cards, status pages and the staff credits.
* **Pictures with Japanese lettering, redrawn in the original style:** the title menu, the quiz header (Q1 to Q20), the WIN and LOSE cards, the HIT, MISS and ANS marks, the EXILED banner, the gate words FIRST, SECOND and THIRD, the item prompt, the item boxes on the floor, the tower captions (CHANGE and INTO ME) and the status-bar labels, including SEAL. The game logo is kept as drawn.
* **Questions that only work in Japanese:** about one question in ten (roughly 480 of 5,000, a sampled estimate) depends on Japanese words: kanji parts, readings, puns, proverbs and loanword coinages. These cannot be translated word for word, so each is rewritten as an English question of the same kind and subject, with a true and checkable answer. Japan-specific trivia that has a factual answer (sumo, TV, emperors, prefectures) is translated as it stands.
* **File size:** the patched ROM is 2 MiB, double the original's 1 MiB, because the English text needs about 700 KB and the original had about 45 KB free. I have not tried it on real hardware.

**The two editions**

* **Standard** states the facts exactly as the Japanese game does, wrong or out-of-date ones included. This is the faithful translation.
* **Corrected Facts** is the same game, but 113 questions whose facts are wrong, dated or doubtful are corrected. Each correction was written down with the Japanese and the reason.
* Six questions are fixed in both editions because they are not facts: one stores the same choice twice, so the quiz would show two identical answers, and five had translation faults.

Pick Standard if you want the game as it was; pick Corrected Facts if you would rather not learn a wrong answer. Everything else is identical.

**My choices in short** (I answered all 12 decision items; the full list is in the project's DECISIONS file)

* **Names:** Riddle Kingdom, Mountain Gate, Quiz Cell, and the two sages Kodo and Torama, read as the game's manual prints them. The patch is named "Riddle King Pocket" in my notes.
* **Rewritten questions:** Japanese-only questions are rewritten as same-kind English questions, as described above.
* **Staff credits:** romanised from the kanji with guessed readings, since the game shows no kana for them (the sage names come from the game's manual).
* **Two editions:** the original's wrong facts are kept in Standard and fixed in Corrected Facts, so you can choose.
* **Item boxes:** the two item boxes on the floor show the single letters L (the life item) and P (the Proof), centred in the original frame.
* **Ordering quizzes:** they lose the game's appended "Put them in order!", because every English ordering question already says it, and the repeat would have split mid-word at the box edge.
* **Intro box:** reads "Where?".
* **Status page:** the life label reads `S.LIFE:`.
* **LOSE card:** the O is drawn with an open hole, so it reads as a brush letter.

**Changes from the original game**

* **Letter size:** English lettering is 9 pixels tall against the original's 11, so that it fits. Picture cards keep the original size.
* **Tower labels:** the room and floor names on the tower save screen were cut off at the original width, so I widened that label window and moved it down one tile row. Every name now shows whole.
* **Quiz text:** quiz questions are drawn one pixel higher than before, so the descenders of a fourth line clear the speech bubble.
* **ROM size:** 2 MiB instead of 1 MiB; saves are interchangeable with the Japanese version.
* **No rule, number or question order was changed** other than the rewrites and corrections described above.

**How it was made: AI translation, independent checks, human decisions**

* Claude worked out how the cartridge stores its text and pictures, translated and redrew everything, built the English text renderer and rebuilt the ROM.
* The final Standard version passed all 13 automated checks, one of them with a judged flag:
  * 20,200 question strings read back from the finished ROM: plain letters only, none missing, all fitting their boxes;
  * every one of the 5,000 questions and all 535 story lines forced onto the screen through the game's own text boxes, with nothing cut off or left in Japanese;
  * a Japanese-text detector that logs every tile drawn, run over 219 saved states, with no Japanese reaching the screen;
  * the attract-mode loop, the endings and the credits;
  * 452 inventory screens and 24 random-press runs compared with the original.
* The random-press run flagged one thing: the gate guard repeats a speech you have already heard and writes nothing new for a while. It did not freeze.
* The Corrected Facts edition got the string check, the full question sweep and the full story sweep.
* After the first full build I played every flow in the emulator and fixed what I found: three pictures still in Japanese, a doubled space, a stray tick, a cut-off `Start`, an off-centre title, a reworded story line and the quiz text height.
* The changed screens were looked at on side-by-side sheets.

**What was not seen on screen** (please report anything odd)

* **No human has played it through.** It was checked with scripted routes and saved states in an emulator, not on real hardware. The emulator played the gate battle, a win, a loss, the side gate, the quizzes and the endings. Sound wasn't listened to.
* An item pickup on the map itself was not seen (pickups draw no text; the counters they change were seen on the status page).
* The later bosses were not reached by natural play. I reached them by setting the game's scene number in memory; their text and pictures are real.
* The eight tower room prompts were not reached by play. The room and floor labels were all seen, by setting the room number in memory.
* There is no debug menu; I searched for one.

**Changelog**

* **v1.1**: the sage 虎魔 is now Torama, the reading in the game's manual (was Koma).
* **v1.0**: first public release, in two editions.

**Sources consulted**

* Japanese text: the WonderSwan ROM itself.
* No other English translation of this game was found.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Title menu

   ![Title menu](images/02-mode-menu.png)

3. Story introduction

   ![Story introduction](images/03-story-intro.png)

4. Plaza map with the LIFE and SEAL bar

   ![Plaza map with the LIFE and SEAL bar](images/04-plaza-status-bar.png)

5. A sage speaks

   ![A sage speaks](images/05-sage-speech.png)

6. Quiz question with four choices

   ![Quiz question with four choices](images/06-quiz-question.png)

7. Quiz Cell menu, listing the question types

   ![Quiz Cell menu, listing the question types](images/07-quiz-cell-menu.png)

8. WIN card

   ![WIN card](images/08-win-card.png)

9. Rules card, with the Proof (P) box

   ![Rules card, with the Proof (P) box](images/09-rules-card-proof.png)

10. Status page

   ![Status page](images/10-status-page.png)

11. Tower caption

   ![Tower caption](images/11-tower-caption.png)

12. Staff credits

   ![Staff credits](images/12-credits.png)

**How to patch**

Apply a BPS file to the Japanese ROM **Nazo Ou Pocket (Japan).ws** (1,048,576 bytes, CRC32 `4ED8820C`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. Choose one edition:

* Standard: `nazo-ou-pocket-en-1.1.bps`; the result is 2,097,152 bytes and should be CRC32 3AF86DD8.
* Corrected Facts: `nazo-ou-pocket-en-corrected-1.1.bps`; the result is 2,097,152 bytes and should be CRC32 3D0CBEA7.

It's a WonderSwan game, so keep the .ws extension. The patched ROM grows to 2 MiB; saves are interchangeable with the Japanese version, so a save from one works in the other. You must provide your own copy of the original Japanese game to apply it. The patch only fits this dump (CRC32 `4ED8820C`); another revision is refused or gives a wrong result. I could not test the result on real hardware or flash cartridges.

**Download:** `nazo-ou-pocket-en-1.1.bps` (Standard) and `nazo-ou-pocket-en-corrected-1.1.bps` (Corrected Facts) on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/nazo-ou-pocket-v1.1).

**Known issues**

* It hasn't been played through by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* The gate guard can repeat a speech you have already heard before moving on, as described above.
* About one question in ten is a rewrite, not a literal translation, in both editions.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project. Original game: Bandai Visual.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
