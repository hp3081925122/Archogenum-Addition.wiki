> **语言 / Language:** [English](Home) | **简体中文**

# 欢迎来到 Archogenum Addition Wiki

**Archogenum Addition**（`archogenum_addition`）是 **Archogenum（太古基因）** 的 1.20.1 Forge 扩展与体验增强附属模组。

## 目录
- **[KubeJS 兼容教程（简体中文）](KubeJS-Guide-zh_CN)** — 使用 KubeJS 注册自定义词条、基因、基因组、基因标签，监听战斗/Tick/采样/合成事件，以及使用 `/genereload` 秒级热重载。
- **[KubeJS Integration Guide (English)](KubeJS-Guide)** — English documentation.

## 速查信息
- **前置依赖**：`Archogenum`、`Fragmentum`
- **可选联动**：`JEI`、`KubeJS`、`Curios`、`Sophisticated Backpacks`、`Refined Storage`
- **内置指令**：
  - `/genereload`（别名 `/genecore reload`，需 OP 2 级）：秒级热重载 `kubejs/server_scripts/` 下的基因、词条、基因组、标签与翻译，无需执行原版 `/reload`。
  - `/genetutorial`（客户端免 OP）：打开内置的异种基因果装配与合成实时演示界面。
- **核心可选开关**（`config/archogenum_addition-common.toml`）：
  - `consume_echo_shard_on_extract = false`（采样/回响攫取是否消耗回响碎片）
  - `enable_split_combat_complexity = false`（是否启用输出/防御双轨复杂度上限）
  - `enable_curios_plasmid_slot = false`（是否启用 Curios 功能基因外载质粒槽）
