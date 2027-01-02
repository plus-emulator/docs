---
title: Hotel events
description: Run community goals, votes, online goals, room competitions, a quest calendar and daily quests, and show them on the hotel view.
sidebar:
  order: 7.65
---

Give your whole hotel something to do together. Players collect points for one big goal, vote for a side, build rooms for a competition, and open a new quest every day of December. Like Habbo, these events stand on the hotel view, so everybody sees them at login.

![A vote between Guitar and Drum on the hotel view, with a meter](../../../assets/features/hotel-events-vote.png)

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables and the examples.
- Volt v2. Volt v1 does not have these windows.
- For some events: your own pictures. See [pictures](#pictures).

| Event | What players do |
| --- | --- |
| [Community goal](#community-goal) | Collect points together until the meter is full. The best players get a badge. |
| [Vote](#vote) | Choose one of two sides. |
| [Online goal](#online-goal) | Get enough players online at the same time. Then everybody can take a badge. |
| [Room competition](#room-competition) | Enter a room, and vote for the rooms of others. |
| [Quest calendar](#quest-calendar) | Do one quest a day, for example in December. |
| [Daily quests](#daily-quests) | Choose an easy or a hard quest each day. |

[Treasure hunts and resolutions](/features/treasure-hunts-and-resolutions/) have their own page.

**Two kinds of calendar.** The [campaign calendar](/features/campaign-calendar/) has doors with a random gift behind each one. The quest calendar on this page gives one quest a day, and pays the reward of that quest. You can use both.

## Turn on an example

A new hotel has three events that are ready and turned off. Each event belongs to a [campaign](/features/campaigns/), which has the dates.

| Campaign | Event | Players see |
| --- | --- | --- |
| `example_goal` | Community goal | "Habbo #FRIENDATHON". Each respect gives 1 point. |
| `example_vote` | Vote | "Guitar VS Drum" |
| `example_competition` | Room competition | "Egyptian Temple" |

1. Turn on one of them and give it an end date. This runs the vote for 7 days:

   ```sql
   UPDATE campaigns
   SET enabled = 1, starts_at = UTC_TIMESTAMP(), ends_at = UTC_TIMESTAMP() + INTERVAL 7 DAY
   WHERE code = 'example_vote';
   ```

2. Type `:update campaigns` in a room. It needs `command.update` and `command.update_campaigns`. You can also send `reload_campaigns` to RCON.
3. Put the event on the hotel view. Add this to `hotel-settings.json` of Volt v2:

   ```json
   "campaigns": {
     "widgets": [
       { "slot": 1, "kind": "goalVote" }
     ]
   }
   ```

4. Load the client again. You do not need to build it.

To stop an event and hide it, turn off the campaign and type `:update campaigns`:

```sql
UPDATE campaigns SET enabled = 0 WHERE code = 'example_vote';
```

**Let an event end by its end date.** PlusEMU gives the prizes at `ends_at`, and the result stays on the hotel view. When you turn the campaign off first, nobody gets a prize.

## Community goal

Players collect points for the same goal. The meter on the hotel view has three levels. Only one goal or vote shows at a time. If you run more, PlusEMU shows the one with the lowest `id`.

### Example: a respect week

This goal needs 500, 2000 and 5000 respects. The best player gets one badge, and the next 9 players get another.

1. Add the two badges. Put their pictures with the badge images in your hotel files.

   ```sql
   INSERT IGNORE INTO badge_definitions (code, required_right)
   VALUES ('ACME_RESPECT1', ''), ('ACME_RESPECT2', '');
   ```

2. Add the campaign, the goal and the prizes:

   ```sql
   INSERT INTO campaigns (code, name, enabled, starts_at, ends_at)
   VALUES ('respect_week', 'Respect week', 1, UTC_TIMESTAMP(), UTC_TIMESTAMP() + INTERVAL 7 DAY);

   INSERT INTO community_goals (code, campaign_id, mode, goal_type, points, level_one, level_two, level_three)
   SELECT 'respectWeek', id, 'points', 11, 1, 500, 2000, 5000 FROM campaigns WHERE code = 'respect_week';

   INSERT INTO community_goal_prizes (goal_id, tier, winners, badge)
   SELECT id, 1, 1, 'ACME_RESPECT1' FROM community_goals WHERE code = 'respectWeek'
   UNION ALL
   SELECT id, 2, 9, 'ACME_RESPECT2' FROM community_goals WHERE code = 'respectWeek';
   ```

3. Type `:update badge_definitions` and `:update campaigns`.
4. Add the texts to `ExternalTexts.json`, and [pack the hotel files again](https://github.com/plus-emulator/Volt/blob/next/docs/hotel-setup.md):

   ```json
   "landing.view.community.headline.respectWeek": "All week",
   "landing.view.community.caption.respectWeek": "Respect week",
   "landing.view.community.info.respectWeek": "Give respect to other players. Every respect counts!",
   "landing.view.community.meter.respectWeek": "%totalAmount% respects so far",
   "landing.view.competition.prizes.respectWeek.caption": "Win a badge",
   "landing.view.competition.prizes.respectWeek.info": "The 10 most respectful players get a badge.",
   "landing.view.competition.prizes.respectWeek.rewardname": "Respect badge",
   "landing.view.competition.prizes.respectWeek.rewardinfo": "You get it when the week ends.",
   "landing.view.competition.prizes.respectWeek.rank1": "First prize",
   "landing.view.competition.prizes.respectWeek.rank2": "Second prize",
   "landing.view.competition.prizes.respectWeek.yourrankinfo": "You have %points% points.",
   "landing.view.competition.prizes.respectWeek.youarenotrankedinfo": "Give a respect to take part."
   ```

5. Add the widgets to `hotel-settings.json`:

   ```json
   "campaigns": {
     "widgets": [
       { "slot": 1, "kind": "communityGoal" },
       { "slot": 3, "kind": "goalPrizes" }
     ]
   }
   ```

### `community_goals`

| Column | Default | What it does |
| --- | --- | --- |
| `code` | | The unique name. The texts and pictures use it. |
| `campaign_id` | | The campaign with the dates. |
| `mode` | `points` | `points`: everybody together. `teams`: two groups against each other. `vote`: a choice between two sides. |
| `goal_type` | `NULL` | The number of the [action](#action-numbers) that gives points. `NULL` counts every finished quest. |
| `goal_data` | `0` | `0` counts every time. For action 17 it can be the ID of one furni. |
| `points` | `1` | The points for each time. |
| `level_one`, `level_two`, `level_three` | | The points for each level. Each one must be higher than the one before. |
| `group_one`, `group_two` | `0` | For `teams`: the IDs of the two groups. Only their members score. |
| `prizes_given` | `0` | PlusEMU sets `1` after it gave the prizes. |

`community_goal_prizes` has one row for each `tier` (1 to 3): the number of `winners` and the `badge`. An empty badge gives no prize. With `teams` and `vote`, only the winning side gets prizes.

### Action numbers

| Number | Action |
| --- | --- |
| `0` / `1` / `3` | Move / turn / pick up furni |
| `2` | Place furni |
| `4` | Switch furni on or off |
| `5` | Stack furni |
| `6` / `7` | Use a floor / a wallpaper |
| `8` | Visit a room of another player |
| `9` | Chat |
| `10` | Send a friend request |
| `11` | Give respect to a player or a pet |
| `12` / `13` | Dance / wave |
| `14` / `15` | Change looks / motto |
| `16` | Wear a badge |
| `17` | Use one furni. `goal_data` is its `furniture.id`. |
| `22` | Wear a hat |
| `23` | Dance with others |
| `24` | Give a gift |
| `27` | Give a drink to another player |

Goals and quests use the same numbers. Other numbers are not counted, so do not use them.

## Vote

A vote is a community goal with the mode `vote`. Each player votes once. The meter moves to the side with more votes, and the levels are the difference between the two sides.

This makes your own vote for 3 days:

```sql
INSERT INTO campaigns (code, name, enabled, starts_at, ends_at)
VALUES ('cats_dogs', 'Cats or dogs', 1, UTC_TIMESTAMP(), UTC_TIMESTAMP() + INTERVAL 3 DAY);

INSERT INTO community_goals (code, campaign_id, mode, level_one, level_two, level_three)
SELECT 'catsDogs', id, 'vote', 5, 20, 50 FROM campaigns WHERE code = 'cats_dogs';
```

Type `:update campaigns`, use the widget `goalVote`, and add these texts:

```json
"landing.view.community.headline.catsDogs": "Your vote",
"landing.view.community.caption.catsDogs": "Cats or dogs?",
"landing.view.community.info.catsDogs": "Choose your side.",
"landing.view.vote_one_button.text.catsDogs": "Cats",
"landing.view.vote_two_button.text.catsDogs": "Dogs"
```

## Online goal

When enough players are online at the same time, the goal is reached. It then stays reached, and each player can take the badge until the campaign ends.

This needs 50 players:

```sql
INSERT IGNORE INTO badge_definitions (code, required_right) VALUES ('ACME_ONLINE', '');

INSERT INTO campaigns (code, name, enabled, starts_at, ends_at)
VALUES ('full_house', 'Full house', 1, UTC_TIMESTAMP(), UTC_TIMESTAMP() + INTERVAL 7 DAY);

INSERT INTO online_goals (campaign_id, users_needed, badge)
SELECT id, 50, 'ACME_ONLINE' FROM campaigns WHERE code = 'full_house';
```

Type `:update badge_definitions` and `:update campaigns`. Run one online goal at a time. Show it with your own widget in `hotel-settings.json`:

```json
{ "slot": 2, "kind": "custom", "elements": [
  { "kind": "title", "text": "Can we get 50 players online?" },
  { "kind": "onlineGoal", "code": "fullHouse", "badgeCode": "ACME_ONLINE" },
  { "kind": "onlineMeter" }
] }
```

The `code` is only for your own texts. Without them, Volt shows its standard texts. You can add these to `ExternalTexts.json`:

```json
"landing.view.community.achieved.caption.fullHouse": "We did it!",
"landing.view.community.achieved.bodytext.fullHouse": "We had 50 players online. Thank you!",
"landing.view.community.achieved.getbadge.fullHouse": "Get your badge"
```

## Room competition

A player opens the own room, and a card at the top of the room asks to enter it. Visitors see the same card with a **Vote** button. The player with the most votes is at the top of the hall of fame.

- Each player can enter one room. The door of the room must be open.
- A player can vote once for each room, and not for the own room.
- There is no automatic prize. Look at the hall of fame and give the prize yourself.

### Example: a cafe competition

Every room needs a sofa and a fridge. Use the names from `furniture.item_name`.

```sql
INSERT INTO campaigns (code, name, enabled, starts_at, ends_at)
VALUES ('cafe_rooms', 'Cafe rooms', 1, UTC_TIMESTAMP(), UTC_TIMESTAMP() + INTERVAL 14 DAY);

INSERT INTO room_competitions (code, campaign_id, votes_per_day)
SELECT 'cafeRooms', id, 5 FROM campaigns WHERE code = 'cafe_rooms';

INSERT INTO room_competition_furniture (competition_id, item_name)
SELECT id, 'sofa_polyfon' FROM room_competitions WHERE code = 'cafeRooms'
UNION ALL
SELECT id, 'fridge' FROM room_competitions WHERE code = 'cafeRooms';
```

Type `:update campaigns`. The card in the room needs no setting. Add these texts to `ExternalTexts.json`:

```json
"roomcompetition.cafeRooms.name": "Best cafe",
"landing.view.competition.hof.cafeRooms.rankdesc.leader": "Best cafe of the hotel",
"landing.view.competition.hof.cafeRooms.rankdesc.other": "One of the best cafes"
```

This widget shows a button to enter and the best rooms:

```json
{ "slot": 2, "kind": "custom", "elements": [
  { "kind": "title", "text": "Build the best cafe" },
  { "kind": "enterRoom", "text": "Enter your room", "enteredText": "You take part", "competitionCode": "cafeRooms" }
] },
{ "slot": 6, "kind": "hallOfFame", "goalCode": "cafeRooms", "competitionCode": "cafeRooms" }
```

### `room_competitions`

| Column | Default | What it does |
| --- | --- | --- |
| `code` | | The unique name. The texts use it. |
| `campaign_id` | | The campaign with the dates. |
| `has_rules` | `1` | `1` shows the rules before a player enters. |
| `votes_per_day` | `5` | How many votes each player has a day. |
| `voting_badge` | `''` | Only players with this badge can vote. Empty means everybody. |
| `first_room_id` | `0` | Rooms with a lower ID are too old to enter. |

`room_competition_furniture` holds the furni that a room must have. Without rows, every room can enter.

## Quest calendar

The calendar opens in the place of **Quests**, and by itself at the first login of each day. Every day has its own quest. Under the days, a player can see the offer of the day.

![The quest calendar with seven days, a finished day, and the furni of the day](../../../assets/features/hotel-events-calendar.png)

This example has 5 days. It uses the pictures of `xmas2013`, which are part of the public hotel files.

1. Add the campaign. `starts_at` is day 1.

   ```sql
   INSERT INTO campaigns (code, name, enabled, starts_at, ends_at)
   VALUES ('xmas2013', 'Advent calendar', 1, '2027-12-01 00:00:00', '2027-12-25 00:00:00');
   ```

2. Add one quest for each day. The `type` is `<prefix>_<day>`.

   ```sql
   INSERT INTO quests
     (campaign_id, type, level_num, goal_type, goal_data, action, chain_code, sort_order, pixel_reward, opens_after_seconds)
   SELECT campaigns.id, CONCAT('xmas2013_', d.day), d.day, d.goal, d.times, d.action,
          CONCAT('xmas2013_', d.day), d.day, 20, (d.day - 1) * 86400
   FROM campaigns
   JOIN (
     SELECT 1 AS day, 9 AS goal, 3 AS times, 'say_hello' AS action
     UNION ALL SELECT 2, 13, 1, 'wave'
     UNION ALL SELECT 3, 12, 1, 'dance'
     UNION ALL SELECT 4, 11, 1, 'respect'
     UNION ALL SELECT 5, 14, 1, 'new_look'
   ) AS d
   WHERE campaigns.code = 'xmas2013';
   ```

   - `goal_type` is an [action number](#action-numbers), and `goal_data` is how many times.
   - `pixel_reward` is the reward in Duckets.
   - `opens_after_seconds` opens each quest one day later. A missed quest stays open until the end. To close it after its own day, set `closes_after_seconds` to the day times 86400.

3. Optional: show an offer of the day. This puts the catalogue offer `24` on day 1:

   ```sql
   INSERT INTO campaign_daily_offers (campaign_id, day, offer_id)
   SELECT id, 1, 24 FROM campaigns WHERE code = 'xmas2013';
   ```

   The offer must be on a catalogue page that the player can open.

4. Type `:update campaigns`. It loads the quests too.
5. Add the texts of each day to `ExternalTexts.json`. Use `quests.<type>.<action>`:

   ```json
   "quests.xmas2013.title": "Advent calendar",
   "quests.xmas2013_1.say_hello.name": "Say hello",
   "quests.xmas2013_1.say_hello.desc": "Say three things to the people around you.",
   "quests.xmas2013_1.say_hello.hint": "Go to a room and chat.",
   "quests.xmas2013_1.say_hello.completed": "Well done! Come back tomorrow."
   ```

6. Turn on the calendar in `hotel-settings.json`:

   ```json
   "campaigns": {
     "seasonalCalendar": {
       "campaignPrefix": "xmas2013",
       "pointsType": 0,
       "dayCount": 5,
       "rareTeasers": []
     }
   }
   ```

| Field | What it does |
| --- | --- |
| `campaignPrefix` | The start of the quest `type`. It is also the name of the picture folder. |
| `pointsType` | The currency beside the offer of the day. `0` is Duckets, `5` is diamonds. |
| `dayCount` | How many days the calendar has, 1 to 100. |
| `rareTeasers` | At most 3 pictures of coming rares: `day`, `pictureName` and `shopPage`. Use `[]` for none. |

After the event, remove `seasonalCalendar` again. Then **Quests** opens the normal list.

## Daily quests

Each day, every player gets the same small list of easy and hard quests. They do not need a campaign. They are not the same as [daily tasks](/features/daily-tasks/), which have their own window.

1. Choose how many easy and how many hard quests each day has:

   ```sql
   UPDATE server_settings SET `value` = '2' WHERE `key` = 'quests.daily_choices';
   ```

2. Type `:update settings` and `:update quests`. They need `command.update`, `command.update_configuration` and `command.update_quests`.
3. Add the widget to `hotel-settings.json`:

   ```json
   "campaigns": {
     "widgets": [
       { "slot": 3, "kind": "dailyQuest" }
     ]
   }
   ```

| Key in `server_settings` | Default | What it does |
| --- | --- | --- |
| `quests.daily_choices` | `0` | How many easy and how many hard quests each day has. `0` turns daily quests off. |

The list changes at midnight in the time zone of the server.

### Example: two more daily quests

PlusEMU has seven standard daily quests. This adds an easy quest (chat 5 times) and a hard quest (send 3 friend requests). Their texts are already in the hotel files.

```sql
INSERT INTO quests (type, level_num, goal_type, goal_data, action, pixel_reward)
VALUES ('daily', 8, 9, 5, 'SAYPICKUPLINES', 20);
INSERT INTO daily_quests (quest_id, is_easy) VALUES (LAST_INSERT_ID(), 1);

INSERT INTO quests (type, level_num, goal_type, goal_data, action, pixel_reward)
VALUES ('daily', 9, 10, 3, 'FRIEND2', 20);
INSERT INTO daily_quests (quest_id, is_easy) VALUES (LAST_INSERT_ID(), 0);
```

Then type `:update quests`. `goal_type` is an [action number](#action-numbers), and `goal_data` is how many times.

## Settings for the hotel view

All settings are in `hotel-settings.json` of Volt v2. Players see a change after they load the client again. When you use more than one event, put all widgets in one `campaigns` block.

| Setting | Default | What it does |
| --- | --- | --- |
| `campaigns.widgets` | none | The widgets on the hotel view, at most 24. |
| `campaigns.shopPages` | none | For each competition code, the link of the catalogue page with its furni. |
| `campaigns.seasonalCalendar` | none | The [quest calendar](#quest-calendar). |
| `campaigns.newPlayerQuests` | none | `campaign` is a quest type that starts by itself for a player who never had a quest. `delaySeconds` is how long after the first room. |
| `hasQuests` | `true` | `false` hides **Quests** in the Progression menu. |
| `hasDailyTasks` | `true` | `false` hides **Daily tasks** in the Progression menu. |
| `isCitizenshipPromoted` | `false` | `true` shows the [citizenship box](/features/new-players/#show-the-way-to-citizenship) under the purse. |

Each widget has a `slot` and a `kind`. Slot 1 is above the news. Slots 2 and 4 are in the wide column, slots 3 and 5 in the narrow column, and slot 6 is at the bottom. With `startsAt` and `endsAt`, a widget shows only between two times, for example `"startsAt": "2027-12-01T00:00:00Z"`.

| Kind | What it shows | Extra fields |
| --- | --- | --- |
| `communityGoal` | The goal with its meter | `shopPage` (optional) |
| `teamGoal` | The goal of two teams | |
| `goalVote` | The vote with two buttons | |
| `goalPrizes` | The prizes, and the place of the player | |
| `dailyQuest` | The quest of the day | |
| `hallOfFame` | The ten best players of a goal or a competition | `goalCode`, `competitionCode` (optional) |
| `custom` | Your own list, at most 20 parts | `elements` |

These are the parts for `elements`. A text can be your own words or a text key.

| Part | Fields |
| --- | --- |
| `title`, `caption`, `subcaption`, `text`, `goalTimer` | `text` |
| `timer` | `text`, `endsAt` |
| `picture` | `path` in your image folder, `.png` or `.gif` |
| `badge` | `text`, `badgeCode` |
| `link`, `button` | `text`, `link` |
| `enterRoom` | `text`, `enteredText`, `competitionCode` |
| `competitionRoom` | `text`, `competitionCode` |
| `onlineGoal` | `code`, `badgeCode` |
| `dailyQuest`, `goalScore`, `onlineMeter`, `spacing` | none |

Volt v1 has its own slots in `ui-config.json`. See [hotel view](/features/hotel-view/).

## Pictures

Put the pictures in the folder that `imageUrl` in `hotel-settings.json` points at. On most hotels this is `c_images`. When a picture is missing, the event works without it.

**You must upload these yourself.** Replace `<code>` with the code of your goal:

| File | Used for |
| --- | --- |
| `reception/<code>Reward.png` | The prize in the widget `goalPrizes`, for example `reception/respectWeekReward.png` |
| `reception/meter_level_1_icon_<code>.png`, and the same for `2` and `3` | The icon of a level that is reached, for the mode `points` |
| `reception/meter_level_1_icon_locked_<code>.png`, and the same for `2` and `3` | The icon of a level that is not reached yet |

**For your own quest calendar**, make the folder `<prefix>_quest_calendar`:

| File | Used for |
| --- | --- |
| `day1_completed.png`, `day2_completed.png` and so on | A finished day |
| `day1_uncomplete.png`, `day2_uncomplete.png` and so on | A day that is not finished. Write it without a `d` at the end. |
| `background_1.png`, `background_2.png` and so on | The background. Each one covers 7 days. |
| `<pictureName>.png` | A picture from `rareTeasers` |

**These are already in the public hotel files:** the normal meters (`reception/meter_level_0.png` to `meter_level_3.png`), the online meter, and the folder `xmas2013_quest_calendar`. To give one goal its own meter, add `reception/meter_level_0_<code>.png` to `meter_level_3_<code>.png`.

Badges also need their normal badge image.

## Common questions

**I turned on a campaign and see nothing.** Type `:update campaigns`, and check that the widget is in `hotel-settings.json`. Then load the client again. Dates in `campaigns` are in UTC. When a part of `campaigns` in `hotel-settings.json` is wrong, Volt leaves it out and names it in the browser console.

**The widget has no text.** The text for your code is missing. Add it to `ExternalTexts.json` and pack the hotel files again.

**Nobody got a prize.** PlusEMU gives prizes at `ends_at`, while the campaign is still enabled. The prize row needs a `badge`.

**How do I run the same goal again?** Clear the old scores, then give the campaign new dates:

```sql
DELETE community_goal_scores FROM community_goal_scores
JOIN community_goals ON community_goals.id = community_goal_scores.goal_id
WHERE community_goals.code = 'PALOOZAVOTE01';

UPDATE community_goals SET prizes_given = 0 WHERE code = 'PALOOZAVOTE01';

UPDATE campaigns
SET enabled = 1, starts_at = UTC_TIMESTAMP(), ends_at = UTC_TIMESTAMP() + INTERVAL 7 DAY
WHERE code = 'example_vote';
```

Then type `:update campaigns`.

**My goal stays at zero.** Check `goal_type` against the [action numbers](#action-numbers). Also check the log: PlusEMU skips a goal when its levels are not rising.
