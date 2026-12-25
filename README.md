## Age of Empires III: Definitive Edition — Mods of the Year 2026 (temporarily without multiplayer)

<img width="1280" height="720" alt="a256209d-2303-4b73-988e-ab7487cbaf26" src="https://github.com/user-attachments/assets/4eca71c3-8a6d-4eb5-a669-24f25d868cde" />

**MOTY2026** is a unified 2026 snapshot modpack for *Age of Empires III: Definitive Edition* that merges three major community overhauls: **Abstract Nations Plus (ANP)**, **Age Of The World (AOTW)**, and **Age of Pirates (AOP)**. It brings together their civilizations, units, maps, and content with cross-mod compatibility fixes for technologies, unit tags, UI, and AI behavior on land and water maps. All original assets and designs belong to the respective authors of ANP (me), AOTW, and AOP.

- **ANP Discord:** https://discord.gg/XmqunzurmH
- **AOTW Discord:** https://discord.com/invite/krkrufwTNr
- **AOP Discord:** https://discord.com/invite/rJaCq4RyNf

**MOTY2026** is a standalone 3-in-1 modification. It does **not** require having the original ANP, AOTW, or AOP mods installed. All release content is locked to the state of these mods as of **December 2026**. This means future updates to any of the original mods will **not** break this pack — however, its content won't be expanded either. Only maintenance and compatibility fixes are planned, with no balance changes or new content.

## Installation

1. Download **`MOTY2026_Installer.exe`** from the [latest Release](https://github.com/MaoMadosa/AoE3DE_MotY_2026/releases/latest).
2. Run it (if Windows SmartScreen pops up: **More info → Run anyway**) and click **Install / Update**.
   - The installer automatically downloads all 4 archive volumes (~6.31 GiB), verifies SHA-256 checksums, extracts the mod (~17.74 GiB unpacked), and disables any conflicting active copies of ANP, AOTW, or AOP.
3. Launch *Age of Empires III: DE* → **Tools → Mods → Local Mods** → enable **`MOTY2026`** and restart the game.

*(Manual install: download `MOTY2026.7z.001–.004` into one folder and extract `.001` with 7-Zip into `%USERPROFILE%\Games\Age of Empires 3 DE\<SteamID>\mods\local\`.)*

> **Multiplayer Note:** Online multiplayer is **currently unsupported / experimental**. While matches can start on some AOP maps (e.g. *Australia*), we hit an instant start-of-game desync on vanilla *Great Plains* even with matching CRCs. For now, **Singleplayer / Skirmish vs AI** is the recommended way to play — MP debugging will continue during to next updates.

## MOTY2026: Merge Breakdown

Let's start with the easy part: **Age of Pirates** can basically chill in the corner and smoke a pipe. Being mostly a map/framework add-on, it barely gets in the way. The main thing I had to do for it was teach all the AI bots how to actually play on its new maps. There were other technical quirks under the hood too, but nothing worth boring you with.

Now for the fun/hard part.
**The big question:** what did I do with duplicate civilizations between ANP and AOTW?
**I kept both versions.**
That gives us **72 playable civilizations** in total, **63** of which are ready for AI bots (with full personalities). To tell them apart, I tweaked the flag visuals a bit and added small labels to the nation names. I mostly edited my own flags (from ANP), with one exception: AOTW's Sicily — its tiny triskelion on a tricolor was hard to read and looked almost identical to the regular Italian flag.

**AI & Vanilla Balance Foundation**
The AI logic and core vanilla balance are based on **ANP**. So all the silly ANP stuff — forts, walls, x1.5 resources, parallel wagon usage — carries over to AOTW civs as well. These are purely global rules; I didn't write any civ-specific bot tweaks like custom deckbuilding for every AOTW nation.

**Global Techs & Artillery**
ANP's general technology and shipment adjustments also apply across all units and buildings from AOP and AOTW. I tried to avoid touching individual balance wherever possible, with **artillery** as the one exception: all artillery now uses the abstract production rule — trains faster by default, but **1 unit at a time**.

**Vanilla Civilizations**
Vanilla civs follow **ANP**, except for **Britain** and **Portugal**, which also got their **AOTW** additions. Otherwise, vanilla civs only borrow **AOTW** visuals.

**Language**
This mod is **English only** *(with English fallback strings duplicated into all 15 official language folders so nothing turns into missing-string codes if your game isn't set to English)*.

That's pretty much all a player actually needs to know. Everything else was just technical grunt work — merge, combine, double-check, don't lose anything, and pray it launches cleanly.

**Seasonal UI & Music**
Oh, right — I also recolored the UI for the holidays and went with **Christmas tree green**. Considered red, decided it would burn everyone's retinas out.

The main menu tracks (for European / Native / Asian civs) and the skirmish/lobby track were replaced as well. Shouldn't trigger any copyright strikes — I've been using this OST on my YouTube channel for almost a year with zero issues.
If you're curious about the exact tracks:
- **Main menu (base / European):** *Air Fryer*
- **Main menu (Native / XP):** *Apricot Jelly*
- **Main menu (Asian / YP):** *She's Real to Me*
- **Skirmish / Lobby:** *It's Him Again*

All from the game **My Dystopian Robot Girlfriend** — Google it strictly at your own risk, discretion, and awareness of the 34 important rules. You have been warned!

**Support & Updates**
Throughout January I'll be patching the modpack based on your feedback.
You can drop bug reports and feedback in the **ANP Discord:** https://discord.gg/XmqunzurmH
Don't expect balance overhauls or new content — I'm only fixing compatibility issues. To update, just run the installer again.
