[English](README.md) | [简体中文](README.zh-CN.md)

# xxsx-mc-smart-core

**xxsx Smart Core** — Multi-version Minecraft client/server AI assistant mod with optional PMX/OBJ voxel building extension (`xxsx_builder`).

## Supported Versions

| Minecraft | Loader | Mod Version | Notes |
| --- | --- | --- | --- |
| MC 1.20.1 | Forge 47.2.0+ | `v1.1.1` | Dual-jar split (`xxsx_mc_smart_core` + optional `xxsx_builder`) |
| MC 1.21.1 | NeoForge 21.1.138 | `v1.1.1` | Dual-jar split + built-in free Kilo fallback chain |
| MC 1.21.11 | NeoForge 21.11.42 | `v1.1.2` | Dual-jar split + built-in free Kilo fallback chain |
| MC 26.1.2 | NeoForge 26.1.2.124 | `v1.1.13` | Smart Core + matching optional builder jar (JPMS split-package fixed) |
| MC 26.2 | NeoForge 26.2.0.7-beta | `v1.1.12` | Smart Core + matching optional builder jar |

All modules share `common/` source code and default to the built-in free Kilo model chain (`Beam -> Auto -> Flint`, no API key required, IP rate-limited), or any custom OpenAI-compatible API configured per player.

## Key Features

- **Natural-Language Chat & Commands (`/ai <message>`)**: Language-adaptive Chinese/English replies, persistent per-player sessions, context compression, `[CMD]` execution with `/ai y` confirmation for state-changing commands, `[QUERY]` runtime registry/recipe/world inspection, and `[KNOWLEDGE]` lookup.
- **Ecosystem Action Catalog**: Queries Curios, Void Terminal, Earth Human, Earth Industry, Arcana, and JEI entrypoints.
- **PMX/OBJ Voxel Building (`/ai build <path>`, optional `xxsx_builder`)**: Binary PMX 2.0 + OBJ parsing, per-voxel barycentric UV texture sampling (PNG/TGA), 2×2×2 supersampling anti-aliasing, CIELAB 107-block color matching, floating-point scale multipliers, and async ForkJoinPool + tick-paced block placement.
- **Configuration**: `config/xxsx_mc_smart_core-common.toml` (AI provider, session/context limits, build speed, safety confirmation, and Nihility Terminal protection rules).

## Governance & Compliance

- [NOTICE.md](./NOTICE.md) — Original authorship, public references & non-affiliation notice
- [CONTRIBUTING.md](./CONTRIBUTING.md) — Contribution & bilingual documentation guidelines
- [SECURITY.md](./SECURITY.md) — Security policy & issue reporting
- [CHANGELOG.md](./CHANGELOG.md) — Version history
- [LICENSE](./LICENSE) — Project License (see LICENSE)
