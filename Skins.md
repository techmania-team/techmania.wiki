Applies to version: 0.4

This page explains how to make skins for TECHMANIA.

# Types and locations

There are currently 3 types of skins in TECHMANIA:
* Note skin: determines the appearance of notes, located at `<TECHMANIA folder>/Skins/Note/<skin name>`.
* VFX skin: determines the appearance of VFX, including the explosion effects when notes are played, and the effect overlaid on notes when Fever is active. Located at `<TECHMANIA folder>/Skins/VFX/<skin name>`.
* Combo skin: determines the appearance of combo text, which is the line of text that appears above played notes to tell you the judgement and current combo. Located at `<TECHMANIA folder>/Skins/Combo/<skin name>`.

Each skin is a folder containing a number of sprite sheets and a `skin.json` file, both of which will be explained later.

# Sprite sheets

All skins are based on sprite sheets so it's important to understand them. The term may have different meanings in other fields, but in the context of TECHMANIA skins, a sprite sheet is a series of sprites, tiled horizontally into one image, where each sprite corresponds to one frame of an animation. The sprites must be identical in size, and tiled tightly, without any margin or padding in-between.

![An image showing the difference between a sprite and a sprite sheet](https://imgur.com/VoOllqf.png)

(Example sprite sheets in this page are taken from [https://www.gamedesigning.org/animation/sprites/](https://www.gamedesigning.org/animation/sprites/))

Not all tiles in a sprite sheet must contain a sprite. It's okay to leave a few empty at the beginning and/or end of the sprite sheet.

![A sprite sheet with empty tiles at the beginning and end](https://imgur.com/QY62oea.png)

For each sprite sheet, you need to write a JSON object to describe it to TECHMANIA, including the number of tiles and which of them contain sprites. For example, a JSON object that describes the sprite sheet just above will look like:
```
{
  "filename": "sprite sheet.png",
  "rows": 3,
  "columns": 4,
  "firstIndex": 1,
  "lastIndex": 10
}
```
This example means, the file `sprite sheet.png` contains 3 rows and 4 columns of tiles, and tiles from #1 to #10 contain sprites. Tile indices start from 0, so the first row contains tiles #0, #1, #2 and #3, the second row contains #4, #5, #6 and #7, and the third row contains #8, #9, #10 and #11. Values of `rows`, `columns`, `firstIndex` and `lastIndex` are all integers, so do not write quotation marks around them.

If a sprite sheet contains only 1 sprite in its only tile, you can omit all fields other than the filename, and the JSON object will look like `{ "filename": "single sprite.png" }`.

Each type of skin adds additional fields to the JSON object, which will be explained in their corresponding sections.

# Note skin
# VFX skin
# Combo skin