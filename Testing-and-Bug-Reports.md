# Testing and bug reports

Post results in [Game testing reports: compatibility, performance, and bugs](https://github.com/iStark/PS5PCEM/discussions/3). Successful runs and failures are both useful. Use one game per top-level comment and replies for later updates.

## Before testing

Record the emulator release tag or commit, game title ID/version, CPU, GPU, driver, RAM and Windows version. Note any changed settings and the scene you intend to test. Close older game instances and use an explicit manual input mode so a test does not advance through menus automatically.

Distinguish a cold launch from a run with an existing pipeline cache. Record the approximate time to reach the scene, the duration tested, and whether an issue occurs every time or only occasionally.

## Capture a normal CLI log

From a source checkout in PowerShell:

```powershell
$env:PS5_INPUT_MODE = "hybrid"
$env:PS5_SHOW_FPS = "1"
.\zig-out\bin\game-run.exe "D:\Games\MyGame\eboot.bin" *> ".\game-test.log"
```

For a packaged build, use `.\game-run.exe` from the package directory. The command runs the game and sends stdout/stderr to the named log. Use a different filename for each run you want to retain. Keep detailed tracing separate from normal FPS measurements; extra diagnostics can change timing and performance.

The FPS counter appears in the actual game window's title when enabled. Measure after the scene settles, without another game or a compiler running in the background. Report the interval and scene, and distinguish menu FPS from gameplay FPS.

## Report template

```markdown
**Game / Title ID / game version:**
**Emulator release or commit / build mode:**
**OS / CPU / GPU / RAM / GPU driver:**
**Settings and launch options:**
**Result:** Does not boot / Intro / Menu / In-game / Playable / Completed
**Scene and duration tested:**
**Loading time / cache already present?:**
**FPS and output resolution:**
**What works:**
**Problem and exact error:**
**Reproduction steps:**
**Expected result:**
**Frequency:** Every run / Intermittent
**Previous working build, if known:**
**Log / screenshots / video / related issue:**
```

Fill in what you can; missing optional details should not stop you from sharing a useful result. For graphics bugs, show the actual game window. A short video is helpful for flickering, disappearing objects, or performance that worsens over time.

For a regression, keep the earlier and current builds identifiable and use the same game files, savedata and settings. Link an existing issue if one already tracks the problem. A successful menu test does not establish that gameplay, later levels or a longer session work correctly.
