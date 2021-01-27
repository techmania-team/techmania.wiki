Applies to version: 0.2

A ruleset is a collection of parameters that determine the difficulty of TECHMANIA. The game contains a built-in, default ruleset, but you can override it with a custom ruleset.

# How to define custom ruleset

1. Make sure you have launched TECHMANIA and visited the options menu at least once.
2. In File Explorer, look for a folder called `TECHMANIA` in your documents folder. It's usually located at `C:\Users\<username>\OneDrive\Documents\TECHMANIA` or `C:\Users\<username>\Documents\TECHMANIA`. You should see a file called `options.json` here.
3. Next to `options.json`, create a new file called `ruleset.json`.
4. Open `ruleset.json`, paste in the following content, and save:

```
{
    "version": "1",
    "rainbowMaxWindow": 0.04,
    "maxWindow": 0.07,
    "coolWindow": 0.1,
    "goodWindow": 0.15,
    "breakThreshold": 0.3,
    "longNoteGracePeriod": 0.15,
    "hitboxWidth": 1.5,
    "chainHeadHitboxWidth": 1.5,
    "chainNodeHitboxWidth": 3,
    "ongoingDragHitboxWidth": 2,
    "ongoingDragHitboxHeight": 2,
    "maxHp": 1000,
    "hpLoss": 50,
    "hpRecovery": 3
}
```

5. If done correctly, the next time you launch TECHMANIA, you should see "Custom ruleset active" on the bottom-right corner.
6. Read about the parameters below and adjust them in `ruleset.json` to your liking. Make sure you write a comma after every line except `hpRecovery`.
7. Save `ruleset.json` and it will apply the next time you start a pattern, either from the main menu or from retrying. You do not need to restart TECHMANIA.
8. If you need to revert to the default ruleset, you can rename `ruleset.json` to something else, such as `ruleset.json.renamed`. When you need the custom ruleset again, rename the file back to `ruleset.json`.

# Parameters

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