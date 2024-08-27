When recording, clips are stored in an SQLite database under `.minecraft/autocut/recordings`. Though a noSQL database may have been more fit due to the differences in the metadata saved, SQLite allows a serverless solution. Also I wanted to learn SQL.
## Format
Every clip has:
- An `id`: A unique numerical id
- A `start_timestamp`: A `long` in UNIX time for the start of the clip
- A `timestamp`: A `long` in UNIX time for the actual event the clip is based on
- An `end_timestamp`: A `long` in UNIX time for the end of the clip
- A `type`: An `Identifier` (in the form `namespace:type`) defining the type of clip

