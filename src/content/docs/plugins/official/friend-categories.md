---
title: "Friend categories"
description: "Players sort their friends into categories of their own, and see in the console when a friend is typing."
sidebar:
  order: 4.3
---

Players sort their friends into categories such as "School" or "Work". The friend list shows each category as its own group.

![The friend list with categories](https://raw.githubusercontent.com/plus-emulator/official-plugins/main/friendcategories/screenshots/friend-list.png)

## What players do

1. Open the friend list, right-click a friend and choose "Category".
2. Type a name under "New category" and choose "Add". The friend goes into the new category.
3. To move the friend, pick another category. "No category" takes them out.
4. "Rename" and "Delete" change a category. The friends of a deleted category go back to no category.

The categories stay after a logout and on other devices. While a friend types a message in the console, the player sees "Name is typing...".

## What you need

- PlusEMU v1.19.0 or later.
- Volt v1.14.0 or later.
- Server part 1.0.0 and client part 1.0.0. See [Install a plugin](/plugins/official/#install-a-plugin).

Since Volt v1.14.0, the client has no friend categories or typing line of its own. Install this plugin to get them.

## Settings

The settings are in the table `server_settings` with the key `plugin.friendcategories.<name>`. After a change, type `:update settings` in the hotel chat.

| Setting | Default | What it does |
|---|---|---|
| `most_categories` | 20 | How many categories a player may have, from 1 to 100. |
| `longest_name` | 25 | How many characters a category name may have, from 1 to 50. |

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/friendcategories/server/README.md): install, settings, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/friendcategories/client/README.md): install, languages and themes.
