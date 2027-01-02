---
title: Renting and limited sales
description: Let players rent a space in a room, rent furniture with an option to buy it, and sell limited furniture with a countdown and a fair raffle.
sidebar:
  order: 5.25
---

Players can rent a piece of a room and decorate it, rent furni for a week before they buy it, and take part in a raffle for limited furni. Like Habbo, this gives them new ways to spend credits, and everybody has the same chance at a rare.

![The For Rent window on a rentable space in a room](../../../assets/features/renting-rent-a-space.png)

## What you need

- PlusEMU 1.26.0 or newer. The database update adds all tables and settings.
- Volt v2. Volt v1 does not have the window for rentable spaces or the countdown for limited furni.

| Feature | On a new hotel |
| --- | --- |
| [Rentable spaces](#rentable-spaces) | Every space is off. You turn on the ones you want. |
| [Furniture for rent](#furniture-for-rent) | Nothing is for rent. You add the offers. |
| [Limited furniture with a raffle](#limited-furniture-with-a-raffle) | The raffle is on for every limited offer. You add the offers. |

## Rentable spaces

A rentable space is a furni that marks a part of a room, such as a market stall. A player pays for a period and can then build inside that space, without rights in the room. When the rent ends, all furni go back to the inventory of the renter. This also works when the renter is offline.

### Turn it on

1. Turn on the spaces of 3x4, 5x5, 6x6 and 7x7 tiles:

   ```sql
   UPDATE rentable_space_terms SET enabled = 1;
   ```

   Or turn on only one of them:

   ```sql
   UPDATE rentable_space_terms
   JOIN furniture ON furniture.id = rentable_space_terms.furniture_id
   SET rentable_space_terms.enabled = 1
   WHERE furniture.item_name = 'hblooza_spacerent5x5';
   ```

2. You do not need to load this table. PlusEMU reads it each time a player opens a space.
3. Open the catalogue page **Habbopalooza**. Only players with the permission `catalog.pages.administrator` see it. The spaces cost nothing there. Place one in a room.
4. Double-click the space with another player. The window shows the price and the **Rent** button.

To stop all new rents, run this and type `:update settings` in a room. Rents that already run go on until their end.

```sql
UPDATE server_settings SET `value` = '0' WHERE `key` = 'rentable_spaces.enabled';
```

### Prices

Each row in `rentable_space_terms` is the price of one furni:

| Column | Default | What it does |
| --- | --- | --- |
| `furniture_id` | | The space furni, from `furniture.id`. |
| `item_id` | `0` | `0` is the price for every space of this furni. The ID of one placed item gives that item its own price. |
| `cost` | `0` | The price for one period. |
| `points_type` | `NULL` | `NULL` is credits, `0` is Duckets, `5` is diamonds. |
| `period_seconds` | | How long a rent lasts. `86400` is one day. |
| `club_level` | `0` | `1` or `2` lets only Habbo Club members rent it. |
| `enabled` | `1` | `0` stops new rents. |

A new hotel has these rows, all for one day:

| Furni | Price |
| --- | --- |
| `hblooza_spacerent3x4` | 10 credits |
| `hblooza_spacerent5x5` | 15 credits |
| `hblooza_spacerent6x6` | 20 credits |
| `hblooza_spacerent7x7` | 25 credits |

### Example: one week for 50 Duckets

This changes the 7x7 space:

```sql
UPDATE rentable_space_terms
SET cost = 50, points_type = 0, period_seconds = 604800, enabled = 1
WHERE item_id = 0
  AND furniture_id = (SELECT id FROM furniture WHERE item_name = 'hblooza_spacerent7x7');
```

### Example: another furni as a space

The furni `spacerent_room` is a space too, but it has no price. Without a price nobody can rent it. This adds one:

```sql
INSERT INTO rentable_space_terms (furniture_id, cost, points_type, period_seconds, club_level)
SELECT id, 30, NULL, 86400, 0 FROM furniture WHERE item_name = 'spacerent_room';
```

### The rules for players

- A player can rent one space at a time in the whole hotel.
- The renter can build only inside the space.
- Normal furni, beds, gates, dice, vending machines, trophies and similar floor furni are allowed. Wall items, Wired, music players, teleports and rollers are not.
- The renter can rent again after the rent has ended.
- The renter, the owner of the space and staff with `moderation.tool` can cancel a rent. The renter gets no money back.
- The price does not go to the room owner.

## Furniture for rent

A player pays a small price and can use the furni for a fixed time. The time starts when the player places it for the first time. When the time ends, the furni disappears. Before that, the player can choose **Extend**, or **Buy-out** to keep it.

### Turn it on

1. Make a catalogue offer for the rent price, and add it to `catalog_offer_rentals`. The [example](#example-rent-a-sofa) below does both.
2. Type `:update catalog`. It needs `command.update` and `command.update_catalog`.
3. Players must load the client again. Then the buttons **Extend** and **Buy-out** work.

To stop it, turn off the offer and type `:update catalog` again. Players keep what they rent until the time ends.

| Column of `catalog_offer_rentals` | What it does |
| --- | --- |
| `offer_id` | The `catalog_offers.id` of the rent offer. |
| `period_seconds` | How long one rent lasts. Use `604800`, which is 7 days. The question for an extension always says "7 more days". |

### Example: rent a sofa

This makes a catalogue page **Rentals** under **Furni**, and puts a sofa on it for 1 credit a week. The same sofa is for sale for 4 credits on other pages of a new hotel, so players can also buy it out.

```sql
INSERT INTO catalog_pages (parent_id, caption, icon, position)
SELECT id, 'Rentals', 195, 1 FROM catalog_pages WHERE link = 'furni' AND catalog_mode = 'NORMAL';
SET @page = LAST_INSERT_ID();

INSERT INTO catalog_offers (localization_key, cost_credits) VALUES ('sofa_polyfon_rent', 1);
SET @offer = LAST_INSERT_ID();

INSERT INTO catalog_offer_products (offer_id, position, product_type, furniture_id, amount)
SELECT @offer, 0, 'furni', id, 1 FROM furniture WHERE item_name = 'sofa_polyfon' AND has_furnidata = 1;

INSERT INTO catalog_page_offers (page_id, offer_id, position) VALUES (@page, @offer, 0);
INSERT INTO catalog_offer_rentals (offer_id, period_seconds) VALUES (@offer, 604800);
```

### What can be rented

- The offer sells exactly one furni, and it is not limited.
- Use simple furni: normal furni, beds, gates, vending machines, dice, rollers, tents, scoreboards and similar. Wired, teleports, music players and discs cannot be rented.
- **Extend** costs the price of the rent offer.
- **Buy-out** costs the price of the normal offer for the same furni. That offer must sell one piece, on a page that every player can open. Without such an offer, there is no **Buy-out** button.

PlusEMU skips a wrong rent offer and writes `Skipped catalog offer` in the log.

## Limited furniture with a raffle

Set a date for a limited furni, and the hotel view counts down to it. During the first minute of the sale, every buyer is in a raffle. After that minute PlusEMU draws the winners. So a fast mouse or a fast connection does not decide who gets the rare.

![The countdown to the next limited furni on the hotel view](../../../assets/features/limited-sales-countdown.png)

### How a sale goes

1. Before the date, the hotel view shows the countdown. The furni is not in the catalogue yet.
2. At the date, the furni comes into the catalogue for everybody.
3. During the raffle, each player can enter once. The player pays at once.
4. PlusEMU draws the winners. They get the furni with its number. The others get their money back, also when they are offline.
5. Is there stock left? Then the next buyers get it at once.

### Plan a limited sale

Replace the date with your own. Dates are in UTC.

```sql
INSERT INTO catalog_pages (parent_id, caption, icon, position)
SELECT id, 'Limited sale', 195, 1 FROM catalog_pages WHERE link = 'furni' AND catalog_mode = 'NORMAL';
SET @page = LAST_INSERT_ID();

INSERT INTO catalog_offers (localization_key, cost_credits) VALUES ('throne_limited', 100);
SET @offer = LAST_INSERT_ID();

INSERT INTO catalog_offer_products (offer_id, position, product_type, furniture_id, amount)
SELECT @offer, 0, 'furni', id, 1 FROM furniture WHERE item_name = 'throne' AND has_furnidata = 1;

INSERT INTO catalog_page_offers (page_id, offer_id, position) VALUES (@page, @offer, 0);
INSERT INTO catalog_offer_limited (offer_id, stack, released_at)
VALUES (@offer, 10, '2027-06-01 18:00:00');
```

Then type `:update catalog`. The countdown comes by itself. You do not need a setting in the client.

| Column of `catalog_offer_limited` | Default | What it does |
| --- | --- | --- |
| `offer_id` | | The `catalog_offers.id`. |
| `stack` | | How many exist. |
| `sold` | `0` | How many are sold. PlusEMU counts this. |
| `released_at` | `NULL` | When the sale opens, in UTC. `NULL` sells at once, without a raffle. |
| `raffle_seconds` | `NULL` | How long the raffle takes for this offer. `NULL` uses the setting below. `0` means no raffle: the first buyers win. At most `86400`. |
| `drawn_at` | `NULL` | When PlusEMU drew the winners. PlusEMU fills this. |

### Settings

These are rows in `server_settings`. Load a change with `:update settings`. It needs `command.update` and `command.update_configuration`.

| Key | Default | What it does |
| --- | --- | --- |
| `rentable_spaces.enabled` | `1` | `0` stops new rents of spaces. |
| `catalog.limited.raffle_seconds` | `60` | How long a raffle takes. `0` turns raffles off. At most `86400`. |
| `catalog.limited.announced_hours` | `24` | How many hours after the start the hotel view still shows the limited furni, while there is stock. |

This gives every raffle two minutes:

```sql
UPDATE server_settings SET `value` = '120' WHERE `key` = 'catalog.limited.raffle_seconds';
```

## Common questions

**The space says that it cannot be rented.** Its row in `rentable_space_terms` has `enabled = 0`, or the furni has no row. Also check that `rentable_spaces.enabled` is `1`.

**My rent offer is not in the catalogue.** Look for `Skipped catalog offer` in the log. The offer must sell one simple furni, and must not be limited.

**There is no Buy-out button.** The same furni needs a normal offer for one piece, on a page that every player can open. After `:update catalog`, load the client again.

**The raffle did not happen.** A raffle needs a date in `released_at`, and `raffle_seconds` must not be `0`. Group furni, teleports and room dimmers are always sold without a raffle.

**Can I sell the same limited offer again?** Make a new offer. It gets its own stock and its own date. See also [limited edition stock](/features/catalogue-offers/#limited-edition-stock).
