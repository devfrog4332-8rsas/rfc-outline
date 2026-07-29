# RFC Outline

> Outline mid-size feature RFCs: motivation, design options, migration, and rollback — with fill-in questions for engineers.

**中文简介：** 中型功能 RFC 大纲（动机、方案对比、迁移、回滚）。 — 详见 [README.zh.md](./README.zh.md).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

## What this skill does

- You scaffold mid-size feature RFCs engineers can fill without losing structure
- Scope: Mid-size product/platform features (not tiny chores)
- Deliverable: RFC outline + option matrix + open questions
- Triggers: RFC outline, design doc outline, feature RFC, technical proposal skeleton.

## Install

After this package is on GitHub:

```bash
npx skills add <github-user>/<repo> --skill rfc-outline
```

Local monorepo: point your agent at `skills/rfc-outline/` (this folder).

## Options

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `scale` | `small` · `mid` · `large` | `mid` |
| `fill` | `skeleton` · `partial` · `draft` | `partial` |
| `include` | `migration` · `rollback` · `security` · `all` | `all` |
| `compare_n` | `2` · `3` · `4` | `3` |

Runtime output language follows `lang` (default **en**). Skill docs stay EN-primary.

## When to use

| Use | Don't |
|-----|--------|
| (see bullets) | (see bullets) |

**Use**

- Cross-team feature needing review
- Migration / dual-run design
- Rollback & risk planning

**Don't**

- Trivial bugfix writeup
- Marketing PRD fluff
- Full code + tests delivery

## Deliverable

RFC outline + option matrix + open questions

Full workflow, hard rules, and QA: see [`SKILL.md`](./SKILL.md).

## Example

Monorepo sample (if present): `../../output/samples/rfc-outline-example-01.md`

## License

MIT — see [LICENSE](./LICENSE).
