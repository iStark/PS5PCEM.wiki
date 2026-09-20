# Architecture

PS5PCEM combines native guest execution with emulation of the surrounding system services and graphics interfaces. This page is an orientation for contributors; the repository's architecture documents contain the detailed implementation notes.

| Layer | Responsibility | Documentation |
| --- | --- | --- |
| Loader and memory | Read ELF/decrypted SELF modules, relocate/link them, and manage guest address mappings | [Loader](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/loader.md), [Memory](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/memory.md) |
| CPU and runtime | Enter guest x86-64 code on Windows, establish execution context, and manage runtime lifetime | [CPU](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/cpu.md), [Runtime](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/runtime.md) |
| HLE | Implement guest-facing kernel, file, input, audio, savedata and other services | [HLE](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/hle.md) |
| AGC and GPU command processing | Register graphics exports, construct/decode command packets, track graphics state, and schedule work | [GPU](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/gpu.md) |
| RDNA2 translation | Decode guest shader instructions and translate supported behavior into SPIR-V | [RDNA2](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/rdna2.md) |
| Vulkan backend | Create pipelines/resources, preserve memory visibility, execute rendering and present frames | [Vulkan](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/vulkan.md) |
| Diagnostics and tools | Inspect modules/shaders/command streams and report faults | [Diagnostics](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/diagnostics.md) |

For an overall module map and executable list, see the [architecture overview](https://github.com/iStark/PS5PCEM/blob/main/docs/architecture/overview.md).

## Contributing a graphics implementation

An exported function returning success does not establish that its operation is implemented. For a graphics command, check the entire path: export resolution, guest ABI, writer and size query, packet decoding, execution, synchronization, and use of the result by a later command.

Test exports through the full registration path so duplicate NIDs cannot hide an implementation. Match writer and size-query units. Include malformed inputs and meaningful boundary cases. For GPU memory operations, a CPU-only test cannot establish visibility of pending GPU writes; use a real-backend probe where applicable.

The [COPY_DATA review](https://github.com/iStark/PS5PCEM/blob/760b22557ab6716471195d686b8e0677c347593d/docs/agc-copy-data-review.md) illustrates this: selector decoding and stale snapshot reads needed corrections after the initial implementation, while a menu test alone did not exercise the new command.

Independent emulator implementations and public hardware documentation are useful comparison sources. Their behavior still needs verification against this project's guest ABI, execution model and tests.

## Current implementation scope

Use [Implementation status](https://github.com/iStark/PS5PCEM/blob/main/docs/implementation-status.md) for subsystem coverage and [Game compatibility](https://github.com/iStark/PS5PCEM/wiki/Game-Compatibility) for observed title behavior. These answer different questions: reaching one game scene does not prove that every service or rendering feature works.

For local work, start with [Building from source](https://github.com/iStark/PS5PCEM/wiki/Building-from-Source), make a focused change, preserve a reproducible baseline, and include relevant tests and game observations with the contribution.
