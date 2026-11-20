> **Language:** **English** | [简体中文](Home-zh_CN)

# Welcome to the Archogenum Addition Wiki

**Archogenum Addition** (`archogenum_addition`) is an expansion, bug-fix, and modpack-scripting addon for **Archogenum** (Minecraft 1.20.1 Forge).

## Pages
- **[KubeJS Integration Guide](KubeJS-Guide)** — Register custom Traits, Genes, Genomes, and Gene Tags, listen to runtime events, use `ArchogenumJS` helpers, and hot-reload with `/genereload`.
- **[KubeJS 兼容教程（简体中文）](KubeJS-Guide-zh_CN)** — 中文完整指南。

## Quick Reference
- **Required Dependencies**: `Archogenum`, `Fragmentum`
- **Optional Integrations**: `JEI`, `KubeJS`, `Curios`, `Sophisticated Backpacks`, `Refined Storage`
- **Commands**:
  - `/genereload` (alias `/genecore reload`, OP 2) — Instantly hot-reloads KubeJS `server_scripts` Traits, Genes, Genomes, Gene Tags, and dynamic translations without running `/reload`.
  - `/genetutorial` (client-side, no OP required) — Opens the interactive Xenofruit assembly & synthesis demo.
- **Key Config Toggles** (`config/archogenum_addition-common.toml`):
  - `consume_echo_shard_on_extract = false`
  - `enable_split_combat_complexity = false`
  - `enable_curios_plasmid_slot = false`
