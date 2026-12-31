# Codex 项目技能

在 Codex 中打开本仓库，按需使用下列技能。例如，输入 `$systematic-debugging 帮我定位这个报错，先复现并找出原因`。原有的 [test-skill](test-skill/SKILL.md) 可用于检查技能是否被识别。

| 项目 | 入口 | 用途 | 上游版本 |
| --- | --- | --- | --- |
| Find Skills | [find-skills](find-skills/SKILL.md) | 查找适合当前任务的技能 | [vercel-labs/skills · d39719a60c](https://github.com/vercel-labs/skills/tree/d39719a60cc463f507bec94c362b15b2bdd08a4e/skills/find-skills) |
| Superpowers | [using-superpowers](using-superpowers/SKILL.md) | 规划、开发、排错、审查和验证，共 15 个技能 | [obra/superpowers · 522986dabe](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195/skills) |
| Planning with Files | [planning-with-files](planning-with-files/SKILL.md) | 将计划、发现和进度写入项目文件 | [OthmanAdi/planning-with-files · 04f1cc362e](https://github.com/OthmanAdi/planning-with-files/tree/04f1cc362ef46a5d59fa32bb2177af4ebb7daf0a/.agents/skills/planning-with-files) |
| Context7 CLI | [context7-cli](context7-cli/SKILL.md) | 用 `ctx7` 查询开发库文档和示例 | [upstash/context7 · b289978345](https://github.com/upstash/context7/tree/b289978345e11765b8e84b1875c701c222ccfee3/skills/context7-cli) |
| Frontend Design | [frontend-design](frontend-design/SKILL.md) | 规划网页和应用的界面设计 | [anthropics/skills · 719bc4d770](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design) |
| Multi Search Engine | [multi-search-engine](multi-search-engine/SKILL.md) | 多引擎检索与结果对比，实际范围取决于可用工具 | [aAAaqwq/AGI-Super-Team · 450aecb9e7](https://github.com/aAAaqwq/AGI-Super-Team/tree/450aecb9e7ce6031e547da7ff171abaedac82bc5/skills/multi-search-engine) |
| Skill Vetter | [skill-vetter](skill-vetter/SKILL.md) | 安装第三方技能前，逐项检查权限和可疑指令 | [UseAI-pro/openclaw-skills-security · 4645f2d047](https://github.com/UseAI-pro/openclaw-skills-security/tree/4645f2d047d63e0682b01745d9fc07720110d386/skills/skill-vetter) |
| Summarize | [summarize](summarize/SKILL.md) | 用 `summarize` 提取或总结网页、视频和文件 | [openclaw/openclaw · fd5f52016a](https://github.com/openclaw/openclaw/tree/fd5f52016acb42001794b81aba1fd41d43cdf931/skills/summarize) |

## Superpowers 的 15 个技能

各技能按上游目录名并列存放，保留相互引用的相对路径。复制到其他项目时，建议一并复制这 15 个目录。

- **入门与诊断**　[using-superpowers](using-superpowers/SKILL.md)、[diagnosing-superpowers](diagnosing-superpowers/SKILL.md)
- **构思与计划**　[brainstorming](brainstorming/SKILL.md)、[writing-plans](writing-plans/SKILL.md)、[executing-plans](executing-plans/SKILL.md)
- **开发与协作**　[using-git-worktrees](using-git-worktrees/SKILL.md)、[test-driven-development](test-driven-development/SKILL.md)、[dispatching-parallel-agents](dispatching-parallel-agents/SKILL.md)、[subagent-driven-development](subagent-driven-development/SKILL.md)
- **排错与验证**　[systematic-debugging](systematic-debugging/SKILL.md)、[verification-before-completion](verification-before-completion/SKILL.md)
- **审查与收尾**　[requesting-code-review](requesting-code-review/SKILL.md)、[receiving-code-review](receiving-code-review/SKILL.md)、[finishing-a-development-branch](finishing-a-development-branch/SKILL.md)
- **编写技能**　[writing-skills](writing-skills/SKILL.md)

## 使用范围

- 这些技能随仓库保存。另一个项目如需使用，可将所需的完整技能目录复制到该项目的 `.agents/skills/` 中。详见 [Codex 技能文档](https://developers.openai.com/codex/skills/)。
- Find Skills 使用 `npx skills`。Context7 使用 `ctx7`，也可通过 `npx` 等工具运行。在线检索需要相应服务的网络访问权限。
- Planning with Files 包含脚本和模板。换设备时需要同步计划文件。此处只收录技能文件，未注册 Codex 自动钩子或 MCP 服务。
- Multi Search Engine 的上游缺少 `name` 和 `description` 字段，也没有附带 `config.json`。本仓库补充了 Codex 识别所需的字段和使用说明，保留上游正文。更新时请检查上游是否已补齐配置。
- Skill Vetter 是人工审查清单。向外部团队报告问题前，请先取得用户同意并移除敏感信息。
- Summarize 需要另装 [summarize 命令行工具](https://github.com/steipete/summarize)，并按所选模型服务配置凭据。请将密钥保存在本机或运行环境中。
- 表中的上游链接指向本次收录的固定版本。各目录均附带对应许可证。更新时请保留所需的脚本、模板和引用文件。
