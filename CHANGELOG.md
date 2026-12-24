# Changelog

All notable changes to **Jan's Signs on Slabs** will be documented in this file.

## [1.0.2] - 2026-12-24
### Added
- **Fabric 1.20.4 Support:** Added full support for **Fabric 1.20.4** (`jans-signs-on-slabs-Fabric-1.20.4-1.0.2.jar`) with zero external dependencies (no Fabric API required).
- **Multi-Loader Repository Structure:** Organized Forge and Fabric builds into dedicated subprojects (`Jans-Signs-on-Slabs-Forge-1.20.4` and `Jans-Signs-on-Slabs-Fabric-1.20.4`).
- **Clean Forge Startup:** Added `pack.mcmeta` (`pack_format: 22`) so Forge 1.20.4 loads the mod cleanly without a `ResourcePackInfo` warning screen.

### Changed
- Standardized the main mod icon (`icon.png`) across all platforms.

## [1.0.1] - 2026-12-23
### Fixed
- Fixed Mixin target method signature for `SignRenderer.render(...)` in Minecraft 1.20.4.

## [1.0.0] - 2026-12-23
### Added
- Initial release for **Minecraft Forge 1.20.4**: lowers standing signs placed on bottom slabs by `0.5` blocks on the client side.
