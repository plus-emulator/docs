---
title: "Battle pass"
description: "A season with tiers, a free track and a gold track. Players earn points by playing and claim credits, duckets, diamonds, furni and badges."
sidebar:
  order: 1
---

The battle pass gives your hotel seasons. A season has a line of tiers and two reward tracks:

- **Free track:** every player gets these rewards.
- **Gold track:** only players with the gold pass of the season get these rewards.

![The battle pass window in the standard look of Volt](https://raw.githubusercontent.com/plus-emulator/official-plugins/v1.2.0/battlepass/screenshots/standard.png)

## What players do

- Players earn points (XP) when they chat, spend time in rooms, unlock achievements and score in games.
- With enough points they reach the next tier and claim its rewards: credits, duckets, diamonds, furni or badges.
- Players can buy the gold pass and buy the next tier in the client.
- The battle pass button is in the toolbar.

## What you need

- PlusEMU v1.1.0 or later.
- Volt v1.2.0 or later.
- Server part 2.2.0 and client part 2.0.0. See [Install a plugin](/plugins/official/#install-a-plugin).

## The first season

At the first start, the plugin adds an example season of 30 days with 10 tiers. So you can try the battle pass at once. Set the setting `example_season` to `false` to switch this off.

## Make your own season

You write a season into three tables of the plugin:

| Table | What it holds |
|---|---|
| `plg_battlepass_seasons` | The name, the start and the end of each season, in UTC. |
| `plg_battlepass_tiers` | The tiers of a season and the points each one needs. |
| `plg_battlepass_rewards` | The rewards of each tier, on the free or the gold track. |

Give every season a new id. A reward is paid once per season id, tier, slot and player, so a reused id does not pay again.

The plugin reads the season again once a minute. You do not need to restart anything. The [server README](https://github.com/plus-emulator/official-plugins/blob/main/battlepass/server/README.md#make-your-own-season) lists every column and has an SQL example.

## Settings

The settings are in the table `server_settings` with the key `plugin.battlepass.<name>`. After a change, type `:update settings` in the hotel chat.

| Setting | Default | What it does |
|---|---|---|
| `gold_pass_price`, `gold_pass_currency` | 25, 5 | The price of the gold pass. The currency is a type: -1 credits, 0 duckets, 5 diamonds or 103 points of the week. A price of 0 stops the sale. |
| `level_price`, `level_currency` | 5, 5 | The price of the next tier. A price of 0 hides the "Level up" button. |
| `xp_per_chat`, `xp_per_minute_in_room`, `xp_per_achievement`, `xp_per_game_score` | 2, 5, 50, 10 | The points for each action. |
| `example_season` | true | Adds the example season when the hotel has no season. |

## Give the gold pass

A player has the gold pass for one season. There are three ways to get it:

- The player buys it in the client.
- Staff type `:givegoldpass <name>`. The player may be offline.
- Your website runs the RCON command `battlepass.give_gold_pass` with the player id, for example after a payment.

## Staff commands

| Command | What it does |
|---|---|
| `:givepassxp <name> <amount>` | Gives points to a player who is online. |
| `:givegoldpass <name>` | Gives the gold pass of the running season. |

Both commands need the permission key `battlepass.staff`. Give it to a rank, then type `:update permissions` in the hotel chat:

```sql
INSERT INTO role_permissions (role_id, permission_key) VALUES (7, 'battlepass.staff');
```

Here `7` is the id of the rank in the table `roles`.

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/battlepass/server/README.md): install, seasons, texts, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/battlepass/client/README.md): install, languages and themes.
