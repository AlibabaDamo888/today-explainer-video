---
name: explainer-video
description: "N 秒解说视频：从一句话需求到可拍的脚本+分镜——钩子、痛点、怎么工作、证据、收尾，逐镜标时长/画面/旁白/屏幕文字，对齐口播。用户说「做个解说视频」时用。"
metadata:
  version: "today.1"
  today:
    category: video
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# explainer-video（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「做一个 30 秒的解释视频」「把这个产品讲清楚拍成短片」
- **用**：「写个 explainer 脚本」
- **不用**：长纪录片
- **不用**：只给一个标题不做分镜

## 怎么做

1. 问清时长、受众、平台、要讲清的一件事。
2. 按「钩子（0–3s）→ 问题 → 怎么做 → 证据 → 一句话收尾」出脚本，并标每秒。
3. 分镜表：镜号 | 时长 | 画面 | 旁白（逐字）| 屏幕文字；标出同步点。

## 规则

- 旁白要能念完（中文约 4–5 字/秒）。
- 时长必须卡死到 N 秒；超了砍内容不砍节奏。
- 屏幕文字 ≠ 旁白，字要少。
