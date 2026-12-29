# 更新日志

本文件记录 `dsh-network-engineer` 的版本变更，版本号与 `package.json` 的 `version` 保持一致。

## [Unreleased]

- 新增 `SCOPE.md`：明确知识库准入标准、拒绝范围与「待核实区」升降级规则。
- 新增 `CHANGELOG.md`：建立版本变更记录。
- 将 `verified: medium` 的 `kb/dptech/` 显式划为「待核实区（provisional）」，同步更新 `kb/README.md` 与 `skills/network-command-kb/SKILL.md` 的检索和使用约束。

## [0.2.0] - 2026-10-24

- `a39d3ad` feat(kb)：新增思科 IOS / IOS XE 文档，扩展至 5 厂商 40 篇。

## [0.1.1] - 2026-10-19

- `b046aae` chore：忽略 npm lockfile（作为发布库）。

## [0.1.0] - 2026-10-16

- `392212e` feat：`dsh-network-engineer` v0.1.0，网络工程师助手预设 + 四厂商命令知识库（32 篇）。
- Persona v2（2026-10-15 整理）：移除提示词中的命令表与路由优先级数值，知识库成为命令语法的唯一事实源；增加概念问题快路径、并行读取与输出约束。
