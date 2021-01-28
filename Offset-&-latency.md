Applies to version: 0.2

TECHMANIA provides 2 ways to adjust the timing of notes and judgements, note offset and input latency. Calibrate and adjust them from the options menu.

# Background information

Each note has a "**correct time**", which means the correct time to play this note is exactly this many seconds after the backing track starts. This is also the moment when the scanline will pass the note's exact center.

TECHMANIA runs a timer, which starts when the backing track starts. When the player plays a note, the game asks the timer for the "**current time**". Then, the game compares current time to the note's correct time, and reaches a judgement based on the time difference.

To complicate matters, input devices, especially touch screens, have input lags, meaning the moment the game receives input is noticeably later than the moment the player made that input.

As an example, say some note's correct time is 2000 ms.

At 1990 ms, the player touches the note on a touch screen with 50 ms lag.

At 2040 ms, the game receives the touch. The current time is 2040 ms, the correct time is 2000 ms, so the game thinks the player played the note 40 ms too late.

The note's keysound also plays at 2040 ms, when it ideally should play at 2000 ms.

# Note offset

