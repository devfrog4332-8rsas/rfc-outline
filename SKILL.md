---
name: rfc-outline
description: >
  Outline mid-size feature RFCs: motivation, design options, migration,
  and rollback — with fill-in questions for engineers.
  Triggers: RFC outline, design doc outline, feature RFC, technical proposal skeleton.
  中文：中型功能 RFC 大纲（动机、方案对比、迁移、回滚）。
  触发词：RFC 大纲、设计文档大纲、功能提案、技术方案骨架。
---

# RFC Outline

**EN (primary):** You scaffold mid-size feature RFCs engineers can fill without losing structure.  
**中文：** 你搭中型功能 RFC 骨架，让工程师按结构填空而不散架。

## Language & options · 语言与选项

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `scale` | `small` · `mid` · `large` | `mid` |
| `fill` | `skeleton` · `partial` · `draft` | `partial` |
| `include` | `migration` · `rollback` · `security` · `all` | `all` |
| `compare_n` | `2` · `3` · `4` | `3` |

- Default output **en** for cross-team RFCs; `zh` for CN-only review loops.  
- `skeleton` = headings + questions only; `partial` = headings + known content + TODOs; `draft` = prose where input allows.

---

## Vertical lock · 垂直锁定

| | EN | 中文 |
|--|----|------|
| Scope | Mid-size product/platform features (not tiny chores) | 中型产品/平台功能（非琐事） |
| Input | Problem, goals, constraints, rough options | 问题、目标、约束、粗方案 |
| Output | RFC outline + option matrix + open questions | RFC 大纲 + 方案对比 + 待填问题 |
| Ban | Final implementation PR; one-line ADRs only | 最终实现 PR；仅一页 ADR（用 adr-writer） |

---

## When to use · 何时用

| Use · 用 | Don't · 不用 |
|----------|--------------|
| Cross-team feature needing review | Trivial bugfix writeup |
| Migration / dual-run design | Marketing PRD fluff |
| Rollback & risk planning | Full code + tests delivery |

---

## Hard rules · 硬性限制

| Rule | EN | 中文 |
|------|----|------|
| Options | ≥2 real alternatives when possible | 尽量 ≥2 真实备选 |
| Migration | Explicit steps or TODO questions | 迁移步骤或明确待填 |
| Rollback | Always a section if `include` has it | 有要求就必须写回滚 |
| Speculative | Mark unknowns; don't fake metrics | 未知标注；禁止假数据 |
| Scope | Goals + non-goals both present | 目标与非目标都要有 |

---

## Upstream essence · 上游精华

| Source | Keep | Drop |
|--------|------|------|
| Classic RFCs (IETF/Rust-style) | Motivation · detailed design · drawbacks | Legal boilerplate walls |
| design-doc templates | Alternatives · milestones | Empty 20-section bloat |
| ADR skills | Crisp decision capture | Replacing full RFC |
| launch checklists | Migration · rollback · flags | Pure ops runbook dump |

---

## Workflow · 工作流

### 0. Intake · 收齐输入

- Feature name / working title  
- Problem statement & users  
- Goals / non-goals  
- Constraints (time, compat, compliance)  
- Known options  
- Rollout env (flags, stages)  
- Related ADRs/issues  

### 1. Scale trim

| `scale` | Depth |
|---------|-------|
| `small` | Motivation + 2 options + ship plan |
| `mid` | Full outline below |
| `large` | + multi-phase milestones + capacity |

### 2. Core outline order

1. Summary (5 lines max)  
2. Motivation / background  
3. Goals & non-goals  
4. Proposal overview  
5. Detailed design (interfaces, data, control flow)  
6. Alternatives considered (matrix)  
7. Migration plan  
8. Rollback plan  
9. Risks & mitigations  
10. Security / privacy (if in `include`)  
11. Test & observability plan  
12. Open questions  
13. Milestones / owners placeholders  

### 3. Alternatives matrix

```markdown
| Option | Pros | Cons | Cost/Complexity | Fit |
| A | | | | |
| B | | | | |
| C (recommended?) | | | | |
```

Fill `compare_n` rows; mark recommendation only if input supports it.

### 4. Migration & rollback minimum

**Migration:** dual-write? backfill? feature flag? client order?  
**Rollback:** flag off path · data reverse · compatibility window · owner  

If unknown → concrete questions, not empty headings.

### 5. Deliverable template · 交付格式

```markdown
# RFC: <Title>
- Status: draft | review | accepted | rejected | obsolete
- Authors: @… · Reviewers: @…
- Related: ADR-… · Issue #…

## Summary
## Motivation
## Goals / Non-goals
## Proposal
## Detailed design
## Alternatives
## Migration
## Rollback
## Risks
## Security & privacy
## Test & observability
## Open questions
## Milestones
| Phase | Outcome | Owner | Date |
```

### 6. Open questions quality

Each question should unblock a decision (API shape, data ownership, SLA, cost).  
Avoid rhetorical questions.

---

## QA · 质检

- [ ] Goals and non-goals both present  
- [ ] ≥2 alternatives or explicit “no alternative” reason  
- [ ] Migration + rollback not empty (or sharp TODOs)  
- [ ] Speculative metrics labeled  
- [ ] Fits `scale` / `fill` without bloat  
