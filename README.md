# 📝 Skill README 优化器 / Skill README Optimizer

为 Agent Skill 仓库生成高质量 README —— 扫描 SKILL.md 结构，按 agentskills.io 规范输出双语、信息完整、首屏可装的项目文档。

Generate publication-ready README for any Agent Skill repo — scans SKILL.md, applies agentskills.io best practices, and outputs a bilingual (zh/en), structured, copy-paste-installable README.

遵循 [Agent Skills 开放标准](https://agentskills.io)，兼容 Claude Code、Cursor、GitHub Copilot、Codex、Windsurf、Gemini CLI、Perplexity Computer 等 30+ AI Agent 平台。

## 安装 / Install

```bash
npx skills add Ficere/skill-readme-optimizer
```

> 需要 Node.js。安装后 Agent 会自动发现并按需加载该技能。
>
> Requires Node.js. Once installed, your agent will auto-discover and load this skill when relevant.

<details>
<summary>其他安装方式 / Alternative methods</summary>

**手动安装 / Manual install：**

```bash
git clone https://github.com/Ficere/skill-readme-optimizer.git
# 将整个目录复制到你的 Agent 的 skills 目录下即可
# Copy the directory to your agent's skills folder:
#   Claude Code:  ~/.claude/skills/
#   Cursor:       .cursor/skills/
#   Copilot:      .github/skills/
#   Codex:        ~/.codex/skills/
#   Gemini CLI:   .gemini/skills/
```

**Perplexity Computer：**

下载本仓库 zip → 在 [Skills 管理页面](https://www.perplexity.ai/computer/skills) 上传。

</details>

## 使用 / Usage

安装后直接用自然语言触发，无需任何配置：

```
帮我给这个 skill 仓库写一份 README
```

```
优化一下我的 skill 的 README，让它符合 agentskills.io 规范
```

```
这个 skill repo 的文档写得太乱了，帮我重新整理成标准格式
```

```
skill README optimization for my biohub-esm-skill repo
```

## 功能 / Features

| 模块 | 说明 |
|------|------|
| **项目扫描** | 自动读取 SKILL.md frontmatter、目录结构、scripts/references/assets 内容，提炼关键信息 |
| **语言策略** | 中文 skill 输出中英双语，英文 skill 输出英文，用户可指定 |
| **结构生成** | 按倒金字塔顺序：标题区 → 安装 → 使用示例 → 功能表 → 折叠详情 → 目录结构 → License |
| **写作规范** | 应用 agentskills.io 最佳实践：首屏可装、自然语言示例、表格优先、折叠渐进式披露 |
| **自查清单** | 输出后自动核查 10 项质量指标，确保无占位符残留、安装命令正确、目录与实际一致 |

<details>
<summary>自查清单详情 / Self-check checklist</summary>

| 检查项 | 说明 |
|--------|------|
| 安装命令首屏可见 | `npx skills add owner/repo` 在前 20 行内出现 |
| owner/repo 正确 | 与实际 git remote 一致，非占位符 |
| 使用示例自然 | 真实用户语言，非 API 调用语法 |
| 功能表完整 | 覆盖 SKILL.md 所有核心能力 |
| 目录结构准确 | 与实际文件树一致 |
| 折叠区格式正确 | `<details>` / `<summary>` 标签配对 |
| 无占位符残留 | 不含 `{{PLACEHOLDER}}` 类文本 |
| License 一致 | 与 SKILL.md 或 LICENSE 文件匹配 |
| 中英文排版规范 | 中英文之间有空格 |
| 敏感领域有免责声明 | 医疗、法律、金融、命理等领域必须包含 |

</details>

## 目录结构 / Structure

```
skill-readme-optimizer/
├── SKILL.md                      # 技能入口（Agent 自动读取）/ Skill entrypoint
├── references/
│   ├── readme-structure.md       # README 节结构规范
│   └── writing-principles.md     # 写作原则与反模式
├── assets/
│   ├── example-readme.md         # 完整示例（天机 skill）
│   └── readme-template.md        # 带占位符的模板
└── README.md
```

## License

MIT
