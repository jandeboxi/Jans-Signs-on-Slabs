# Changelog

All notable changes to **Jan's Signs on Slabs** will be documented in this file.
# Changelog

## [1.0.2] - 2026-12-23
### Fixed
- Added missing `pack.mcmeta` (`pack_format: 22`) so Forge loads the mod cleanly without showing a `ResourcePackInfo` warning on startup.

## [1.0.1] - 2026-12-23
### Fixed
- Fixed JAR packaging and Gradle build configuration so `mods.toml`, mixins, and compiled mod classes are properly bundled into the release JAR.
- Updated output JAR naming to `jans-signs-on-slabs-Forge-1.20.4-1.0.1.jar`.

## [1.0.0] - 2026-12-23
### Added
- Initial release of **Jan's Signs on Slabs** for Minecraft **1.20.4** (Forge).
- Visually lowers standing signs placed on bottom slabs by 0.5 blocks so they sit flush instead of floating.
- Client-side only implementation (works on vanilla and modded servers without server-side installation).
