# [BMS](https://en.wikipedia.org/wiki/Be-Music_Source)
Plain text. Contains a header field and a main data field.

Header format: `#[definition_setter] [definer]`

Data format: `#XXXYY:ZZZZZZ`

XXX defines the number of the measure, YY defines the channel, and the ZZ defines the components of the measure using 2-digit 36 base.

Headers can refer to notes. "#WAV01 sound.wav" means all notes written as ZZ=01 will play the sound. "#BPM02 120" means a note with ZZ=02 will cause BPM change.

# [bmson](https://bmson-spec.readthedocs.io/en/master/doc/index.html#format-overview)
BMS's wiki page refers to this format. It's based on JSON.

Note that the root object does not directly include notes. It includes sounds, and a sound includes notes that play it.

Events are separated from notes.

All timing is expressed in pulses. Each beat is equally divided into an equal number, such as 240, of pulses. Many games use 48 pulses per peat.

bmson does not define measures or time signatures. It includes bar lines to simulate time signatures.

# [osu!](https://osu.ppy.sh/help/wiki/osu!_File_Formats/Osu_(file_format))
Plain text. First line specifies version.

Each section starts with "[section header]", and contains "key: value" pairs or comma-separated values.

Each note is in format `x,y,time,type,hitSound,objectParams,hitSample`.

# [Stepmania](https://github.com/stepmania/stepmania/wiki/sm)
Yet another plain text format with header and note data.