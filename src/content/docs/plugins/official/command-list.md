---
title: "Command list"
description: "Shows the chat commands that a player may use above the chat bar while they type one, with the words and the description of each."
sidebar:
  order: 3
---

The command list shows the chat commands above the chat bar while a player types one. A player who types `:ha` sees `:ha` and `:hal`, each with the words it takes and what it does.

![The command list above the chat bar in the standard look of Volt](https://raw.githubusercontent.com/plus-emulator/official-plugins/v1.1.0/commandlist/screenshots/standard.png)

## What players do

Type a colon and at least two letters in the chat bar of a room, for example `:ha`. The list shows every command that starts with those letters.

| Key | What it does |
|---|---|
| Up and Down arrows | Move the highlight. |
| Tab | Puts the highlighted command in the chat bar. |
| Enter | Puts the highlighted command in the chat bar. When you typed the whole command, Enter sends it. |
| Escape | Closes the list. The text stays. |
| Mouse or touch | Click or tap a command to put it in the chat bar. |

A smiley such as `:D` or `:P` still goes to the room with Enter. The list works with the keyboard, the mouse, touch screens and screen readers.

Words in `<` and `>` are words you type after the command. For example `:ha <message>` means `:ha Hello everyone`. Words in `[` and `]` may be left out.

## What you need

- PlusEMU v1.4.0 or later.
- Volt v1.5.0 or later.
- Server part 1.0.0 and client part 1.0.0. See [Install a plugin](/plugins/official/#install-a-plugin).

## Who sees which command

The emulator decides, with the same rule as the chat command `:commands`:

- A command without a permission key is for every player.
- A command with a key, such as `command.ha`, is for the ranks that have that key in the table `role_permissions`.
- The commands of plugins follow the same rule, so they are in the list too.

To give a rank a command, add the key and type `:update permissions` in the hotel chat:

```sql
INSERT INTO role_permissions (role_id, permission_key) VALUES (7, 'command.ha');
```

Here `7` is the id of the rank in the table `roles`. The list comes fresh each time a player starts a command, so the change shows at once.

The plugin has no settings on the server.

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/commandlist/server/README.md): install, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/commandlist/client/README.md): install, languages and themes.
