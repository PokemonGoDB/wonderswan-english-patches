# Shaman King: Asu e no Ishi (WonderSwan Color) - AI English translation patch v1.1

**Shaman King: Asu e no Ishi** (シャーマンキング 未来への意志, "Shaman King: Will for the Future") is a story RPG for the WonderSwan Color, published by Bandai in 2002. Based on Hiroyuki Takei's manga *Shaman King*, it follows Yoh Asakura, Amidamaru, Anna, Manta, Ren, Horohoro, Ryu, Faust, Chocolove, Lyserg and the rest of the cast through 31 chapters from Funbari Hill to the Shaman Fight and the battles against Hao. Between story chapters you visit locations on the Funbari Hill map, grow your shamans and guardian ghosts on the Training Ground board using Five-Element Seals, and fight turn-based battles with Arts, elemental attacks and Over Souls; it also supports 2-player co-op link battles against the CPU. It was released only in Japan. This patch translates the whole game and redraws the pictures that carry lettering.

> **Please read:** this translation was made **with AI** (Claude), as a hobby project. A person (me) made every judgement call before release, but nobody on the project is a professional translator. I'm sharing it as it is for anyone who wants to play. Please **don't upload it to romhacking sites** (romhacking.net and the like). It may not be up to the standard of a real fan translation and it doesn't belong there.

**What's translated**

* **All the game's text:** all 3,861 dialogue and event messages, menus, items, special moves, battle messages, the 86 skill descriptions of the developers' memo list, battle cries (including the 31 lines of the developers' demonstration battle), status and party screens, place names, link-play text and the staff credits.
* **Pictures redrawn in English** in the original style: the title-screen subtitle plate (`WILL FOR THE FUTURE`, carved into the sword blade like the original) and title menu, all 71 speaker name plates, battle and HUD labels (`SHAMAN`, `SPIRIT`, `MATERIAL`, `ITEMS`, `SPECIAL`, `PARTY`, `STATUS`, `SAVE`, `GROWTH`), `READY`, `FIGHT!!`, `SHAMAN FIGHT!`, `START!!` intro banner, the boot copyright screen, the element orbs of the attract-mode pentagram (`Wo` / `Fi` / `Ea` / `Me` / `Wa`), the station boards (`FUNBARI HILL`, `IKEIKEBUKURO`, `IZUMO CITY`), the green platform sign (`FUNBARI ONSEN` / `LAWNS`), the red shop banner (`OPEN`), and the four link stage names (`Warm-up`, `Asakura`, `X-Laws`, `Hao Duel`).
* **The look:** English text is drawn with a custom proportional 12-dot font (`skm-latin12`, capitals and digits 10 px high — the same height as the game's own Latin letters and katakana), keeping the 2-line dialogue box readable while staying within the original 4 MiB cartridge size.
* **Names and wording:** 82 decision items were reviewed with screenshots and answered by me across four rounds. Character and series names follow the accepted English manga/anime forms (`Chocolove`, `Horohoro`, `Lyserg`, `Redseb`, `Seyrarm`, `Meene`, `Peyote`, `Tokageroh`, `Morphin`, `Venstar`, `Cebin`, `Denbat`, `Amidamaru`, `Bason`, `Kororo`, `Over Soul`, `furyoku`, `Shaman Fight`). The original big katakana title logo (`シャーマンキング`, alongside the English `SHAMAN KING`), the zodiac kanji strip on the Training Ground, and the zodiac kanji wall on the battle-entry arena backdrop are kept Japanese on purpose. `真空仏陀切り` is unified to `Vacuum Slash` in both the special list and the battle cry so the name fits cleanly before the affinity icon and stays consistent; `ふんばり浴衣` is `Funbari Kimono` so it fits one row in the 72 px item list; the two graphic-designer credit headings read `Artists` to clear the names below; the Status screen panel heading keeps `SPIRIT` paired with `SHAMAN`.
* **Saves:** the patch keeps the original save layout unchanged, so saves are interchangeable with the Japanese version.
* **File size:** the patched image stays **4 MiB** (4,194,304 bytes, the WonderSwan Color's largest ROM size). I have not tested it on real hardware or a flash cartridge.

**Two patches: Standard and Debug edition**

* **Standard** (`shaman-king-asu-e-no-ishi-en-1.1.bps`): the full English translation above, with gameplay and menus unchanged. Play this one.
* **Debug edition** (`shaman-king-asu-e-no-ishi-en-debug-1.1.bps`): the exact same translation plus a 99-byte patch that opens the developers' two unused screens from the `PUSH START BUTTON` title screen:
  * **Hold B + press START** for the **Test Menu** (mode `0Bh`): `Battle` starts a fixed cemetery battle against Silva and returns to the test menu; `Select 1–3` show `UNDER CONSTRUCTION`; B or START restarts cleanly from the copyright screen.
  * **Hold any Y button (Y1–Y4) + press START** for the **Portrait / Background Viewer** (mode `14h`): X up/down cycles characters, X left/right expressions, Y left/right backgrounds, Y up/down special-move cut-ins (clamped safely to `0–28` so it does not crash past the ends like the original). B restarts cleanly when the screen is still.
  * Pressing **START** alone plays the game identically to the standard patch. For testers; checked in an emulator only.

**How it was made: AI translation, independent checks, human decisions**

* Claude mapped the cartridge's uncompressed Shift-JIS script banks (`00–07`), name/item tables (bank `3A`), code-bank strings, 4bpp planar picture resources, and 12x12 blitter; built a variable-width font renderer and relocator that fits inside the 4 MiB ROM; translated the script; and hand-drew the English picture resources.
* The final build (`skm29`, commit `f35b134f`) passed all 15 automated QA checks: static check (3,861 script units redirected, 682 code strings patched, 0 problems; 35/35 redrawn pictures pixel-exact), rendering sweep of all 3,861 dialogue boxes (0 flagged; original verified as control), runtime Japanese detector across power-on and 54 saved states (0 Japanese glyphs; original verified as control), full 2-loop attract capture on both ROMs, endings and credits capture through title return, fresh power-on screen inventory (267 pairs), measured alignment audit (0 unknown flags), and two random-press soak suites across 22 states (set A: 2 × 80,000 frames; set B: 2 × 40,000 frames; 0 flags, 0 insensitive states; planted-hang self-test caught). All 386 captured screens were reviewed in the ledger (0 pending).
* Separate mechanics audit, independent script/screen reviews, and full + targeted independent checklist runs were completed and every build/documentation finding was fixed before release.
* All 82 decision items were answered by me across four rounds (final round answered 2026-11-30).

**What was not seen on screen** (please report anything odd)

* **No human playtest through the whole game.** It was tested via scripted routes, saved states, and linked emulator pairs, not played start-to-finish by hand or tested on real hardware / flash cartridges.
* **Not seen on screen:** winning the scripted-loss Silva battle (loss and retry seen; battle-68 win seen); late-chapter shops and late Training Grounds; an Options screen (the game has none); the battle element wheel on a natural load (drawn and seen after forcing a reload); the night station backdrop via natural script trigger (redrawn signs verified by forcing the BG index); the status panels of the six spirits other than Amidamaru (they share the same tile set); the link-battle **win** path and its reward lines (translated and checked as text; EN–EN, JP–JP and EN–JA handshake, party pick, all four stage names, Round 1 battle, loss path and cable-cut `Link error` were all seen on linked emulator pairs); dead strings with no caller (1 duplicate string, 29 dead effect labels, 34 unreferenced battle cries).
* **Mixed EN–JA link play:** English-with-English link works cleanly; English-with-Japanese works with normal pauses between button presses, but rapid A presses at the post-battle rematch prompt can trigger `Link error` on one console due to typing-speed differences. Play English with English when you can.
* **Attract / credit frame timing:** the timing hooks keep the overall loop pace identical to the original (49,454 attract iterations and 15,835 credit iterations in both versions); each of the six attract captions appears 1 frame (16.7 ms) later than the original, and credit pages have 1–5 frames of draw transient before matching the original's frames.

**Changelog**

* **v1.1** (2026-12-14) — The startup notice on an original monochrome WonderSwan is now in English. The game still requires Color hardware. Codex made this update. Startup was checked in an emulator using both hardware IDs. All six Color captures through frame 1,200 matched v1.0. Testing covered startup only, without a physical console.
* **v1.0**: first public release (Standard and Debug edition).

**Sources consulted**

* Japanese text: the WonderSwan Color v1.1 ROM itself.
* Series names and terms: official English *Shaman King* releases (VIZ / Kodansha manga, 2001/2021 anime, Anime News Network, MyAnimeList) and established fan usage where official sources differ. I searched for another English translation on 2026-11-26 (web searches in English and Japanese, cdromance, retrogametalk): none found. If a human translation is released, that one should be preferred.

**Images** (original on the left, English on the right)

1. Title screen: original katakana logo kept, subtitle redrawn as `WILL FOR THE FUTURE`

   ![Title screen: original katakana logo kept, subtitle redrawn as WILL FOR THE FUTURE](images/01-title.png)

2. Title menu (`New Game`, `Continue`, `Link`)

   ![Title menu (New Game, Continue, Link)](images/02-title-menu.png)

3. Opening narration

   ![Opening narration](images/03-narration.png)

4. Story dialogue with redrawn speaker name plates

   ![Story dialogue with redrawn speaker name plates](images/04-dialogue.png)

5. Funbari Hill map

   ![Funbari Hill map](images/05-map.png)

6. Cemetery story event

   ![Cemetery story event](images/06-cemetery-event.png)

7. Field menu (`Status`, `Items`, `Special`, `Party`, `Growth`, `Save`)

   ![Field menu (Status, Items, Special, Party, Growth, Save)](images/07-menu.png)

8. Status screen (`SHAMAN` / `SPIRIT`, stats, element levels, `GP`, `CLASS 8TH`)

   ![Status screen (SHAMAN / SPIRIT, stats, element levels, GP, CLASS 8TH)](images/08-status.png)

9. Items screen

   ![Items screen](images/09-items.png)

10. Special moves list

    ![Special moves list](images/10-special-moves.png)

11. Training Ground (Growth) board

    ![Training Ground (Growth) board](images/11-grow-board.png)

12. Battle commands (`Wait` / `Go!`, `Attack`, `Arts`, `Elem`, `Soul`)

    ![Battle commands (Wait / Go!, Attack, Arts, Elem, Soul)](images/12-battle-commands.png)

13. Battle message

    ![Battle message](images/13-battle-message.png)

14. Staff credits

    ![Staff credits](images/14-credits.png)

15. Startup warning on the original monochrome WonderSwan

   ![Startup warning on the original monochrome WonderSwan](images/15-monochrome-startup.png)

**How to patch**

Apply the BPS file to the Japanese ROM **Shaman King - Asu e no Ishi (Japan) (Rev 1).wsc** (4,194,304 bytes, CRC32 `34908CB4`) in your browser with the [Swan Revival patcher](https://swanrevival.com/patcher/), or with Floating IPS, beat or ROM Patcher JS. The result is 4,194,304 bytes:

* Standard: `shaman-king-asu-e-no-ishi-en-1.1.bps`; the result should be CRC32 2B105D02.
* Debug edition: `shaman-king-asu-e-no-ishi-en-debug-1.1.bps`; the result should be CRC32 14473A20.

It's a WonderSwan Color game, so keep the .wsc extension. You must provide your own copy of the original Japanese game to apply it. The patch only fits the v1.1 dump (CRC32 `34908CB4`); another revision is refused or gives a wrong result.

**Download:** `shaman-king-asu-e-no-ishi-en-1.1.bps`, `shaman-king-asu-e-no-ishi-en-debug-1.1.bps` on the [release page](https://github.com/PokemonGoDB/wonderswan-english-patches/releases/tag/shaman-king-asu-e-no-ishi-v1.1).

**Known issues**

* It hasn't been played start to finish by a person (see "What was not seen on screen"). If you find leftover Japanese or anything broken, please tell me where it happened.
* Mixed English–Japanese link play can show `Link error` if A is mashed quickly at the rematch prompt; link two English ROMs or pause briefly between presses.
* A save state made on the Japanese ROM and loaded on the English build keeps previously loaded Japanese VRAM tiles until the screen redraws them. Cartridge SRAM saves are fully interchangeable.

**Credits:** Translation and hacking: Claude (Anthropic) for the WonderSwan Translation Project.

**A Note On My Justifications for AI Use**

I have been an avid fan of the Wonderswan system for a very long time now. It was actually a motivating factor for my various attempts to learn Japanese (which have all failed so far). I always wanted to explore the game catalog more, but the lack of English translations made it extremely difficult to do so. Here's the thing: There's a reason many of these games have not been translated yet. It's not just the fact that Japanese > English translation is difficult. There's also the fact that the original developers used all kinds of tricks and technical feats to make these games work. Most games do not have a searchable directory of text that you can just replace with English equivalents. While some are easier than others, translations for some of these would take not only an expert in Japanese > English translation, but also someone with vast game development and programming experience.

I say all that to say: I get why people are apprehensive about AI usage for this type of thing. However, these games have been around for a very long time now and most of them have still not received a translation. I (and others) have chosen to spend our time and money to utilize AI to translate the games and actually make them playable for the wider community. If you don't agree with that, that's completely fine. I am more than happy to remove any of my translations if better, human ran translations are released at a later date. We already decided to skip any games where someone is actively working on a manual translation. While nowhere near what a manual translation effort would be, I do spend a considerable amount of time trying to work through each game's translation. I stress over small details and try my best to make the right calls. And I've probably messed some stuff up, which is why I welcome feedback.

I'm just looking forward to digging through all of these games. It's a great time to be into Wonderswan games.
