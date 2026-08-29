# {{BOOK_TITLE}} — 辨证系统索引 (INDEX)

> 本书由 shennong-distill-skill 蒸馏，产出 **1 个辨证决策系统**（主 SKILL.md + references 知识库 + safety 安全层）。
> 处理时间: {{DATE}}

## 关于这本书

- **作者**: {{AUTHOR}}
- **成书年代**: {{YEAR}}
- **版本**: {{VERSION}}
- **书型**: {{六类之一}}
- **一句话主旨**: {{ONE_LINE_THEME}}
- **整书理解**: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- **精华长文**: [DIGEST.md](./DIGEST.md)
- **术语词典**: [GLOSSARY.md](./GLOSSARY.md)
- **辨证系统主入口**: [SKILL.md](./SKILL.md)

---

## 系统结构

```
{{book-slug}}/
├── SKILL.md               ← 辨证决策系统主入口（四诊→辨证→立法→方药→医嘱→免责）
├── references/
│   ├── 方剂晶体结构.md      ← {{N}} 首核心方剂五维结构
│   ├── 辨证速查.md          ← 症状→辨证→方剂索引
│   ├── 药物数据库.md        ← 药物性味归经/毒性/禁忌（本草类）
│   └── 医案精选.md          ← 医案解析链条（医案类）
├── safety/                ← 安全层（免责/剂量/配伍禁忌/红旗症状）
├── test-prompts.json      ← 压力测试用例
└── DIGEST.md              ← 精华长文
```

---

## 方证列表 (按六经/辨证框架分组)

### {{六经/框架 1}}

- `{{方剂1}}` — {{方证一句话}}（见 references/方剂晶体结构.md）
- `{{方剂2}}` — {{方证一句话}}

### {{六经/框架 2}}

- `{{方剂3}}` — {{方证一句话}}

---

## 类方鉴别图 (mermaid)

```mermaid
graph LR
    A[桂枝汤 表虚有汗] -->|contrasts| B[麻黄汤 表实无汗]
    C[柴胡桂枝汤] -->|composes| A
    C -->|composes| D[小柴胡汤]
    E[桂枝加葛根汤] -->|depends| A
```

图例:
- `-->`  contrasts-with（类方鉴别）
- `==>`  depends-on（方证从属）
- `-.->`  composes-with（合方组合）

---

## 推荐学习顺序 (从基础方证到合方)

1. **{{基础方证}}** — 无前置
2. **{{进阶方证}}** — 依赖基础
3. **{{合方}}** — 组合以上

---

## 安装使用

本目录是构建产物。让 agent 真正调用，把整个目录复制到宿主 skills 目录：

```bash
cp -r {{book-slug}} ~/.workbuddy/skills/
```

## 接入 darwin-skill

```
darwin evolve books/{{book-slug}}/
```

---

## 审计轨迹

- 候选单元池: [candidates/](./candidates/)
- 被淘汰的候选（含原因）: [rejected/](./rejected/)
- 整书理解: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
