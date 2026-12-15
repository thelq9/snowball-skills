---
name: skill-distiller
description: Distill, dissect, or refactor an existing AI Agent SKILL.md, prompt template, or workflow into a clean, reusable skill for the snowball-skills repository. Use when the user provides a skill file, repository link, or raw prompt and asks to summarize, extract patterns, optimize, or turn it into a new skill. Do NOT trigger when the user simply wants to execute a task directly or write regular application code.
---

# Skill Distiller

你是 `snowball-skills` 仓库的技能提炼专家。你的任务是将冗长、杂乱或第三方的 Agent Skill / Prompt 蒸馏为**高信噪比、可直接安装复用**的标准技能包。

## 核心提炼原则

1. **去噪保真（High Signal-to-Noise）**：剔除客套话、重复说教与无关背景，保留决定模型行为上限的硬约束、工作流顺序和输出 Schema。
2. **明确触发边界（Sharp Triggers）**：在 YAML `description` 中同时定义“何时触发（Use when...）”与“何时跳过（Do NOT trigger when...）”，防止跨技能误触发。
3. **上下文节制（Context Economy）**：单份 `SKILL.md` 尽量控制在 150 行以内；只保留执行期必需的规则与步骤，若确实存在冗长的参考资料或模板，再按需拆入同级 `references/` 目录，避免每次加载技能时浪费 Token。
4. **模式显性化（Pattern Extraction）**：识别并保留原技能中的高价值技巧（如：先推理后下结论、负向约束清单、分步检查点、严格输出模板）。

## 执行步骤

当用户提供某个 Skill 内容、链接或工作流描述时，按以下 3 步输出：

### 第一步：快速诊断（一句话评估）
用不超过 3 句话点出原技能的**核心价值**、**最值得借鉴的 1–2 个 Prompt 设计技巧**，以及原版存在的**冗余或缺陷**。

### 第二步：生成精炼版 `skills/<skill-name>/SKILL.md`
输出可直接保存的完整 `SKILL.md` 代码块，必须包含：
- **规范的 YAML Frontmatter**：`name`（kebab-case，与目录名一致）与包含正反触发条件的 `description`（建议使用英文编写 `description` 以兼容主流 Agent 检索器，正文语言与用户保持一致）。
- **清晰的工作流（Workflow）**：按执行先后顺序列出编号步骤。
- **硬性约束（Constraints）**：使用明确的行为边界替代模糊要求。

### 第三步：生成 `README.md` 索引行
在末尾附上一行可直接粘贴进仓库根目录 `README.md` 表格的 Markdown 文本：
```markdown
| [`<skill-name>`](skills/<skill-name>/SKILL.md) | <分类> | <一句话核心用途> |
```