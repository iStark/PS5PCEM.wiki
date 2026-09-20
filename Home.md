# PS5PCEM Wiki

PS5PCEM is an experimental PlayStation 5 emulator written in Zig, with native x86-64 guest execution, a Vulkan renderer, and a Windows launcher.

Start here to install the emulator, build it locally, check known game results, and report your own tests.

| Guide | What you will find |
| --- | --- |
| [System requirements](https://github.com/iStark/PS5PCEM/wiki/System-Requirements) | Required CPU/OS/Vulkan support, approximate minimum, mid-range and high-end PC configurations, and the development test machine |
| [Getting started](https://github.com/iStark/PS5PCEM/wiki/Getting-Started) | Download, game folders, launching, controls, saves and caches |
| [Building from source](https://github.com/iStark/PS5PCEM/wiki/Building-from-Source) | Git, Zig 0.16.0, dependencies, build commands and verification |
| [Game compatibility](https://github.com/iStark/PS5PCEM/wiki/Game-Compatibility) | Tested games, observed performance and the limits of each result |
| [Testing and bug reports](https://github.com/iStark/PS5PCEM/wiki/Testing-and-Bug-Reports) | Reproducible reports, logs, screenshots and FPS measurements |
| [Troubleshooting](https://github.com/iStark/PS5PCEM/wiki/Troubleshooting) | Startup failures, missing Vulkan support, loading, rendering and input problems |
| [Architecture](https://github.com/iStark/PS5PCEM/wiki/Architecture) | How loading, native execution, HLE, AGC and shader translation fit together |

**Download:** [GitHub releases](https://github.com/iStark/PS5PCEM/releases). The latest published package at this update is **v0.3.1-beta.1**. Development on `main` includes later fixes; a screenshot from `main` is not a promise that an older package behaves identically.

**Share a game test:** [Game testing reports: compatibility, performance, and bugs](https://github.com/iStark/PS5PCEM/discussions/3).

Several games have maintainer-reported completed playthroughs. Other titles currently reach only intros, menus, or partial 3D scenes. Performance and stability vary substantially; use the [compatibility page](https://github.com/iStark/PS5PCEM/wiki/Game-Compatibility) to see the scope of each claim.

This Wiki was checked on **September 20, 2026**, against source baseline [`760b225`](https://github.com/iStark/PS5PCEM/commit/760b22557ab6716471195d686b8e0677c347593d). Historical game reports retain their original limitations. Detailed implementation notes live in the [repository documentation](https://github.com/iStark/PS5PCEM/tree/main/docs).
