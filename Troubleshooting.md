# Troubleshooting

Start with the [system requirements](https://github.com/iStark/PS5PCEM/wiki/System-Requirements), then capture the exact error using the [testing guide](https://github.com/iStark/PS5PCEM/wiki/Testing-and-Bug-Reports). Include your build and GPU driver; similar symptoms can have different causes.

| Symptom | What to check |
| --- | --- |
| Nothing opens; process exits immediately | Confirm Windows x64 and x86-64-v3 CPU support. Earlier releases accidentally used AVX-512; `v0.3.1-beta.1` changed the default CPU baseline. An illegal-instruction exception such as `0xc000001d` is useful to include in a report. |
| Launcher reports missing Vulkan or an old API version | Install the GPU vendor's driver and restart the launcher. Check the adapter name it reports. The Vulkan SDK does not replace the graphics driver. |
| A game uses the integrated GPU on a system with a discrete GPU | Check the adapter in the log/launcher and the Windows per-application graphics preference for the runner. Include the selected adapter in your report. |
| `game-run.exe` or `eboot.bin` is missing | Keep both emulator executables together; select the full game folder. Verify the executable path and use `--app0` when running a separate patched executable. |
| `TruncatedSelf`, missing modules, or missing assets | Preserve the original files and check whether the full title directory is present. Include the named file and size/range error. A damaged or incomplete input cannot be diagnosed as an emulator regression from the error name alone. |
| Intro video fails in an AVPlayer title | Check `ffmpeg -version` and `ffprobe -version`, the media path, and the log. Those tools are used by some media paths. |
| Menu advances without input | Set `PS5_INPUT_MODE` to `controller`, `keyboard`, or `hybrid` before a direct CLI launch. The automatic development input mode can send Cross pulses. |
| Controller or keys do not work | Check the launcher input profile, selected controller and window focus. Try a single controller and the keyboard profile to narrow the problem. |
| Long loading or very low FPS | Use ReleaseFast for comparisons, close extra instances, and record cold/warm startup separately. Shader compilation and emulation work can dominate even on a powerful PC. Some current 3D milestones run below 1 FPS. |
| Flicker, missing objects, incorrect colors or lighting | Attach real-window screenshots/video, identify the scene, and name a previous working build if known. These symptoms need rendering investigation; repeatedly reloading assets is not an established explanation. |
| Vulkan validation fails to initialize | For a diagnostic run, check the installed SDK/layer paths. Normal release use does not require validation layers. Include the layer error instead of changing graphics settings blindly. |
| Game freezes or crashes intermittently | Record time to failure, the last visible scene, exact error and whether a fresh process reproduces it. Keep the log from the failed run as well as a successful comparison. |

The CPU-baseline issue is explained in the [v0.3.1-beta.1 release notes](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/release-notes/v0.3.1-beta.1.md). Input behavior and data paths are documented in [Getting started](https://github.com/iStark/PS5PCEM/wiki/Getting-Started) and the [architecture overview](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/architecture/overview.md).

## Known development limitations

- Compatibility and performance vary by title and scene. Intro or menu rendering is not proof of a playable game.
- Ghost of Yotei's recorded 3D difficulty scene is approximately 0.6 FPS. Loading can take minutes.
- VR headset presentation, tracking and host OpenXR support are deferred.
- The baseline test suite has ten known `rdna2` SPIR-V failures. A failure in a new build still needs comparison with that baseline.
- The default Vulkan smoke sequence has a [reported `IndexedCopyMismatch` failure](https://github.com/iStark/PS5PCEM/commit/c72fd4a73a5b1679226b5aa0ce8331313edefec0); the isolated COPY_DATA probe passes at `760b225`.
- A reported intermittent Big Helmet Heroes startup fault remains unexplained despite two successful review launches.

See [Game compatibility](https://github.com/iStark/PS5PCEM/wiki/Game-Compatibility) for title-specific limits and the [review record](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/agc-copy-data-review.md) for the latest documented test counts. Post new findings in the [game testing discussion](https://github.com/iStark/PS5PCEM/discussions/3).
