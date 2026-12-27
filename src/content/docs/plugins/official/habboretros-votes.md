---
title: "HabboRetros votes"
description: "Players vote for the hotel on HabboRetros from inside the hotel and get a reward for each vote."
sidebar:
  order: 4.6
---

Players vote for your hotel on [HabboRetros](https://habboretros.com) from inside the hotel. The hotel checks each vote with HabboRetros before it pays a reward.

![The vote window in the standard look of Volt](https://raw.githubusercontent.com/plus-emulator/official-plugins/main/habboretros/screenshots/air.png)

- Rewards can be any currency, furni, a badge or an effect, with extra rewards for a streak of votes.
- The vote window opens once a day, at every login or never. A toolbar icon shows while the player can vote.
- A player who closes the vote page too early gets the reward at the next login within 24 hours.

## What you need

- PlusEMU v1.10.0 or later.
- Volt v1.5.0 or later.
- Server part 1.1.0 and client part 1.1.0. See [Install a plugin](/plugins/official/#install-a-plugin).
- A HabboRetros account with your hotel on it.

## Set it up

1. Give your rank the permission key `habboretros.setup`:

   ```sql
   INSERT INTO role_permissions (role_id, permission_key) VALUES (9, 'habboretros.setup');
   ```

   Here `9` is the id of the rank in the table `roles`. Then type `:update permissions` in the hotel chat.

2. Type `:habboretros setup` in the hotel chat.
3. Fill in the server slug, the API key and the signing secret from the API page of your server on HabboRetros. Press "Test connection".
4. Copy the **Return URL** from the window to the HabboRetros API page.
5. Set the rewards and press "Save".
6. Send a test vote from HabboRetros while the setup window is open. You get the normal rewards, and your streak does not change.

Do not use the HabboRetros vote check of Atom CMS together with this plugin. A vote on the website uses up the vote of the day, and the player gets no reward. [The guide](https://github.com/plus-emulator/official-plugins/blob/main/habboretros/README.md#do-not-use-it-with-the-habboretros-check-of-atom-cms) shows what to change in Atom CMS.

## Show your online count

HabboRetros can show how many players are online. The setup window shows the link it needs, such as `https://example.com/api/online-count`. Atom CMS already has this link. For another website, see [Online count](/getting-started/configuration/#online-count).

## More

- [Server part](https://github.com/plus-emulator/official-plugins/blob/main/habboretros/server/README.md): install, commands, settings, update and remove.
- [Client part](https://github.com/plus-emulator/official-plugins/blob/main/habboretros/client/README.md): install, languages and themes.
