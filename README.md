# Ridegear Guybrave — English Translation

An English fan translation of the Japanese PlayStation release of *Ridegear Guybrave* (雷弩機兵ガイブレイブ, SLPS-00905).

## Progress

- **Script extraction** — Identified and decoded the game's Shift-JIS message archives.
- **English drafts** — 1,750 message IDs, 431 executable labels, 52 weapon and shield labels, and 14 entries from preview graphics. The message drafts cover the main story and demo, town dialogue, Colosseum and Memory Card prompts, shared battle text, and equipment descriptions.
- **Story chapters** — Organized existing and new dialogue into nine working chapters, from pilot training through the epilogue.
- **Optional town dialogue** — Drafted all 820 message entries in the Colossus Town, Debris Town, and Rusty Town dialogue tables, including story-state variants.
- **English font** — The test uses proportional letter spacing and stores instructions for assembling dialogue tiles from the [Lil’ Manster dialogue bitmap](https://github.com/Miacidae/Lil-Manster-Public/tree/10cd967dfc0d7c6e5f75990f6ee0a4c9faad0c91/text_dialogues/font).
- **Menus and battle UI** — Surveyed the original menu text and battle graphics to identify which elements need English drafts.
- **In-game translation** — Test v3 inserts 116 message IDs covering the opening training, the lab return, selected early story and town dialogue, Memory Card prompts, and selected Colosseum text. Later chapters and many interface elements still display Japanese.

## Public test v3

Headless testing on DuckStation's stable core reached the English lab briefing, Colossus Town, and a live Colosseum match. PCSX-Redux also passed the opening loading transition. The ZIP contains a BPS patch for Track 1 of the original Japanese disc and installation instructions. Start from a fresh boot after applying the patch. [Public test release](https://github.com/mlastes1987/ridegear-guybrave-psx/releases/tag/english-test-v3)

## Screenshots

![The English lab briefing after the opening loading screen in v3](screenshots/lil-manster-v3-lab-briefing.png)

### Variable-width English pilot

![Opening training scene with variable-width English dialogue](screenshots/lil-manster-training.png)

![Colosseum Gear selection with an English description for Ken's Ridegear](screenshots/lil-manster-colosseum.png)

### Original Japanese release

![Original title screen](screenshots/original-title.png)

![Opening cinematic showing the sun rising over a planet](screenshots/original-opening.png)
