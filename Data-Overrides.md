**English** | [简体中文](资料覆盖与保存)

# Data overrides and saves

Open **F6 → TACZ Workshop** with permission level 2. Search by display name, item ID, or data ID. Edit guns, attachments, ammunition, and supported LR Tactical data from the installed packs. Use **Disable** or **Restore** to change whether an entry appears in its content index, or **Reset** to remove the Workshop override and return to the pack's definition.

### Edit and save a TaCZ weight override

Filter the in-game list, select an entry, then search its fields for weight. Change 3.5 to 4.0, return to the manager and use Save All. The server saved the new value for that entry.

![Filtering a game data entry, editing its weight, and saving the staged change on the server](https://raw.githubusercontent.com/wiki/JMK-39/TACZWorkshop/media/bilingual-editors/TACZWorkshop/en.gif)

[Watch with English narration](https://raw.githubusercontent.com/wiki/JMK-39/TACZWorkshop/media/bilingual-editors/TACZWorkshop/en.mp4) · [Download English subtitles](https://raw.githubusercontent.com/wiki/JMK-39/TACZWorkshop/media/bilingual-editors/TACZWorkshop/en.srt)

## Apply changes

Edit one or more entries and choose **Save All** in the data manager. The server validates the batch, saves the overrides, and refreshes the active content pack data and the snapshot sent to players who join later. Wait for the server's result before testing the changes.

With TaCZ 1.2.0, Workshop uses TaCZ's compressed gun-pack messages. Identical snapshots reuse the prepared messages and skip a duplicate broadcast. During play, the client rebuilds its indices from the received snapshot while TaCZ continues model warmup on a background worker. The integrated server keeps ticking while the data pages are open.

A save normally reloads only TaCZ and supported LR Tactical content. If that targeted reload cannot apply the changes, Workshop falls back to reloading the active data packs in their current order. A subsequent save waits for the active reload.

## Ammunition in a carried backpack

Sophisticated Backpacks **3.26.22.2264+** and Sophisticated Core **1.5.40.2493+** are optional. Install both to use backpack ammunition. With the required Workshop dependencies alone, the data editor and ordinary inventory ammunition remain available.

Keep the backpack in your inventory or equip it in a supported Curios slot. In Workshop 26.11.28, the ammo display requests the contents of the backpack at its current slot. TaCZ can count its matching ammunition and use it when you reload.

## Files and upgrades

| File relative to the server directory | Contents |
| --- | --- |
| `config/kineticcore/taczworkshop/data_overrides.json` | Saved content overrides and disabled states |
| `config/kineticcore/taczworkshop/data_overrides.json.bak` | Backup from the previous save when a file already existed |

TACZ Workshop 26.11.24 moves the old `config/kineticcore/taczdata.json` and `taczdata.json.bak` when the server first loads overrides. Existing files at the new paths take precedence, and conflicting old files remain at their previous paths. Keep the referenced TaCZ and LR Tactical packs installed so their content IDs can still resolve.

[Recipes and workbenches](Recipes) · [Home](Home)
