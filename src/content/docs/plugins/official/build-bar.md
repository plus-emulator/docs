---
title: "Build bar"
description: "Builders attach Builders Club furni to a bar with nine slots, place them with a click, and swap named build profiles."
sidebar:
  order: 1.5
---

The build bar keeps nine Builders Club furni ready. A builder clicks a slot, then clicks a tile for each furni to place.

![The build bar in the standard look of Volt, with the list of profiles](https://raw.githubusercontent.com/plus-emulator/official-plugins/main/buildbar/screenshots/air.png)

The idea for this plugin comes from Rustbbo.

## What builders do

The bar shows for a player who may place Builders Club furni in the room: the owner of the room, or an admin of the group of the room.

| To do this | Do this |
|---|---|
| Attach a furni | Click an empty slot and choose a furni, or drag one from the Builders Club warehouse onto a slot. |
| Place a furni | Click its slot, then click a tile for each furni. `Esc` or a second click on the slot stops. |
| Set the direction or the state | Right-click the slot. On a phone, hold it. |
| Place at a set height | Click "Z" and type a height from 0 to 40, or use the arrows. |
| Make a build profile | Click the plus and type a name. |
| Swap profiles | Use the arrows, or click the name of the profile and choose one from the list. |
| Move the bar | Drag the dots at the left. A double-click on them puts the bar back. |
| Hide the bar | Click the build bar button in the room tools. |

Each profile has its own nine furni. The profiles stay after a logout and on other devices.

| Keys | What they do |
|---|---|
| `Alt` + `1` to `9` | Use a slot. |
| `Alt` + `Up` or `Down` | The previous or the next profile. |

## Builders Club only

Only furni from the Builders Club warehouse go on the bar. Furni from the normal catalogue cost credits, so the bar refuses them. The rules of the [Builders Club](/features/builders-club/) stay as they are, with the limit of furni and the rule for players without a membership.

## What you need

- PlusEMU v1.19.0 or later.
- Volt v1.16.0 or later.
- Server part 1.0.0 and client part 1.0.0. See [Install a plugin](/plugins/official/#install-a-plugin).

## Settings

The settings are in the table `server_settings` with the key `plugin.buildbar.<name>`. After a change, type `:update settings` in the hotel chat.

| Setting | Default | What it does |
|---|---|---|
| `most_profiles` | 20 | How many build profiles a player may have, from 1 to 30. |
| `longest_name` | 25 | How many characters a profile name may have, from 1 to 50. |

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/buildbar/server/README.md): install, settings, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/buildbar/client/README.md): install, languages and themes.
