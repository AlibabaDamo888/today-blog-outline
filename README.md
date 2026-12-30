# today-blog-outline

```yaml
skill: blog-outline
repo: https://github.com/AlibabaDamo888/today-blog-outline
for: Today (todayai.cn) local skill
category: writing
what: "写博客大纲：H2/H3 层级、每节字数目标、竞品缺口、图表与图片插入位、可选 FAQ、内链区。"
use_when:
  - "写稿前先出大纲"
  - "想看竞品没写的缺口有哪些"
  - "规划一篇长文的骨架"
not_for:
  - "要完整简报（用 seo-content-brief）"
  - "已经有大纲要写全文"
triggers:
  - "写个博客大纲"
  - "这篇 H2 H3 怎么排"
  - "先出个 outline"
  - "列下小标题"
skill_path: ~/.today/skills/user/blog-outline/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-blog-outline.git ~/.today/skills/user/blog-outline
commands:
  - "读 references/upstream-skill.md 的完整流程（AgriciDaniel/claude-blog）"
input: "主题、关键词、受众"
output: "Markdown 大纲（含字数、图表位、FAQ、内链区）"
runtime: "纯提示词"
upstream: https://github.com/AgriciDaniel/claude-blog
upstream_stars: "3251"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)（2026-12-28：3251 ★ · MIT · 最近更新 2026-12-15）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-blog-outline.git ~/.today/skills/user/blog-outline
```

「给这个选题出个 H2/H3 大纲，约 2500 字」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)

## 许可证

MIT，见 `LICENSE`。
