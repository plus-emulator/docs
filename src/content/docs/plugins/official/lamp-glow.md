---
title: "Lamp glow"
description: "Lamps light the floor, the walls, the furni and the avatars around them, in their own colour and with soft shadows."
sidebar:
  order: 5
---

A lamp that is on lights the room around it. The colour comes from the picture of the lamp, and the light of several lamps mixes.

![A room with the lamps on](https://raw.githubusercontent.com/plus-emulator/official-plugins/main/lampglow/screenshots/lamps-on.png)

[Try the lamps yourself](https://plusemu.dev/showcase/lamp-glow.html).

## What you need

- PlusEMU v1.19.0 or later.
- Volt v1.15.0 or later.
- Server part 1.2.0 and client part 1.2.0. See [Install a plugin](/plugins/official/#install-a-plugin). When you update from 1.0.0, replace both parts together.
- For the light in photos: PlusEMU v1.23.0 with its [camera service](/features/camera/), and Volt v1.16.0.

## Choose the lamps

The column `interaction_type` in the table `furniture` makes a floor furni a lamp:

| Value | Use it for |
|---|---|
| `lampglow_lamp` | A furni that shows its lit picture in state 1. This is the normal case. |
| `lampglow_lamp_reversed` | A furni that shows its lit picture in state 0. |

1. Note the old value, so you can put it back. Then set the new one:

   ```sql
   UPDATE furniture SET interaction_type = 'lampglow_lamp' WHERE item_name = 'jp_lantern';
   ```

2. Type `:update items` in the hotel chat.
3. Type `:unload` in each open room that has such a lamp. Everyone leaves that room for a moment.
4. Load the hotel page again.

When the room gets light while the lamp looks off, use the other value.

## Settings

The settings are in the table `server_settings` with the key `plugin.lampglow.<name>`. After a change, type `:update settings` in the hotel chat. Players see it after they load the hotel page again.

| Setting | Default | What it does |
|---|---|---|
| `brightness` | 100 | How strong the light is, in percent: 10 to 300. |
| `reach` | 6 | How many tiles away from the lamp the light ends: 2 to 12. |
| `room_dim` | 50 | How much darker the rest of the room gets while a lamp is on, in percent: 0 to 80. |

Each player can turn the light off in the settings of the client.

## Limits

- At most 8 lamps shine in one room at the same time.
- Only floor furni can be lamps. Wall furni do take light.
- The light shows only in Volt.

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/lampglow/server/README.md): install, settings, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/lampglow/client/README.md): install, languages and themes.
