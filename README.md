#Wardrobe Unlock All - a Kerosene addon (version 1.0.0)
=======================================================

Verified in game: tested with Kerosene 0.13.0-alpha, ViceHook 0.10.1 and GTA VI
1.0.2.1 (Vodka) on both Jason and Lucia; working flawlessly.

What it does
------------
Adds one action to Kerosene, "Unlock All Clothing", that fills the current
story character's wardrobe with every clothing, hair and cosmetic piece the
game's catalog has for them that they don't already own.

  * Catalog: 6,309 pieces from Kerosene 0.13.0's wardrobe_catalog.inc (game
    1.0.2.1 catalog_sp.zmt). The Male / Female body items are left out.
    About 3,129 pieces fit Jason and 3,340 fit Lucia.
  * Fitting pieces: catalog gender 0 (any) or the character's own (1 male for
    Jason, 2 female for Lucia). The ~160 untagged pieces (mostly hair/brow
    colours, makeup, tattoos) are tried for both; any the game has no slot
    for are counted as not accepted.
  * Already-owned pieces are skipped, so pressing the button again later only
    adds what is still missing (resumable and idempotent).
  * Pieces are added through the game's own purchase transaction with no cash
    change, the same path Kerosene 0.13.0's Item Spawner uses
    (wallet::addItems, from ReSerendipity's PR #223 "Add All to Wardrobe"):
    the slot search picks each piece's slot, a change is booked per piece and
    up to 25 pieces are committed per transaction.
    VI_GIVE_ITEM_TO_PED_ASYNC is NOT used (the game answers status 5 and
    drops clothing given that way).
  * After the last batch the addon reads the same character's wardrobe back
    and reports the actual owned count and how many pieces were added or not
    accepted (no slot / commit refused).
  * "Stop" stops after the current batch; pieces already added stay.

Menu
----
Kerosene menu (F2) > Addons > Wardrobe Unlock All (one page)

  Enabled                 default ON   Gates Unlock All Clothing. Turning it
                                       off (or Kerosene's Turn Everything Off,
                                       KEROSENE_EVENT_EFFECTS_OFF) stops a
                                       running unlock after its current batch
                                       and blocks new runs. Saved by Kerosene
                                       in values.ini.

  Status
  Character               Jason, Lucia or "-" (whose wardrobe was read).
  Wardrobe                "owned of fitting owned (missing missing)", e.g.
                          "12 of 3129 owned (3117 missing)".
  Status                  Ready / Unlocking: x of y missing checked (n%),
                          z accepted / Done / Stopped / Nothing to do /
                          Waiting for Jason or Lucia... / error text.

  Actions
  Unlock All Clothing     Adds every missing fitting catalog piece in
                          batches of 25 through the game's transaction. Shows
                          a corner notification at start and finish.
  Stop                    Visible only while running. Stops after the current
                          batch; press Unlock All Clothing again to continue.

The info rows are refreshed on menu open, every 3 seconds while the menu is
open, and at the end of a run; they only read cached values.

Save your game after unlocking, and consider a save backup first: adding
thousands of records changes the save. Reopen Kerosene's own Wardrobe page to
see the new pieces and wear them.

Install
-------
Copy WardrobeUnlock.asi into:
  ...\Grand Theft Auto VI\Vodka\mods\
next to Kerosene.asi. Start the game (or reload plugins with Insert if it is
already running). ViceHook loads the addon and its page appears under
Kerosene's Addons list.

Uninstall
---------
Close the game, delete:
  ...\Vodka\mods\WardrobeUnlock.asi
and, optionally, to forget the saved Enabled switch:
  ...\Vodka\mods\Kerosene\addons\local.wardrobe-unlock\
Nothing else is touched.

How it works
------------
* Wardrobe reading (worker fiber): takes PLAYER_PED_ID() and its inventory id
  with _INVENTORY_GET_INVENTORY_ID_FROM_PED (0x5C09919CEC2DCB5D); if that ped
  has no inventory (e.g. a model change), falls back to the played story
  character's persistent-character ped. Character detection follows
  Kerosene's whoMale(): compare against the persistent-character peds of Lucia
  (0xD058819F) and Jason (0x072B3FF4), then VI_GET_PERSCHAR_CHARACTER_HASH
  (0xE14D40F7F7B2B95D), then IS_PED_MALE.
  The inventory tree is read like Kerosene's wardrobe::load(): any wardrobe
  record (item 0x350BCC77, slot 0x3DABBFA7) is found with
  INVENTORY_GET_GUID_FROM_ITEMID (0xE7A37576779202C1), walked up parent GUIDs
  (+0x14) to the inventory root, then down through character nodes (item
  0x4F31C2D3) to each character's wardrobe (item 0x350BCC77). The wardrobe's
  children (_INVENTORY_GET_INVENTORY_ITEM_CHILD, 0xD4C7C4BB3265B7A0) are its
  owned pieces; the body item inside tells whose wardrobe it is (0x28B9713F =
  Jason / male, 0xF31883A7 = Lucia / female) and the one matching the played
  character is used.

* Adding pieces (worker fiber): the game's own purchase transaction with no
  cash change, copied from Kerosene 0.13.0's wallet::addItems (game 1.0.2.1):
    Ready(p.id, p.storage)
    NewTransaction(query, reason 0xBC9403C8, 0, 0)
    per missing piece:
      FindSlots(query, item, 1, ...)   first slot with nonzero id (+0x30)
                                       and nonzero 16-byte owner GUID (+0x00)
      MakeChange(change, item, 1, slotCopy, slotId, 0, reason,
                 id from base + 0x0ABB6900, 0, 1)
      AddChange(tx, change, 0)
      FreeChange(change)
    every up to 25 pieces: Commit(query, &transaction, &tx) once
    (with no changes, the transaction object's delete slot is called)
  After each commit it waits up to about 2 seconds (40 checks, 50 ms steps)
  for the character's wardrobe child count to grow, then continues.
  At the end it re-reads the same wardrobe node and recounts the catalog; the
  increase in owned catalog pieces is the number actually added. Pieces the
  game refused are reported.

* Game code guard: before the first game call the addon checks the PE image
  timestamp at base+pe+8 (must be 1794606036, game 1.0.2.1) and SizeOfImage
  (0x0B06D000), and the first 12 bytes of all 10 functions it calls:
    inventory ready        0x00129270
    inventory from handle  0x050AB0D0
    ped entity             0x0526E340
    new transaction        0x02EC2410
    find slots             0x008F8C70
    make change            0x02EBA520
    add change             0x015A4F20
    free change            0x00BFE920
    commit                 0x00DAABA0
    free                   0x04D9C130
  On any mismatch it refuses to run, shows the error in Status and logs the
  reason to ViceHook.log.

* Safety and threading: raw game calls (guardedPurse, addItemsRaw) are
  wrapped in SEH (__try/__except); a fault stops the run and is reported.
  No natives are called on Kerosene's UI fiber: wardrobe reads and the unlock
  run are post_job jobs on Kerosene's worker fiber (where natives and WAIT
  are valid); the tick and info rows only read cached atomics.

* Files and logging: Kerosene saves the Enabled switch in
  Vodka\mods\Kerosene\addons\local.wardrobe-unlock\values.ini when Addon
  Settings > Save Values is on. The addon writes no files itself.
  ViceHook.log lines are tagged "local.wardrobe-unlock" (search "Wardrobe
  Unlock All"): loaded line, starting line, progress every 10 batches,
  warnings for batches that did not land or failed, and the final result.

Notes and limitations
---------------------
* Only Jason and Lucia have wardrobes; other peds report "only Jason and
  Lucia have a wardrobe (play one of them)".
* The catalog includes roughly 78-80 "never unlocked" (probably cut) pieces
  per character. They are attempted like the rest; if the game refuses them
  they are counted and reported as not accepted, and are retried on the next
  press.
* Kerosene's Wardrobe page keeps its own cached view; reopen it to see the
  newly added pieces.
* The addon only adds its own ASI and uses its own data folder. It does not
  modify Kerosene.asi, the body-size patch, Kerosene Multiplayer (Multi.asi),
  Suppressor Durability (SuppressorDurability.asi), ViceHook.dll, the VISE
  proxy/loader or any VISE files.

Rebuild
-------
Needs MSVC (Visual Studio 2022 or Build Tools with Desktop development with
C++) and the ViceHook SDK included in source\sdk\vicehook. From a prompt in
the source folder run:
  build.bat
It produces WardrobeUnlock.asi (exports kerosene_addon_info,
kerosene_addon_init, kerosene_addon_shutdown; imports only ViceHook.dll and
KERNEL32.dll). Source: wardrobe_unlock.cpp; catalog: wardrobe_items.inc
(generated from Kerosene 0.13.0's wardrobe_catalog.inc).

Built 17 Dec 2026 against Kerosene 0.13.0-alpha headers (game 1.0.2.1).
Installed ASI: 223,744 bytes
SHA-256: 56F52D224500903B8B1DD99F14C2A1C0E4088969D1CC9C5F44362B49E3E3571A
