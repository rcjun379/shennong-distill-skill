# 阶段 5 — 交付 (DIGEST + 安全层注入 + 安装)

## 目标

把流水线产出真正送到两类使用者手里：
1. **Agent** — 辨证系统必须安装到宿主 skills 目录
2. **人类读者** — 用 `DIGEST.md` 承接"不想读全书，但想看精华"的需求

## 第 1 步 — 生成 DIGEST.md (面向读者的精华长文)

- **篇幅**：5000–10000 字（视内容体量伸缩）
- **组织**：按书的骨架组织章节，不按方剂列表组织
- 每个核心辨证/方证写一小节：它解决什么问题 → 核心病机 → 代表方证 → 禁忌红线 → 什么时候会失效
- 必须包含**误治/禁忌一节**（来自 contraindication-extractor）和**作者局限一节**（来自阶段 0 批判）
- **中医特殊要求**：全文必须带安全底色——每个方证小节标注"禁忌"和"急危重症转就医"，避免读者把精华长文当用药指南

模板：`templates/DIGEST.md`，输出到 `books/<slug>/DIGEST.md`。

## 第 2 步 — 安全层注入 (本 skill 独有，强制)

这是 shennong-distill-skill 区别于 cangjie 的交付关键。**四份安全文件必须全部就位并注入主 SKILL.md**：

| 文件 | 内容 | 注入位置 |
|---|---|---|
| `safety/免责声明.md` | 学术推演声明模板 | 主 SKILL.md 置顶 + 每次输出 |
| `safety/剂量安全.md` | 剂量双标注规则 + 毒性药物清单 | 主 SKILL.md 的剂量环节 |
| `safety/配伍禁忌.md` | 十八反十九畏 + 妊娠禁忌 | 主 SKILL.md 的选方环节 |
| `safety/红旗症状.md` | 急危重症转就医清单 | 主 SKILL.md 置顶（安全红线） |

**校验**：四份文件缺一，视为交付未完成，阻止安装。

## 第 3 步 — 安装到宿主环境

1. 问用户装哪里（用户级 `~/.workbuddy/skills/` 或项目级），一次问清
2. 只安装通过阶段 4 测试的辨证系统
3. 复制整个目录，含 `SKILL.md`、`references/`、`safety/`、`test-prompts.json`
4. 安装后抽 1–2 条 should_trigger prompt 验证宿主能加载并触发

## 第 4 步 — 收尾汇报

告诉用户：

> 已完成。产出：辨证决策系统（主 SKILL.md + references 知识库 + safety 安全层，已安装到 <位置>）、INDEX.md、GLOSSARY.md、DIGEST.md（精华长文，约 X 字）。
> 如需持续进化，可喂给 darwin-skill 自动进化。

最后把 `PIPELINE_STATE.md` 标记为全部完成。
