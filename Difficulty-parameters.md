Applies to version: 0.1.1

Below are the current values of difficulty parameters. They will be continuously adjusted in future versions. There may also be a way to customize them in a future version.

# Judgements
```
Judgement | Timing window | Score
-----------------------------------------------------
R-MAX     | 0-30 ms       | 300,000 / number of notes
MAX       | 30-50 ms      | R-MAX - 1
COOL      | 50-100 ms     | R-MAX * 0.7
GOOD      | 100-150 ms    | R-MAX * 0.4
MISS      | 150-300 ms    | 0
BREAK     | > 300 ms      | 0
```

# HP
```
Max HP: 1000
Per MISS/BREAK: -50
Other judgements: +4
```

# Combo
```
Ongoing long notes (hold, drag, repeat hold) add 1 combo each 60 pulses (1/4 beat).
```

# Fever
```
Max Fever: 1
Per R-MAX/MAX: +8 / number of notes
MISS: -0.25 * current amount
BREAK: -0.5 * current amount
```
These values make it too easy to accumulate Fever in shorter tracks, and too difficult in longer tracks. The accumulation rate may be adjusted to be related to track length in the future.

Once activated, Fever lasts 10 seconds.

# Fever bonus
```
MAX: +1
COOL: +5
```
Fever does not affect HP regeneration.

# Hitbox
For all types of notes, the hitbox is a square, whose side length is equal to the height of a lane. This makes it difficult to play chain notes in Touch/KM patterns of faster tracks, so these notes may receive extended hitboxes in the future.

Currently long notes (hold, drag, repeat hold) require continuous input until the last pulse. It may be better to allow a few grace pulses at the end, so the player can cease input a bit earlier than intended and still complete the note.