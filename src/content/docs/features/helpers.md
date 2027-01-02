---
title: Helpers and guardians
description: Let experienced players give tours, answer questions and review bully reports, and choose who may do it and what they earn.
sidebar:
  order: 7.9
---

Helpers are players who help other players. They give tours and answer questions in a private chat. Guardians are helpers who also read reported chats and vote if somebody was bullied. New players feel welcome, and your staff gets fewer small questions.

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables, settings and permissions.
- Volt v2. Volt v1 has an older helper tool, but it does not have the windows for chat reviews.
- At least one helper who is on duty. For chat reviews you need three guardians on duty, or a [lower number of votes](#example-for-a-small-hotel).

Both parts are on by default. In a new database, every staff role from Trial Moderator up can use them.

## How a player asks for help

1. The player clicks **Help** and then **I need help in using something**.
2. **Take a tour** asks for somebody who shows the hotel. **Ask a question** opens a window to type a question of at least 15 characters.
3. A helper on duty gets the request and has 30 seconds to accept it. If the helper does not answer, the next one gets it.
4. Both players chat in their own window. The helper can visit the player or invite the player to a room.
5. At the end, the player says if they would recommend the helper.

The [guide of new players](/features/new-players/) also has a button for a tour.

![A helper gets a request for a tour](../../../assets/features/helpers-request.png)

## How a helper goes on duty

1. Open the Me menu and choose **Helper Tool**.
2. Tick what you want to do: **Tour requests**, **Help requests** or **Bully reports**. The last one shows only for guardians.
3. Turn the switch on. The window shows how many others are on duty.

In Volt v2, a helper who does nothing for five minutes goes off duty by itself.

## Choose who may help

There are two ways. Use one or both.

### With a role

| Permission | What it gives |
| --- | --- |
| `helper.tool` | The helper tool: tours and questions. |
| `helper.chat_reviews` | Bully reports too. It works only together with `helper.tool`. |

This makes a role for players who help, without any staff rights:

```sql
INSERT INTO roles (slug, name, description, weight, security_level, is_staff)
VALUES ('helper', 'Helper', 'Gives tours, answers questions and reviews chats.', 5, 1, 0);

INSERT INTO role_permissions (role_id, permission_key)
SELECT id, 'helper.tool' FROM roles WHERE slug = 'helper'
UNION ALL
SELECT id, 'helper.chat_reviews' FROM roles WHERE slug = 'helper';
```

Then type these in a room:

```text
:update permissions
:giverole Alice helper
```

Alice logs in again to see **Helper Tool** in the menu. Read more about [roles](/administration/manage-roles/).

### With the talent track

Players can also become a helper by themselves. They follow the helper track in the Talents window. Levels open in order:

| To become | The player does all of this |
| --- | --- |
| Helper | Is registered for 1 day, visits 5 rooms, is online for 30 minutes, gives 2 respects, takes a tour of 1 minute, asks a question, gives feedback, and passes the Habbo Way quiz. |
| Guardian | Answers 5 questions, gives a tour of 1 minute, gets 1 recommendation, and is on duty for 30 minutes. |

Somebody must give the first tours and answers, so start with a few helpers that have the role.

To use only roles, run this and restart PlusEMU:

```sql
UPDATE talents SET data_actions = '' WHERE type = 'helper' AND level IN (3, 5);
```

To undo it, run this and restart PlusEMU:

```sql
UPDATE talents SET data_actions = 'USE_GUIDE_TOOL' WHERE type = 'helper' AND level = 3;
UPDATE talents SET data_actions = 'JUDGE_CHAT_REVIEWS' WHERE type = 'helper' AND level = 5;
```

## Give helpers a reward

Helpers always earn hidden achievements with badges. You can also give them a currency. This gives 10 duckets for each good answer or tour, at most 10 times a day:

```sql
UPDATE server_settings SET `value` = '0' WHERE `key` = 'helpers.reward_type';
UPDATE server_settings SET `value` = '10' WHERE `key` = 'helpers.reward_amount';
UPDATE server_settings SET `value` = '10' WHERE `key` = 'helpers.reward_daily_limit';
```

Then type `:update settings`.

The helper gets the reward only when the player answers **Yes** to the question about the recommendation. The same two players count once a day. A day starts at midnight UTC.

## Helper settings

These are rows in `server_settings`. Load a change with `:update settings`. The command needs `command.update` and `command.update_configuration`. A restart also works.

| Key | Default | What it does |
| --- | --- | --- |
| `helpers.enabled` | `1` | `0` turns helpers **and** chat reviews off. |
| `helpers.answer_seconds` | `30` | How long a helper can think about a request, 5 to 600. |
| `helpers.queue_seconds` | `300` | How long a request waits before it ends, 10 to 3600. |
| `helpers.request_cooldown_seconds` | `60` | The time between two requests of one player, 0 to 86400. |
| `helpers.reward_type` | `0` | The currency: `-1` credits, `0` duckets, `5` diamonds. |
| `helpers.reward_amount` | `0` | The amount, 0 to 100000. `0` gives nothing. |
| `helpers.reward_daily_limit` | `10` | The most rewards for one helper per day, 0 to 1000. |

## How a chat review works

1. A player clicks **Help**, then **Report a bully**, and chooses a player who spoke.
2. PlusEMU takes the last chat of that room. The names are hidden: the reported player is "Suspect" and the others are "User 1", "User 2" and so on.
3. Up to five guardians on duty get the case. The vote starts when three of them accept it.
4. They vote **OK**, **Bullying** or **Severe** within two minutes.
5. PlusEMU counts the votes and acts.

The player who reported and the reported player never get their own case. Staff with `moderation.tool` cannot be reported here.

![A guardian reads a chat without names and votes](../../../assets/features/helpers-chat-review.png)

### What happens with the result

| Result | When | What happens |
| --- | --- | --- |
| OK | More than half voted OK | Nothing for the suspect. The reporter reads that the report was not valid. |
| Bullying | More than half voted Bullying or Severe, and Severe did not win | A mute if you set one. Without a mute, the moderators get a ticket. |
| Severe | The same, with more votes for Severe than for Bullying | A mute if you set one. The moderators always get a ticket. |
| No result | Too few votes, or a tie | No mute. The moderators get a ticket. |

The ticket is in the moderation tool, with the names and the chat. So a report never gets lost when there are too few guardians. If fewer than three are free, the case goes to the moderators at once.

A player whose last three reports in 24 hours all ended with OK cannot send new bully reports for a while.

## Chat review settings

| Key | Default | What it does |
| --- | --- | --- |
| `chat_reviews.enabled` | `1` | `0` turns the vote off. Bully reports then go to the online staff as an alert. |
| `chat_reviews.guardians` | `5` | The most guardians for one case, 1 to 9. |
| `chat_reviews.votes_needed` | `3` | The votes a result needs. Not more than `chat_reviews.guardians`. |
| `chat_reviews.answer_seconds` | `30` | How long a guardian can think before accepting, 5 to 600. |
| `chat_reviews.voting_seconds` | `120` | How long the vote takes at most, 15 to 3600. |
| `chat_reviews.record_minutes` | `15` | How many minutes of chat the guardians see, 1 to 1440. |
| `chat_reviews.record_lines` | `50` | The most chat lines they see, 1 to 200. |
| `chat_reviews.report_cooldown_seconds` | `300` | The time between two reports of one player, 0 to 86400. Staff with `chat.report.unlimited` do not wait. |
| `chat_reviews.invalid_reports` | `3` | After this many OK results in a row, the reporter is blocked. `0` never blocks. |
| `chat_reviews.invalid_reports_hours` | `24` | The hours that count for that block, 1 to 720. |
| `chat_reviews.mute_minutes_bad` | `0` | Minutes of mute after Bullying, 0 to 10080 (7 days). |
| `chat_reviews.mute_minutes_very_bad` | `0` | Minutes of mute after Severe, 0 to 10080. |

### Example: automatic mutes

This mutes for 10 minutes after Bullying and for 2 hours after Severe:

```sql
UPDATE server_settings SET `value` = '10' WHERE `key` = 'chat_reviews.mute_minutes_bad';
UPDATE server_settings SET `value` = '120' WHERE `key` = 'chat_reviews.mute_minutes_very_bad';
```

Then type `:update settings`. A longer mute from a moderator stays. Start with the default `0`, and turn mutes on when you trust your guardians.

### Example for a small hotel

Two guardians are enough here:

```sql
UPDATE server_settings SET `value` = '3' WHERE `key` = 'chat_reviews.guardians';
UPDATE server_settings SET `value` = '2' WHERE `key` = 'chat_reviews.votes_needed';
```

Then type `:update settings`.

## Look back at old cases

PlusEMU keeps each help session and each review. This shows the last 20 help sessions:

```sql
SELECT helper_cases.id, requester.username AS player, helper.username AS helper,
       helper_cases.description, helper_cases.started_at, helper_cases.helpful, helper_cases.reported
FROM helper_cases
LEFT JOIN users AS requester ON requester.id = helper_cases.requester_id
LEFT JOIN users AS helper ON helper.id = helper_cases.helper_id
ORDER BY helper_cases.id DESC LIMIT 20;
```

The chat lines are in `helper_messages`. Reviews are in `chat_reviews`, and the votes are in `chat_review_votes`. In both, `0` is OK, `1` is Bullying, `2` is Severe, and empty is no answer.

## Common questions

**Players read "No Helpers available".** Nobody is on duty for that kind of request. A tour needs a helper who ticked **Tour requests**, and a question needs **Help requests**.

**A helper does not see Helper Tool.** Log in again after you gave the role. Check also that `helpers.enabled` is `1`.

**A guardian does not see Bully reports.** The role needs both `helper.tool` and `helper.chat_reviews`.

**Every bully report goes straight to the moderators.** Fewer guardians are free than `chat_reviews.votes_needed`. Ask more guardians to go on duty, or lower the number.

**Can a player report a helper?** Yes. Both windows have a **Report** link. The moderators then get a ticket with the whole chat.
