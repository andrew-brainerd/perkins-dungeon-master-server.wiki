<!-- Title comes from the page name when rendered -->
<!-- markdownlint-disable MD041 -->

This is a rough overview of how data is organized within the MongoDB collections. It is a cursory look at how collections relate to one another and omits many fields. A `...` row signifies that more data may exist in a collection, but is not relevant to this overview.

`players` - Humans registered in the system
| key      | description               |
|----------|---------------------------|
| _id      | MongoDB-Generated ID      |
| name     | player username           |
| ...      | ... (including auth data) |

`characters` - Player Characters (potentially more than one per `player`)
| key        | description                                        |
|------------|----------------------------------------------------|
| _id        | MongoDB-Generated ID                               |
| name       | character name                                     |
| playerId   | ID of the `player` to which the character belongs  |
| gameId     | ID of the `game` character is currently in         |
| ...        | ... (including character sheet data and inventory) |
| ...        | ... (including fine location within a dungeon)     |

`perkinsGames` - Game instances, created and joined by characters
| key        | description                         |
|------------|-------------------------------------|
| _id        | MongoDB-Generated ID                |
| createdBy  | ID of player who created the `game` |
