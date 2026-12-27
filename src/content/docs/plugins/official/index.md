---
title: "Official plugins"
description: "The official plugins for PlusEMU and Volt. What each one does, what it needs and how to install it."
sidebar:
  order: 0
  label: Overview
---

The official plugins add ready-made features to your hotel. You do not change the emulator or the client. Each plugin comes ready to use, with its source code, in the [official-plugins repository](https://github.com/plus-emulator/official-plugins).

## The plugins

| Plugin | What it does | Needs |
|---|---|---|
| [Battle pass](/plugins/official/battle-pass/) | A season with a free and a gold reward track. Players earn points by playing and claim rewards per tier. | PlusEMU v1.1.0, Volt v1.2.0 |
| [Build bar](/plugins/official/build-bar/) | Builders attach Builders Club furni to a bar, place them with a click and swap named build profiles. | PlusEMU v1.19.0, Volt v1.16.0 |
| [Build tool](/plugins/official/build-tool/) | Builders select furni in a room, then move, copy, raise, turn or pick them up at once, with undo and redo. | PlusEMU v1.2.0, Volt v1.4.0 |
| [Command list](/plugins/official/command-list/) | Shows the chat commands that a player may use above the chat bar while they type one. | PlusEMU v1.4.0, Volt v1.5.0 |
| [Delete item](/plugins/official/delete-item/) | Players delete furni from their own inventory, with a confirm step. | PlusEMU v1.19.0, Volt v1.14.0 |
| [Fishing](/plugins/official/fishing/) | Players fish in deep water: cast, strike at the bite and fight the fish. A fish bucket sells the catch for any currency. | PlusEMU v1.6.0, Volt v1.5.0 |
| [Friend categories](/plugins/official/friend-categories/) | Players sort their friends into categories, and see when a friend is typing. | PlusEMU v1.19.0, Volt v1.14.0 |
| [HabboRetros votes](/plugins/official/habboretros-votes/) | Players vote for the hotel on HabboRetros from inside the hotel and get rewards. | PlusEMU v1.10.0, Volt v1.5.0 |
| [Lamp glow](/plugins/official/lamp-glow/) | Lamps light the room around them, in their own colour and with soft shadows. | PlusEMU v1.19.0, Volt v1.15.0 |
| [Stress test](/plugins/official/stress-test/) | Fills a room with players and bots without an account, to see how the hotel runs. | PlusEMU v1.7.0 |

The versions are the oldest ones that work. A later version works too.

## Two parts

Almost every official plugin has two parts, and then you need both. The stress test has only a server part.

- **The server part** is one `.dll` file. It runs in the PlusEMU emulator.
- **The client part** is one folder. It runs in the Volt client.

The two parts of a plugin can have different version numbers. Update both parts together.

## Download

All plugins are in one release. Download the zip files from the [latest release](https://github.com/plus-emulator/official-plugins/releases/latest).

| Plugin | Server part | Client part |
|---|---|---|
| Battle pass | `battlepass-server-2.2.0.zip` | `battlepass-client-2.1.0.zip` |
| Build bar | `buildbar-server-1.0.0.zip` | `buildbar-client-1.0.0.zip` |
| Build tool | `buildtool-server-1.1.0.zip` | `buildtool-client-1.1.2.zip` |
| Command list | `commandlist-server-1.0.0.zip` | `commandlist-client-1.0.0.zip` |
| Delete item | `deleteitem-server-1.0.0.zip` | `deleteitem-client-1.0.0.zip` |
| Fishing | `fishing-server-1.1.0.zip` | `fishing-client-1.1.0.zip` |
| Friend categories | `friendcategories-server-1.0.0.zip` | `friendcategories-client-1.0.0.zip` |
| HabboRetros votes | `habboretros-server-1.1.0.zip` | `habboretros-client-1.1.0.zip` |
| Lamp glow | `lampglow-server-1.2.0.zip` | `lampglow-client-1.2.0.zip` |
| Stress test | `stress-server-1.0.0.zip` | none |

`fishing-hotel-files-1.0.0.zip` holds the fishing rod avatar effect. It is optional.

## Install a plugin

The steps are the same for every plugin. The examples use fishing and the folders that the [PlusEMU installer](https://github.com/plus-emulator/plusemu-installer) makes: `/var/www/hotel` on Linux and `C:\Hotel` on Windows. For another plugin, use its file names from the table above.

### Linux

Type these commands in a terminal on the server.

1. Download and install the server part:

   ```bash
   cd /tmp
   curl -fLO https://github.com/plus-emulator/official-plugins/releases/latest/download/fishing-server-1.1.0.zip
   unzip -o fishing-server-1.1.0.zip
   sudo cp fishing.dll /var/www/hotel/emulator/plugins/
   ```

2. Download the client part and unpack it into the `plugins` folder of the client:

   ```bash
   curl -fLO https://github.com/plus-emulator/official-plugins/releases/latest/download/fishing-client-1.1.0.zip
   sudo unzip -o fishing-client-1.1.0.zip -d /var/www/hotel/client/plugins/
   ```

3. [Turn the plugin on](#turn-the-plugin-on) in the client.

4. Restart the emulator, so it loads the plugin. Players are disconnected for a few seconds:

   ```bash
   sudo systemctl restart plusemu
   ```

### Windows

Type these commands in PowerShell as Administrator on the server.

1. Download and install the server part:

   ```powershell
   cd $env:TEMP
   Invoke-WebRequest https://github.com/plus-emulator/official-plugins/releases/latest/download/fishing-server-1.1.0.zip -OutFile fishing-server.zip
   Expand-Archive fishing-server.zip -DestinationPath fishing-server -Force
   Copy-Item fishing-server\fishing.dll C:\Hotel\emulator\plugins\
   ```

2. Download the client part and unpack it into the `plugins` folder of the client:

   ```powershell
   Invoke-WebRequest https://github.com/plus-emulator/official-plugins/releases/latest/download/fishing-client-1.1.0.zip -OutFile fishing-client.zip
   Expand-Archive fishing-client.zip -DestinationPath C:\Hotel\client\plugins -Force
   ```

3. [Turn the plugin on](#turn-the-plugin-on) in the client.

4. Restart the emulator, so it loads the plugin. Players are disconnected for a few seconds:

   ```powershell
   Restart-Service PlusEMU
   ```

### Turn the plugin on

Open `ui-config.json` in the `configuration` folder of the client. Add the name of the plugin to the list `plugins.enabled`:

```json
"plugins.enabled": ["fishing"],
```

When the list has other plugins already, add the name with a comma: `["commandlist", "fishing"]`. When the line is not there, add it as the first line after the `{` at the top of the file.

The names are `battlepass`, `buildbar`, `buildtool`, `commandlist`, `deleteitem`, `fishing`, `friendcategories`, `habboretros` and `lampglow`. The folder of the client part must keep that name.

### Check that it works

1. Log in to the hotel with the owner account, enter a room, and type `:plugins list` in the chat. The plugin must show the state `Active`.
2. Load the hotel page again. The page of each plugin says where players find it.

The README of each part has the full steps, and the steps to update or remove the plugin. Each plugin page links to them.

## Themes

Every official plugin matches the standard look of Volt and the themes Liquid glass (light and dark) and Cyberpunk. A theme of your own can change a plugin with its CSS values. The client README of each plugin lists them.

## Write your own plugin

The official plugins come with their source code, so you can read how they work. To write your own, start with [Write a plugin for Plus](/plugins/server/) and [Volt plugins and themes](/plugins/client/).
