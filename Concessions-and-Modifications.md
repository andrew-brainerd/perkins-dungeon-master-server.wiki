<!-- markdownlint-disable MD024 -->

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

## Rolling for Abilities

### Problem

When working with a physical character sheet, the steps to roll abilities are:

1. Roll 4d6
2. Throw out the lowest roll
3. Note the total
4. Repeat 1-3 for 6 total ability scores
5. Assign scores to abilities as the player sees fit

Step 5 is somewhat problematic from a UI perspective, so we must tweak the rules slightly to improve player experience.

### Solution

Instead of asking the player to assign the exact totals to individual skills, the totals are initially assign in order. Then, the player may increment or decrement allocation to fit their character. Specific skill values will be restricted to the range of the minimum and maximum value from the roll, the total number of skill points allocated is limited to the initial total, and all skill points must be assigned before proceeding.

For example, an initial roll may look something like:

```none
Strength:     10
Dexterity:    16
Constitution: 13
Intelligence: 10
Wisdom:       10
Charisma:     15
```

If the player wishes to up their `Wisdom`, they will have to take points away from a skill that is above their minimum roll of `10`, and the cannot increment `Wisdom` higher than their maximum roll of `16`. A valid reallocation would be:

```none
Strength:     10
Dexterity:    13
Constitution: 10
Intelligence: 10
Wisdom:       16
Charisma:     15
```

An invalid reallocation would be:

```none
Strength:     7
Dexterity:    16
Constitution: 13
Intelligence: 10
Wisdom:       13
Charisma:     15
```

This is invalid because, even thought the roll total is preserved, `strength` is below the minimum roll.
