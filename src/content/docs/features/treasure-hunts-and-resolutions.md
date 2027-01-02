---
title: Treasure hunts and resolutions
description: Hide the steps of a treasure hunt in your hotel, and sell statues that challenge players to reach an achievement in time.
sidebar:
  order: 7.66
---

In a treasure hunt, players look for hidden links in your hotel. The first one who finds them all is announced to everybody. With a resolution, a player promises to reach an achievement in time, and a statue in the room shows that it worked. Like Habbo, both give players a goal of their own.

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables and an example hunt.
- Volt v2. Volt v1 does not have these windows.

| Feature | On a new hotel |
| --- | --- |
| [Treasure hunt](#treasure-hunt) | Off. The example `example_hunt` is ready. |
| [Resolutions](#resolutions) | On. But the statues are only on a catalogue page for staff, so players cannot buy them yet. |

For goals, votes and competitions, see [hotel events](/features/hotel-events/).

## Treasure hunt

Each step of a hunt is a secret word. A link with that word completes the step when a player clicks it. Players can find the steps in any order. After the last step, the player gets a badge if you chose one.

### Turn on the example

1. Turn on the campaign. This runs the hunt for 7 days:

   ```sql
   UPDATE campaigns
   SET enabled = 1, starts_at = UTC_TIMESTAMP(), ends_at = UTC_TIMESTAMP() + INTERVAL 7 DAY
   WHERE code = 'example_hunt';
   ```

2. Type `:update campaigns` in a room. It needs `command.update` and `command.update_campaigns`.
3. Put the links in your hotel. The example hunt has the code `wf15` and the steps `first`, `second` and `third`, so these are the links:

   ```text
   treasurehunt/wf15/first
   treasurehunt/wf15/second
   treasurehunt/wf15/third
   ```

To stop it, run this and type `:update campaigns` again:

```sql
UPDATE campaigns SET enabled = 0 WHERE code = 'example_hunt';
```

### Where to hide a link

**In the hotel news.** The button in the news completes the step:

```sql
INSERT INTO server_landing (title, `text`, button_text, button_link)
VALUES ('Who took the cake?', 'Somebody left crumbs here...', 'Follow the crumbs', 'treasurehunt/wf15/first');
```

Then type `:update promotions`. It needs `command.update` and `command.update_promotions`.

**On the hotel view.** Add a widget to `hotel-settings.json` of Volt v2, and load the client again:

```json
"campaigns": {
  "widgets": [
    { "slot": 3, "kind": "custom", "elements": [
      { "kind": "text", "text": "Do you see that strange door?" },
      { "kind": "link", "text": "Open the door", "link": "treasurehunt/wf15/second" }
    ] }
  ]
}
```

With `startsAt` and `endsAt` you can show a step only at certain times. See [settings for the hotel view](/features/hotel-events/#settings-for-the-hotel-view).

### Example: your own hunt

This hunt has four steps and a badge. Choose words that players cannot guess.

```sql
INSERT IGNORE INTO badge_definitions (code, required_right) VALUES ('ACME_HUNT', '');

INSERT INTO campaigns (code, name, enabled, starts_at, ends_at)
VALUES ('lost_cake', 'The lost cake', 1, UTC_TIMESTAMP(), UTC_TIMESTAMP() + INTERVAL 14 DAY);

INSERT INTO treasure_hunts (code, campaign_id, badge)
SELECT 'lostCake', id, 'ACME_HUNT' FROM campaigns WHERE code = 'lost_cake';
SET @hunt = LAST_INSERT_ID();

INSERT INTO treasure_hunt_steps (hunt_id, code)
VALUES (@hunt, 'crumbs-81'), (@hunt, 'spoon-27'), (@hunt, 'candle-46'), (@hunt, 'plate-93');
```

1. Type `:update badge_definitions` and `:update campaigns`.
2. Add the name to `ExternalTexts.json`, and [pack the hotel files again](https://github.com/plus-emulator/Volt/blob/next/docs/hotel-setup.md):

   ```json
   "treasure_hunt.lostCake.name": "The lost cake"
   ```

3. Use links such as `treasurehunt/lostCake/crumbs-81`.

Changes in the two tables below work at once. Only the campaign needs `:update campaigns`.

| Column of `treasure_hunts` | Default | What it does |
| --- | --- | --- |
| `code` | | The unique name. It is part of every link. |
| `campaign_id` | | The campaign with the dates. |
| `min_level`, `min_level_paying` | `0` | The lowest account level for players, and for Habbo Club members. Keep `0`: PlusEMU does not raise this level by itself. |
| `badge` | `''` | The badge after the last step. It must be in `badge_definitions`. Empty gives no badge. |
| `first_winner_id` | `NULL` | The first player who finished. PlusEMU fills this. |

| Column of `treasure_hunt_steps` | What it does |
| --- | --- |
| `hunt_id` | The `id` of the hunt. |
| `code` | The secret word: letters, digits, `_` and `-`, at most 64. Capital letters count: `Cake` and `cake` are two words. |

## Resolutions

A player places the statue in a room and double-clicks it. Then the player picks an achievement and must reach the next level before the time is over. When it works, the statue shows the badge. Otherwise the challenge has failed.

![A resolution with the chosen achievement, the progress and the time left](../../../assets/features/resolutions-progress.png)

### Sell the statue

This makes a catalogue page **Resolutions** under **Furni**, with the statue for 25 credits:

```sql
INSERT INTO catalog_pages (parent_id, caption, icon, position)
SELECT id, 'Resolutions', 195, 1 FROM catalog_pages WHERE link = 'furni' AND catalog_mode = 'NORMAL';
SET @page = LAST_INSERT_ID();

INSERT INTO catalog_offers (localization_key, cost_credits) VALUES ('resolution_statue', 25);
SET @offer = LAST_INSERT_ID();

INSERT INTO catalog_offer_products (offer_id, position, product_type, furniture_id, amount)
SELECT @offer, 0, 'furni', id, 1 FROM furniture WHERE item_name = 'china_c24_resolution1';

INSERT INTO catalog_page_offers (page_id, offer_id, position) VALUES (@page, @offer, 0);
```

Type `:update catalog`. It needs `command.update` and `command.update_catalog`. To stop selling it, run this and type `:update catalog` again:

```sql
UPDATE catalog_offers SET enabled = 0 WHERE localization_key = 'resolution_statue';
```

These five furni are ready to use: `ny2013_res`, `ny2013_extrares`, `china_c24_resolution1`, `china_c24_resolution2` and `ach_resolution_test`.

### Change the time and the achievements

PlusEMU reads both tables each time a player opens a statue. No reload is needed.

| Table | Column | Default | What it does |
| --- | --- | --- | --- |
| `resolution_furniture` | `item_name` | | The furni, from `furniture.item_name`. |
| | `days` | `30` | How many days the player has. |
| | `levels` | `1` | How many levels the player must go up. |
| `resolution_achievements` | `item_name` | | The furni. |
| | `group_name` | | An achievement that the player can pick, from `achievements`. |

Each ready furni has 16 achievements, such as giving respect, making friends and visiting rooms.

This gives players two weeks instead of a month:

```sql
UPDATE resolution_furniture SET days = 14 WHERE item_name = 'china_c24_resolution1';
```

This removes the achievement for winning at Battle Banzai from the list:

```sql
DELETE FROM resolution_achievements
WHERE item_name = 'china_c24_resolution1' AND group_name = 'ACH_BattleBallPlayer';
```

### Use another furni

Use one of the five ready furni if you can. Another furni only works when its asset has the logic `furniture_achievement_resolution`. Then set `interaction_type` to `achievement_resolution` in `furniture`, add rows to the two tables above, and type `:update items`.

### The rules for players

- The statue must be in a room, and it must belong to the player.
- A player can have one open challenge for each achievement.
- The player can pick another achievement while the time runs. The progress then starts again.
- A failed challenge stays failed. The player needs a new statue.
- When the statue gets a new owner, it starts again.

## Common questions

**A player clicks the link and nothing happens.** Check that the campaign is live, and that you typed `:update campaigns`. Compare the capital letters in the link with the tables.

**The hunt has no name in the messages.** Add `treasure_hunt.<code>.name` to `ExternalTexts.json` and pack the hotel files again.

**Can I use a hunt again next year?** Make a new hunt with a new code. Then everybody starts at zero.

**A player cannot pick an achievement.** The player already has the highest level, or already has an open challenge for the same achievement.
