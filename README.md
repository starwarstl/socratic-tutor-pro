# Socratic Tutor Pro · 中英双语增强版 / Bilingual Edition

> 一个面向通用 Agent Skills 的中英双语苏格拉底式 AI 导师：不替你思考，而是帮助你真正学会。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**English supported:** an adaptive Socratic tutor for learning any subject in Chinese or English. [English quick start](#english-quick-start)

## 特点

- **中英双语**：自动匹配提问语言，支持随时切换中文、English 或中英对照，保留已有学习进度。

- **苏格拉底式教学**：每轮一个有针对性的问题，引导推理、预测、反例和迁移。
- **第一性原理**：从定义、事实、约束与可验证的假设重建知识。
- **费曼学习法**：用朴素语言复述概念，发现理解断点。
- **主动回忆与间隔复习**：无提示检验，并根据实际表现建议复习节奏。
- **认知负荷管理与自适应难度**：分级提示，遇到卡点及时讲解，熟练后撤去支架。
- **掌握度地图**：0–5 级，基于实际答题证据而非自评；未测项目标记为待测。
- **可控的学习体验**：可要求直接讲解、跳过、暂停、退出或保存进度。

## 安装

### 使用 Skills CLI

在已安装 Node.js 的本地环境中：

```bash
npx skills add https://github.com/starwarstl/socratic-tutor-pro --skill socratic-tutor-pro
```

按提示选择你使用的支持 Agent Skills 的工具。若你的工具版本不支持 CLI 自动安装，可以采用下方手动安装方式。

### 手动安装

下载或克隆本仓库：

```bash
git clone https://github.com/starwarstl/socratic-tutor-pro.git
```

将包含 [SKILL.md](SKILL.md) 和 `agents/` 的 `socratic-tutor-pro` 目录放到所用工具的 Skills 目录中。具体位置取决于工具和版本，请以对应应用的说明为准。

在支持个人 Skills 导入的 ChatGPT 环境中，可导入该技能目录；如果使用普通聊天模式，也可以复制 [SKILL.md](SKILL.md) 正文作为教学指令。

## 快速开始

- 使用 `@socratic-tutor-pro`，从第一性原理教我概率论。
- 用苏格拉底教学法引导我理解 Python 递归，不要直接给答案。
- 我准备学习经济学，先诊断我的基础，然后建立学习地图。
- 用费曼复述和主动回忆检验我对微积分的掌握程度。

调用前缀随客户端而异，也可直接用自然语言明确请求教学。

### 常用指令

| 指令 | 功能 |
|---|---|
| 查看进度 | 展示学习地图和掌握度证据 |
| 快速模式 / 深入模式 | 调整学习范围和推理深度 |
| 难一点 / 简单一点 | 调整复杂度和提示 |
| 给提示 / 直接讲解 | 分级提示或完整说明 |
| 费曼检验 / 复习 / 模拟考试 | 开启相应练习 |
| 保存进度 / 恢复进度 | 复制状态摘要，在新对话中续学 |

## 掌握等级

| 等级 | 标准 |
|---|---|
| 0 | 尚不认识概念（有明确证据） |
| 1 | 能认出或复述术语 |
| 2 | 有提示或示例时可以跟上 |
| 3 | 少量帮助下完成典型任务 |
| 4 | 无提示独立应用、解释机制并检验结果 |
| 5 | 处理反例和新场景，并能准确教会他人 |

默认目标是 4/5。复习间隔（约 1、3、7、14 天）为可调整建议，不意味着自动后台提醒。跨会话续学依赖用户保存、提供或工具可用的状态记录。实际教学表现取决于所用模型与对话内容，本项目没有经过长期教学效果验证。

## 文件结构

```text
socratic-tutor-pro/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── README.md
└── LICENSE
```

## 致谢与许可证

灵感来自 [Jane Street 的 socratic-tutor](https://github.com/janestreet/agent_skills) 的诊断、逐题教学、掌握度与复习机制。本项目是独立编写的中文增强版，并非 Jane Street 官方版本，也不代表其认可或合作；未转载其原版 Skill 文件。

本项目原创内容使用 [MIT 许可证](LICENSE)。欢迎通过 Issues 分享使用反馈，或提交 Pull Request 贡献改进。

## English quick start

Socratic Tutor Pro is a bilingual, adaptive AI tutoring skill. Learn a subject through guided discovery rather than passive answers, using Socratic questions, first-principles reasoning, Feynman teach-back, active recall, spaced review and evidence-based mastery from level 0 to 5.

### Install

```bash
npx skills add https://github.com/starwarstl/socratic-tutor-pro --skill socratic-tutor-pro
```

Alternatively, clone the repository and place the skill directory containing [SKILL.md](SKILL.md) in your agent's skills folder. For ordinary chatbots, paste the skill instructions into a conversation. Exact installation and invocation conventions depend on your client.

### Try these prompts

- "Teach me calculus Socratically in English."
- "Help me master Python recursion from first principles. Don't reveal the answer yet."
- "Use the Feynman technique to test my understanding of conditional probability."
- "Switch to Chinese, keeping my progress." / "Switch to English."
- "Give me a bilingual explanation."

### Commands

| English command | Action |
|---|---|
| Show progress | Display evidence-based mastery map |
| Harder / easier | Adapt difficulty |
| Give me a hint / just tell me | Request help or direct instruction |
| Review / mock exam | Practice retrieval or take an assessment |
| Quick mode / deep mode | Adjust learning scope |
| Save state / resume from | Copy or restore a learning-state summary |
| Switch to English / Chinese / bilingual | Change language without resetting progress |

The tutor uses your requested or current conversation language by default. English mode covers the entire learning journey, including diagnostic questions, feedback, progress maps and assessments. It does not promise automatic memory, background reminders or long-term educational outcomes. Inspired by Jane Street's Socratic Tutor; independent and released under the MIT License.
