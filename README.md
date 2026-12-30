# today-explainer-video

```yaml
skill: explainer-video
repo: https://github.com/AlibabaDamo888/today-explainer-video
for: Today (todayai.cn) local skill
category: video
what: "N 秒解说视频：从一句话需求到可拍的脚本+分镜——钩子、痛点、怎么工作、证据、收尾，逐镜标时长/画面/旁白/屏幕文字，对齐口播。"
use_when:
  - "「做一个 30 秒的解释视频」「把这个产品讲清楚拍成短片」"
  - "「写个 explainer 脚本」"
not_for:
  - "长纪录片"
  - "只给一个标题不做分镜"
triggers:
  - "做个解说视频"
  - "30 秒解释视频"
  - "写个 explainer 脚本"
  - "分镜怎么写"
skill_path: ~/.today/skills/user/explainer-video/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-explainer-video.git ~/.today/skills/user/explainer-video
commands:
  - "读 references/upstream-skill.md 的完整流程（iart-ai/motion-skills）"
input: "一个动画需求（主题、时长、比例、素材"
output: "N 秒脚本 + 逐镜分镜表"
runtime: "纯提示词 + HTML/CSS/JS 模板；scripts/ 为 ffmpeg 校验工具（contact-sheet.sh、probe-mp4.sh 可跑；seek-shot.sh 要 Playwright）"
upstream: https://github.com/iart-ai/motion-skills
upstream_stars: "3,832"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)（2026-12-28：3,832 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-explainer-video.git ~/.today/skills/user/explainer-video
```

说「做一个 30 秒的 explainer，讲我们的记账 App 怎么自动分类」。

## 实测（2026-12-28，Today Linux 沙箱）

`scripts/contact-sheet.sh`、`scripts/probe-mp4.sh` 实测通过；脚本产出以文字分镜为主。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/script-to-screen-workflow.md
references/upstream-skill.md
scripts/README.md
scripts/contact-sheet.sh
scripts/probe-mp4.sh
scripts/seek-shot.sh
```

## 致谢

- 上游：[iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)

## 许可证

MIT，见 `LICENSE`。
