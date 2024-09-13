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
- `start_timestamp`: `timestamp - 250`
- `timestamp`: Right when the user breaks a block
- `end_timestamp`: `timestamp + 250`
- `type`: `autocut:break_block`
- `description`: "Broke Dirt" (example)
- `source`: "username" (name on scoreboard)
- `object`: `minecraft:dirt` (example)
- `source_x`/`source_y`/`source_z`: The user's location
- `object_x`/`object_y`/`object_z`: The block's location

### Attacking Entities (including players)
// TODO: Add info about item used
// TODO: Add entity type info
- `start_timestamp`: `timestamp - 250`
- `timestamp`: Right when the user attacks an entity
- `end_timestamp`: `timestamp + 250`
- `type`: `autocut:attack_entity`
- `description`: "Attacked Zombie" (example)
- `source`: "username" (name on scoreboard)
- `object`: `Zombie` (example)
- `source_x`/`source_y`/`source_z`: The user's location
- `object_x`/`object_y`/`object_z`: The entity's location

### Using Items
- `start_timestamp`: `timestamp - 250`
- `timestamp`: When the user starts using an item
- `end_timestamp`: `timestamp + 250`
- `type`: `autocut:use_item`
- `description`: "Used My Favorite Snowball" (example)
- `source`: "username" (name on scoreboard)
- `object`: `minecraft:snowball` (example)
- `source_x`/`source_y`/`source_z`: The user's location