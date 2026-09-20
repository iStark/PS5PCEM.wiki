# Building from source

These instructions target **Windows x64** and the source baseline documented on the [Home page](https://github.com/iStark/PS5PCEM/wiki/Home).

## Tools

- [Git for Windows](https://git-scm.com/install/windows).
- **[Zig 0.16.0](https://ziglang.org/download/#release-0.16.0)**. Extract the Windows x86-64 archive and add its directory to `PATH`. Use the tested compiler version rather than a nightly build.
- Internet access for the first dependency download.
- A Vulkan-capable driver to run the renderer or games. The Vulkan SDK is optional for ordinary compilation.

Confirm the tools in a new PowerShell window:

```powershell
git --version
zig version
```

`zig version` should report `0.16.0`. The [package manifest](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/build.zig.zon) pins LibAtrac9, minimp3, FAAD2 and Opus dependencies. Zig fetches them during the build; no manual source copying or submodule initialization is needed. Zig compiles the bundled C dependencies as part of the build.

## Clone and build

```powershell
git clone https://github.com/iStark/PS5PCEM.git
Set-Location PS5PCEM
git rev-parse --short HEAD
zig build build-game-run build-launcher -Doptimize=ReleaseFast
.\zig-out\bin\ps5pcem.exe
```

The two build steps produce `zig-out/bin/game-run.exe` and `zig-out/bin/ps5pcem.exe`. Building only the runner is also supported:

```powershell
zig build build-game-run -Doptimize=ReleaseFast
```

Use **ReleaseFast** for performance comparisons. The default is **ReleaseSafe**, which retains safety checks; **Debug** is useful for debugging and can be much slower. Keep optimization mode consistent between benchmark runs. A first build can take several minutes, particularly during shader-translator compilation; network downloads and disk speed also affect setup time.

The default x86-64 CPU target is `x86_64_v3`. Custom `-Dcpu=` targets affect portability. Changing the CPU target is not a substitute for support for the instructions used by a particular guest title.

## Verify a build

```powershell
# Unit and integration tests
zig build test --summary all

# Compile the check targets without running their tests
zig build check

# Isolated real-Vulkan COPY_DATA probe on current main
zig build vulkan-smoke -Doptimize=ReleaseFast -- --copy-data
```

At baseline `760b225`, the full suite reported **1263/1274 passed, one skipped and ten failed**. HLE passed 461/461 and GPU passed 208/208. The ten failures were existing `rdna2` SPIR-V tests, with an existing allocator-leak report in that module. Compare failure names and your commit before deciding whether a failure is new. The [review record](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/agc-copy-data-review.md) contains the exact scope of validation. These numbers will change as development continues.

The isolated probe passes at that baseline. The broader default `vulkan-smoke` sequence has a [reported `IndexedCopyMismatch` failure](https://github.com/iStark/PS5PCEM/commit/c72fd4a73a5b1679226b5aa0ce8331313edefec0); a successful isolated probe does not certify the entire graphics backend or game compatibility.

## Update a checkout

Stop any running game, review `git status`, and preserve your local work before updating. For a clean checkout:

```powershell
git pull --ff-only
git rev-parse --short HEAD
zig build build-game-run build-launcher -Doptimize=ReleaseFast
```

For an exact historical build, use a separate checkout or branch at the release tag or commit of interest. Keep its executable, settings and result logs identifiable. The compiler version required by an older revision may differ.

## Optional developer tools

The [LunarG Vulkan SDK](https://vulkan.lunarg.com/sdk/home) provides validation and inspection tools. FFmpeg/FFprobe are runtime dependencies for some media paths. Inno Setup and signing tools belong to the release packaging workflow, not to a normal local runner build. See [build and packaging documentation](https://github.com/iStark/PS5PCEM/blob/main/docs/getting-started.md).

For shader/module inspection, use `zig build --help` to see `module-info`, `graph-info`, `pm4-dump` and other targets. Some tooling can be built for Linux/macOS; direct native guest execution currently requires Windows x64.
