# 中型功能 RFC 大纲（动机、方案对比、迁移、回滚）

> 中型功能 RFC 大纲（动机、方案对比、迁移、回滚）。

**English：** Outline mid-size feature RFCs: motivation, design options, migration, and rollback — with fill-in questions for engineers. — 主文档见 [README.md](./README.md).

## 这个 skill 做什么

- 你搭中型功能 RFC 骨架，让工程师按结构填空而不散架
- 范围：中型产品/平台功能（非琐事）
- 交付：RFC 大纲 + 方案对比 + 待填问题
- 触发词：RFC outline, design doc outline, feature RFC, technical proposal skeleton.

## 安装

上传到 GitHub 后：

```bash
npx skills add <github-user>/<repo> --skill rfc-outline
```

本地 monorepo：让 Agent 读取 `skills/rfc-outline/`（本目录）。

## 选项

| 选项 | 取值 | 默认 |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `scale` | `small` · `mid` · `large` | `mid` |
| `fill` | `skeleton` · `partial` · `draft` | `partial` |
| `include` | `migration` · `rollback` · `security` · `all` | `all` |
| `compare_n` | `2` · `3` · `4` | `3` |

运行时输出语言跟随 `lang`（默认 **en**）。公开文档仍以英文 README 为主。

## 何时用

**用**

- Cross-team feature needing review
- Migration / dual-run design
- Rollback & risk planning

**不用**

- Trivial bugfix writeup
- Marketing PRD fluff
- Full code + tests delivery

## 交付物

RFC 大纲 + 方案对比 + 待填问题

完整工作流、硬性限制与质检见 [`SKILL.md`](./SKILL.md)。

## 示例

若 monorepo 中有样例：`../../output/samples/rfc-outline-example-01.md`

## 许可

MIT — 见 [LICENSE](./LICENSE)。
