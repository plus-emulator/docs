---
title: Campaigns
description: Turn seasonal reward tracks and quests on or off, change their dates, and load the change without a restart.
sidebar:
  order: 7.4
---

A campaign is a schedule for limited-time content. A [reward track](/features/reward-tracks/) or a group of [quests](/features/achievements-and-quests/#quests) points at a campaign and is open while that campaign is live. When you change the campaign, everything that points at it follows.

The [campaign calendar](/features/campaign-calendar/) does not use this table. It keeps its own dates.

## Change a campaign

1. Look up the campaign:

   ```sql
   SELECT id, code, name, enabled, starts_at, ends_at FROM campaigns;
   ```

2. Change it. This example turns Habboween off:

   ```sql
   UPDATE campaigns SET enabled = 0 WHERE code = 'habboween2026';
   ```

   This example gives a campaign a new end date:

   ```sql
   UPDATE campaigns SET ends_at = '2027-01-15 23:59:59' WHERE code = 'dec26_games';
   ```

3. Load the change in the hotel:

   ```text
   :update campaigns
   ```

The command needs `command.update` and `command.update_campaigns`. You can also send `reload_campaigns` to RCON. Players who are online see the change at once. Saved progress stays.

PlusEMU also opens and closes campaigns by itself at `starts_at` and `ends_at`. You do not need the command for that.

## The campaigns table

| Column | What it does |
| --- | --- |
| `code` | The unique name of the campaign. Use only lowercase letters, digits and `_`. PlusEMU skips a campaign with another code and writes a warning in the log. |
| `name` | A name for you. Players do not see it. |
| `enabled` | `1` turns the campaign on. `0` turns it off, whatever the dates say. |
| `starts_at` | The start, in UTC. `NULL` means no start date. |
| `ends_at` | The end, in UTC. `NULL` means no end date. It must be later than `starts_at`. |

Do not delete a campaign that a track or quest still uses. That content then stays closed, and the log names the rows.

## After the update

The update that adds campaigns moves your dates for you:

- Each reward track gets its own campaign with the same dates. The campaign code is the track ID in lowercase, for example `habboween2026`. When that code is taken, the code ends with `_track`.
- Each group of quests with dates gets one campaign. Quest groups that end with a number, such as `xmas2012_1` and `xmas2012_2`, share the campaign `xmas2012`. When that code is taken, the code ends with `_quests`.
- Quests without dates stay open.

The columns `starts_at`, `ends_at` and `enabled` of `reward_tracks` and the columns `timestamp_unlock` and `timestamp_lock` of `quests` are gone. Change your own SQL scripts if they use these columns.
