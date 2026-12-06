# DalamudPlugins

个人维护的 FFXIV Dalamud 自定义插件聚合仓库。

## 仓库地址

```text
https://raw.githubusercontent.com/RoefQwQ/DalamudPlugins/main/pluginmaster.json
```

## 当前状态

目前清单为空（待机中），后续有自研或维护中的插件发布时会统一挂载到此入口。

> [!NOTE]
> 原先挂载的 **InventoryTools (中文版)** 已停止维护并从本仓库下线，请前往上游原版 [Critical-Impact/InventoryTools](https://github.com/Critical-Impact/InventoryTools)。已安装的旧版本不会再收到更新，可在插件安装器中卸载或移除旧订阅。

## 使用方法

1. 在游戏内输入 `/xlsettings`，打开 **实验性（Experimental）** 标签页。
2. 在 **自定义插件库（Custom Plugin Repositories）** 中添加上方仓库地址并保存。
3. 打开 `/xlplugins` 即可浏览或更新本仓库当前上架的插件。

## 分发说明

- 本仓库仅负责托管 `pluginmaster.json`（及必要时的发布包附件），可通过 `.github/workflows/sync.yml` 的 `repository_dispatch` 按 `InternalName` 自动新增、更新或下线插件条目。
- 未来上架的插件可能包含公开源码或仅发布二进制的私有源码插件，具体源码与隐私说明会在对应插件条目中标明。
