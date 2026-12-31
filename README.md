# Wardrobe Unlock All

A [Kerosene](https://github.com/NaVAWU/Kerosene) addon with two buttons: **Unlock All Clothing**, which fills Jason's or Lucia's wardrobe with every clothing, hair and cosmetic piece the game's catalog has for them that they don't already own - never tattoos, and watches and story clothing only while their toggles are on; and **Unlock Equipped**, which adds only the pieces the character is wearing right now (read from their live clothing look) that aren't in the wardrobe yet.

![Version](https://img.shields.io/badge/version-1.3.1-blue)
![Kerosene](https://img.shields.io/badge/Kerosene-0.13.0--alpha-orange)
![Tested in game](https://img.shields.io/badge/tested%20in%20game-Jason%20%26%20Lucia-brightgreen)

**Verified in game** (Vodka, GTA VI 1.0.2.1, Kerosene 0.13.0-alpha, ViceHook 0.10.1): tested on both Jason and Lucia, both working flawlessly. (That covers Unlock All Clothing up to 1.2.0. Unlock Equipped's live-look read was checked in game on Kerosene 0.15.0-alpha, game 1.0.2.1: Jason's 9 worn catalog pieces were read and reported already in the wardrobe. Adding a missing piece with it, and the 1.3.1 guards below, have not been tested in game yet.)

## Features

- **Unlock All Clothing.** Adds every fitting catalog piece the current story character's wardrobe is missing: about **2,681 pieces fit Jason** and **2,904 fit Lucia** with everything on (2,638 / 2,862 with Unlock Watches off, 2,630 / 2,858 with Unlock Story Clothing off), out of the 6,309-piece catalog of clothing, hair and cosmetics (the Male / Female body items are left out).
- **Second button: Unlock Equipped.** Adds only what the character is wearing at the moment you press it, read from their live clothing look (the game's MetaPed component list, each piece's item hash at definition `+0x50`; the same read as Kerosene 0.15.0's `metaped::worn`). Useful for mission outfits, disguises and anything else the game puts on the character without putting it in the wardrobe. Tattoos, body/person pieces, other-gender pieces, pieces outside the catalog and **never-unlockable gear** (catalog flag 16: cut / Extra Pieces-only items such as flight and bike helmets, respirators, the hazmat suit, novelty masks, the onesie) are left out, and so are pieces the wardrobe has no room for (the same `wardrobeRoom` check Kerosene 0.15.0 uses: slot owned by the wardrobe with `fits > 0`; hairstyles, hair colours and the like commit but show nowhere). Pieces the wardrobe already has are skipped. Unlike Unlock All Clothing it ignores the Unlock Watches and Unlock Story Clothing toggles - whatever is actually worn gets saved. Usually only a handful of pieces, so it finishes in a second or two.
- **Equipped status row.** Shows what the character is wearing right now: how many catalog pieces Unlock Equipped can save, how many of them the wardrobe already has, how many are missing, and how many other worn items can't be saved (never-unlockable gear, non-catalog Extra Pieces / NPC kit gear, other genders, tattoos).
- **No tattoos.** The 448 Jason / 436 Lucia tattoo pieces in the catalog are left out: the game can change tattoos but not take them off again, so adding them would be one-way.
- **Watches are optional.** A saved **Unlock Watches** toggle (on by default) decides whether watches (and the bracelets and other accessories the game files under Watches, signature / collector watches included) are unlocked and counted.
- **Story clothing is optional.** A saved **Unlock Story Clothing** toggle (on by default) decides whether pieces flagged as story items (mission outfits such as the Giorgio sets; 51 fit Jason, 46 fit Lucia) are unlocked and counted.
- **Uses the game's own purchase transaction, at no charge.** Not a raw inventory write and not `VI_GIVE_ITEM_TO_PED_ASYNC` (the game answers "status 5" and drops clothing given that way): the same path Kerosene 0.13.0's Item Spawner uses (`wallet::addItems`, from ReSerendipity's pull request #223 "Add All to Wardrobe"). Pieces are added in batches of up to 25 per committed transaction.
- **Resumable and idempotent.** Already-owned pieces are skipped, so pressing it again later only adds what is still missing.
- **Stop** appears while a run is active and stops after the current batch; pieces already added stay in the wardrobe.
- **Reads back the result.** After the last batch the addon re-reads the same character's wardrobe and reports how many pieces actually landed; anything the game refused (no slot or refused commit) is reported.
- **Enabled switch + Turn Everything Off.** The action goes through the saved **Enabled** toggle and responds to `KEROSENE_EVENT_EFFECTS_OFF` (Kerosene's Turn Everything Off): switching it off stops a running unlock after its current batch and blocks new ones.
- **Live status rows.** Character, owned vs. fitting catalog count, and progress/status (`Ready`, `Unlocking: x of y checked (n%)`, `Done`, `Stopped`, `Nothing to do`, or the error).
- **Same catalog and character logic as Kerosene's Wardrobe.** Catalog generated from Kerosene 0.13.0's `wardrobe_catalog.inc` (game 1.0.2.1); the wardrobe is found through the same inventory tree and the character is identified the same way (`whoMale`: persistent-character ped, character hash, body fallback).

## What's new in 1.3.1

- **Unlock Equipped no longer adds gear the game doesn't keep properly.** Feedback: items from Kerosene's Extra Pieces (NPC / situational gear, e.g. flight helmets, hazmat suit, masks) that the mod added did show on the body but after a restart only came back with a saved look and never appeared in the in-game wardrobe categories. Those are catalog pieces flagged **never-unlockable** (`kFlagNever`, 27 fit Jason / 29 fit Lucia, mostly also unsold); Unlock Equipped now leaves them out and says how many worn items were skipped. (Unlock All Clothing still attempts them as before, reporting any the game refuses.)
- **Wardrobe-room check before adding** (Kerosene 0.15.0's `wardrobeRoom`: the slot search must offer a slot owned by this character's wardrobe with `fits > 0`). Worn hairstyles, hair colours, facial hair and brow colours come back as a grooming slot with `fits = 0`, and a change there commits but shows nowhere in the wardrobe; they are now skipped and reported as not saveable instead of leaving invisible records.
- **Clearer Equipped row and notifications** for items that can't be saved: non-catalog Extra Pieces (NPC kit gear the game's wardrobe can't hold at all - Kerosene keeps those on the live look and in saved outfits, not the wardrobe), never-unlockable gear, other genders and tattoos.

## What's new in 1.3.0

- **Unlock Equipped button**: adds only the catalog pieces the character is wearing right now (from their live clothing look) that aren't in the wardrobe yet - mission outfits, disguises and other worn pieces included. Tattoos and body parts are never added; the Unlock Watches / Unlock Story Clothing toggles don't limit it.
- **Equipped status row** showing what is worn and how much of it the wardrobe is missing.
- Since 1.2.0: **Unlock Story Clothing toggle** (saved, on by default): turn it off to leave story-flagged pieces - mission outfits such as the Giorgio sets - out of the Unlock All Clothing run and the Wardrobe count.
- Since 1.1.0: **tattoos are no longer unlocked** (they are one-way: the game can change them but not remove them), and **Unlock Watches** (saved, on by default) makes watches, signature / collector ones included, optional.

## Requirements

- Kerosene **0.10.0 or newer** (addon API 1.1). Developed and tested with **Kerosene 0.13.0-alpha** and **ViceHook 0.10.1** on **GTA VI 1.0.2.1** (Vodka).
- The addon is a single `.asi` next to `Kerosene.asi`. Nothing else needs to be patched or replaced.

## Installation

1. Download `WardrobeUnlock-1.3.1.zip` (or take `WardrobeUnlock.asi` from the package).
2. Copy **`WardrobeUnlock.asi`** into your Kerosene mods folder:

   ```
   ...\Grand Theft Auto VI\Vodka\mods\
   ```

   It goes right next to `Kerosene.asi`.
3. Start the game (or reload plugins with Insert if it is already running). ViceHook loads the addon; its page is under **Addons -> Wardrobe Unlock All**.

To uninstall, close the game and delete `WardrobeUnlock.asi`. Optionally delete the addon's data folder to forget the saved Enabled switch:

```
...\Vodka\mods\Kerosene\addons\local.wardrobe-unlock\
```

Nothing else is touched.

## Usage

Open **Kerosene menu (F2) -> Addons -> Wardrobe Unlock All**. Play as Jason or Lucia, check the status rows, then press **Unlock All Clothing** (everything missing) or **Unlock Equipped** (only what you are wearing that the wardrobe doesn't have yet - check the **Equipped** row first to see if anything is missing).

### Settings

| Row | Default | What it does |
| --- | --- | --- |
| **Enabled** | On | Gates both actions. When off, **Unlock All Clothing** and **Unlock Equipped** do nothing and a running unlock stops after its current batch. Turned off by Kerosene's Turn Everything Off. Saved by Kerosene (`values.ini`). |
| **Unlock Watches** | On | Includes watches (and the other accessories in the Watches category, signature watches included) in the **Unlock All Clothing** run and in the Wardrobe count. Off: they are left alone. Does not affect **Unlock Equipped**: what the character is wearing is always saved. Saved by Kerosene (`values.ini`). |
| **Unlock Story Clothing** | On | Includes story-flagged pieces (mission outfits such as the Giorgio sets) in the **Unlock All Clothing** run and in the Wardrobe count. Off: they are left alone. Does not affect **Unlock Equipped**: story pieces the character is wearing are saved too. Saved by Kerosene (`values.ini`). |

### Status

| Row | Shows |
| --- | --- |
| **Character** | `Jason`, `Lucia` or `-` (the story character whose wardrobe was read). |
| **Wardrobe** | `owned of fitting owned (missing missing)`, e.g. `12 of 2681 owned (2669 missing)`. Tattoos are never counted; watches and story clothing only while their toggles are on. |
| **Equipped** | What the character is wearing right now, read from their live look: `N worn, M in the wardrobe (K missing)` e.g. `9 worn, 7 in the wardrobe (2 missing)` (N counts only pieces Unlock Equipped can save); if any worn items can't be saved it adds `; X can't be saved`, and with none saveable shows `0 saveable (X worn can't be saved)`. Saveable = catalog pieces fitting the character, not tattoos and not never-unlockable cut gear. `-` if the look can't be read. The missing ones are what **Unlock Equipped** adds (unless the wardrobe has no room for them). |
| **Status** | `Ready.`, `Unlocking: x of y missing checked (n%), z accepted` (or `Unlocking equipped: ...`), `Done: ...`, `Stopped: ...`, `Nothing to do: ...`, `Waiting for Jason or Lucia...`, or the error with a pointer to `ViceHook.log`. |

The status rows are refreshed when the menu opens, every 3 seconds while it is open, and at the end of a run. They only read cached values.

### Actions

| Row | What it does |
| --- | --- |
| **Unlock All Clothing** | Adds every fitting catalog piece missing from this character's wardrobe, in batches of 25 through the game's purchase transaction (tattoos never; watches and story clothing only with their toggles on). Shows a corner notification at start and finish. |
| **Unlock Equipped** | Adds only the catalog pieces the character is wearing right now (their live look: mission outfits, disguises and anything else the game put on them included) that aren't in the wardrobe yet and that the wardrobe has room for. Tattoos, body/person pieces, other-gender pieces, non-catalog pieces (Kerosene's Extra Pieces / NPC kit gear) and never-unlockable cut gear (helmets, respirators, hazmat suit, novelty masks, onesie...) are left out and reported as not saveable; anything already in the wardrobe is skipped (so it often reports nothing to do). Ignores the Unlock Watches / Unlock Story Clothing toggles. Same game transaction; shows a corner notification at start and finish. |
| **Stop** | Only visible while an unlock is running. Stops after the current batch; pieces already added stay. Press the same button (**Unlock All Clothing** or **Unlock Equipped**) again to continue. |

**Save your game after unlocking** (and consider making a save backup first: adding thousands of wardrobe records changes the save). Reopen Kerosene's own **Wardrobe** page to see the new pieces there.

## How it works

### Reading the wardrobe

- The addon takes `PLAYER_PED_ID()` and its inventory with `_INVENTORY_GET_INVENTORY_ID_FROM_PED` (`0x5C09919CEC2DCB5D`). If the player is in a model change with no inventory of their own, it falls back to the story character's persistent-character ped.
- Character: same order as Kerosene's `wardrobe::whoMale()` — compare the ped with the persistent-character peds of Lucia `0xD058819F` and Jason `0x072B3FF4`; then ask `VI_GET_PERSCHAR_CHARACTER_HASH` (`0xE14D40F7F7B2B95D`); then fall back to `IS_PED_MALE`.
- The inventory tree is read like Kerosene's `wardrobe::load()`: any wardrobe record (`0x350BCC77` in slot `0x3DABBFA7`) is found with `INVENTORY_GET_GUID_FROM_ITEMID` (`0xE7A37576779202C1`), walked up parent GUIDs to the inventory root, then down through the root's character nodes (`0x4F31C2D3`) to each character's wardrobe (`0x350BCC77`). A wardrobe's children (`_INVENTORY_GET_INVENTORY_ITEM_CHILD`, `0xD4C7C4BB3265B7A0`) are its owned pieces; the body item inside tells whose wardrobe it is (`0x28B9713F` = Jason / male, `0xF31883A7` = Lucia / female). The wardrobe matching the played character is used.
- Fitting pieces: catalog `gender` `0` (any) or matching the character (`1` male for Jason, `2` female for Lucia). Tattoos (category 38) are always skipped; watches (category 23) are skipped when Unlock Watches is off, and story-flagged pieces (flag 8) when Unlock Story Clothing is off. The roughly 160 untagged pieces (mostly hair/brow colours and makeup) are tried for both; any the game has no slot for on that character are counted as not accepted.

### Adding pieces

The game's own purchase transaction with no cash change, copied from Kerosene 0.13.0's `wallet::addItems` (game 1.0.2.1):

1. `Ready(p.id, p.storage)` checks the inventory is usable.
2. `NewTransaction(query, reason 0xBC9403C8, 0, 0)` starts a transaction.
3. Per missing piece: `FindSlots(query, item, 1, ...)` finds its slot (the first slot with a nonzero id and a nonzero 16-byte owner GUID); the no-item instance id is read from `base + 0x0ABB6900`; `MakeChange(change, item, 1, slotCopy, slotId, 0, reason, id, 0, 1)` builds a change; `AddChange(tx, change, 0)` books it; `FreeChange(change)` frees the temporary.
4. After up to 25 pieces: `Commit(query, &transaction, &tx)` commits once (or the transaction object's delete slot is called when there are no changes).
5. The addon waits up to about 2 seconds for the character's wardrobe child count to grow, then continues with the next batch.

A batch with no slot for any piece ("nothing to commit") is counted as refused and skipped. At the end the same wardrobe node is read again and the catalog is recounted to report the actual owned total; the difference from the starting count is the number added.

### Reading what the character is wearing (Unlock Equipped)

- The live look is read from `PLAYER_PED_ID()` - whoever you control, including a model you became in Kerosene's Peds: the ped reference is resolved with `0x0526E340` (the same resolver as `kPedEntityRva`), its ECS handle at `CPed + 0x9C` gives the MetaPed object with `0x00FE83B0`, and that object's component list (`count +0x160`, blocks `+0x168`, 3 entries of `0x28` per block, entry `+0` the definition) gives each piece's item hash at `definition + 0x50` (offsets and routine from Kerosene 0.15.0's `metaped.cpp`, `metaped::worn`; game 1.0.2.1). Duplicate item hashes (LOD/proxy copies) are removed.
- Those item hashes are matched against the 6,309-piece catalog: only clothing / hair / cosmetic pieces that fit the played character's gender, are not tattoos (category 38) and are not flagged `kFlagNever` (16 - cut / Extra Pieces-only gear the game never puts in the wardrobe properly) are kept; body items (`0x28B9713F` / `0xF31883A7`), other-gender pieces, never-unlockable pieces and pieces outside the catalog (Kerosene's 7,402 Extra Pieces / NPC kit gear; their item hashes share nothing with the catalog) are left out and counted as not saveable.
- Pieces already in the wardrobe are skipped. Each remaining piece is checked with `wardrobeRoomRaw`, the same rule as Kerosene 0.15.0's `wardrobeRoom`: the slot search (`FindSlots`) must offer a slot whose 16-byte owner GUID, with the two 32-bit words of each 64-bit half swapped (`swapWords`, as `wallet::slotOwners` writes it), equals the character's wardrobe record GUID and whose `fits` (+0x20) is greater than 0. Hairstyles, hair colours, facial hair and brow colours only get a grooming slot with `fits = 0`, and a change there commits but shows nowhere in the wardrobe; those are skipped and logged. A piece whose room can't be checked (-1: slot search unavailable) is left to the transaction and the read-back count.
- The pieces with room - usually only what the game put on the look without owning it - go through the same purchase transaction as Unlock All Clothing (one batch, at most 25 pieces), and the wardrobe is read back to count how many of them actually landed (a worn watch or story piece is counted even when its toggle is off).
- The Equipped row runs the same live-look read and tally in the periodic wardrobe scan (without the room check, so a worn no-room piece still shows as missing there until pressed).
- A piece with no room is counted as not accepted; in the read-back its absence simply counts as not added, and the log says how many had no room.

### Game code guard

Before the first game call the addon checks the running executable (Kerosene's `wallet::check()` method, narrowed to the functions it calls):

- PE timestamp at `base + pe + 8` must be **1794606036** (game 1.0.2.1) and `SizeOfImage` **0x0B06D000**.
- The first 12 bytes of each called function must match the recorded bytes.
- Functions checked: inventory ready `0x00129270`, inventory from handle `0x050AB0D0`, ped entity `0x0526E340`, MetaPed object `0x00FE83B0`, new transaction `0x02EC2410`, find slots `0x008F8C70`, make change `0x02EBA520`, add change `0x015A4F20`, free change `0x00BFE920`, commit `0x00DAABA0`, free `0x04D9C130`.
- On any mismatch the addon refuses to run, sets Status to the error and logs the reason to `ViceHook.log`.

All raw game calls (`guardedPurse`, `addItemsRaw`, the two calls in `lookObjects`) are wrapped in SEH (`__try`/`__except`); a fault stops the run and is reported instead of crashing. No natives are called on Kerosene's UI fiber: wardrobe reads, the live-look read and the unlock run are `post_job` jobs on Kerosene's worker fiber (where natives and `WAIT` are valid); the tick and info rows only read cached atomics.

### Files and logging

- Kerosene saves the **Enabled** toggle in `Vodka\mods\Kerosene\addons\local.wardrobe-unlock\values.ini` when Addon Settings > Save Values is on. The addon itself writes no files.
- `ViceHook.log` lines are tagged `local.wardrobe-unlock` (also search "Wardrobe Unlock All"): loaded line with catalog size and Kerosene version, start line (`starting for ...` or `starting equipped unlock for ...: N worn catalog pieces, M not in the wardrobe`), a progress line every 10 batches, warnings for batches that did not land or failed, and the final done/stopped line with batches, added, not accepted, and owned/total (equipped runs log `done: equipped unlock, ... M of N worn pieces not in the wardrobe added ...`).

## Notes and limitations

- Only Jason and Lucia have wardrobes; any other ped reports "only Jason and Lucia have a wardrobe".
- Tattoos are never unlocked: the game can change them but not take them off again. Watches and story clothing are skipped by Unlock All Clothing when their toggles are off; a toggle doesn't change a run already in progress (its list is fixed when it starts).
- **Unlock Equipped** reads the live look of the ped you control (`PLAYER_PED_ID()`), not the wardrobe's worn flags, so it also sees pieces the game put on the character without adding them to the wardrobe (mission outfits, disguises, live-look pieces Kerosene had to put on directly). It skips anything the wardrobe already has, so in ordinary play it often reports **Nothing to do** - the normal clothes a character wears are already owned. When you are playing a borrowed model (Kerosene's Peds / model change) the worn pieces read are that model's, and they are added to the story character's wardrobe (Jason's for a male model, Lucia's for a female one).
- **Kerosene's Extra Pieces (NPC gear, story-outfit pieces, kit items, phone cases) can't be put in the wardrobe by this mod.** They are not in the clothing catalog at all (Kerosene keeps 7,402 of them outside it in 0.15.0 and puts them on the live look by their own keys); the game's wardrobe doesn't hold them, and Kerosene itself only brings them back through a saved outfit (`live:` tokens). `Unlock Equipped` leaves them out and the Equipped row / notifications say how many worn items can't be saved. Use Kerosene's **Outfits > Save Current As** to keep them on the character.
- **Never-unlockable catalog gear the tester hit** (catalog flag `kFlagNever`, e.g. the Extra Pieces group items such as flight/bike helmets, Full Respirator, BDC Hazmat Suit, novelty masks, racing gloves, parachute bag, the onesie: 27 fit Jason / 29 fit Lucia): Unlock Equipped skips these in 1.3.1 because the game added them to the wardrobe record without showing them in its categories or keeping them on the character after a restart. Unlock All Clothing still attempts them as before (they are usually reported not accepted). If you want them on the body, pick them in Kerosene's Extra Pieces and save the outfit there.
- The catalog includes roughly **78-80 "never unlocked" (probably cut) pieces per character** (`kFlagNever`). They are attempted like the rest; if the game refuses them they appear in the "not accepted" count and are retried (and reported) on the next press.
- The addon adds pieces to the wardrobe; it does not change the character's current outfit. Use Kerosene's Wardrobe to wear them.
- Kerosene's Wardrobe page keeps its own cached view; reopen it (or reopen the menu) to see newly added pieces.
- Compatibility: the addon only uses its own `.asi` and its own data folder. It does not modify `Kerosene.asi`, the body-size patch, Kerosene Multiplayer (`Multi.asi`), Suppressor Durability (`SuppressorDurability.asi`), `ViceHook.dll`, the VISE loader/proxy or any VISE files.

## Building from source

Everything needed is included in `source/` (the addon source, the generated 6,309-piece catalog `wardrobe_items.inc`, the Kerosene addon header, `build.bat`, and the ViceHook SDK headers). You need MSVC - Visual Studio 2022 or Build Tools with **Desktop development with C++**.

From the `source` folder:

```bat
build.bat
```

It produces `WardrobeUnlock.asi` (exports `kerosene_addon_info`, `kerosene_addon_init`, `kerosene_addon_shutdown`; imports only `ViceHook.dll` and `KERNEL32.dll`; 245,760 bytes, SHA-256 `761AEE8F4BA617D391969FCDAF7D4AB0CE302E0A592AA49EEAB409B7C6DDC83D`). Copy it into `Vodka\mods\` next to `Kerosene.asi`.

## Package contents

```
WardrobeUnlock-1.3.1/
+-- WardrobeUnlock.asi          # ready-to-use addon (x64, 245,760 bytes)
+-- README.md
+-- README.txt
+-- source/
    +-- wardrobe_unlock.cpp     # addon source
    +-- wardrobe_items.inc      # 6,309-piece catalog from Kerosene 0.13.0
    +-- build.bat
    +-- include/kerosene_addon.h
    +-- sdk/vicehook/           # ViceHook SDK (MIT, see LICENSE and NOTICE.md)
```

## Credits

- **Kerosene** and its addon API by [NaVAWU](https://github.com/NaVAWU) and contributors (addon API by NaVAWU, spawning in 1.2 by Kyuhl).
- **The purchase-transaction item add** (`wallet::addItems`) comes from [ReSerendipity](https://github.com/ReSerendipity)'s pull request #223, *Add All to Wardrobe*, as carried by Kerosene 0.13.0 and used by Gamen0ut's #236 *Fill Consumables* and Kerosene's Item Spawner.
- **Wardrobe catalog and inventory layout**: Kerosene 0.13.0's `wardrobe_catalog.inc`, `wardrobe.cpp`, `wallet.cpp` and `items.cpp` (game 1.0.2.1).
- **ViceHook SDK** by Ethan Aldrich (MIT); native ids and names from GTA VI NativeDB via ScriptHook VI (CC BY 4.0). See `source/sdk/vicehook/LICENSE` and `NOTICE.md`.

## License

This addon is provided as-is for the Kerosene modding community; use it and modify it freely. Bundled ViceHook SDK files remain under their own license (`source/sdk/vicehook/LICENSE`).
