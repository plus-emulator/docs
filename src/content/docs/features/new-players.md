---
title: New players
description: Give new players a warm start with a name and looks screen, a furnished first room, a guide, and gifts on their first days.
sidebar:
  order: 2.9
---

A new player chooses a name, a look and a furnished first room. Then Frank, the guide, welcomes them in that room, explains the hotel, and gives presents on the first three days. Like Habbo, nobody starts in an empty hotel without help.

![The screen where a new player chooses one of three furnished rooms](../../../assets/features/new-players-room-choice.png)

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables and settings.
- Volt v2. Volt v1 does not have these windows, so its players start as before. Their first days begin when they use Volt v2 while their account is still new.

Everything is on by default. You only need this page when you want to change something.

## What a new player sees

1. **Name and looks.** The name from your website is already filled in. The player can keep it or type a new one, and chooses clothes and colours.
2. **First room.** The player chooses one of three rooms. PlusEMU makes the room with all its furni and sets it as the home room. Players who already have a room or a home room skip this screen.
3. **The guide.** Frank stands near the door of the home room. He talks, opens his menu, points at buttons, and gives the gifts. The player can also [take a tour](/features/helpers/) with a real person.
4. **Gifts.** Day 1: a fridge. Day 2: a cat, dog or pig, and 3 club days. Day 3: a TV, a sofa or a rubber duck.
5. **The lobby.** A beginner who stays in the home room for 90 seconds gets an invitation to a room with other players.

The next day opens at midnight UTC, after the player finished the day before. A player who stays away for a week goes on where they stopped.

![Frank welcomes a new player in the first room](../../../assets/features/new-players-guide.png)

## Turn it on or off

1. Run one of these in your database:

   ```sql
   -- Everything off: screens, guide, gifts and lobby invitation
   UPDATE server_settings SET `value` = '0' WHERE `key` = 'newcomers.flow_enabled';
   ```

   ```sql
   -- Only the guide off. The gifts then come in a window.
   UPDATE server_settings SET `value` = '0' WHERE `key` = 'newcomers.guide_enabled';
   ```

2. Type `:update settings` in a room, or restart PlusEMU. The command needs `command.update` and `command.update_configuration`.

Use `'1'` to turn it on again. Players who joined while it was off then see the screens at their next login. To prevent that, run this before you turn it on:

```sql
UPDATE users SET newcomer_steps = 0;
```

## Settings

These are rows in `server_settings`. Load a change with `:update settings`.

| Key | Default | What it does |
| --- | --- | --- |
| `newcomers.flow_enabled` | `1` | `0` turns everything on this page off. |
| `newcomers.beginner_hours` | `24` | An account younger than this is a beginner. Beginners get the lobby invitation. |
| `newcomers.new_hours` | `168` | The guide and the gifts start for accounts younger than this. Keep it higher than `newcomers.beginner_hours`. |
| `newcomers.lobby_room` | `0` | The ID of the room for the lobby invitation. `0` picks a random room that is open now. |
| `newcomers.guide_enabled` | `1` | `0` removes the guide. |
| `newcomers.guide_name` | `Frank` | The name of the guide. |
| `newcomers.guide_motto` | `Hotel manager` | The motto of the guide. |
| `newcomers.guide_gender` | `M` | `M` or `F`. |
| `newcomers.guide_look` | Frank's uniform | The figure code of the guide. |
| `newcomers.guide_chat_style` | `2` | The number of the chat bubble. |
| `newcomers.old_player_gifts` | `0` | `1` offers the gifts to players with an older account too. |

The tables for rooms, guide texts and gifts need no reload. PlusEMU reads them each time.

### Choose the lobby room

Use a friendly room where people meet, for example room 123:

```sql
UPDATE server_settings SET `value` = '123' WHERE `key` = 'newcomers.lobby_room';
```

Then type `:update settings`.

## Add your own first room

Volt v2 shows three places with the types `10`, `11` and `12`. You cannot add a fourth place, but you can put your own room in any of them.

The easy way is to build the room in the hotel and copy it:

1. Build a room and furnish it. Leave the room when it is ready.
2. Check the room ID. This must show your room:

   ```sql
   SELECT id, caption, model_name FROM rooms WHERE id = 123;
   ```

3. Copy it to place `10`. Change `123` to your room ID. Run all lines together:

   ```sql
   SET @room = 123, @place = '10';

   START TRANSACTION;

   UPDATE newcomer_rooms
   JOIN rooms ON rooms.id = @room
   SET newcomer_rooms.model_name = rooms.model_name,
       newcomer_rooms.wallpaper = rooms.wallpaper,
       newcomer_rooms.floor = rooms.floor,
       newcomer_rooms.landscape = rooms.landscape
   WHERE newcomer_rooms.type = @place;

   DELETE FROM newcomer_room_items WHERE type = @place;

   INSERT INTO newcomer_room_items (type, item_name, x, y, z, rot, wall_pos, extra_data)
   SELECT @place, furniture.item_name, items.x, items.y, items.z, items.rot,
          COALESCE(items.wall_pos, ''), items.extra_data
   FROM items
   JOIN furniture ON furniture.id = items.base_item
   WHERE items.room_id = @room
     AND items.limited_number = 0
     AND CHAR_LENGTH(items.extra_data) <= 255
     AND furniture.interaction_type IN ('default', 'bed', 'gate', 'vendingmachine');

   COMMIT;
   ```

4. Replace the picture `nux/nux_room_10_round.png` in your hotel images folder (`imageUrl` of Volt v2). It is a PNG of 296 by 315 pixels.
5. Change the texts `room.name.10` and `room.description.10` in `ExternalTexts.json`, and [pack the hotel files again](https://github.com/plus-emulator/Volt/blob/next/docs/hotel-setup.md#2-prepare-the-art).

Good to know:

- The SQL copies only simple furni: chairs, tables, beds, gates and drink machines. Wired, teleports, trophies and credit furni stay behind.
- Every new player gets a real copy of each item and can trade it. Do not use rares.
- Keep the room you copied when it has its own floor plan. The new rooms use that floor plan.
- Players who already have their room keep it as it is.

### Change only the name of the room

`%username%` becomes the name of the player.

```sql
UPDATE newcomer_rooms SET room_name = 'The home of %username%', description = 'My first room!';
```

| `newcomer_rooms` column | Default | What it does |
| --- | --- | --- |
| `type` | | The place on the screen: `10`, `11` or `12`. |
| `room_name`, `description` | `%username%'s  room`, `%username% has entered the building` | The name and description of the new room. |
| `model_name` | | The floor plan, an ID from `room_models`. |
| `wallpaper`, `floor`, `landscape` | `0.0` | The wall, floor and window view. |
| `users_max` | `75` | The visitor limit of the new room. |
| `enabled` | `1` | `0` refuses this room. Volt still shows its picture, so keep all three at `1`. |

## Change the guide

### Name and look

This gives the guide another name and look:

```sql
UPDATE server_settings SET `value` = 'Lisa' WHERE `key` = 'newcomers.guide_name';
UPDATE server_settings SET `value` = 'Your host' WHERE `key` = 'newcomers.guide_motto';
UPDATE server_settings SET `value` = 'F' WHERE `key` = 'newcomers.guide_gender';
UPDATE server_settings SET `value` = 'hr-515-33.hd-600-1.ch-635-70.lg-716-66-62.sh-735-68' WHERE `key` = 'newcomers.guide_look';

UPDATE newcomer_guide_lines
SET text = 'Welcome, %username%! I am Lisa, your host. Click on the floor to walk. This is your home room!'
WHERE day = 1 AND step = 1 AND position = 1;
```

Then type `:update settings`. To use the look of a player, copy it from `users.look`. The last query matters, because the first line says "I'm Frank".

### What the guide says

`newcomer_guide_lines` holds the script. Each day has steps, and each step has lines. See all lines of day 1:

```sql
SELECT step, position, kind, text, pause_seconds
FROM newcomer_guide_lines WHERE day = 1 ORDER BY step, position;
```

| Column | What it does |
| --- | --- |
| `day` | The day, from 1. Day `0` holds the greeting for a player who comes back during a day. |
| `step`, `position` | The order. A player who leaves starts again at the same line. |
| `kind` | What happens, see below. |
| `text` | At most 500 characters. |
| `pause_seconds` | How long the guide waits before the next line. |

| `kind` | What `text` holds |
| --- | --- |
| `say` | The words. `%username%` becomes the name of the player. |
| `point` | The button an arrow points at, such as `INVENTORY`, `NAVIGATOR` or `CATALOGUE`. |
| `link` | A client link, such as `navigator/search/party` or [help bubbles](#help-bubbles). |
| `gift` | Nothing. The player takes the gift of this day and step. |

Change one line:

```sql
UPDATE newcomer_guide_lines SET text = 'Pool parties start here every Friday!'
WHERE day = 1 AND step = 1 AND position = 2;
```

`newcomer_guide_choices` holds the menu at the end of a step: `proceed` goes on, `link` opens a client link, and `tour` asks for a tour. Without a row for a step, the guide goes on by himself. This adds a button to the first menu:

```sql
INSERT INTO newcomer_guide_choices (day, step, position, kind, label, link)
VALUES (1, 1, 3, 'link', 'Show me the shop', 'catalog/open');
```

### Help bubbles

A help bubble is a small text next to a button. On day 1 the guide shows five of them. The link has pairs of a button and a text key:

```text
helpBubble/add/CHAT_INPUT/nux.bot.info.chat.1/BOTTOM_BAR_NAVIGATOR/nux.bot.info.navigator.1
```

Useful button names are `CHAT_INPUT`, `BOTTOM_BAR_INVENTORY`, `BOTTOM_BAR_MEMENU`, `BOTTOM_BAR_NAVIGATOR`, `BOTTOM_BAR_CATALOGUE`, `CAMERA_BUTTON`, `HELP_BUTTON`, `SETTINGS_BUTTON` and `CREDITS_BUTTON`.

The words are in `ExternalTexts.json`. Start your own text keys with `nux.`, and pack the hotel files again after a change. To remove the bubbles:

```sql
DELETE FROM newcomer_guide_lines WHERE day = 1 AND kind = 'link' AND text LIKE 'helpBubble/%';
```

## Add a gift

Each row in `newcomer_gifts` is one choice. When a day and step have several rows, the player picks one. `newcomer_gift_products` says what is in the gift.

### One more choice on day 3

```sql
INSERT INTO newcomer_gifts (day, step, position, picture)
VALUES (3, 1, 4, 'hof_furni/icons/plant_small_cactus_icon.png');

INSERT INTO newcomer_gift_products (gift_id, position, kind, product_code, reward)
VALUES (LAST_INSERT_ID(), 1, 'furni', 'plant_small_cactus', 'plant_small_cactus');
```

### A whole new day

This adds day 4, with one gift that holds a plant and a badge:

```sql
INSERT INTO newcomer_guide_lines (day, step, position, kind, text, pause_seconds) VALUES
  (4, 1, 1, 'say', 'Day four already, %username%! I have one more present for you.', 5),
  (4, 1, 2, 'gift', '', 0),
  (4, 1, 3, 'say', 'Have fun in the hotel!', 4);

INSERT INTO newcomer_gifts (day, step, position, picture)
VALUES (4, 1, 1, 'hof_furni/icons/plant_bonsai_icon.png');

SET @gift = LAST_INSERT_ID();

INSERT INTO newcomer_gift_products (gift_id, position, kind, product_code, text_key, reward) VALUES
  (@gift, 1, 'furni', 'plant_bonsai', '', 'plant_bonsai'),
  (@gift, 2, 'badge', '', 'Welcome badge', 'Z64');
```

Players who already finished day 3 do not get the new day.

| `newcomer_gifts` column | What it does |
| --- | --- |
| `day`, `step` | Must match a line with the kind `gift`. |
| `position` | The order of the choices. |
| `picture` | A path in your hotel images folder. |
| `menu_text` | Empty: the gift window opens. With words in every gift of the step: the choices are in the menu of the guide. |

| `kind` | `reward` | `amount` |
| --- | --- | --- |
| `furni` | The `item_name` from `furniture` | How many, 1 to 50 |
| `pet` | `type breed colour name`, such as `0 0 FFFFFF Buddy` for a dog | Not used |
| `club` | Empty | Club days |
| `badge` | A code from `badge_definitions` | Not used |

The window takes the gift's name from `product_code`. Use `text_key` instead for your own words.

Teleports, trophies, group furni and other furni that need extra data cannot be a gift. PlusEMU hides a gift that it cannot give and writes `Newcomer gift ... is left out` in its log.

### Gifts for players who joined earlier

```sql
UPDATE server_settings SET `value` = '1' WHERE `key` = 'newcomers.old_player_gifts';
```

Type `:update settings`. At their next login, older players see the question if they want the gifts. They get the gifts of one day at a time, without the guide.

Read the text `nux.offer.old.user.summary` in `ExternalTexts.json` first. The standard text promises free credits and a YouTube TV, which are not in these gifts. Change it to what you really give, and pack the hotel files again.

## Show the way to citizenship

Volt v2 can show the box "Become a Habbo Citizen" under the purse. It opens the citizenship [talents](/features/achievements-and-quests/), and goes away when the player has the highest level.

Add this to `hotel-settings.json` of Volt v2. Players see it after they load the client again:

```json
"isCitizenshipPromoted": true
```

## Common questions

**Frank does not come.** He only comes to the player's own home room. The account must be younger than `newcomers.new_hours` at the first room visit. Check also that your website fills `users.account_created` (in UTC). When it is empty, PlusEMU sees the player as an old player.

**A new player does not see the room screen.** The player already has a room or a home room. Some websites make a room at registration. Turn that off on the website.

**I changed the guide and nothing happened.** For the name and look, type `:update settings`. Then leave the room and enter it again.

**How do I see the next day without waiting?** Log the player out, and run this with the right name:

```sql
UPDATE user_newcomer_journeys
SET opens_on = UTC_DATE()
WHERE user_id = (SELECT id FROM users WHERE username = 'Alice');
```

**How do I start again with a test player?** Log the player out first. This works for an account that is younger than `newcomers.new_hours`:

```sql
SET @player = (SELECT id FROM users WHERE username = 'Alice');
DELETE FROM user_newcomer_journeys WHERE user_id = @player;
DELETE FROM user_newcomer_gifts WHERE user_id = @player;
UPDATE users SET newcomer_steps = 3 WHERE id = @player;
```

The room screen only comes back when the player has no rooms and no home room.
