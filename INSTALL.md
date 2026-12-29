# Installing The Wizard of Oz: Another World - Rung Rung, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Oz no Mahoutsukai - Another World - Rung Rung (Japan)** (SLPS-02335), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Oz no Mahoutsukai - Another World - Rung Rung (Japan).bin` | 513,032,352 bytes | `1451c476a27b3be29e846e2affe02b62a3c58816` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `RungRung-EN-v1.0.xdelta` | The patch |
| `Oz no Mahoutsukai - Another World - Rung Rung (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Oz no Mahoutsukai - Another World - Rung Rung (Japan).bin`
2. XDelta patch = `RungRung-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Oz no Mahoutsukai - Another World - Rung Rung (English).bin`.

### With the command line

```
xdelta3 -d -s "Oz no Mahoutsukai - Another World - Rung Rung (Japan).bin" "RungRung-EN-v1.0.xdelta" "Oz no Mahoutsukai - Another World - Rung Rung (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Oz no Mahoutsukai - Another World - Rung Rung (English).bin` | 513,032,352 bytes | `363c6a2f9e7ec449ccb739d4b1b088c0a7b92501` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
