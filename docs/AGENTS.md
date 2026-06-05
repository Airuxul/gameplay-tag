# AGENTS — `com.air.gameplay-tag`

**Last Updated:** 2026-06-02 · **Scope:** canonical agent entry (this repository)

## User documentation

| File | Language |
|------|----------|
| [README.md](../README.md) | English |
| [README.zh-CN.md](../README.zh-CN.md) | Chinese |
| [TODO.zh-CN.md](../TODO.zh-CN.md) | Chinese backlog — IDs sync with [TODO.md](TODO.md) |

## Agent documentation

| File | Purpose |
|------|---------|
| [AGENTS.md](AGENTS.md) | This file |
| [DOC_GOVERNANCE.md](DOC_GOVERNANCE.md) | Doc workflow for this repo |
| [CHANGELOG_AGENT.md](CHANGELOG_AGENT.md) | Agent change log |
| [TODO.md](TODO.md) | English optimization backlog |
| [TODO.md](TODO.md) | Optimization backlog (existing features; meta [TODO_ROADMAP](https://github.com/Airuxul/AirUnityPackage/blob/main/docs/TODO_ROADMAP.md)) |

## Package role

| Item | Value |
|------|--------|
| Package id | `com.air.gameplay-tag` |
| Layer | Standalone **domain** UPM package |
| Meta index | [AirUnityPackage](https://github.com/Airuxul/AirUnityPackage) (`config/registry.json`) |
| Feature tag | `domain-gameplay-tag` (see meta [PACKAGE_TAGS](https://github.com/Airuxul/AirUnityPackage/blob/main/.cursor/rules/PACKAGE_TAGS.md)) |

**Dependencies:** none on `com.air.unity-game-core`, `com.air.game-core`, or `com.air.unity-ui`. Runtime asmdef has empty `references`.

## Module map

| Path | Responsibility |
|------|----------------|
| `Runtime/GameplayTagDatabase.cs` | ScriptableObject tag tree; `Instance` via `Resources.Load` |
| `Runtime/GameplayTag.cs`, `GameplayTagContainer.cs`, `GameplayTagQuery.cs` | Tag value, sets, query matching |
| `Runtime/GameplayTagComponent.cs` | `GameObject` tag holder |
| `Editor/GameplayTagManagerWindow.cs` | UIToolkit tag editor (`Tools/Gameplay Tag Manager`) |
| `Editor/*PropertyDrawer*.cs`, `GameplayTagDatabaseEditor.cs` | Inspector UX |

## Required reads before doc updates

1. `docs/AGENTS.md`
2. `docs/DOC_GOVERNANCE.md`
3. `README.md`, `README.zh-CN.md`

## Meta repository standards

When editing C# or package layout, also follow (meta repo):

- [C_SHARP_STANDARDS](https://github.com/Airuxul/AirUnityPackage/blob/main/.cursor/rules/C_SHARP_STANDARDS.md)
- [ARCHITECTURE](https://github.com/Airuxul/AirUnityPackage/blob/main/.cursor/rules/PACKAGE_ARCHITECTURE.md)
- [CONSTRAINTS](https://github.com/Airuxul/AirUnityPackage/blob/main/.cursor/rules/PACKAGE_CONSTRAINTS.md)

Use `Runtime/` + `Editor/` only; namespace `Air.GameplayTag` / `Air.GameplayTag.Editor`.

## Runtime database contract

- `GameplayTagDatabase.Instance` loads `Resources/GameplayTagDatabase` (asset file name **`GameplayTagDatabase`**, under any `Resources/` folder).
- Recommended path: `Assets/Resources/GameplayTagDatabase.asset`.
- Editor may host multiple databases; runtime singleton uses the Resources asset only.
