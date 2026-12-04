# Installing the Sentimental Journey English translation (v1.0)

The download contains only the changes to the game's disc image, not the game. You need your
own disc image of Sentimental Journey (Japan), the Redump version.

## What you need

- The Redump version of **Sentimental Journey (Japan)** (product code SLPS-01473), with one
  `.cue` and one `.bin` file. The disc has a single data track.
- The file that gets patched is the `.bin`, and it must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Sentimental Journey (Japan).bin` | 338,551,584 bytes | `68a61168a0b9b2b0ed60629cf9014f27c01db0f5` |

  With any other file the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web
  browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator. Tested in DuckStation. Not tested on real hardware.

## What is in the zip

| File | What it is |
|---|---|
| `SentimentalJourney-EN-v1.0.xdelta` | The patch, for the `.bin` |
| `Sentimental Journey (English).cue` | Optional cue sheet, only for the side-by-side alternative below. Most people do not need it |
| `README.txt` | The release notes |

## How to apply

Patch `Sentimental Journey (Japan).bin` with the `.xdelta`. Keep the file name, and open your
usual `.cue`. That is all.

### With Delta Patcher

1. Original file = your `Sentimental Journey (Japan).bin`
2. XDelta patch = `SentimentalJourney-EN-v1.0.xdelta`
3. Tick Backup original file in the settings, then Apply patch.

### With the command line

xdelta3 writes a new file, so rename the original first:

```
ren "Sentimental Journey (Japan).bin" "original.bin"
xdelta3 -d -s "original.bin" SentimentalJourney-EN-v1.0.xdelta "Sentimental Journey (Japan).bin"
```

### Check the result

The patched file is 338,551,584 bytes, the same size as the original, with this SHA-1 checksum:

| File | SHA-1 after patching |
|---|---|
| Patched `.bin` | `d5ae62e70e8222c594db46e847ef3cb7e7c48b9b` |

## Alternative: keep the Japanese and English discs side by side

Leave your files alone, save the patched file as `Sentimental Journey (English).bin` in any
folder, put `Sentimental Journey (English).cue` from the zip next to it, and open that `.cue`.

## After patching

Start a new game. A save state made on the Japanese game keeps the old program and text in memory,
so load the game normally instead. Saves made with the Japanese game were not tested.

Controls are those of the Japanese game. Circle confirms and advances the text, and Cross cancels.
On the name-entry screen, pick letters from the grid and choose OK when the name is done.

Extras on the title menu opens only when the memory card holds a save from a finished game.
