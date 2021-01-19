Applies to version: 0.1.1

Refer to the [terminology](https://github.com/techmania-team/techmania/wiki/Terminology) page if necessary.

# File and folder structure
The track folder is located in the same folder as TECHMANIA.exe, named `Tracks`. Each subfolder in `Tracks` corresponds to one track. Each track folder contains all resource files, as well as a `track.tech` file that contains the patterns and metadata. The content of `track.tech` is an object of type [TrackBase](https://github.com/techmania-team/techmania/blob/master/TECHMANIA/Assets/Scripts/Track.cs), serialized as JSON.

By default, a track folder is named `<Artist> - <Title> - <creation time>`, but the name does not matter. The game reads in artist and title from `track.tech`, not the folder's name.

# Supported formats
* Audio: .wav, .ogg
* Video: .wmv, .mp4
* Image: .jpg, .png

# Controls on drag notes
* Click a drag head to select the note. Curves can not detect clicks at this moment; do not click on them.
* Select a drag note to show the anchors, control points and the anchor receiver (the brown line in the middle of the curve).
* Left click the anchor receiver to add an anchor. Make sure the click lands on the brown line, not the curve.
* Left click and drag an anchor or control point to move it. Beware of [invalid note placements](https://github.com/techmania-team/techmania/wiki/Invalid-note-placements).
* Hold Ctrl, left click and drag an anchor to reset its control points.
* Right click an anchor or control point to remove it.

# Other notes
All features and options in the editor are, hopefully, either self-explanatory or explained by an accompanying tooltip. Here are some more notes on various aspects.

* If a button is greyed out, it means that feature will be added in a future version.
* If a note sits on the divider between 2 scans, it is considered to be at the beginning of the second scan, not the end of the first scan. In a future version there will be a way to change that.
* The editor will always leave at least 1 empty scan at the end of the pattern. If you place a note in the last scan, a new scan will be added. However, removing all notes from the last scan will not delete that scan; close and re-open a pattern to delete excessive empty scans.
* Currently, undo and redo will cause all notes to be deleted and respawned. This may take a few seconds. I will optimize this in a future version.