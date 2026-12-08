---
title: "Build tool"
description: "Builders select many furni in a room and move, copy, raise, turn or pick them up at once, with undo and redo."
sidebar:
  order: 2
---

The build tool lets a builder change many furni in a room at once. Each furni keeps its exact height, so a stacked build stays whole.

![The build tool with six selected furni in the standard look of Volt](https://raw.githubusercontent.com/plus-emulator/official-plugins/v1.2.0/buildtool/screenshots/standard.png)

## What builders do

1. Open the room tools (the arrow on the left side of the room) and click "Build tool".
2. Click furni in the room to select them. Selected furni glow green, as in Wired.
3. To select many at once, hold Shift and drag over the floor. "Area" adds every floor furni between the selected ones. "Same kind" adds every furni of the same kind in the room.
4. Press an arrow to move the selection one tile, or an arrow under "Copy" to place a copy next to it.
5. Set an exact height, a state such as on or off, or a direction. Or raise and lower the selection in steps.
6. Pick up the selection, or use "Undo" and "Redo" for the last 20 steps.

The tool works on floor furni only.

## What you need

- PlusEMU v1.2.0 or later.
- Volt v1.4.0 or later.
- Server part 1.1.0 and client part 1.1.0. See [Install a plugin](/plugins/official/#install-a-plugin).

## Who may use the tool

Right after the install, every player may use the build tool. To let only some ranks use it:

1. Turn the setting `all_players` off:

   ```sql
   UPDATE server_settings SET value = 'false' WHERE `key` = 'plugin.buildtool.all_players';
   ```

2. Give the permission key `buildtool.use` to the ranks that may build:

   ```sql
   INSERT INTO role_permissions (role_id, permission_key) VALUES (7, 'buildtool.use');
   ```

   Here `7` is the id of the rank in the table `roles`.

3. Type `:update settings` and `:update permissions` in the hotel chat.

## Rights

The hotel decides every change with the same rules as when a player moves a furni by hand:

- The owner of the room changes every furni in it.
- A player with rights in the room changes every furni in it.
- Staff change furni in any room when their rank has the key `room.rights.any` or `room.owner.any`.
- A player without rights changes nothing.

The tool never makes furni. A copy takes the furni from the inventory of the builder. A pick up sends each furni to the inventory of its owner.

## Settings

The settings are in the table `server_settings` with the key `plugin.buildtool.<name>`. After a change, type `:update settings` in the hotel chat.

| Setting | Default | What it does |
|---|---|---|
| `max_furni` | 200 | The most furni in a selection, from 1 to 1000. |
| `all_players` | true | `true`: every player may use the tool. `false`: only ranks with the key `buildtool.use`. |

After an action, the builder waits 10 ms for each furni it changed. So one builder cannot slow down a room.

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/buildtool/server/README.md): install, rights, limits, texts, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/buildtool/client/README.md): install, languages and themes.
