<!-- markdownlint-disable MD024 -->
<!-- Title comes from the page name when rendered -->
<!-- markdownlint-disable MD041 -->

Implementing a tabletop roleplaying game in code, even with AI, is inherently limited by the practical limits of programming. This document describes tweaks, workarounds, and deviations from the SRD necessary to implement the game.

## Party Movement and Story Progression

### Problem

A human dungeon master relies on a mix of subtle queues and direct queries to figure out when the party is ready to do things like rest in a town, travel to new areas, or exit a dungeon. There are also decisions to be made such as travel pace and lifestyle. A computerised DM, even with conversational AI, needs to be told these things are happening.

### Possible Solutions

1. A "Party Leader" could be the sole person responsible for initiating these actions.
2. Allow any player to initiate one of these actions, but require the rest of the party to acknowledge that they are ready to move on.
3. Allow for total player independence. (_This would require some careful planning for conversation logs and system messages._)

## Tabletop Freedom

### Problem

Tabletop roleplay with a human DM allows for massive freedom. Even with AI, it is impossible for the types of game systems to exist to accommodate every reasonable action or effect.

### Solution

We (and players) will need to accept these limitations in a general context. Some spells such as Prestidigitation will need to either be omitted or will need alternative, fixed actions inspired by the original.

## Inspiration and Metagaming

### Problem

The DM is responsible for taking actions to maintain the roleplaying atmosphere relative to their and the party's preferences. "Inspiration" may be awarded at the DM's discretion as a reward, and the DM is also responsible for policing metagaming or actions that would be considered to be outside of a PC's aliment or background.

### Possible Solution

A system may be put in place for players to nominate another player for `Inspiration`, approved by party vote or the party leader. A similar system could be put in place to warn players about metagaming or other actions of poor roleplaying.
