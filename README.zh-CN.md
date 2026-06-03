# Gameplay Tag（`com.air.gameplay-tag`）

[English](README.md)

UE4 风格分层 Gameplay Tag：编辑器工具、容器、查询与 `GameObject` 组件。

**分层：** 独立域包，不依赖 `com.air.unity-game-core`、`com.air.game-core` 或 `com.air.unity-ui`。

## 安装

```json
"com.air.gameplay-tag": "file:../CustomPackages/packages/com.air.gameplay-tag"
```

## 快速开始

1. 打开 **Tools → Gameplay Tag Manager**（Gameplay 标签管理器）。
2. 点击 **Create New**，将资源保存为 **`Assets/Resources/GameplayTagDatabase.asset`**（文件名须为 `GameplayTagDatabase`，运行时 `GameplayTagDatabase.Instance` 才能通过 `Resources.Load` 加载）。
   - 也可：**Assets → Create → Gameplay → Gameplay Tag Database**，再把资源放到 `Resources/` 下并保持上述文件名。
3. 在管理器树中 **+ Add Root Tag** 添加标签，编辑后点击 **Save** 保存。
4. 在 GameObject 上添加 **`GameplayTagComponent`**，在 Inspector 中配置标签。

## 相关

- 元仓库：[PACKAGE_TAGS.md](../../../.cursor/rules/PACKAGE_TAGS.md)（`domain-gameplay-tag`）
