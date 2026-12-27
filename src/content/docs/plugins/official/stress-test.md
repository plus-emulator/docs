---
title: "Stress test"
description: "Fill a room with players and bots without an account, to see how the room and the hotel run with many avatars."
sidebar:
  order: 6
---

The stress test brings players and bots without an account into a room. They walk and talk, so you see how the hotel runs with many avatars. They are never saved.

![A room full of stress players who walk and talk](https://raw.githubusercontent.com/plus-emulator/official-plugins/main/stress/screenshots/crowd.png)

## Commands

| Command | What it does |
|---|---|
| `:stress players 500` | Brings 500 players in at the door. You can ask for 1 to 2000. |
| `:stress players 200 heavy` | Puts players on horses on the roller under you, or on the first roller of the room. |
| `:stress players clear` | Removes the players and their horses. |
| `:stress bots 300` | Brings bots in at the door. |
| `:stress bots clear` | Removes the bots. |

- You use it in your own rooms. A rank with the key `stress.any_room` uses it in every room that has an owner.
- A room holds at most 2,000 stress avatars and horses, and the hotel 4,000.
- They all leave when you leave the room.

## What you need

- PlusEMU v1.7.0 or later. That version removed the built-in `:stress` command.
- Server part 1.0.0. There is no client part. See [Install a plugin](/plugins/official/#install-a-plugin).

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/stress/server/README.md): install, permission keys, update and remove.
