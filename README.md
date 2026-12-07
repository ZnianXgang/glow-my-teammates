# Glow My Teammates

> **Teammates glow for each other** — a server-side Fabric mod built on the vanilla `/team` system. No client mod, no custom team management; works on dedicated servers, singleplayer and LAN.

<details>
<summary>💡 What does it look like?</summary>

Members of an enabled team see their teammates outlined in a bright glow from any distance, and nobody else sees a difference. The glow is rendered natively by the game, so every vanilla client supports it.
</details>

## ✨ Features

- **Per-viewer glow** — every player sees only their own teammates glowing.
- **Opt-in per team** — one command enables glow for a team; vanilla behavior is unchanged until then.
- **Mobs can glow too** — with `non_player_glow`, mobs in a glow-enabled team glow for their teammates (off by default).
- **Locator-bar filtering** — viewers in glow-enabled teams can see only their teammates on the locator bar.
- **Fine-grained permissions** — every command gated by a permission node, compatible with LuckPerms.
- **Vanilla-friendly** — the glowing effect and the `Glowing` tag are never touched, and `/team remove` cleans up instantly.

## 📦 Requirements

| | Minecraft 26.1.x | Minecraft 26.2 | Minecraft 26.3 | Minecraft 26.4 |
|---|---|---|---|---|
| Fabric Loader | ≥ 0.18.4 | ≥ 0.18.4 | ≥ 0.19.3 | ≥ 0.20.0 |
| Fabric API | ≥ 0.155.3+26.1.2 | ≥ 0.157.0+26.2 | ≥ 0.160.5+26.3 | ≥ 0.169.1+26.4 |

Each Loader version is the minimum that version's Fabric API build requires; all targets compile for Java 25.

Install like any Fabric mod: drop the jar into `mods/`. **Server-side only**, so vanilla clients can connect as-is; command feedback is translated server-side (English & Simplified Chinese).

## 🚀 Quick start

```
/team add red
/team join red @a
/teamglow team add red
```

Done — members of `red` now glow for each other.

## 🛠️ Commands

Every command is gated by a permission node under `glow-my-teammates.command.*` (LuckPerms-compatible). Without a permission mod, management commands fall back to OP level 2; `/teamglow status` is available to everyone.

| Command | Permission node (fallback) | Description |
|---|---|---|
| `/teamglow status` | `glow-my-teammates.command.status` (all) | Show whether team glow is enabled |
| `/teamglow toggle` | `glow-my-teammates.command.toggle` (OP 2) | Toggle team glow globally |
| `/teamglow team list` | `glow-my-teammates.command.team` (OP 2) | List teams with glow enabled |
| `/teamglow team add <team>` | `glow-my-teammates.command.team` (OP 2) | Enable glow for a team (with autocompletion) |
| `/teamglow team remove <team>` | `glow-my-teammates.command.team` (OP 2) | Disable glow for a team (with autocompletion) |
| `/teamglow config list` | `glow-my-teammates.command.config` (OP 2) | List feature switches and their values |
| `/teamglow config get <switch>` | `glow-my-teammates.command.config` (OP 2) | Show one feature switch |
| `/teamglow config set <switch> <true\|false>` | `glow-my-teammates.command.config` (OP 2) | Set a feature switch |
| `/teamglow config reset <switch>` | `glow-my-teammates.command.config` (OP 2) | Reset a feature switch to its default |

### Feature switches

| Switch | Default | Effect |
|---|---|---|
| `non_player_glow` | `false` | Mobs in a glow-enabled team glow for their teammates. Every dirty entity-data packet then goes through the mod's per-packet path, so keep it off on mob-dense farms. |
| `locator_bar_teammates_only` | `false` | Viewers in a glow-enabled team see only their teammates on the locator bar, including non-player transmitters. Viewers outside such teams are unaffected. |

## ⚙️ Configuration

Stored per world at `<world>/glow-my-teammates.json` (schema `[1, 1]`):

```json
{
  "enabled": true,
  "teams": ["red", "blue"],
  "configVersion": [1, 1],
  "config": {
    "locatorBarTeammatesOnly": false,
    "nonPlayerGlow": false
  }
}
```

- Legacy configs migrate automatically on first load — never edit the file by hand.
- Writes are atomic (temp file + atomic move); a failed write is reported in chat instead of being lost silently.

## 🤔 Behavior notes

- **Vanilla glowing is untouched** — the mod only adds or clears its own bit on top of the server's flags.
- **`/team remove <team>` cleans up immediately** — no stale glow until re-login.
- **No self-glow in third person** — deliberate; players always receive the no-glow variant for themselves.
- **Network footprint** — one extra tiny packet per teammate per data update; on large servers, keep glow enabled only for the teams that need it.

## 🧱 Building from source

Uses [Stonecutter](https://stonecutter.kikugie.dev/) to build all supported versions from one codebase.

```bash
# Dev build (default) — jar version carries a "-SNAPSHOT" suffix
./gradlew build
# Release build — clean version, no suffix
./gradlew build -Prelease
```

Output: `versions/<mc>/build/libs/glow-my-teammates-<version>+<mc>.jar`, e.g. `glow-my-teammates-1.3.0-SNAPSHOT+26.3.jar` or `glow-my-teammates-1.3.0+26.3.jar`. Server-Translations API is bundled, so a single jar is all you need.

## 📋 Changelog

See [CHANGELOG.md](CHANGELOG.md) for release notes and breaking changes.

## 📜 License

CC0-1.0 — do whatever you want with it.
