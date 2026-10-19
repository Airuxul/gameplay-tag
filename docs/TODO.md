# TODO — `com.air.gameplay-tag`

**Last Updated:** 2026-06-03 · **Owner:** package maintainers · **Scope:** gameplay-tag domain follow-ups (English)

> **User doc (Chinese):** [../TODO.zh-CN.md](../TODO.zh-CN.md)

> **Boundary:** Tag hierarchy, database, containers/queries, scene component, editor manager.  
> **Out of scope:** `GameRuntime`, UI framework, connector, entity/command stacks.  
> **Meta rollup:** [AirUnityPackage `docs/TODO_ROADMAP.md`](https://github.com/Airuxul/AirUnityPackage/blob/main/docs/TODO_ROADMAP.md)

## Capability baseline

- `GameplayTag` matching (exact + parent), `GameplayTagContainer`, `GameplayTagQuery`
- `GameplayTagDatabase` ScriptableObject + Resources singleton
- `GameplayTagComponent` on `GameObject`
- Editor: Tag Manager (UI Toolkit), property drawers, rename/add/remove

## TODO

| ID | Pri | Title | Description |
|----|-----|-------|-------------|
| GT-01 | P0 | Rename → unsaved state | `TagTreeItem.SaveRename` should call `MarkAsModified()`. |
| GT-02 | P0 | Rename/delete propagation | Serialized `tagName` strings in scenes/prefabs not updated on DB rename. |
| GT-03 | P1 | Runtime DB loading strategy | Fail-fast or injectable provider vs silent empty `CreateInstance` fallback. |
| GT-04 | P1 | Optional runtime validation | `IsRegistered` / strip unknown tags when DB present. |
| GT-05 | P1 | Cache `GetAllTags()` | Property drawers call full tree walk every open. |
| GT-06 | P2 | Editor DB source consistency | Drawers use Resources `Instance` vs manager edits selected asset. |
| GT-07 | P2 | `GameplayTagQuery` inspector | No drawer for `And`/`Or`/`Not` trees. |
| GT-08 | P3 | `SaveStatusIndicator` | Remove or wire `NotifySaved`. |
| GT-09 | P3 | `GetTags()` mutability | Return read-only view from `GameplayTagComponent`. |
| GT-10 | P3 | Editor tests | Matching, queries, DB CRUD without game-core harness. |

## Do not assign here

| Topic | Owner package |
|-------|----------------|
| Ability/effect/cooldown systems | Game / feature layer |
| Networking / tag replication | Game / net layer |
| Gameplay events (`EventManager`) | `com.air.game-core`, or game code for its own event ids |
| UI panel flows | `com.air.unity-ui` |
