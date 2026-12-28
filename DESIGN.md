# DESIGN.md — Spatial Design Presentation Spec

> 一份给 AI Agent 读的设计规范：让 Agent 按环境设计师的逻辑生成方案展示页，而不是套通用网页模板。
> A design spec for AI agents: generate spatial-design presentation pages the way an environmental designer thinks, not like a generic landing page.

## 1. Core Principle / 核心原则

**Space first, decoration last.** Every page answers three questions in order:

1. **Where is it?** — site, context, constraints （场地与语境）
2. **How do people move through it?** — circulation, sequence, thresholds （流线与序列）
3. **What does it feel like?** — material, light, scale （材料、光线、尺度）

If a section answers none of these, delete it.

## 2. Page Structure / 页面结构

A compliant page MUST contain, in this order:

| # | Section | Purpose | Required content |
|---|---------|---------|------------------|
| 1 | Hero | Identity in one screen | Project name (EN + 中文）, one-line concept, full-bleed visual |
| 2 | Site / 场地 | Context before form | Location type, existing conditions, constraints |
| 3 | Concept / 概念 | The one idea | Single metaphor or rule that generates the whole design |
| 4 | Circulation / 流线 | Movement narrative | Entry → sequence → climax → exit, as a diagram or numbered path |
| 5 | Material & Light / 材料与光 | Atmosphere evidence | Palette with hex codes, material list, daylight strategy |
| 6 | Data / 数据 | Proof, not adjectives | Areas, capacities, ratios — real numbers only |
| 7 | Footer | Credit | Author, tools, year |

## 3. Visual Tokens / 视觉令牌

```yaml
color:
  ink:        "#12161A"   # Graphite Shadow — primary text / dark ground
  titanium:   "#8A9299"   # Matte Titanium — secondary text, hairlines
  bone:       "#E5E2DC"   # Bone White — light ground
  teal:       "#3B5259"   # Muted Teal — accent, use sparingly (≤10% of surface)
  accent:     "#7C5CFF"   # Agent violet — interactive / AI-generated markers only
type:
  display:    "serif or high-contrast sans, tight tracking, large scale jumps (≥3x body)"
  body:       "neutral sans, 16–18px, line-height 1.7, max measure 65ch"
  caption:    "mono, uppercase, letter-spacing 0.12em, 11–12px"
space:
  unit:       "8px"
  section-gap:"clamp(80px, 12vw, 160px)"
  radius:     "2px max — architecture is orthogonal; no pill buttons"
motion:
  rule:       "slow reveals only (600–900ms ease-out); no bounce, no parallax gimmicks"
  metaphor:   "camera dolly, not slot machine"
```

## 4. Rules for Agents / 给 Agent 的硬规则

1. **No generic SaaS layout.** No hero + 3 feature cards + pricing + FAQ. This is a spatial narrative, not a product funnel.
2. **Numbers must be real.** Never invent areas, budgets, or capacities. Mark unknowns as `TBD`, never fabricate.
3. **Palette discipline.** Use the tokens above. Accent violet marks AI-generated content only.
4. **Bilingual labels.** Section titles in English + 中文. Body copy in the user's language.
5. **Diagrams over decoration.** Circulation, section, and axonometric diagrams beat stock imagery.
6. **Imperfection is evidence.** Renders and photos keep natural asymmetry, real light, believable wear. No plastic perfection.
7. **One concept sentence.** If the concept needs two sentences, the design isn't clear yet — say so.

## 5. Prompt Template / 提示词模板

```text
Read DESIGN.md. Generate a presentation page for [project name].
Site: [location type + constraints]. Concept: [one sentence].
Circulation: [entry → ... → exit]. Materials: [list].
Data: [real numbers only, TBD where unknown].
Follow the section order, tokens, and agent rules exactly.
Output a single self-contained HTML file.
```

## 6. Checklist / 验收清单

- [ ] Three questions answered in order (where / movement / feeling)
- [ ] Concept fits in one sentence
- [ ] Every number is real or marked TBD
- [ ] Accent ≤10% of surface, violet only on AI markers
- [ ] No SaaS sections, no pill buttons, no bounce motion
- [ ] Bilingual section titles

---

*Spec v0.1 — by Kevin-Duo. MIT.*

## 7. Case Study Pattern / 案例调研模式

Distilled from real graduation-design case research. Every precedent case MUST be
presented in exactly four beats — no free-form praise:

1. **概况 Context** — location, era, designer, scale (real numbers)
2. **核心问题 Core problem** — the specific, pointable defect
3. **设计策略 Strategy** — what was actually done, verb first
4. **人本落点 Human landing** — whose daily life changed, and how you can tell

End a case set with a **comparison table** （方向 / 案例 / 核心问题 / 设计策略 / 人本落点）.
A case without a human landing is decoration; cut it.
