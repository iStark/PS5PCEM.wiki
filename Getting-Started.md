# Getting started

## Install a published build

1. Check [system requirements](https://github.com/iStark/PS5PCEM/wiki/System-Requirements) and install a current graphics driver for your GPU.
2. Download the Windows installer or portable ZIP from [Releases](https://github.com/iStark/PS5PCEM/releases). Record the release tag when reporting results.
3. Install it or extract the complete ZIP into a writable folder. Keep `ps5pcem.exe` and `game-run.exe` together, along with the supplied supporting files.
4. Start `ps5pcem.exe`, check its Vulkan status, and select your game directory.
5. Choose your input profile in Settings and select **Launch game**.

Some AVPlayer media paths invoke `ffmpeg` and `ffprobe`. For titles that use those paths, install a Windows build linked from the [FFmpeg download page](https://ffmpeg.org/download.html), put its `bin` directory on `PATH`, and restart the launcher. Check availability in PowerShell with `ffmpeg -version` and `ffprobe -version`. This dependency is visible in the [AVPlayer implementation](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/src/hle/libs/av_player.zig); it is not required merely to compile the emulator.

## Select the complete game folder

The launcher looks for `eboot.bin` in the selected directory or its `decrypted` subdirectory. Select the full title folder, including its assets and required modules, rather than copying only the executable into a new folder.

A typical layout is:

```text
MyGame/
  eboot.bin
  sce_sys/
    param.json
    icon0.png
  sce_module/
  ... game data and other title-specific directories ...
```

The exact layout depends on the title. Use game content and system files you are entitled to use; obtaining or decrypting console content is outside this setup guide.

## Launch directly from PowerShell

From the directory containing the packaged executables:

```powershell
$env:PS5_INPUT_MODE = "hybrid"
$env:PS5_SHOW_FPS = "1"
.\game-run.exe "D:\Games\MyGame\eboot.bin"
```

For a source build, run from the repository root and replace the executable path with `.\zig-out\bin\game-run.exe`.

`hybrid` enables manual keyboard and controller input. You can instead select `controller` or `keyboard`. Set an explicit mode for reproducible testing: direct CLI launches without one retain an automatic Cross-button pulse used during development and may advance past a menu.

If the executable is in a separate patch directory, explicitly mount the full game data:

```powershell
.\game-run.exe --app0 "D:\Games\MyGame" "D:\Games\MyGamePatch\eboot.bin"
```

## Controls

The launcher supports remapping. Default keyboard mappings include:

| Action | Key |
| --- | --- |
| Left stick | WASD |
| Right stick | Alt + arrow keys |
| D-pad | Arrow keys |
| Cross / Circle / Square / Triangle | Space / E / F / Q |
| Options | Enter |
| Touchpad button | Tab |

DualSense and DualShock 4 use the native HID path over USB or Bluetooth; Xbox-compatible pads use XInput. See the [input implementation](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/src/input/root.zig) and [launcher documentation](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/architecture/overview.md) for further details.

## Saves, settings and caches

Packaged launcher sessions use the application directory as their home. Development launcher sessions under `zig-out/bin` use the repository root. Direct CLI sessions should be started from the intended working directory.

- `ps5pcem.ini`: launcher settings and input preferences.
- `savedata/<titleId>/<slot>/`: per-title saved games.
- `vulkan_pipeline_cache.bin`: persisted Vulkan pipeline cache.

Keep savedata when updating builds. Cache warmth can affect startup time and performance, so mention it when comparing runs. Close the previous game process before starting another test.
