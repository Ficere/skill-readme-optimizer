# README 结构规范

Agent Skill 仓库 README 的标准结构，按阅读顺序排列。

## 1. 标题区

```markdown
# 🔮 技能名 / English Name

一句话中文描述 —— 输入什么，输出什么，核心卖点。

One-line English description with the same information.

遵循 [Agent Skills 开放标准](https://agentskills.io)，兼容 Claude Code、Cursor、GitHub Copilot、Codex、Windsurf、Gemini CLI、Perplexity Computer 等 30+ AI Agent 平台。
```

要点：
- emoji 选择与技能主题相关的，但不要堆砌
- 一句话描述必须包含「做什么」和「给谁用」
- 兼容性声明放在标题区而非底部，这是 Agent Skill 的核心卖点

## 2. 安装 / Install

```markdown
## 安装 / Install

\```bash
npx skills add owner/repo
\```

> 需要 Node.js。安装后 Agent 会自动发现并按需加载该技能。
>
> Requires Node.js. Once installed, your agent will auto-discover and load this skill when relevant.
```

安装命令必须在首屏（前20行内）可见。

折叠区放替代安装方式：

```markdown
<details>
<summary>其他安装方式 / Alternative methods</summary>

**手动安装 / Manual install：**

\```bash
git clone https://github.com/owner/repo.git
# 将整个目录复制到你的 Agent 的 skills 目录下即可
# Copy the directory to your agent's skills folder:
#   Claude Code:  ~/.claude/skills/
#   Cursor:       .cursor/skills/
#   Copilot:      .github/skills/
#   Codex:        ~/.codex/skills/
#   Gemini CLI:   .gemini/skills/
\```

**Perplexity Computer：**

下载本仓库 zip → 在 [Skills 管理页面](https://www.perplexity.ai/computer/skills) 上传。

</details>
```

## 3. 使用 / Usage

```markdown
## 使用 / Usage

安装后直接用自然语言触发，无需任何配置：

\```
自然语言示例1（最常见的使用场景）
\```

\```
自然语言示例2（次常见场景）
\```

\```
自然语言示例3（边界场景或高级用法）
\```
```

要点：
- 提供 3-5 个自然语言示例
- 从最简单到最复杂排列
- 使用真实的、用户会说的话，而非技术化的命令
- 不要用代码块内的 # 注释来解释示例

## 4. 功能 / Features

```markdown
## 功能 / Features

| 模块 | 说明 |
|------|------|
| **模块A** | 简短说明该模块做什么 |
| **模块B** | 简短说明该模块做什么 |
```

要点：
- 使用表格而非列表，信息密度更高
- 模块名加粗
- 说明简洁，每行不超过一句话

## 5. 详细说明（折叠）

对于评分系统、输入格式、算法细节等深度内容，使用折叠区：

```markdown
<details>
<summary>评分细则 / Scoring breakdown</summary>

| 维度 | 分值 | 评估内容 |
|------|------|----------|
| ... | ... | ... |

</details>
```

## 6. 独立脚本 / Standalone Script（如有）

仅当 scripts/ 目录下有可独立运行的脚本时包含此节：

```markdown
## 独立脚本 / Standalone Script

`scripts/xxx.py` 也可以脱离 Agent 平台独立运行（Python 3，无第三方依赖）：

\```bash
python scripts/xxx.py --input data.json --output result.json
\```
```

如果输入格式复杂，放折叠区：

```markdown
<details>
<summary>输入 JSON 示例 / Sample input</summary>

\```json
{...}
\```

</details>
```

## 7. 目录结构 / Structure

```markdown
## 目录结构 / Structure

\```
skill-name/
├── SKILL.md               # 技能入口（Agent 自动读取）
├── scripts/
│   └── xxx.py             # 说明
├── references/
│   ├── xxx.md             # 说明
│   └── yyy.md             # 说明
├── LICENSE
└── README.md
\```
```

要点：
- 只展示有意义的文件，不列 .git/ .gitignore 等
- 每个文件后用 # 注释说明用途

## 8. 免责声明 / Disclaimer（如需）

以下领域必须包含免责声明：
- 医疗健康
- 法律咨询
- 金融投资
- 命理占卜
- 安全审计

```markdown
## 免责声明 / Disclaimer

中文免责声明。

English disclaimer.
```

## 9. License

```markdown
## License

MIT
```

简洁即可，指向 LICENSE 文件。

## 附：不要做的事

- 不要用 badge 墙（超过3个 badge 就太多了）
- 不要写 "Contributing" 节（除非真的接受 PR）
- 不要写 "Changelog" 节（用 GitHub Releases）
- 不要写冗长的 "Background" 或 "Motivation" 节
- 不要在 README 里重复 SKILL.md 的全部内容
- 不要使用 `![image](url)` 内嵌截图（GitHub Markdown 渲染不稳定）
- 不要在安装命令中包含 `sudo`
