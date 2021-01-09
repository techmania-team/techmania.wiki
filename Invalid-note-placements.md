Due to the variety of note types, it is possible to place notes in a way that is considered invalid. These placements may cause the game to freeze when loading, make some notes unplayable, or make the pattern hard to read. As of version 0.1, the editor prevents you from making some, but not all, of the invalid placements. For now it is up to the pattern author to avoid these placements. The editor will be able to detect more invalid placements in the future.

Please refer to the [Terminology](https://github.com/macmillan333/techmania/wiki/Terminology) page when necessary.

For the purpose of defining invalid placements, anchors in drag notes are considered notes.

# Universal: all notes
* Notes can not be placed at the exact same (pulse, lane) with each other.
* Notes can not be placed before pulse 0.
* Notes can not be placed above lane 0 or below lane 11.

# Universal: long notes (drag, hold, repeat hold)
* Long notes cannot cover other notes.

# Chain notes
* No 2 chain heads or chain nodes can be placed at the same pulse. This includes hidden notes.
* Chain paths can not cross scans.

# Drag notes
* Drag curves can not cross scans.
* Inside a drag note, each anchor must be placed to the right of the previous one.
* On an anchor, the left control point must be to the left of the anchor, and the right control point must be to the right.
* The anchors and control points can not be set in a way that makes the curve flow to the left at any point.

# Hold notes
* Hold notes can not be longer than 2 scans.

# Repeat notes
* Each repeat head must be connected to at least 1 repeat note.
* Each repeat note (including repeat hold note) must be connected to a repeat head.
* Repeat notes can not be more than 2 scans away from the repeat head it's connected to. Note that crossing scans is allowed, but discouraged.
* The end points of repeat hold notes can not be more than 2 scans away from the repeat head it's connected to.

# Interaction between different types
* Chain paths, repeat paths, hold trails, repeat hold trails and drag curves can not cross each other.