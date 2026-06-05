# 待办 — `com.air.gameplay-tag`

**最后更新：** 2026-06-03 · **范围：** Gameplay Tag 领域现有功能的后续优化（中文）

> **职责边界：** 标签层级、数据库、容器/查询、场景组件、编辑器管理器。  
> **不负责：** `GameRuntime`、UI 框架、连接器、实体/命令栈。  
> Agent 英文条目：[`docs/TODO.md`](docs/TODO.md)

## 现有能力概要

- `GameplayTag` 精确/父级匹配，`GameplayTagContainer`、`GameplayTagQuery`
- `GameplayTagDatabase` ScriptableObject + Resources 单例
- `GameplayTagComponent` 挂于 `GameObject`
- 编辑器：标签管理器（UI Toolkit）、属性绘制器、增删改重命名

## 待办列表

| ID | 优先级 | 标题 | 说明 |
|----|--------|------|------|
| GT-01 | P0 | 重命名未标脏 | `SaveRename` 后应 `MarkAsModified()`。 |
| GT-02 | P0 | 重命名/删除传播 | 场景/预制体序列化字符串未随数据库重命名更新。 |
| GT-03 | P1 | 运行时库加载策略 | 失败快速或注入式提供方，避免静默空库。 |
| GT-04 | P1 | 运行时可选校验 | `IsRegistered`、剥离未知标签。 |
| GT-05 | P1 | 缓存 `GetAllTags()` | 属性面板避免每次全树遍历。 |
| GT-06 | P2 | 编辑器数据源一致 | 绘制器用 Resources `Instance` vs 管理器编辑选中资产。 |
| GT-07 | P2 | Query 检视器 | `And`/`Or`/`Not` 树无专用绘制器。 |
| GT-08 | P3 | `SaveStatusIndicator` | 删除或接通 `NotifySaved`。 |
| GT-09 | P3 | `GetTags()` 可变性 | 返回只读视图。 |
| GT-10 | P3 | 编辑器测试 | 匹配、查询、CRUD，不依赖 game-core 测试架。 |

## 请勿在本包实现

| 主题 | 归属 |
|------|------|
| 技能/效果/冷却系统 | 游戏/功能层 |
| 网络同步 | 游戏/网络层 |
| 玩法事件总线 | `com.air.unity-game-core` 或游戏代码 |
| UI 面板流程 | `com.air.unity-ui` |
