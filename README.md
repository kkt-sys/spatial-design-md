<div align="center">

# spatial-design-md

### 给 AI Agent 读的环境设计展示规范
### A DESIGN.md spec for spatial-design presentation pages

![Spec](https://img.shields.io/badge/Spec-DESIGN.md-7C5CFF?style=for-the-badge)
![Agent](https://img.shields.io/badge/For-AI_Agents-12161A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge)

</div>

---

## Why / 为什么

AI 生成的方案展示页千篇一律：Hero + 三卡片 + 价格表。那是 SaaS 落地页，不是空间叙事。

环境设计师讲方案的顺序是：**在哪里 → 人怎么走 → 什么感觉**。这份规范把这个顺序写成 Agent 能执行的硬规则：章节次序、视觉令牌、数字纪律、验收清单。

AI-generated presentation pages all look like SaaS landing pages. Spatial designers argue in a different order: **where it is → how people move → what it feels like**. This spec turns that order into executable rules for agents.

## What's inside / 内容

| File | What |
|------|------|
| [`DESIGN.md`](./DESIGN.md) | 规范本体：结构、令牌、Agent 硬规则、提示词模板、验收清单 |
| [`examples/graduation-design/`](./examples/graduation-design/) | 真实案例：毕业设计嵌入式口袋公园，案例四段式 + 三方案对比表 |
| [`examples/conch-museum/`](./examples/conch-museum/) | 概念案例：贝壳博物馆，旧仓库螺旋改造 |

## Quick start / 快速开始

把 `DESIGN.md` 丢给你的 Agent，然后：

```text
Read DESIGN.md. Generate a presentation page for [project name].
Site: [location type + constraints]. Concept: [one sentence].
Circulation: [entry → ... → exit]. Materials: [list].
Data: [real numbers only, TBD where unknown].
Follow the section order, tokens, and agent rules exactly.
Output a single self-contained HTML file.
```

## Core rules / 核心规则

1. **Space first** — where / movement / feeling, in that order
2. **No SaaS layout** — no feature cards, no pricing, no FAQ
3. **Real numbers only** — unknowns are `TBD`, never fabricated
4. **Palette discipline** — graphite / titanium / bone / teal; violet marks AI content only
5. **Diagrams over decoration** — circulation and section beat stock imagery
6. **One concept sentence** — if it needs two, the design isn't clear yet

## Roadmap

- [ ] Figma MCP 适配层（规范 → Figma 变量）
- [ ] 更多真实案例（展板、竞赛、文创）
- [ ] 规范校验脚本（自动检查章节与令牌）

---

<div align="center">

*Design is how it works in space. Agent is how it works for you.*

**Kevin-Duo** · Environmental Design × AI Agent × Creative Technology

</div>
