# TheTrainGame — desync at game start (2026-11-03 19:32)

## What happened
- Host (gustebeast#1889, slot 0) was dropped with **"Network desync on turn 00003"**, i.e. during map init, before any player input.
- Not a crash: no crash dump, Blizzard error type is a desync report.
- Game ID: `W3-EFE1723D-45EC-E45F-8391-2D1F3E470FBE4BFCB736`
- Map: `Maps/Favorites/TheTrainGameBETA.w3x`, MapHash `1f544f90363625968d7656f072ba50e426359e48` (matches the SHA1 of the copy in `evidence/`). Map file built 2026-11-03 19:08.
- WC3 retail 3.0.1, build 24371 / War3 build 7003, Battle.net custom game.
- Players (7, no AI): slot 0 gustebeast#1889, 1 Jeffdude#11843, 2 Azurae#2125, 3 Redrot#1648, plus map-controlled slots 20/21/22 ("Player 21–23").
- **Intermittent:** the next game at 19:34 with the same 4 humans (different slot order) ran with no desync report.

## Evidence (`evidence/`)
Copied from `Documents\Warcraft III\Errors\2026-11-03 19.32.19 e9ff37dc\` (originals still there; WC3 overwrites `Logs\` on each game, the `Errors\` copy persists).
- `Desync.txt`: Blizzard report. Checksums of note, all others 0:
  tempest 598300ac, net 1292b41c, rand 4d8eed54, game 27e61fb1, upgrade 315e7b81, custom unit/item/destructable/ability/upgrade/misc nonzero.
- `SHAWN_110326_192910_Desync.log`: per-turn hash blocks (turns 1–3), **local client only**. Labels are FourCCs (e.g. `cust`, `rand`, `cnet`, `misc`, `gwar`). The first block (FourCC 1768977253) changes on turn 3: `#0# 0→0x19`, `#1# 0x59A2→0x52B`, `#2# 0x59A2→0x59CB`. The log holds two hash dumps; `rand` and that first block differ between them.
- `War3Log.txt`: full client log for the session.
- `SHAWN_110326_192910_replay.w3g`, `TempReplay.w3g`: replay up to the drop (only 1.3 KB).
- `test_ready.txt`: written by the map's test kit at the same second as the drop.
- `TheTrainGameBETA.w3x`: the exact map that was played.

**Missing, and needed to pin it down:** the desync logs from the other three players (`Documents\Warcraft III\Logs\*_Desync.log` / `Errors\…` on their machines, from 19:32). Diffing their hash blocks against this one shows which subsystem split.

## Source
This repo (TypeScript → Lua). Latest `main` before this handoff was `07bf3a5` (2026-10-27). The BETA map was built 2026-11-03 19:08, and it isn't known which exact commit it came from. Compare `evidence/TheTrainGameBETA.w3x`'s `war3map.lua` against a fresh build of `main` before trusting line numbers. The line refs below are from an older local checkout, so search by function name.

## Leads (unverified)
1. **Startup save-catalog read**: `src/save.ts:398` `encodeDiskCatalog()`. Every client runs `InitGameCache(slotCacheFile(slot))` and `Preloader(slotSaveFile(slot))` for each slot during init. Preloader runs JASS from each player's own disk, so whatever a save file calls can differ per machine (players with different saves, or none). The code comment assumes only the read-back strings differ; check that the save files' content (what `Preload` writes) runs nothing that touches synced state or allocates handles. Then check that nothing uses local results before the `BlzSendSyncData` catalog arrives (`src/saveSync.ts:67`). This fits a turn-3 desync and also fits it being intermittent (it depends on whose saves exist).
2. **Test kit enabled in the BETA build**: `src/tests/testKit.ts` wrote `CustomMapData/TheTrainGame/test_ready.txt` at game start. The Preload write itself is local and harmless, but anything the test kit does at init (spawning, toggles listed in the file: `fog`, `night`, `daynight`, `difficulty`, `saves`…) should be checked for `GetLocalPlayer`-gated or disk-dependent state changes. It probably shouldn't ship in a played build regardless.
3. Other `GetLocalPlayer()` uses: `src/cheat.ts:40` (camera command → sync data, looks correct).
