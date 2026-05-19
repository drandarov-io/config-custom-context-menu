# Custom Context Menu Actions

This folder contains custom action definitions for [ContextMenuForWindows11](https://github.com/ikas-mc/ContextMenuForWindows11).

Each `*.json` file defines one context menu action.

| Command | Purpose | Notes |
| --- | --- | --- |
| `FFProbe` | Runs `ffprobe -hide_banner` on the selected file. | Uses `ffprobe` from `PATH`. |
| `Magick Animate` | Builds an animated `.webp` from multiple selected files. | Output: `{parent}/{name0}_animated.webp` |
| `Magick H Combine` | Combines multiple selected images horizontally. | Output: `{parent}/{name0}_combined.webp` |
| `Magick V Combine` | Combines multiple selected images vertically. | Output: `{parent}/{name0}_combined.webp` |
| `SHA256` | Computes the SHA-256 hash of the selected files individually. | Uses PowerShell `Get-FileHash`. |
| `Trid` | Identifies file type with TrID and the local `triddefs.trd` database. | Accepts files and directories. |
| `ShareX Editor` | Opens the selected file in ShareX image editor mode. | Runs `ShareX.exe -ImageEditor <file>` directly. |
| `ShareX Pin` | Pins the selected file on the screen using ShareX PinToScreen action. | Runs `ShareX.exe -PinToScreen <file>` directly. |

## Notes

- These commands assume the referenced tools and paths exist on this machine.
- Most actions target files; ImageMagick actions are configured for multi-select input.
