When recording, clips are stored in an SQLite database under `.minecraft/autocut/recordings`. Though a noSQL database may have been more fit due to the differences in the metadata saved, SQLite allows a serverless solution. Also I wanted to learn SQL.
## Format
Every clip has:
- An `id`: A unique numerical id
- A `start_timestamp`: A `long` in UNIX time for the start of the clip
- A `timestamp`: A `long` in UNIX time for the actual event the clip is based on
- An `end_timestamp`: A `long` in UNIX time for the end of the clip
- A `type`: An `Identifier` (in the form `namespace:type`) defining the type of clip
- An `enabled` field: Technically an `integer`, it's really just a boolean.

There are a few additional fields that some clips have:
- `description`: A description of the event
- `source`: The source of the event
- `object`: What the source acted on
- `source_x`/`source_y`/`source_z`: Where the source was
- `object_x`/`object_y`/`object_z`: Where the object was

## Events
### Block Breaking
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: Right when the user breaks a block
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:break_block`
- `description`: "Broke Dirt" (example)
- `source`: "username" (name on scoreboard)
- `object`: `minecraft:dirt` (example)
- `source_x`/`source_y`/`source_z`: The user's location
- `object_x`/`object_y`/`object_z`: The block's location

### Attacking Entities (including players)
// TODO: Add info about item used
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: Right when the user attacks an entity
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:attack_entity`
- `description`: "Attacked Zombie" (example)
- `source`: "username" (name on scoreboard)
- `object`: `minecraft:zombie` (example)
- `source_x`/`source_y`/`source_z`: The user's location
- `object_x`/`object_y`/`object_z`: The entity's location

### Using Items
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: When the user starts using an item
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:use_item`
- `description`: "Used My Favorite Snowball" (example)
- `source`: "username" (name on scoreboard)
- `object`: `minecraft:snowball` (example)
- `source_x`/`source_y`/`source_z`: The user's location

### Dying
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: Right when the user dies
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:death`
- `description`: "Player101 was killed by Player201 using [Diamond Sword]" (your death message)
- `object`: `Player101` (name on scoreboard)
- `object_x`/`object_y`/`object_z`: The users's location

### Placing a Block
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: Right when the user places a block
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:place_block`
- `description`: "Placed Dirt" (example)
- `source`: "username" (name on scoreboard)
- `object`: `minecraft:dirt` (example)
- `source_x`/`source_y`/`source_z`: The user's location
- `object_x`/`object_y`/`object_z`: The blocks's location

### Shooting a Player
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: When the arrow hits the player
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:shoot_player`
- `description`: "Shot a player with an arrow"
- `source`: "username" (name on scoreboard)
- `source_x`/`source_y`/`source_z`: The user's location
Note that this one is spoofed by Hypixel when you join a game - you seem to always be at x=8.5, z=8.5, so you can filter it out.

### Taking Damage
- `start_timestamp`: `timestamp - configurable`
- `timestamp`: Right when the user takes damage
- `end_timestamp`: `timestamp + configurable`
- `type`: `autocut:take_damage`
- `description`: "Took 1.2 damage" (example, the precision is configurable)
- `object`: `Player101` (name on scoreboard)
- `object_x`/`object_y`/`object_z`: The user's location