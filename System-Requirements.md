# System requirements

The software requirements below come from the current code and published packages. The three hardware tiers are **planning estimates**, not measured minimum specifications or promises of a particular frame rate.

## Required platform support

| Component | Requirement |
| --- | --- |
| Operating system | Windows x64. Published packages specify Windows 10 version 2004 or newer; current development testing uses Windows 11. |
| CPU instruction set | **x86-64-v3**, including AVX2, BMI2 and FMA, for the default builds. AVX-512 is not required. Check the actual CPU capabilities rather than its release year. |
| Graphics driver | A working **Vulkan 1.2 or newer** implementation. The renderer also requires timeline semaphores and a graphics/compute queue; windowed output needs presentation and swapchain support. |
| Game content | A complete, decrypted title directory supplied by the user. The emulator does not include game content or console system files. |
| Input | Keyboard or a supported controller. DualSense/DualShock 4 and Xbox-compatible XInput paths are implemented. |

The launcher reports the detected Vulkan adapter and basic readiness. Passing this check does not test every shader or feature used by a game. Linux and macOS builds of individual tools do not currently provide the Windows native guest-execution path. See the [build configuration](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/build.zig), [renderer](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/src/vulkan/backend.zig), and [platform notes](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/architecture/overview.md).

## Approximate hardware tiers

All three tiers must satisfy the platform requirements above.

| Component | Minimum / entry estimate | Mid-range development target | High-end target |
| --- | --- | --- | --- |
| Intended use | Initial experiments and simpler titles | Regular testing, debugging and local builds | More headroom for large scenes, caches and parallel builds |
| CPU | 4 cores / 8 threads with strong per-core performance | 6-8 cores / 12-16 threads | 8-16 modern cores, prioritizing per-core performance as well as throughput |
| System RAM | 16 GB | 32 GB | 64 GB or more |
| Dedicated GPU memory | 4-6 GB | 8-12 GB | 16 GB or more |
| Storage | SSD, with space for the complete game and caches | NVMe SSD preferred | NVMe SSD with ample space for games, build caches and diagnostic captures |

The entry tier has **not** been validated as sufficient for every listed game. The high-end column is not a maximum supported configuration: the project has no published hardware ceiling. Integrated graphics and other GPU/driver combinations need additional community testing; shared graphics memory is not equivalent to the same amount of dedicated VRAM.

Game storage varies by title. For development, reserving roughly **20-30 GB** beyond the game files is a practical initial allowance for Zig, dependencies and build artifacts, rather than a fixed requirement. Repeated builds, retained captures and caches can use substantially more.

## Current reference machine

The September 20 development checks used:

- AMD Ryzen 7 7700, 8 cores / 16 threads.
- 32 GB installed system RAM.
- NVIDIA GeForce RTX 3070 Ti, 8 GB VRAM, driver 595.71.
- Windows 11 Pro, build 26200.
- Zig 0.16.0 and ReleaseFast game-run builds.

This is a tested configuration, not a claim that these exact components are required. A short Big Helmet Heroes menu measurement was **3.48 FPS** after background compilation finished. Other recorded results range from 60 FPS in Dreaming Sarah's opening scene to approximately 0.6 FPS at Ghost of Yotei's difficulty scene. These are different workloads and build-specific observations; see [game compatibility](https://github.com/iStark/PS5PCEM/wiki/Game-Compatibility) and the [menu review](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/agc-copy-data-review.md).

## What additional hardware can help

Strong CPU performance matters for guest execution, command processing and shader translation. More RAM and VRAM provide working-set headroom. An SSD helps loading and cache access. Additional cores can help compilation and concurrent development work.

Current bottlenecks also include incomplete emulation, synchronization, shader translation and resource transfers. A faster GPU alone cannot guarantee playable performance in a title that is currently slow or incomplete.

The **Vulkan SDK is optional** for normal builds and play attempts: the emulator loads Vulkan from the installed graphics driver. Developers can install the [LunarG SDK](https://vulkan.lunarg.com/sdk/home) for validation and diagnostic tools.
