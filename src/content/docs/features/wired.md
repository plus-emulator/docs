---
title: Wired
description: Build room interactions with triggers, conditions, effects, selectors, variables, and the Wired Web API.
sidebar:
  order: 3
---

Wired connects furniture and room events without changing the emulator's code. Builders use it for games, puzzles, movement, messages, and score systems.

## How a stack works

A basic Wired stack groups boxes on the same floor tile.

| Box | Purpose |
| --- | --- |
| Trigger | Starts the stack when an event happens, such as a user entering or speaking |
| Condition | Checks whether the stack can run |
| Effect | Changes the room, furniture, or selected users |
| Selector | Chooses the furniture or users that other boxes act on |
| Add-on | Changes how the stack chooses, limits, or runs its effects |

A greeting stack can combine a room-entry trigger with a message effect. Conditions can restrict who receives the message. Configure each box in the client before checking the result in the room.

Effects can have delays. Moving, editing, or removing a box can cancel its unfinished work. Ordinary effects attached to a user also stop when that user's room visit ends.

## Variables, links, and scores

Variables store values that room logic can read and change. PlusEMU includes variable triggers, conditions, effects, and variable-driven visual effects.

Wired Label, Wired Link, and Room Linker support more complex room setups. Leaderboard boxes support score displays. Wired chests and contracts support controlled exchanges of items.

### Cinematic Wired

Cinematic boxes take over the camera of a user, as in a film. They are on the catalogue page **Cinematic Wired** (PlusEMU v1.15.0 and Volt v1.11.0 or later).

- Effects: Control User Camera, Stop Camera Control, Move Camera to Location, Camera Follows Object, Zoom Camera, Camera Shake, Camera FX, Darkness & Spotlight, Cinematic Speech and Close Cinematic Speech.
- Conditions: Camera is Controlled and Camera Is Not Controlled.
- Trigger: User Skips Camera Control. A user can always click **Skip** to get the camera back.

The same update adds the effects **Play Trax Sound** and **User walks to Furni**.

### User effects, speech and moving furni

PlusEMU v1.22.0 and Volt v1.15.0 add the last Wired 2.0 boxes:

| Box | What it does |
| --- | --- |
| Give User Effect | Gives users an avatar effect. |
| User Has Effect, User Does Not Have Effect | Conditions that check the effect of a user. |
| Move Furni Towards | Moves furni towards a target. |
| Set Speech Visibility | Sets who can read what users say. |

### What a box needs

Available boxes depend on the emulator version, catalogue, and client assets. A box needs a matching furniture definition and editor, as well as server support.

Players can buy the Wired boxes that Habbo sells. Boxes that Habbo does not sell are on the staff-only **Wired (staff)** catalogue page. This page needs the `catalog.pages.administrator` permission, and catalogue search does not show its items. Database migrations create the page and move the boxes when you update.

## Open the Wired menu

Type one of these commands in the room chat:

| Command | Opens |
| --- | --- |
| `:wf` or `:wired` | The Wired menu on its current tab |
| `:var` or `:variables` | The variables tab |
| `:inspect` or `:inspection` | The inspection tab |

The monitor, variables, and inspection tabs show the data that the emulator sends. If you cannot read Wired in the room, the client shows an alert instead.

## Hide Wired furniture

The room owner, or staff who can manage any room, can type:

```text
:hidewired
```

The command toggles Wired furniture visibility and saves the choice for the room. Run it again to show the boxes for editing.

## Web API

The Variables Web API add-on generates read and write keys for a room. External tools send those keys in the `X-Wired-Read-Key` and `X-Wired-Write-Key` headers.

The API is served by the emulator's `WebServer`, normally on `127.0.0.1:8080`. On an nginx installation, add this route to the hotel's server block:

```nginx
location /api/public/ {
	proxy_pass http://127.0.0.1:8080;
}
```

Check nginx configuration before reloading it. The installer's existing furniture-data route does not expose the Wired API by itself. On a Windows installation, IIS (Internet Information Services) needs a matching rewrite rule from `api/public/` to `http://127.0.0.1:8080/api/public/`.

For example, list the variables in room `123` with its read key:

```bash
curl 'https://your-domain/api/public/rooms/123/variables' \
	-H 'X-Wired-Read-Key: replace-with-room-read-key'
```

The API also has routes under `/api/public/rooms/{roomId}/variables_profile/` for variable profiles. Use a read key for read-only integrations. Keep write keys out of public pages and client bundles.

For complete route and request definitions, see [WiredWebApiEndpoints.cs](https://github.com/plus-emulator/PlusEMU/blob/master/Communication/Http/WiredWebApiEndpoints.cs).

## Limits and room settings

### Execution cost

Every room has a Wired execution cost cap. When the Wired of a room costs more, the room counts as heavy. The cap follows the account level of the room owner:

```text
cap = 312.5 x (account level + 2)
```

The account level is `users.account_level`. New accounts start at level 8, which gives a cap of 3125. A level below 1 counts as 1.

The cap also sets the most permanent variables in the room: furni variables = cap / 200, user variables = cap / 50, global variables = cap x 3 / 200, rounded down. With a cap of 3125, that is 15, 62 and 46.

The Wired monitor also shows a cap of 4000 floor furni and 4000 wall furni.

### Hotel-wide limits

These `server_settings` keys are optional. PlusEMU uses the default when a key is missing. Reload them with `:update settings`.

| Key | Default | What it does |
| --- | --- | --- |
| `wired.max_depth` | `20` | How deep one Wired stack can trigger another. |
| `wired.max_executions_per_pass` | `10000` | Wired executions in one pass. |
| `wired.max_pending_stacks` | `10000` | Stacks that can wait to run. |
| `wired.execution_cost_cap` | not set | One execution cost cap for every room. It replaces the cap from the account level. |

### Who can inspect and change Wired

Each room has a row in `room_wired_settings` with `inspect_mask`, `modify_mask` and `timezone`. Room owners set them in the Wired menu. The masks add up these values:

| Value | Who |
| --- | --- |
| `1` | Everyone (inspect only) |
| `2` | Users with rights |
| `4` | Group members |
| `8` | Group admins |

A room without a row lets only the owner, staff and group admins inspect and change Wired (mask `8`). Everyone who can change Wired can also inspect it. `timezone` is a time zone ID, at most 64 characters, used by time conditions. When it is empty, the Wired menu shows the server's time zone.

The time zones that players can choose come from `wired.timezones` in `ui-config.json`, separated by commas. The server checks that each one is a valid time zone ID.

### Volt settings

| `ui-config.json` key | Default | What it does |
| --- | --- | --- |
| `wired.timezones` | `""` | The time zones in the Wired settings, separated by commas. Empty offers every time zone the browser knows. |
| `wired.selfdonation.enabled` | `false` | Shows the self-donation option in the Wired tools. The player also needs the permission `catalog.self_donation`, which only roles with security level 7 get at first. |
| `wired.selfdonation.max.amount` | `500` | The highest self-donation amount. |
| `wired.action.kick.from.room.max.length` | `100` | The longest kick message. |
| `wired.action.mute.user.max.length` | `100` | The longest mute message. |
| `wired.webapi.url` | the host and port of `socket.url` | The address of the [Web API](#web-api) that the Wired tools show. |

## When a stack does nothing

Check the trigger and conditions first. Confirm that selected users or furniture still exist in the room and that the relevant boxes share the intended tile.

If the box does not appear in the catalogue or has no usable editor, check the matching client assets and furniture definitions. Restarting a room cannot add missing catalogue content.
