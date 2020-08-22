* [Terminologies](#Terminologies)
  * [Track](#Track)
  * [Pattern](#Pattern)
  * [Scan](#Scan)
  * [Pulse](#Pulse)
* [File and Folder Structure](#File-and-Folder-Structure)
* [Track and Pattern Setup](#Track-and-Pattern-Setup)
  * [Select Track](#Select-Track)
  * [Track Setup](#Track-Setup)
  * [Pattern Setup](#Pattern-Setup)
* [Pattern Editor](#Pattern-Editor)
  * [Edit](#Edit)
  * [Scans and Lanes](#Scans-and-Lanes)
  * [Note Type](#Note-Type)
  * [Timing](#Timing)
  * [Keysounds](#Keysounds)
  * [Markers](#Markers)
  * [Workspace](#Workspace)
  * [Play Button](#Play-Button)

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

Select a track, then click "Open >". Click the "New" button to create a new track.

From this point on, Save, Undo and Redo become available. You can use keyboard shortcuts (Ctrl-S, Ctrl-Z, Ctrl-Y) for these.

## Track Setup

After opening a track, you move to the Track Setup screen. It has 3 parts.

### Resources (Left)

This panel lists all the audio, video and image files found in the track folder. All dropdowns from now on are based on this list, so you are encouraged to import all resources as soon as possible. Imported resources will be copied to the track folder.

### Track Metadata (Middle)

A few options specific to the track, and are shared by all patterns inside it.

* Preview track, Start time, End time

Preview track is the audio file that will be played when the player selects this track and chooses a pattern. It will be played from Start time to End time, both in seconds.

This feature is not implemented in Alpha 1.

* Eyecatch image

The icon that goes to the left of each track in track selection screens.

* Background image

The background image during loading. This will also be the background image during gameplay, if a background video is not specified.

This feature is not implemented in Alpha 1.

* Background video, Video start time

The background video played during gameplay. If not set, the game will show the background image instead.

"Video start time" refers to the delay between the start of a pattern's backing track, and the start of the background video. The video itself will always start from its beginning. In seconds. Can be negative, making the video start earlier than the backing track.

This feature is not implemented in Alpha 1.

### Pattern List (Right)

The list of all patterns in the current track. Select one, then click "Open >" to move on to the Pattern Setup screen.

## Pattern Setup

A few options specific to the selected pattern, not shared by other patterns. The resource panel from earlier is also visible, giving you one more chance to import resources. After you are done, click "Edit pattern >" to finally start editing the pattern.

* Level

Choose from 1 to 12.

* Backing track

The audio file that plays at the beginning of the pattern. Usually this should be the whole track, stripped of all keysounds. Some other rhythm games play this track as a hidden keysound; we don't do that here.

* Time of first beat

In seconds.

* Initial BPM

This can change in the middle of the pattern.

* Beats per scan

This cannot change in the middle of the pattern.

# Pattern Editor

![Pattern Editor Screenshot](https://i.imgur.com/P3n180r.png)

## Edit

* Select All (Ctrl-A): select all notes in the pattern.
* Cut (Ctrl-X): cut all selected notes.
* Copy (Ctrl-C): copy all selected notes.
* Paste (Ctrl-V): paste previously cut/copied notes at the scanline. The timing of pasted notes are adjusted so that the leftmost note sits at the scanline. Pasting can fail if any pasted note collides with any existing note.
* Delete (Delete key): delete all selected notes.

## Scans and Lanes

* Add 1 scan: add 1 scan at the end of the pattern.
* Trim trailing scans: delete empty scans at the end of the pattern.
* Toggle hidden lanes: not implemented in Alpha 1.

## Note Type

Not implemented in Alpha 1.

## Timing

* Divisions per beat: adjust snapping of newly added notes, as well as the scanline; does not affect existing notes.
* BPM Change: add, modify or delete a BPM change event at the scanline.

## Keysounds

* Selected: the keysound(s) of selected notes.
* Upcoming: the keysound(s) of upcoming notes.

In both cases, if you click "modify" and put multiple keysounds into the "selected" column, they will apply to selected/upcoming notes successively. For example, if you set upcoming keysounds to "s1.wav", "s2.wav" and "s3.wav", the next note you place will have keysound "s1.wav", the next note "s2.wav", the next note "s3.wav", the next note warps back to "s1.wav", and so on.

## Markers

Shows markers of each scan, each beat, the time of each beat, and all BPM events. The initial BPM is not shown here.

Click or touch anywhere in this area to move the scanline. Pasting, BPM changes and playback are dependent on scanline location.

## Workspace

Place, move or delete notes in the pattern here.

* Left click on empty position: add note
* Left click on existing note: select note; hold Ctrl or Shift to select multiple
* Right click: delete note
* Scrollwheel: scroll the pattern
* Ctrl-Scrollwheel: zoom in/out

## Play Button

Play the backing track as well as keysounds of all placed notes, starting at the scanline. You can also press the space key. During playback, most editing functions are disabled. You can still place new notes, but their keysounds will not be played.