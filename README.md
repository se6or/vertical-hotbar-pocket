# Vertical Hotbar Pocket

Minecraft Bedrock resource pack for Pocket UI on iPad. Version 0.1.20.

The hotbar is moved to the bottom-right of the screen as a 3x3 grid, with the three-dots button in the row's last cell. Single-finger taps work without a second finger on the camera.

## Install

1. Download `Vertical-Hotbar-Pocket-0_1_20.mcpack` and open it with Minecraft. Minecraft says "Import Started".
2. From the main menu, go to **Settings → Global Resources** and activate the pack **before** adding it to a world.
3. Enter the world and confirm the pack is active under Resource Packs.
4. Disable any older version of this pack. Only one should be active.
5. Leave the world and re-enter after changing packs.

## Files

- `Vertical-Hotbar-Pocket-0_1_20.mcpack`: the installable pack.
- `manifest.json`, `pack_icon.png`, `ui/hud_screen.json`: the pack source, for editing.

## Editing the position and size

Edit `ui/hud_screen.json`, then rebuild the pack. The position is in `hotbar_panel_pocket_5x2` (`offset`), and the slot size is in `gui_hotbar_grid_item_4x3` and `hotbar_ellipsis_cell`.

Build:

```bash
zip -r Vertical-Hotbar-Pocket.mcpack manifest.json pack_icon.png ui
```
