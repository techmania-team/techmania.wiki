* [Terminologies](#Terminologies)
  * [Track](#Track)
  * [Pattern](#Pattern)
  * [Scan](#Scan)
  * [Pulse](#Pulse)
* [File and Folder Structure](#File-and-Folder-Structure)
* [Other Notes](#Other-Notes)

# Terminologies

### Track

A collection of different patterns on the same song. Equivalent to "song" or "beatmap" in other rhythm games.

### Pattern

The unit of gameplay. Each pattern has a name, a difficulty level, and is specific to one control scheme.

### Scan

A section of a pattern, corresponding to one scanline moving from one side of the screen to the other, once. At any time during gameplay, 2 scans are visible on the screen.

In a pattern, each scan spans the same number of beats. This number (Beats per scan; BPS in short) is set during pattern setup, and must stay constant throughout the pattern. However BPM can change, so each scan can span different amounts of time.

TECHMANIA does not use the terms "measure" or "bar".

### Pulse

This term is hidden to players and pattern makers, but is visible in the track files. A pulse is simply 1/240 of a beat. Under the hood, the temporal positions of all notes are expressed in integer pulses.

# File and Folder Structure

The track folder is located in the same folder as TECHMANIA.exe, named `Tracks`. Each subfolder in `Tracks` corresponds to one track. Each track folder contains all resource files, as well as a `track.tech` file that contains the patterns and metadata. The content of `track.tech` is an object of type [TrackBase](https://github.com/macmillan333/techmania/blob/master/TECHMANIA/Assets/Scripts/Track.cs), serialized as JSON.

By default, a track folder is named `<Artist> - <Title> - <creation time>`, but the name does not matter. The game reads in artist and title from `track.tech`, not the folder's name.

# Other Notes

All features and options in the editor are, hopefully, either self-explanatory or explained by an accompanying tooltip. Here are some more notes on various aspects.

* As soon as you open a pattern for editing, the editor will load all keysounds in the background. This may take a few seconds, and until they are all loaded, playback will be temporarily disabled.
* You can select the number of hidden lanes shown in the editor. This is only visual; decreasing the lanes shown does not actually delete any lane or note.
* If a button is greyed out, it means that feature will be added in a future version.
* Buttons and toggles regarding note types currently do nothing.
* If a note sits on the divider between 2 scans, it is considered to be at the beginning of the second scan, not the end of the first scan. In a future version there will be a way to change that.
* The editor will always leave exactly 1 empty scan at the end of the pattern. If you place a note in that scan, a new scan will be added. Likewise, if you remove notes so that there are multiple empty scans at the end, all but one will be deleted.
* Currently, undo and redo will cause all notes to be deleted and respawned. This may take a few seconds. I will optimize this in a future version.