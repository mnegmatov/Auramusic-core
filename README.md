# AURA Music Core

Core modules for [AURA Music](https://github.com/mnegmatov/Auramusic), an independent iOS-focused derivative of SimpMusic. This repository is consumed as a pinned Git submodule by the application.

AURA-specific changes focus on iOS playback-state handling, audio cache performance, offline queue recovery, Low Power Mode behavior, lock-screen metadata and reduced optional integration overhead. The original Core architecture, Git history and attribution are preserved.

## Build and development

Clone the [application repository](https://github.com/mnegmatov/Auramusic) recursively, then follow its iOS build instructions. The parent repository pins the tested Core revision; do not assume that the latest Core commit is automatically incorporated.

For bugs and feature requests, specify both application and Core commit IDs. See the parent project's [contribution guidance](https://github.com/mnegmatov/Auramusic/blob/aura-ios-optimization/CONTRIBUTING.md) and [security policy](https://github.com/mnegmatov/Auramusic/blob/aura-ios-optimization/SECURITY.md).

## Status

Development preview. Physical-device performance, long-running memory use and comprehensive playback regression testing remain pending.

## License and credits

[GPL v3.0 with additional terms under Section 7](LICENSE), including required notices and the upstream AI training notice. Preserve original copyright and attribution.

Based on SimpMusic by maxrave-dev - https://github.com/maxrave-dev/SimpMusic

[Compare the AURA Core changes with the original baseline](https://github.com/mnegmatov/Auramusic-core/compare/c0957c67b548ef8e46e2b64f7bdc3c723173d047...64e624b5346e9763d625a4a1c3c9583bb03f17f3).
