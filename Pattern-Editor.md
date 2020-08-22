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

The track folder is located in the same folder as TECHMANIA.exe, named `Tracks`. Each subfolder in `Tracks` correspond to one track. Each track folder contains all resource files, as well as a `track.tech` file that contains the patterns and metadata. The content of `track.tech` is an object of type [TrackBase](https://github.com/macmillan333/techmania/blob/master/TECHMANIA/Assets/Scripts/Track.cs), serialized as JSON.

By default, the folder of a track is named `<Artist> - <Title> - <creation time>`, but the name does not matter. The game reads in artist and title from `track.tech`, not the folder's name.

# Track and Pattern Setup

Click "Editor" in the main menu to enter the editor. There are a few screens to go through before editing actual patterns.

## Select Track

Select a track then click "Open >". Click the "New" button to create a new track.

From this point on, Save, Undo and Redo become available. You can use keyboard shortcuts (Ctrl-S, Ctrl-Z, Ctrl-Y) for these.

## Track Setup

After opening a track, you move to the Track Setup screen. It has 3 parts.

### Resources (Left)

This panel lists all the audio, video and image files found in the track folder. All dropdowns from now on are based on this list, so you are encouraged to import all resources as soon as possible. Imported resources will be copied to the track folder.

### Track Metadata (middle)



## Pattern Setup