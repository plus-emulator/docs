---
title: Small extras
description: More respects for Duckets, plant harvest, breeding nests, mystery trophies, stickie poles, teleport pairs, hot looks, badge links and group blocking.
sidebar:
  order: 8.5
---

These are small features that make daily life in your hotel nicer. Like Habbo, players can breed puppies in a nest, leave a note on a pole, or copy a popular look.

![Two dogs in a breeding nest, with the possible colours of the puppy](../../../assets/features/small-extras-breeding.png)

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables and settings.
- Volt v2. It shows everything on this page. Volt v1 does not have the windows for teleport pairs, stickie poles and group blocking.

| Extra | On a new hotel |
| --- | --- |
| [More respects](#more-respects) | On |
| [Plant harvest and compost](#plant-harvest-and-compost) | On |
| [Breeding nests](#breeding-nests) | On, for sale |
| [Mystery trophy](#mystery-trophy) | On, but not for sale yet |
| [Stickie pole](#stickie-pole) | On, for sale |
| [Teleport pairs](#teleport-pairs) | On |
| [Hot looks](#hot-looks) | On |
| [Badge link](#badge-link) | You add the badge |
| [Group blocking](#group-blocking) | Off |
| [Take back all Marketplace offers](#take-back-all-marketplace-offers) | On |

## Settings

These are rows in `server_settings`. Load a change with `:update settings` in a room. It needs `command.update` and `command.update_configuration`.

| Key | Default | What it does |
| --- | --- | --- |
| `respect.replenish.enabled` | `1` | `0` turns off buying more respects. |
| `respect.replenish.cost` | `20` | The price in Duckets. Keep it the same as in the [client](#more-respects). |
| `monsterplants.harvest.enabled` | `1` | `0` turns off the harvest of plants. |
| `monsterplants.compost.enabled` | `1` | `0` turns off the compost of dead plants. |
| `pets.breeding.chances` | `1,3,4` | The chance in percent for an epic, a rare and an uncommon baby. All others are common. |
| `pets.breeding.level_chances` | `5,10,15` | What is added to these chances when both parents have the highest level. |
| `pets.respect.min_account_days` | `0` | How old an account must be, in days, to scratch a pet. |
| `avatar.hot_looks.days` | `30` | Hot looks counts players who were online in the last days. |
| `group.blocking.enabled` | `0` | `1` lets group managers block players. |
| `room.category.enforce` | `1` | Asks the owner for a category when the room has none. `0` turns the question off. |

This turns off buying more respects:

```sql
UPDATE server_settings SET `value` = '0' WHERE `key` = 'respect.replenish.enabled';
```

Use `'1'` to turn it on again. The other settings work in the same way.

## More respects

A player who gave all respects of the day can buy new ones. This works once a day. The player then has the full number for a day again.

To change the price, change it in two places. First in the database:

```sql
UPDATE server_settings SET `value` = '50' WHERE `key` = 'respect.replenish.cost';
```

Type `:update settings`. Then set the same price in `hotel-settings.json` of Volt v2:

```json
"respectRefillPrice": 50
```

Without this, Volt asks for 20 Duckets while PlusEMU takes 50.

## Plant harvest and compost

- **Harvest.** The owner of a grown monster plant can turn it into a seed of the same rarity. This only works when the plant has not bred.
- **Compost.** The owner of the room can turn a dead plant into a heap of compost. The heap goes to the owner of the plant.

Both are buttons in the menu of the plant.

## Breeding nests

Two pets of the same kind go into a nest. The owner of the nest then gives the baby a name. The nest disappears, and the parents stay as they are.

The nests for dogs, cats, pigs, terriers and bears are for sale on the catalogue page **Breeding Boxes**, for 15 credits.

This gives better chances: 2% epic, 6% rare and 12% uncommon.

```sql
UPDATE server_settings SET `value` = '2,6,12' WHERE `key` = 'pets.breeding.chances';
```

## Mystery trophy

A player opens this box, writes a text, and gets a random trophy with that text.

On a new hotel, only staff can find the box. This makes a catalogue page **Mystery trophy** under **Furni**, and sells the box for 10 credits:

```sql
INSERT INTO catalog_pages (parent_id, caption, icon, position)
SELECT id, 'Mystery trophy', 195, 1 FROM catalog_pages WHERE link = 'furni' AND catalog_mode = 'NORMAL';
SET @page = LAST_INSERT_ID();

INSERT INTO catalog_offers (localization_key, cost_credits) VALUES ('mystery_trophy', 10);
SET @offer = LAST_INSERT_ID();

INSERT INTO catalog_offer_products (offer_id, position, product_type, furniture_id, amount)
SELECT @offer, 0, 'furni', id, 1 FROM furniture WHERE item_name = 'gift_mysterytrophy';

INSERT INTO catalog_page_offers (page_id, offer_id, position) VALUES (@page, @offer, 0);
```

Type `:update catalog`. It needs `command.update` and `command.update_catalog`.

The possible trophies are in `mystery_trophy_prizes`. PlusEMU reads this table each time, so you do not need a reload.

| Column | Default | What it does |
| --- | --- | --- |
| `item_name` | | A floor furni, from `furniture.item_name`. |
| `weight` | `1` | The chance. A weight of 3 comes three times as often as a weight of 1. |

A new hotel has 3 football trophies. This adds a duck trophy and a globe trophy:

```sql
INSERT INTO mystery_trophy_prizes (item_name, weight)
VALUES ('prizetrophy2*1', 1), ('prizetrophy3*1', 1);
```

The window says "1:3 odds". If you change the number of trophies, also change the text `mysterytrophy.header.description` in `ExternalTexts.json`.

## Stickie pole

Put a stickie pole in a room, and every visitor can leave a note on the wall. Visitors do not need rights. They write the note first, and use a sticky note from their own inventory.

The pole is for sale on the catalogue page **Accessories**, for 50 Duckets. There is no setting. Take the pole out of the room to stop new notes.

## Teleport pairs

A player can make a new pair from two teleports. This helps when one of the old pair is lost.

1. Put both teleports in the same room. They must both be yours.
2. Click one of them, and choose **Relink**.
3. Choose the other teleport, and press **Relink**.

## Hot looks

In the window **Change Your Looks**, the tab with the star shows up to 20 looks that many players wear now. A click puts one on. Nobody sees whose look it is. PlusEMU makes the list again every 10 minutes.

![The tab Hot Looks in the window Change Your Looks](../../../assets/features/small-extras-hot-looks.png)

## Badge link

A button in the hotel news can give a badge. Each player gets it once.

1. Add the badge, if it is new. Put its picture with the badge images in your hotel files.

   ```sql
   INSERT IGNORE INTO badge_definitions (code, required_right) VALUES ('ACME_SUMMER', '');
   ```

2. Add the link. This one works for 7 days:

   ```sql
   INSERT INTO badge_requests (request_code, badge_code, starts_at, ends_at)
   VALUES ('summer', 'ACME_SUMMER', UTC_TIMESTAMP(), UTC_TIMESTAMP() + INTERVAL 7 DAY);
   ```

3. Add the news with the button:

   ```sql
   INSERT INTO server_landing (title, `text`, button_text, button_link)
   VALUES ('Summer is here!', 'Take your summer badge.', 'Get the badge', 'badge/request/summer');
   ```

4. Type `:update badge_definitions` and `:update promotions`. They need `command.update`, `command.update_badge_definitions` and `command.update_promotions`.

| Column of `badge_requests` | Default | What it does |
| --- | --- | --- |
| `request_code` | | The last part of the link, at most 50 characters. |
| `badge_code` | | The badge. It must be in `badge_definitions`. |
| `enabled` | `1` | `0` turns the link off. |
| `starts_at`, `ends_at` | `NULL` | The dates, in UTC. `NULL` means no limit. |

A change in `badge_requests` works at once. This stops the badge:

```sql
UPDATE badge_requests SET enabled = 0 WHERE request_code = 'summer';
```

## Group blocking

Managers of a group can block a player. The player then leaves the group and cannot join again, ask to join, or get an invitation. A manager can unblock the player later.

1. Turn it on in the database, and type `:update settings`:

   ```sql
   UPDATE server_settings SET `value` = '1' WHERE `key` = 'group.blocking.enabled';
   ```

2. Turn on the button in `hotel-settings.json` of Volt v2, and load the client again:

   ```json
   "hasGroupBlocking": true
   ```

To turn it off, use `'0'` and `false`. Players who were blocked can then join again. PlusEMU keeps the list for when you turn it on again.

## Take back all Marketplace offers

On the page with the own offers in the [Marketplace](/features/economy/), the button **Recall all** takes back every offer that is not sold. The furni go back to the inventory. There is no setting.

## Common questions

**A player cannot buy more respects.** The player must first give all respects of the day, and needs enough Duckets. It works once a day.

**The Harvest button is not there.** The plant is not grown yet, or it has already bred.

**The badge button is grey.** The player has the badge already, or the link is off. Check the dates in `badge_requests`. They are in UTC.

**There is no Block button in the group.** Turn on both settings: `group.blocking.enabled` in the database and `hasGroupBlocking` in `hotel-settings.json`.
