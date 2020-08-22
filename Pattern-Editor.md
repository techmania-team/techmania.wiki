# Terminologies

### Track

A collection of different patterns on the same song. Equivalent to "song" or "beatmap" in other rhythm games. In fact I'm considering renaming this term to "beatmap", to avoid confusion with audio tracks.

### Pattern

The unit of gameplay. Each pattern has a name, a difficulty number, and is specific to one control scheme.

### Scan

A section of a pattern, corresponding to one scanline moving from one side of the screen to the other, once. At any time during gameplay, 2 scans are visible on the screen.

In a pattern, each scan spans the same number of beats. This number (Beats per scan) is set during pattern setup, and cannot change in the middle of a pattern. However BPM can change, so each scan can span different amounts of time.

TECHMANIA does not use the term "measure" or "bar".

### Pulse

This term is hidden to players and pattern makers, but is visible in the track files. A pulse is simply 1/240 of a beat. Under the hood, the temporal positions of all notes are expressed in integer pulses.

# File and Folder Structure

The track folder is located in the same folder as TECHMANIA.exe, named `Tracks`. Each subfolder in `Tracks` correspond to one track. Each track folder contains all resource files, as well as a `track.tech` file that contains the patterns and metadata.

# Track and Pattern Setup

Click "Editor" in the main menu to enter the editor. There are a few screens to go through before editing actual patterns.

## Select Track

## Track Setup

## Pattern Setup