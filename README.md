# Gameplay Tag (`com.air.gameplay-tag`)

[简体中文](README.zh-CN.md)

UE4-style hierarchical gameplay tags: editor tooling, containers, queries, and `GameObject` components.

**Layer:** standalone domain package — does not depend on `com.air.unity-game-core`, `com.air.game-core`, or `com.air.unity-ui`.

## Install

```json
"com.air.gameplay-tag": "file:../CustomPackages/packages/com.air.gameplay-tag"
```

## Quick start

1. Open **Tools → Gameplay Tag Manager**.
2. Click **Create New** and save the asset as **`Assets/Resources/GameplayTagDatabase.asset`** (file name must be `GameplayTagDatabase` so runtime `GameplayTagDatabase.Instance` can load it via `Resources.Load`).
   - Alternative: **Assets → Create → Gameplay → Gameplay Tag Database**, then place the asset under a `Resources/` folder with that name.
3. Add tags in the manager tree (**+ Add Root Tag** / child nodes), then **Save**.
4. Add **`GameplayTagComponent`** to GameObjects and assign tags in the Inspector.

## Related

- Meta repo: [PACKAGE_TAGS.md](../../../.cursor/rules/PACKAGE_TAGS.md) (`domain-gameplay-tag`)
