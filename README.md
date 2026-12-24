# T32K for Windows 11

T32K is a small freeware Turrican clone made for the 32k game competition at the Mekka & Symposium 2000 demoparty. The whole game fits into 32 KB, including music played through a built-in C64 SID emulation.

The original does not start on 64-bit Windows because it is packed inside a 16-bit DOS executable. This is the original game with small patches, not a remake.

![Title screen and gameplay](screenshot.png)

## Download

Get the ZIP from the Releases page, unzip it and run `t32k.exe`. No installation needed. Keep `ddraw.dll`, `ddraw.ini` and `Shaders` next to the EXE.

## Controls

| Key | Action |
|---|---|
| Left / Right | walk |
| Up | jump |
| Ctrl (left or right) | shoot, start game on the title screen |
| Esc | back to title, quit from there |
| Alt+Enter | fullscreen / window |

The "R" pill is a restart point.

## What was changed

- Extracted the game from its 16-bit DOS packer (it no longer writes `C:\t.exe`)
- Graphics run through [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) 7.1 (MIT license, included)
- Left Ctrl works as well as right Ctrl
- Much lower CPU usage in the frame wait loop
- Keyboard is re-acquired after losing focus, window is no longer always on top

Gameplay, graphics, music and level are untouched. Not tested all the way to the end of the level.

The scripts used to extract and patch the game are in `source` inside the ZIP (Python, needs `unicorn`). The unmodified original archive is in `original`.

## Credits

All credit for the game goes to its authors: Myth, TmbINC, KB, Arthus, Kojote and Ryg. The game remains the property of its authors. If you are one of them and want this taken down, please open an issue.
