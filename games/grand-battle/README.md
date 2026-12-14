# One Piece: Grand Battle Swan Colosseum (WonderSwan Color) - AI English translation patch v1.5

**From TV Animation One Piece: Grand Battle Swan Colosseum** is Bandai and Dimps' 2002 fighting game for the WonderSwan Color, released only in Japan. It covers the story up to the Alabasta saga: Twin Capes, Whisky Peak, Little Garden, Drum Island, then Alabasta. In Event Battle each of the 13 fighters takes on seven opponents across seven stages, with a short exchange before every fight. Most of them replay a moment from the series, and a few are "what if" match-ups that never happened in canon. Along the way there's a Kung-fu Dugong bonus round, a final showdown with Crocodile in the underground temple, and 60 wanted posters to collect, each with its own effect.

This patch translates it into English.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call and played the build before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* All the game's text: every Event Battle scene, all 13 endings, the battle call-outs, the wanted posters and their effects, and the Luffy vs Crocodile finale.
* Graphics: the title menu, banners, buttons, settings, the Continue screen, the poster screen, the character name tags on select and VS screens, stage names, the Stage Select banner, the Mini-Game result and ranking lines, the link-cable message and the copyright screen. All of them are redrawn in English in the original's colours and layout.
* Wanted posters: Mihawk's heading 世界最強剣士 now reads "Greatest Swordsman". Nine posters whose artwork printed Bandai's 2002 spellings (PERU, COSA, CARUE...) now show the names fans know (PELL, KOZA, KAROO...), redrawn from the posters' own lettering.
* Left original: the title logo stays Japanese, and 絶対正義 ("Absolute Justice") on the Marines' posters is kept because it's part of the artwork and looks cooler.

Names follow what most fans use online (the One Piece Wiki), not any one publisher: Monkey D. Luffy, Roronoa Zoro, Nami, Usopp, Sanji, Tony Tony Chopper, Tashigi, Smoker, Mr. 2 Bon Clay, Miss All Sunday, Sir Crocodile, Portgas D. Ace, Mr. 1 (Daz Bonez), Karoo, Koby and Benn Beckman. Attack call-outs use the English names fans know: Gum-Gum Axe, Lion Song, Fire Fist, Flame Fence, Cloven Rose, Mouton Shot. Places: Twin Capes, Whisky Peak, Little Garden, Drum Castle, Nanohana Harbor, Sandora River, Rainbase, Alubarna. Bon Clay keeps his voice: "okama" and Okama Kenpo as in the manga, "moi" for あちし, and "Don't be ridicu-loooous!!".

**How it was made: AI translation, independent checks, human decisions**

* Claude translated the script directly from the Japanese text in the ROM, and did all the hacking (text engine, font, graphics).
* A second, independent Claude reviewer checked all 292 messages against the Japanese and corrected 17. A polish pass followed, and a separate verifier checked every proposed change against the Japanese: 41 of 42 accepted.
* Every message was rendered in an emulator with every glyph logged: 292 messages, 718 pages, no overflow and no leftover Japanese. All 13 Event Battle routes were played to their endings by script without any Japanese reaching the message box.
* A final pass reread every message against the Japanese, played Grand Battle mode (Single and Tag), paged through all 60 wanted posters, and watched the staff roll.
* The judgement calls were listed with the Japanese, a literal reading and the options, and I decided each one by hand. They include names and epithets, Bon Clay's speech, a few departures from the literal text, and which graphics to keep. Then I played it.

**Changelog**

* **v1.5** (2026-12-14) — Translated the pause commands Resume, Character Select and Title. Tested all three destinations. Tested on both hardware IDs in Beetle and through startup in ares. No physical console or full playthrough was tested for this update. Codex made this update.
* **v1.4** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.3. Testing covered startup only, without a physical console.
* **v1.3**: names checked one by one against what fans use. Fixes Carue to Karoo (in the text and on the poster), Coby to Koby (the poster keeps its original KOBY), Ben to Benn Beckman, and four move names (Bombardier Arabesque, Atomic Spar, Flame Fence, Cloven Rose).
* **v1.2**: first public release. Compared with the earlier private builds, it adds Mihawk's poster heading in English, the official names on nine posters (both found by the final pass), and a better line break in one dialogue line.

**Sources consulted**

* Japanese text: the WonderSwan Color ROM itself.
* Names, techniques and places: the One Piece Wiki (onepiece.fandom.com), as the measure of what fans use. Mr. 2 stays Bon Clay, as in every English release.
* Fonts: hand-drawn pixel fonts made for this patch; banner lettering in Avenir Next Condensed Demi.

**Images** (original on the left, English on the right)

1. Title screen

   ![Title screen](images/01-title.png)

2. Options menu

   ![Options menu](images/02-options.png)

3. Character select

   ![Character select](images/03-character-select.png)

4. Event Battle: Sanji scolds Luffy

   ![Event Battle: Sanji scolds Luffy](images/04-sanji.png)

5. Tashigi challenges Zoro

   ![Tashigi challenges Zoro](images/05-tashigi-vs-zoro.png)

6. Bon Clay

   ![Bon Clay](images/06-bon-clay.png)

7. Kung-fu Dugong bonus round

   ![Kung-fu Dugong bonus round](images/07-kung-fu-dugongs.png)

8. Stage Select

   ![Stage Select](images/08-stage-select.png)

9. Wanted posters: Mihawk

   ![Wanted posters: Mihawk](images/09-wanted-posters.png)

10. Crocodile in the underground temple

   ![Crocodile in the underground temple](images/10-crocodile.png)

11. Copyright screen

   ![Copyright screen](images/11-copyright.png)

12. The main menu: Event Battle, Grand Battle, Options, Treasure

   ![The main menu: Event Battle, Grand Battle, Options, Treasure](images/12-main-menu.png)

13. Grand Battle: choosing the mode

   ![Grand Battle: choosing the mode](images/13-grand-battle-mode.png)

14. The Treasure menu with Mini-Game

   ![The Treasure menu with Mini-Game](images/14-treasure-menu.png)

15. Game Settings: computer level, time limit, erase data, sound test

   ![Game Settings: computer level, time limit, erase data, sound test](images/15-game-settings.png)

16. The Battle Ranking screen

   ![The Battle Ranking screen](images/16-battle-ranking.png)

17. Wanted Posters: reading a poster effect

   ![Wanted Posters: reading a poster effect](images/17-poster-effect.png)

18. Mini-Game: the Disciples count at the end of the round

   ![Mini-Game: the Disciples count at the end of the round](images/18-mini-game-result.png)

19. The Disciple Ranking

   ![The Disciple Ranking](images/19-disciple-ranking.png)

20. Event Battle: location card, Drum Castle

   ![Event Battle: location card, Drum Castle](images/20-drum-castle.png)

21. Event Battle: Luffy answers Sanji

   ![Event Battle: Luffy answers Sanji](images/21-luffy-hungry.png)

22. Event Battle: Zoro at Whisky Peak

   ![Event Battle: Zoro at Whisky Peak](images/22-zoro-huh.png)

23. Event Battle: Usopp and the broken seat

   ![Event Battle: Usopp and the broken seat](images/23-usopp-wrecked.png)

24. Event Battle: Chopper

   ![Event Battle: Chopper](images/24-chopper-not-food.png)

25. Event Battle: versus screen, Chopper and Sanji

   ![Event Battle: versus screen, Chopper and Sanji](images/25-vs-chopper-sanji.png)

26. Event Battle: Smoker at Marine HQ

   ![Event Battle: Smoker at Marine HQ](images/26-smoker-whip.png)

27. Event Battle: Marine versus screen, Tashigi and Smoker

   ![Event Battle: Marine versus screen, Tashigi and Smoker](images/27-vs-marine.png)

28. Event Battle: Baroque Works versus screen, Mr.2 and Nami

   ![Event Battle: Baroque Works versus screen, Mr.2 and Nami](images/28-vs-baroque-works.png)

29. Event Battle: Usopp introduces himself

   ![Event Battle: Usopp introduces himself](images/29-usopp-king.png)

30. Event Battle: Miss All Sunday at Whisky Peak

   ![Event Battle: Miss All Sunday at Whisky Peak](images/30-miss-all-sunday.png)

31. Event Battle: Chopper guards Drum Castle

   ![Event Battle: Chopper guards Drum Castle](images/31-chopper-castle.png)

32. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/32-monochrome-startup.png)

33. Pause menu

   ![Pause menu](images/33-pause-menu.png)

**How to patch**

Apply the BPS to the Japanese ROM "From TV Animation One Piece - Grand Battle Swan Colosseum (Japan)" (CRC32 F8A1DD2B) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result should be CRC32 10BE593F. The ROM keeps its size (8 MB), so it runs anywhere the original does. Keep the .wsc extension.

You must provide your own copy of the original Japanese game to apply it.

**Download:** `grand-battle-en-1.5.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/grand-battle-v1.5).

**Known issues**

* Link-cable features (poster trading and 1P vs 2P) couldn't be tested here, because I don't have two flash carts currently. Their messages are translated but haven't been seen on two consoles.
* The title logo is still the Japanese one, on purpose.
* If you find leftover Japanese, cut text or a crash, please tell me where it happened.

**Technical notes (for the curious)**

* New proportional font (8-pixel capitals with a drop shadow), drawn at any pixel offset inside the game's 16x16 text cells by a small hook in its glyph routine. About 35 characters fit on a line.
* The English script lives in a bank that was empty in the original. Each Japanese message now starts with an 8-byte jump to its English version, so every existing pointer still works.
* The ROM doesn't grow: all new text and code sit in space that was blank (FFh) in the original.
* The developers left some unused scenes in the game: a ROM version screen ("ROM Ver. 0.031 02/05/27"), a character and palette viewer, a link-cable test and two debug battles. They're already in English and no menu reaches them, so the patch leaves them alone.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
