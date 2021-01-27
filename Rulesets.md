Applies to version: 0.2

A ruleset is a collection of parameters that determine the difficulty of TECHMANIA. The game contains a built-in, default ruleset, but you can override it with a custom ruleset.

# How to define custom ruleset

1. Make sure you have launched TECHMANIA and visited the options menu at least once.
2. In File Explorer, look for a folder called `TECHMANIA` in your documents folder. It's usually located at `C:\Users\<username>\OneDrive\Documents\TECHMANIA` or `C:\Users\<username>\Documents\TECHMANIA`. You should see a file called `options.json` here.
3. Next to `options.json`, create a new file called `ruleset.json`.
4. Open `ruleset.json` with any text editor, paste in the following content (including the braces), and save:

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
6. Read about the parameters below and adjust them in `ruleset.json` to your liking. Make sure you write a comma after every line except `hpRecovery`. Note that the values you pasted just now are the same values as the default ruleset.
7. Save `ruleset.json` and it will apply the next time you start a pattern, either from the main menu or from restarting/ retrying. You do not need to restart TECHMANIA.
8. If you need to revert to the default ruleset, you can rename `ruleset.json` to something else, such as `ruleset.json.renamed`. When you need the custom ruleset again, rename the file back to `ruleset.json`.

# Parameters

Below are descriptions of each parameter in the ruleset.

### Version

Please do not modify the line `"version": "1",`.

### Timing windows

When you play a note, the game will compare the current time and the note's correct time, and reach a judgement as below. All time windows are in seconds.

![A diagram illustrating how the game makes judgements.](https://imgur.com/8Skl6pB.png)

If it's `breakThreshold` seconds past a note's correct time and the game still received no input on that note, it becomes a BREAK.

`longNoteGracePeriod` is a special window applied to long notes (hold, drag and repeat hold). For the last `longNoteGracePeriod` seconds during a long note, missing input will not cause a MISS.

### Hitbox sizes

Hitbox is the area where a note receives touches and clicks. Hitbox sizes are in multiples of a lane's height (which is 1/4 of a scan's height); all notes' hitboxes have a height of 1. For example, when `hitboxWidth` is 1.5, it means hitbox widths are 1.5 times their height. During gameplay, you can press F5 to show/hide the hitboxes.

Notes that involve dragging (chain, drag) are harder to hit correctly than other notes, so they receive special rules. `chainHeadHitboxWidth` and `chainNodeHitboxWidth` define the hitbox width of chain heads and chain nodes, respectively. Drag notes have normal hitboxes at rest, but once the player starts dragging, the hitbox size changes to `ongoingDragHitboxWidth` and `ongoingDragHitboxHeight`.

### HP

**Watch out!** HP-related parameters must be integers.

The player starts with `maxHp` points of HP, each MISS or BREAK decreases HP by `hpLoss` points, and other judgements increase HP by `hpRecovery` points.

# Other parameters

The following parameters currently cannot be customized.

### Score
```
Judgement | Score
---------------------------------------
R-MAX     | 300,000 / number of notes
MAX       | R-MAX - 1
COOL      | R-MAX * 0.7
GOOD      | R-MAX * 0.4
MISS      | 0
BREAK     | 0
```

### Combo
Ongoing long notes (hold, drag, repeat hold) add 1 combo each 60 pulses (1/4 beat).

### Fever accumulation
Each Rainbow MAX or MAX increases Fever by `(track length in seconds) / (number of notes) / 12.5`. A full Fever bar corresponds to 1. This equation means that a perfect play will fill up the Fever bar roughly once every 12.5 seconds, regardless of track length and the number of notes.

A MISS will decrease the current Fever by 25%; a BREAK by 50%.

Once activated, Fever lasts 10 seconds.

### Fever bonus
```
MAX: +1
COOL: +5
```
Fever does not affect HP regeneration.