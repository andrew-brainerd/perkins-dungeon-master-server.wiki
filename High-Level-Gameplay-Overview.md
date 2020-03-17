<!-- markdownlint-disable MD033 -->
<!-- Title comes from the page name when rendered -->
<!-- markdownlint-disable MD041 -->

This is a 10,000' view of the player experience. Fine details on how systems work will be included in focused pages.

## The Game Client

Gameplay in Perkins is a text-based roleplaying experience. Some elements, such as combat grids and character sheets, have limited graphical representations to prevent the need for the player to keep track of an excessive amount of information mentally or by impractical textual description. "Text-based" in this context means two things:

1. Story narration, NPC interaction, setting description, and many other things are communicated via human-readable text (as opposed to video-game-like graphics and audio)
2. "ASCII" style art for the limited graphical items (as if the game client was a terminal program)

Steadfast and restrictive adherence to point `2` is not required. Deviations from what could truly be done in a generic terminal are allowed for sake of aesthetics or usability. For example, colors and fonts that are easier on the eyes than harsh hues and monospace text are allowed. "ASCII" above is in quotations as the full Unicode character set should also be allowed. For now, we'll "know it when we see it" if something breaks this guideline.

Most gameplay actions are done via command-line input in a view similar to a chat client. Communicative text lives in a scrolling window above the input box, and the player types out their actions as chat messages. If an outgoing message is not recognised as a discrete command, the message is assumed to be dialog and will be shown in the message log as such. Limited semi-graphical elements "pop" into and out of existence in fixed panes that do not scroll with the message log, but may cause it to be resized or repositioned.

## Commands

Since an eventual goal of Perkins is to explore conversational AI, communication of player actions to the API from the game client shall be sent in the form of textual commands (as opposed to endpoints dedicated to specific actions) regardless of how the command was issues. For example, imagine a hypothetical action such as combat movement in a grid. One potential representation of the combat arena is a visual grid, and the player is allowed to complete their movement phase either by issuing a command or by clicking in the grid. A grid click would still be communicated to the server as, `move 10 feet northwest`<sup>1</sup>. This allows for a good deal of independence in development of the core gameplay logic from the game client. It also has a security side-benefit in that most (if not all) action validation will inherently exist server-side, reducing the potential for client hacks to circumvent gameplay rules.

Syntax for all discrete commands can take multiple forms for the sake of immersion and improving the "conversational" feel. Let's label them as `orthodox` and `nebulous`. `Orthodox` commands are the stable, code-like syntax that will always<sup>2</sup> parse to the desired action. Interaction with graphical elements will always issue commands in this format. `Nebulous` command format is loose, conversational, and less likely to remain stable across server updates. In the short term, this means that command interpretation is done to the best of our ability in imperative text processing. In the long term, this is one area where the conversational AI will take over.

## Gameplay

The actual game is [[based on SRD 5.1|Content-Sources]] as if the players are together in a tabletop session, with a number of [[changes and concessions|Concessions-and-Modifications]] taken to account for the shift to a computer-driven experience. The game world exists as a directed graph, where each node is an `area`. The entire party shall always be in the same `area`<sup>3</sup>, though individuals may have different specific positions within each `area`. The high-level types of `area` are:

1. `settlement`<sup>4</sup>- Town, city, encampment, building, etc. This is an area wherein players may rest, trade, interact with NPCs, and make use of any other facilities defined within that `area`. This is the primary non-combat zone where storytelling roleplay takes place.
2. `dungeon`- Large grid-based area where players have fixed turns and combat takes place
3. `encounter`- Similar to a dungeon, but smaller and meant for combat segments that pop up during travel or in story-oriented areas. They do not exist geographically within the directed graph, but are temporary areas understood by players to exist either in the travel segment between `area`s or within a `settlement`. Players are moved automatically as soon as the combat encounter is resolved.

### Non-Combat Areas

Out of combat, players may speak at any time they wish. If the party is speaking with an NPC, then the NPC can hear any player's messages. Conversation trees exist "behind the scenes," and progression through them is based on player dialog. This happens in the same system as the commands described above. For example, a player may issue a direct command, such as `ask Steve about goblins`<sup>5</sup>, or a more roleplay-oriented message such as, `Steve, what's up with these goblins?`. As with all commands, the former syntax should be guaranteed, while support for the latter may shift with development and will eventually be improved by conversational AI. Movement between areas in this mode happens when the party is ready.

### Combat Areas

Combat is turn based and, per the SRD, the order is determined by rolling for initiative. Players are allowed to send conversational messages within this mode at any point, but combat actions must be sent during their turn.<sup>6</sup>

### Travel

Travel between nodes works according to the SRD's travel rules, where the party elects a certain pace, with the time/stat (de)buffs that accompany it. Encounters may happen during these segments, though the particular strategy for entering them is TBD.

<sup>1</sup>_Example only; may not be the actual command syntax._

<sup>2</sup>_Barring documented developmental API changes._

<sup>3</sup>_Some tabletop campaigns find ways to split the party up. The current thought is that this would be hard to do in a text-based system, as focus would need to shift between sub-groups and metagaming would be very hard to stop._

<sup>4</sup>_We really need a better name for this one._

<sup>5</sup>_Again, this may not be the actual syntax._

<sup>6</sup>_We'll need to do some more research and thinking on combat. It might make sense to limit message delivery to players that are within earshot if the area is large enough for has walls. Some form of turn time limit may also be in order._
