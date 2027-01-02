---
title: Room queue and raid protection
description: Let players wait for a full room or watch it, protect rooms against raids, and ask owners for a room category.
sidebar:
  order: 4.2
---

When a room is full, players can wait in a queue and watch the room while they wait. Room owners can also protect their room against a raid, which is a group of strangers that comes in at the same moment to cause trouble.

## What you need

- PlusEMU 1.26.0 or newer. The database update adds the settings and the table.
- Volt v2. Volt v1 does not have these windows. Its players read that the room is full, and do not stand in the queue.

Everything on this page is on by default. The raid protection of a room works only after its owner turns it on.

## The queue of a full room

A player who opens a full room sees a small window with their place in the queue. When somebody leaves the room, the first player goes in.

- Habbo Club members stand before all other players.
- The room owner and staff with `room.enter_full` go in at once. In a new database, all staff roles have this permission.
- **Change to spectator view** shows the room with a red frame. The player can look around and read the chat, but has no avatar and cannot talk. The place in the queue stays.
- A player who closes the window, goes to another room or logs out loses their place.
- A ban, a doorbell and a password still work. PlusEMU checks them before the queue.
- Teleports do not lead to a queue. A player who takes a teleport to a full room reads that it is full.

![A player watches a full room and waits for a place](../../../assets/features/room-queue-spectator.png)

### Turn the queue on or off

1. Run this in your database:

   ```sql
   UPDATE server_settings SET `value` = '0' WHERE `key` = 'room.queue.enabled';
   ```

2. Type `:update settings` in a room, or restart PlusEMU. The command needs `command.update` and `command.update_configuration`.

Use `'1'` to turn it on again. Without the queue, players read that the room is full.

### Queue settings

| Key | Default | What it does |
| --- | --- | --- |
| `room.queue.enabled` | `1` | `0` turns the queue off. |
| `room.queue.max_waiting` | `100` | The most players in the queue of one room. `0` also turns the queue off. |
| `room.queue.max_spectators` | `25` | The most players who can watch one room at the same time. `0` means that nobody can watch. |

Example for a big event, with a longer queue and more spectators:

```sql
UPDATE server_settings SET `value` = '250' WHERE `key` = 'room.queue.max_waiting';
UPDATE server_settings SET `value` = '100' WHERE `key` = 'room.queue.max_spectators';
```

Then type `:update settings`. PlusEMU sends everything in the room to each spectator, so a high number costs more server power.

## Raid protection

PlusEMU counts the strangers who come into a room in a short time. When there are too many, it calls that a raid. In a protected room, it then kicks or bans those players. In a room without protection, it only warns the owner.

These players never count as raiders:

- the owner, and players with rights in the room
- members of the room's group
- staff
- players who stayed in the room for at least a minute during the last 30 days

### What the room owner does

1. Enter the room and open the room info window.
2. Click **Raid protection**.
3. Tick **Enable raid protection**, make your choices, and click **Save**.

Group admins of the room and staff with `room.owner.any` can do this too.

![The raid protection window of a room](../../../assets/features/room-raid-protection.png)

| Choice | Standard | What it does |
| --- | --- | --- |
| Enable raid protection | Off | Turns the protection on for this room. If a raid is going on, PlusEMU acts at once. |
| Sensitivity | Medium | How many strangers make a raid. High needs the fewest. Choose Low for a busy game or event. |
| When a raid is detected | Temporary ban | Kick the raiders, or ban them from the room for a time. |
| Ban length | 15 minutes | 5 minutes to 1 week. |
| Block suspicious visitors during a raid | Off | Stops visitors at the door after a raid started. |
| Block visitors for | 15 minutes | 5 minutes to 3 hours, counted from the last raider. |
| How strict? | Medium | Low stops the raiders. Medium also stops new accounts. High stops everybody except the owner, staff, players with rights and group members. |

The owner gets an alert when a raid starts. Without protection, the alert has a link to this window. The link works only inside that room.

### Turn raid protection on or off for the hotel

```sql
UPDATE server_settings SET `value` = '0' WHERE `key` = 'room.raid.enabled';
```

Then type `:update settings`. Use `'1'` to turn it on again. The button shows or hides the next time a player enters the room. The choices of each room stay saved.

### Raid settings

| Key | Default | What it does |
| --- | --- | --- |
| `room.raid.enabled` | `1` | `0` turns raid protection off in every room. |
| `room.raid.visitors_low` | `12` | Strangers that make a raid at Low sensitivity. |
| `room.raid.visitors_medium` | `8` | The same at Medium. A room whose owner never changed the choices uses this number for the warning. |
| `room.raid.visitors_high` | `5` | The same at High. |
| `room.raid.window_seconds` | `20` | The strangers must come within this time. |
| `room.raid.active_seconds` | `120` | The raid is over when no raider came for this time. |
| `room.raid.guard_new_account_hours` | `72` | An account younger than this is new for "How strict? Medium". |

Use numbers above 0. The lowest number of visitors is 2.

In a busy hotel, many strangers can enter a popular room together. This makes false alarms rare:

```sql
UPDATE server_settings SET `value` = '25' WHERE `key` = 'room.raid.visitors_low';
UPDATE server_settings SET `value` = '15' WHERE `key` = 'room.raid.visitors_medium';
UPDATE server_settings SET `value` = '10' WHERE `key` = 'room.raid.visitors_high';
```

Then type `:update settings`.

### See which rooms use it

```sql
SELECT rooms.id, rooms.caption, room_raid_protection.enabled, room_raid_protection.last_raid_at
FROM room_raid_protection
JOIN rooms ON rooms.id = room_raid_protection.room_id
ORDER BY room_raid_protection.last_raid_at DESC;
```

`last_raid_at` is in UTC.

## Ask for a room category

Some rooms have a category that players cannot choose, for example because you made that category staff only. When the owner enters such a room, Volt v2 asks for a new category and the trade setting. This keeps rooms easy to find in the navigator.

The question is on by default. To turn it off:

```sql
UPDATE server_settings SET `value` = '0' WHERE `key` = 'room.category.enforce';
```

Then type `:update settings`.

| Key | Default | What it does |
| --- | --- | --- |
| `room.category.enforce` | `1` | `0` never asks the owner. |

This example makes the category "Agencies" staff only. The owners of rooms in it then get the question:

```sql
UPDATE navigator_categories SET required_permission = 'navigator.searches.administrator'
WHERE category_type = 'category' AND public_name = 'Agencies';
```

Then type `:update navigator`. It needs `command.update` and `command.update_navigator`.

## Common questions

**Players read that the room is full and get no queue.** Check `room.queue.enabled` and `room.queue.max_waiting`, and type `:update settings`. A teleport never leads to a queue.

**There is no button for the spectator view.** `room.queue.max_spectators` is `0`.

**I do not see the Raid protection button.** Only the owner, group admins and staff with `room.owner.any` see it. Check also `room.raid.enabled`, and enter the room again.

**A friend was banned as a raider.** Give friends rights in the room, or make them members of the room's group. You can undo the ban in the room settings.

**The owner gets the category question at each visit.** The owner closed the window without a choice. Choose a category and click **Ok**.
