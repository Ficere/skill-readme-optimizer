# {{EMOJI}} {{SKILL_NAME_ZH}} / {{SKILL_NAME_EN}}

{{ONE_LINE_ZH}} —— {{CORE_SELLING_POINT_ZH}}

{{ONE_LINE_EN}}

遵循 [Agent Skills 开放标准](https://agentskills.io)，兼容 Claude Code、Cursor、GitHub Copilot、Codex、Windsurf、Gemini CLI、Perplexity Computer 等 30+ AI Agent 平台。

## 安装 / Install

```bash
npx skills add {{OWNER}}/{{REPO}}
```

> 需要 Node.js。安装后 Agent 会自动发现并按需加载该技能。
>
> Requires Node.js. Once installed, your agent will auto-discover and load this skill when relevant.

<details>
<summary>其他安装方式 / Alternative methods</summary>

**手动安装 / Manual install：**

```bash
git clone https://github.com/{{OWNER}}/{{REPO}}.git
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
{{USAGE_EXAMPLE_1}}
```

```
{{USAGE_EXAMPLE_2}}
```

```
{{USAGE_EXAMPLE_3}}
```

## 功能 / Features

| 模块 | 说明 |
|------|------|
| **{{FEATURE_1_NAME}}** | {{FEATURE_1_DESC}} |
| **{{FEATURE_2_NAME}}** | {{FEATURE_2_DESC}} |
| **{{FEATURE_3_NAME}}** | {{FEATURE_3_DESC}} |

<!-- 如有评分系统、复杂逻辑等详细说明，用折叠区 -->
<!--
<details>
<summary>{{DETAIL_TITLE}} / {{DETAIL_TITLE_EN}}</summary>

| 维度 | 分值 | 评估内容 |
|------|------|----------|
| ... | ... | ... |

</details>
-->

<!-- 仅当 scripts/ 下有可独立运行的脚本时包含此节 -->
<!--
## 独立脚本 / Standalone Script

`scripts/{{SCRIPT_NAME}}` 也可以脱离 Agent 平台独立运行（{{RUNTIME}}，无第三方依赖）：

```bash
python scripts/{{SCRIPT_NAME}} --input data.json --output result.json
```

<details>
<summary>输入 JSON 示例 / Sample input</summary>

```json
{{SAMPLE_INPUT_JSON}}
```

</details>
-->

## 目录结构 / Structure

```
{{REPO}}/
├── SKILL.md               # 技能入口（Agent 自动读取）
├── scripts/
│   └── {{SCRIPT_FILE}}    # {{SCRIPT_DESC}}
├── references/
│   └── {{REF_FILE}}       # {{REF_DESC}}
├── LICENSE
└── README.md
```

<!-- 仅在医疗、法律、金融、命理等敏感领域时包含 -->
<!--
## 免责声明 / Disclaimer

{{DISCLAIMER_ZH}}

{{DISCLAIMER_EN}}
-->

## License

{{LICENSE}}
