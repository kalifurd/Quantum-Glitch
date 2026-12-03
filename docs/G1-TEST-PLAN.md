# G1 test plan: Euclid to Odyalutai

**Question:** can the game place a player in Odyalutai (galaxy 256) offline, and does that state survive save, reload, base use and return travel?

G1 does not involve a mod. It first checks whether the game engine accepts Odyalutai as a location at all. A save edit is the cheapest way to check that. If the engine refuses the location, no mission or crafted device can get around it, and the design needs an owner decision before G2.

## What we know (unverified, from community sources)

- Galaxy is stored as an 8-bit value (0-255). Euclid is 0. In the 1-based list, Iousongola is 255 and Odyalutai is 256, so Odyalutai is most likely **stored index 255 (0xFF)**. No source states this directly. Test 1 checks it.
- Several sources say Odyalutai has no normal in-game route. Players report reaching it only by teleporting to another player's featured base. One 2026 guide says it "cannot be reached through editing alone". One 2021 player says the save editor's coordinate viewer "doesn't work with the last one". These claims contradict each other, so we test them.
- Jumping through the core of galaxy 255 (Iousongola) returns you to Euclid, so the normal centre-jump loop skips Odyalutai.
- No known mission action moves a player between galaxies. Rewards live in `METADATA/REALITY/TABLES/REWARDTABLE.MBIN` and missions use `GcGenericMissionSequence`. Test 4 searches the current build for an action that does.

Sources: [Steam: Galaxy nb 256 Odyalutai](https://steamcommunity.com/app/275850/discussions/0/3062996006147486524/), [Steam: Last galaxy](https://steamcommunity.com/app/275850/discussions/0/658216290030362527/), [allthings.how save editor guide](https://allthings.how/no-mans-sky-save-editor-download-install-and-edit-saves-safely/), [STEP wiki: MISSIONS folder](https://stepmodifications.org/wiki/NoMansSky:MISSIONS_Folder), [STEP wiki: Modding tools](https://stepmodifications.org/wiki/NoMansSky:Modding_Tools).

## Setup (once)

1. Record the game build (title screen or Steam build ID) and the save editor version.
2. Go offline: Steam offline mode, and in-game network play off.
3. Back up the whole save folder (Windows Steam: `%AppData%\HelloGames\NMS`) to a dated zip outside that folder.
4. Start a **new save in an empty slot**. Use a Creative or Custom game so tests are fast. Never use your main save.
5. Play until you can save at a save beacon or on your ship, then quit the game completely.
6. Tools: GoatFungus NMS Save Editor (raw JSON mode) or NomNom. Close the game before every edit.

## Tests

Record each result in the table at the end. Restore from the backup if anything breaks.

### Test 1: Find the galaxy field
- Open the throwaway save in the editor's raw JSON view and find your current address. The field is likely called `RealityIndex`, inside the player's universe/galactic address. Confirm the name.
- Use the coordinate viewer to move the save to Eissentam (galaxy 10). Check that the field changes to 9.
- **Pass:** you know the field name and that it is 0-based.

### Test 2: Set the index to 255
- Use the coordinate viewer to select Odyalutai. If it refuses, edit the raw field to 255 and keep the rest of the address unchanged.
- Load the game.
- **Record:** the galaxy name shown on the galaxy map and the discovery screen, whether the game loads at all, whether the save gets reset or moved, and what the terrain and sky look like.
- **Pass:** the game loads, it names the galaxy Odyalutai, and the system is playable.

### Test 3: Persistence
Do this only if Test 2 passes.
- Save, quit, reload. Is the player still in Odyalutai?
- Build a base computer and a few parts. Save and reload. Is the base still there?
- Warp to another system inside Odyalutai, then save and reload.
- Use a portal or the space anomaly to return to the Euclid base. Is that base still intact?
- **Pass:** all four survive.

### Test 4: Native route (desk research, no game needed)
Do this while Tests 1-3 are pending.
- Extract the current build's mission and reward tables with PSArcTool/AMUMSS and MBINCompiler, into `extracted/`, which is gitignored.
- Search mission sequences and reward tables for galaxy-changing or teleport actions, such as anything around the galaxy-centre jump, Atlas paths or the "TUT_TRANSITION" style rewards.
- **Record:** any candidate action, its file path, and whether it can target a specific galaxy index.
- **Pass:** at least one native action can set a target galaxy. If none exists, the Quantum Glitch would need an executable hook, which AGENTS.md says needs owner approval.

## Decision after G1

| Outcome | What it means for the mod |
|---|---|
| Tests 2-3 pass and Test 4 finds an action | Best case. Build the device on that native action in G2. |
| Tests 2-3 pass, no native action | The engine supports Odyalutai, but we'd need a hook or a scripted save edit. Owner decides. |
| Test 2 fails or Test 3 is unstable | Odyalutai is off the table. Retarget the finale to a different galaxy, or make the "glitch" an illusion inside Euclid. Owner decides. |

## Results log

| Test | Build | Date | Steps taken | Expected | Actual | Evidence (screenshot) | Rolled back? |
|---|---|---|---|---|---|---|---|
| 1 | | | | Field found, 0-based | | | |
| 2 | | | | Loads in Odyalutai | | | |
| 3 | | | | All four survive | | | |
| 4 | | | | Native action found | | | n/a |
