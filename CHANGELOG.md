# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.3.0] - 2026-12-09

### Added

- Support for **Minecraft 26.4**, whose command system requires serializable argument types.

### Changed

- Fabric Loader requirements are now per version and match each version's Fabric API minimum: 0.18.4 for 26.1 and 26.2, 0.19.3 for 26.3 and 0.20.0 for 26.4.
- The 26.4 build uses Stonecutter version gates to keep `GlowCommand` compatible with 26.1–26.3.
- The Java package and Maven group moved from `com.glow.teammates` to `me.znianxgang.glow`.
- The 26.1 build now targets **Minecraft 26.1.2**; only the jar name changes.
- Development builds now use a `-SNAPSHOT` suffix instead of `-dev`.
- `fabric.mod.json` now takes its `minecraft` dependency from a per-version property.
- Build toolchain updated to Gradle **9.9.1**, Fabric Loom **1.19-SNAPSHOT** and Stonecutter **0.10**.

## [1.2.1] - 2026-09-16

### Changed

- Minimum Fabric API for Minecraft 26.3 is now `0.160.5+26.3`, and the 26.3 build targets the final release.

### Fixed

- `locator_bar_teammates_only` now refreshes locator-bar connections for non-player transmitters, including on team changes.

## [1.2.0] - 2026-09-11

### Breaking Changes

- `/teamglow on` and `/teamglow off` are replaced by **`/teamglow toggle`**.
- Bare `/teamglow config` no longer prints the switch list; use **`/teamglow config list`**.
- Setting a switch now uses `/teamglow config set <switch> <value>`.
- `/teamglow status` now reports only the global on/off state.
- Permission nodes were consolidated: `command.on`/`command.off` → `command.toggle` and `command.team.add`/`.remove`/`.list` → `command.team`.
- `/teamglow team list` now requires **OP 2**.
- Minimum Fabric Loader is now **0.19.3** for 26.1–26.3, and minimum Fabric API is `0.155.3+26.1.2`, `0.157.0+26.2` and `0.160.3+26.3`.

### Added

- `/teamglow config list` — every switch with its current value.
- `/teamglow config get <switch>` — the current value of a single switch.
- `/teamglow config reset <switch>` — restore a switch to its default value.
- Support for **Minecraft 26.3**.

### Changed

- Development builds now carry a `-dev` version suffix.

### Fixed

- `/teamglow team add` and `/teamglow team remove` suggestions now narrow as you type.
- Schema-1 config files with a null `config` object are repaired on load instead of skipped.
- Hardened the locator-bar rebuild and non-player glow cleanup against stale levels and disconnecting players.
- An unreadable config file is left untouched instead of being overwritten with defaults, and saves are refused until a restart reads it.
- A config with a newer major `configVersion` now logs a warning instead of being silently rewritten.
- An orphaned `.tmp` file from an interrupted save is removed once at startup.
- The locator-bar rebuild drain is bounded per tick instead of spinning forever.
- The `LICENSE` file is now actually bundled into the jar.

### Performance

- Config-switch changes skip the locator-bar rebuild when the filter is inert.

## [1.1.2] - 2026-08-13

### Fixed

- Teammates now lose their outline immediately when leaving a glowing team.
- Item frames, boats and other non-living entities with vanilla glow are handled correctly when first seen.
- A player joining or leaving a glowing team now sees their own locator bar update immediately.
- Players switching between two glow-enabled teams no longer see everyone on their locator bar.
- The config file path in the server log no longer shows a redundant separator.

### Performance

- Fewer scoreboard lookups and fewer redundant packets per entity update.
- Dimensions with the locator bar game rule disabled skip connection rebuilding.

## [1.1.1] - 2026-08-03

### Changed

- The locator bar now shows only teammates in a glow-enabled team.
- Switch renamed `locator_bar_hide_other_glowing_teams` → `locator_bar_teammates_only`.
- Existing configs migrate automatically on first load.

## [1.1.0] - 2026-08-02

### Added

- Permission nodes for every `/teamglow` command, compatible with LuckPerms.
- **`/teamglow config`** to view and toggle feature switches.
- Server-side translations in English and Simplified Chinese.
- Non-player entity glow for mobs in glowing teams (off by default).
- Locator bar filter that hides glow-enabled teams from each other (off by default).
- Singleplayer and LAN support.

### Fixed

- Config saves failing on Windows when the file was locked.
- Stale settings leaking between worlds from an old config file.
- Already-glowing mobs not clearing when non-player glow is turned off.
- Locator bar filter not resetting when the mod is disabled.
- Wrong "team not found" message when adding an existing team.
- Command changes being silently lost after a failed save.

### Performance

- Reduced packet allocation for glowing entities.
- Faster cleanup when toggling non-player glow.

## [1.0.3] - 2026-08-01

### Fixed

- The glow packet no longer wipes other entity flags.
- Config saves are crash-safe.
- Fixed a rare crash when a player disconnects at the wrong moment.

### Performance

- Reduced per-tick overhead by skipping unnecessary scoreboard lookups.
- Entity data packet processing is roughly 60% lighter per viewer.

## [1.0.2] - 2026-07-31

### Performance

- Glow packets are event-driven and sent only when needed.

## [1.0.1] - 2026-07-30

### Added

- Support for **Minecraft 26.1 and 26.2** from a single codebase via Stonecutter.

## [1.0.0] - 2026-07-28

### Added

- Teammates glow for each other, visible only to members of the same team.
- Fully server-side; no client mod required.
- Built on the vanilla `/team` system.
- `/teamglow` command to control which teams glow.
- Permission-controlled commands (OP level 2).
- Per-world config saved as `glow-my-teammates.json`.
- Does not interfere with vanilla glowing (spectral arrows, potions).
