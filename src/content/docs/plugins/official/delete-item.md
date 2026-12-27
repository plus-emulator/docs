---
title: "Delete item"
description: "Players delete furni from their own inventory, with an amount for a stack and a confirm step."
sidebar:
  order: 3.3
---

A furni in the inventory gets a "Delete" button. For a stack, the player chooses how many to delete, then confirms once more.

![The Delete button in the inventory](https://raw.githubusercontent.com/plus-emulator/official-plugins/main/deleteitem/screenshots/inventory-action.png)

- The emulator deletes only furni in the player's own inventory. It never deletes a furni in a room, and nothing while the player trades.
- It deletes all the chosen furni or none of them, at most 500 at once.
- Deleted furni do not come back.
- A Wired chest that still has furni inside is not deleted. The player empties it first.

## Who may delete

Only a rank with the permission key `command.emptyitems` sees the button. This is also the key of the chat command `:emptyitems`. Change it in the table `role_permissions`, then type `:update permissions` in the hotel chat. The button follows when the player loads the hotel page again.

## What you need

- PlusEMU v1.19.0 or later.
- Volt v1.14.0 or later.
- Server part 1.0.0 and client part 1.0.0. See [Install a plugin](/plugins/official/#install-a-plugin).

Since Volt v1.14.0, the client has no delete window of its own. Install this plugin to keep one.

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/deleteitem/server/README.md): install, permission key, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/deleteitem/client/README.md): install, languages and themes.
