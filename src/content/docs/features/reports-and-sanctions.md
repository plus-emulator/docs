---
title: Reports and sanctions
description: See what players and staff get when somebody is reported, set the steps of the sanctions, change the texts, and take back a ban.
sidebar:
  order: 4.6
---

A player who reports somebody can see what happened with the report, and can ask staff to look again. Staff get a clear next step for each player, from a warning to a ban. Like Habbo, the rules are the same for everybody, and a player knows what comes next.

![My reports, with three reports and the answer to one of them](../../../assets/features/reports-my-reports.png)

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables, settings and texts.
- Volt v2. Volt v1 does not have the window **My reports** or the appeal.
- Staff with the permission `moderation.tool`. See [permissions](/administration/ranks-and-permissions/).

Everything is on by default.

## What players see

- **Reports.** A player opens **Help** and sends a report. One report can be open at a time, and there are 60 seconds between two reports. The reported player is then ignored. If they are friends, the friendship ends. Volt asks first.
- **My reports.** In **Help**, the link **My reports status** shows the last 50 reports, with the answer of staff. A player can delete a report that still waits.
- **Appeal.** When staff closed a report without action, the player can press **Appeal** once. The report then goes back to staff.
- **Own sanctions.** In **Help**, the link **My sanction status** shows the last sanction, the days of probation, and what comes next.
- **Hidden words.** In **Settings**, a player can hide words from the chat. A word has 3 to 30 letters. The words are hidden only for this player.

## What staff see

Open a report in the mod tools and choose the right topic. Then use one of the buttons:

| Button | What it does |
| --- | --- |
| **Default Sanction** | Gives the next sanction. The text beside it shows which one, for example `BAN 18h`. |
| **Close as resolved** | Closes the report. The player reads that you took action. |
| **Close as useless** | Closes the report. The player reads that it was not a real report. |
| **Release** | Gives the report back, so that another staff member can take it. |

- A message that you send to the reporter from this window arrives as an answer to the report.
- A sanction also closes the other open reports about the same player.
- The player information shows the last sanction.
- Staff can only give a sanction to a player with a lower rank.

Staff also need the permission for each kind of sanction:

| Permission | For |
| --- | --- |
| `moderation.tickets` | The room chat in a report |
| `moderation.caution` | Warnings |
| `moderation.mute` | Mutes |
| `moderation.ban.soft` | Bans |

### List and visit players

![The list of the players in a room with their class and a Visit button](../../../assets/features/reports-player-list.png)

| Command | What it does |
| --- | --- |
| `:uc` | Lists the players in this room with their class. |
| `:uc new` | Lists only one class in this room. |
| `:uc hotel` | Lists the players in the whole hotel. |
| `:uc hotel muted` | Lists only one class in the whole hotel. |
| `:visit <name>` | Takes you to the room of this player. |

| Class | Who it is |
| --- | --- |
| `staff` | Staff |
| `new` | An account younger than 7 days |
| `muted` | Muted now |
| `trade_locked` | Cannot trade now |
| `sanctioned` | Had a sanction and is on probation |
| `regular` | Everybody else |

Players can use `:visit` too, but only for their friends.

## How the sanctions work

Each sanction starts a probation of 30 days. During that time, the next sanction is one step higher. Only sanctions with a running probation count. After 30 days without a sanction, the player starts at the first step again. These are the standard steps:

| Step | Sanction |
| --- | --- |
| 1 | A warning |
| 2 | Muted for 1 hour |
| 3 | Banned for 18 hours |
| 4 | Banned for 7 days |
| 5 | Banned for 30 days |
| 6 | Banned forever |

A topic can have a heavier sanction of its own. For example, a report about scripting gives a ban of 31 days at once.

## Settings

These are rows in `server_settings`. Load a change with `:update settings`. It needs `command.update` and `command.update_configuration`.

| Key | Default | What it does |
| --- | --- | --- |
| `moderation.sanction.ladder` | `ALERT,MUTE:1,BAN:18,BAN:168,BAN:720,BAN_PERMANENT` | The steps, from light to heavy. The number is in hours. |
| `moderation.sanction.probation_days` | `30` | How many days the probation takes after each sanction. |
| `moderation.report.muted_players` | `1` | `0` stops reports from muted players. |
| `moderation.report.appeal_days` | `180` | How many days after the answer a player can appeal. |
| `moderation.info_url` | empty | A web address with your rules. Players see it with a warning. |

### Example: softer steps

This gives two warnings before the first mute, and never a ban forever:

```sql
UPDATE server_settings
SET `value` = 'ALERT,ALERT,MUTE:1,MUTE:24,BAN:24,BAN:168'
WHERE `key` = 'moderation.sanction.ladder';
```

Use only `ALERT`, `MUTE:<hours>`, `BAN:<hours>` and `BAN_PERMANENT`. PlusEMU skips a part that it does not know.

### Example: link your rules

Use the address of your own page:

```sql
UPDATE server_settings
SET `value` = 'https://example.com/rules'
WHERE `key` = 'moderation.info_url';
```

## Change the texts

### The text for each topic

The player who gets a sanction reads the `message_text` of the topic that staff chose. Look at all of them before you open your hotel. A topic without a text shows the text in `moderation.sanction.default_message`.

```sql
SELECT id, caption, message_text, default_sanction, mute_time, ban_time FROM moderation_topic_actions;
```

| Column | What it does |
| --- | --- |
| `message_text` | The text, at most 255 characters. Empty uses `moderation.sanction.default_message`. |
| `default_sanction` | `alert`, `mute` or `ban`. Anything else counts as `alert`. |
| `mute_time` | The mute, in hours. |
| `ban_time` | The ban, in seconds. `604800` is 7 days. |

This sets a clear text and a mute of 2 hours for bullying:

```sql
UPDATE moderation_topic_actions
SET message_text = 'Be kind to others. Do not bully or threaten anybody.',
    default_sanction = 'mute', mute_time = 2
WHERE caption = 'bullying';
```

Load it with `:update moderation`. It needs `command.update` and `command.update_moderation`.

### The other texts

These are rows in `server_locale`. Load a change with `:update locale`. It needs `command.update` and `command.update_locale`.

| Key | When players see it |
| --- | --- |
| `moderation.sanction.alert` | After a warning |
| `moderation.sanction.mute` | After a mute. `%hours%` is the time. |
| `moderation.sanction.ban`, `moderation.sanction.ban_days` | After a ban. `%hours%` or `%days%` is the time. |
| `moderation.sanction.ban_permanent` | After a ban forever |
| `moderation.sanction.trade_lock` | After a trade lock. `%days%` is the time. |
| `moderation.sanction.reason` | The line with the reason, `%reason%` |
| `moderation.sanction.default_message` | The reason when the topic has no text |
| `moderation.ban.other_account` | At login, when the computer or the connection is banned |

```sql
UPDATE server_locale
SET `value` = 'Please read our rules and be nice to each other.'
WHERE `key` = 'moderation.sanction.default_message';
```

## Take back a ban

There is no button for this. Use the database. This example is for the player `Tester1`.

1. Remove the ban:

   ```sql
   DELETE FROM bans WHERE bantype = 'user' AND value = 'Tester1';
   ```

2. Remove the ban from the history of the player too. Otherwise the next sanction is one step heavier.

   ```sql
   DELETE FROM user_sanctions
   WHERE user_id = (SELECT id FROM users WHERE username = 'Tester1')
     AND kind IN ('BAN', 'BAN_PERMANENT')
   ORDER BY id DESC
   LIMIT 1;
   ```

3. Type `:update bans` in a room. It needs `command.update` and `command.update_bans`.

A ban of a computer or a connection is a separate row, with `bantype` `machine` or `ip`. Find it with:

```sql
SELECT id, bantype, value, reason, added_by, expire FROM bans WHERE bantype <> 'user';
```

Delete the right row by its `id`, and type `:update bans`.

To take back a mute, type `:unmute <name>`.

## Common questions

**The default sanction does nothing.** Check that the staff member has the permission for this sanction, and a higher rank than the player.

**A player says that the sanction is too heavy.** Look at the player's history. Each row with `probation_ends_at` in the future counts for the next step.

```sql
SELECT kind, hours, reason, added_by, created_at, probation_ends_at FROM user_sanctions
WHERE user_id = (SELECT id FROM users WHERE username = 'Tester1') ORDER BY id DESC;
```

**I took back a ban, and the player still cannot enter.** Type `:update bans`. Then look for a second row with the type `ip` or `machine`.

**Are waiting reports gone after a restart?** No. They stay in the database, and staff see them again.
