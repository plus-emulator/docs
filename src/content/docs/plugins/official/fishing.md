---
title: "Fishing"
description: "Players fish in deep water: cast, strike at the bite and fight the fish above their avatar. A fish bucket sells the catch for any currency of the hotel."
sidebar:
  order: 4
---

Players fish in deep water in a room. They cast, wait for a bite, strike in time, and then fight the fish with the mouse, right above their avatar. Each landed fish goes into their fish bucket, where they see what they caught and sell it.

![The fight above the avatar, the landed fish and the fish bucket in the standard look of Volt](https://raw.githubusercontent.com/plus-emulator/official-plugins/v1.2.0/fishing/screenshots/standard.png)

## What players do

1. Walk next to deep water. The "Cast your line" button shows above the chat bar.
2. Press it. The avatar turns to the water and holds the rod, and the float lands in the water.
3. Wait. When a fish bites, the button says "Strike!". Press it, or press Space, before the bar runs out.
4. The fight starts in a bubble above the avatar. Move the mouse left and right to keep a beam of light over the fish. The arrow keys move the beam too. The green bar fills while the fish is in the beam. The red bar fills while it is not.
5. A full green bar lands the fish. A full red bar lets it escape.

The room sees it too: a float above the player who waits, a "!" during the fight, and the landed fish with its name and weight.

The fish bucket opens from the menu of your own avatar in the toolbar. It shows each kind of fish: how many you have, your heaviest one, and the price of one. Fish you never caught show as a dark shape. You sell one kind or all fish at once.

## What you need

- PlusEMU v1.6.0 or later.
- Volt v1.5.0 or later.
- Server part 1.1.0 and client part 1.1.0. See [Install a plugin](/plugins/official/#install-a-plugin).
- Deep water in a room: the furni "Deep Water Patch" (`bw_water_2`). The setting `water_furni` names other water furni.

## Your own fish

The plugin comes with 14 example fish, from the Sardine (common, credits) to the Great White Shark and the Kraken (legendary, diamonds). The fish are in the table `plg_fishing_fish`. Each fish has:

- A name, a rarity from common to legendary, and a chance to bite.
- A lightest and a heaviest weight in grams.
- A price and a currency type: -1 credits, 0 duckets, 5 diamonds, or any other type of the hotel, such as seasonal points.
- A difficulty from 1 to 10. A hard fish swims faster and needs a longer fight.
- A picture: the item name of a floor furni, or your own picture.
- Optional: the water furni where the fish lives.

For example, a rare fish that pays 25 duckets:

```sql
INSERT INTO plg_fishing_fish (Id, Name, Rarity, Chance, MinGrams, MaxGrams, Price, Currency, Difficulty, Shape, Pattern, Colors, Image, Waters, Enabled)
VALUES (20, 'Sunset Bass', 2, 60, 500, 2400, 25, 0, 6, 1, 1, '#ff8a3d,#c2451c,#ffe2c2', 'coralking_c18_tropicalfish', '', 1);
```

The plugin reads the fish again once a minute. You do not need to restart anything. The [server README](https://github.com/plus-emulator/official-plugins/blob/main/fishing/server/README.md#your-own-fish) explains every column.

## Settings

The settings are in the table `server_settings` with the key `plugin.fishing.<name>`. After a change, type `:update settings` in the hotel chat.

| Setting | Default | What it does |
|---|---|---|
| `water_furni` | `bw_water_2` | The item names of the furni that count as deep water, split by commas. |
| `reach` | 1 | How many tiles a player may stand from the water. |
| `rod_effect` | 158 | The avatar effect while a player fishes. 158 is a long stick that every hotel has. 0 shows no effect. |
| `shortest_wait_seconds`, `longest_wait_seconds` | 4, 14 | The time before a fish bites is random between these two. |
| `strike_milliseconds` | 1600 | How long a player has to strike after the bite. |
| `example_fish` | true | Adds the 14 example fish when the fish table is empty. |

## The fishing rod effect

The plugin brings its own avatar effect: a rod with a reel, a line and a float, in the hand of the avatar. It is optional.

![The fishing rod effect in all 8 directions](https://raw.githubusercontent.com/plus-emulator/official-plugins/v1.2.0/fishing/screenshots/rod-effect.png)

An effect is a file of the hotel, so you add it once:

1. Download `fishing-hotel-files-1.0.0.zip` from the [latest release](https://github.com/plus-emulator/official-plugins/releases/latest). Copy `FishingRod.hab` to the effect folder of your hotel files. Use `FishingRod.nitro` when your hotel serves `.nitro` files.
2. Add this line to the list `effects` in `gamedata/EffectMap.json`:

   ```json
   { "id": "900", "lib": "FishingRod", "type": "fx", "revision": 1 }
   ```

3. Set `plugin.fishing.rod_effect` to `900` in the table `server_settings`, and type `:update settings` in the hotel chat.

Keep the id 900. The effect has that id inside its file.

## Fair play

The server decides everything that matters. The client cannot pick its fish, its weight or its bite time.

- The server picks the fish and when it bites.
- A fight must last at least as long as the fish needs to be reeled in.
- A player who walks away from the water, leaves the room or logs out loses the fish on the line.
- A sale is paid once, also when the emulator stops in the middle of it.

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/fishing/server/README.md): install, fish table, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/fishing/client/README.md): install, sounds, languages and themes.
