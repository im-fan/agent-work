# Agent Work — AI Agent Skills for Codex & Antigravity

**Agent Work 是面向 Codex 和 Antigravity 的 AI Agent 工作方法库（AI Agent Skills），内置 24 个可组合的工作模式，覆盖需求澄清、提示词优化、架构设计、变更影响分析、实证研究、故障排查、代码审查和多 Agent 协作。**

Agent Work is a Markdown-based skill library for Codex and Antigravity. It provides 24 composable modes for requirements clarification, prompt engineering, architecture, impact analysis, research, debugging, code review, and multi-agent collaboration.

方法灵感来自土豆姐（Lauren Tan）的 AI 实践分享和 pstack。项目使用标准的 `SKILL.md` 入口与按需加载的方法文档，可以在现有 AI 对话中直接调用，无需额外运行时依赖。

[快速开始](#快速开始) · [安装与更新](#安装与更新) · [24 个工作模式](#24-个工作模式) · [实战示例](#实战示例) · [常见问题](#常见问题-faq)

## Agent Work 能解决什么问题？

| 你的问题 | 推荐模式 | 主要产出 |
| --- | --- | --- |
| 需求说不清楚，AI 总是理解偏差 | `align` / `interview` | 明确目标、约束和验收条件 |
| 有一个想法，但不知道怎样写好提示词 | `reframe+sharpen` | 专业的问题描述和可复用提示词 |
| 不确定技术方案是否合理 | `challenge` / `research` | 有证据支撑的决策建议 |
| 准备删除旧字段，担心影响现有调用方 | `why+impact` | 字段的设计原因、受影响的调用方和迁移约束 |
| 两份压测报告的结论不一致 | `benchmark` | 指标口径、基线差异和证据缺口 |
| 代码反复修复同一类问题 | `root+guard` | 根因分析、机制约束与验证建议 |
| 想确认 AI 的开发结果是否可靠 | `verify` / `audit` | 验收结论、证据缺口或指令审计报告 |
| 想把重复工作变成可复用流程 | `automate` | 可执行、可交接的工作流设计 |

### 工作原理

用户描述任务后，可以指定工作模式，也可以用 `auto` 让 Agent 按交付目标选择适用的方法。Agent 加载对应的方法文档，结合当前对话、项目规则和实际证据完成交付。

```mermaid
flowchart TD
    A["用户任务 / 当前对话"] --> B{"选择工作模式"}
    B -->|help| H["查看模式与用法"]
    B -->|指定模式| C["单模式或 + 组合"]
    B -->|auto| D["通常选择 1–3 个模式"]
    C --> E["按需加载方法文档"]
    D --> E
    E --> F["结合上下文、项目约束与证据"]
    F --> G["交付提示词、方案、研究或验收结论"]
```

## 快速开始

安装后直接输入以下任意命令，便可在当前会话中调用 Agent Work。

| 操作 | Codex | Antigravity |
| --- | --- | --- |
| 查看帮助 | `$agent-work help` | `/agent-work help` |
| 查看模式说明 | `$agent-work help verify` | `/agent-work help verify` |
| 自动选择方法 | `$agent-work auto <任务>` | `/agent-work auto <任务>` |
| 指定模式 | `$agent-work challenge <任务>` | `/agent-work challenge <任务>` |
| 组合模式 | `$agent-work root+guard <任务>` | `/agent-work root+guard <任务>` |

第一次使用时，建议用 `auto` 提交一个真实任务，例如：

```text
$agent-work auto 帮我分析当前技术方案是否存在更简单的实现路径
```

省略任务内容时，Agent 会沿用当前对话最近明确的目标、材料和约束。

## 安装与更新

### Codex 安装

在终端将项目克隆至用户级 Skills 目录。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/im-fan/agent-work.git "$HOME/.agents/skills/agent-work"
```

重新打开 Codex 会话，输入 `$agent-work help` 查看帮助。若已安装同名 Skill，请先保留已有版本，再替换为本仓库内容。

通过 Git 克隆安装后，可执行以下命令更新。

```bash
git -C "$HOME/.agents/skills/agent-work" pull --ff-only
```

### Antigravity（agy）安装

将本仓库作为 `agent-work` Skill 目录放入 Antigravity 已配置的 Skill 安装位置，保留 `SKILL.md`、`references/` 和 `playbooks/` 的相对目录结构。通过 `/agent-work help` 查看帮助。

## 24 个工作模式

工作模式分为六类。每个模式均有独立文档，定义适用场景、工作方法和交付内容。

```mermaid
flowchart TD
    A["Agent Work · 24 个模式"]
    A --> B["需求理解<br/>align · interview<br/>reframe · sharpen"]
    A --> C["目标与决策<br/>goal · principles<br/>stretch · challenge"]
    A --> G["理解与设计<br/>why · teach<br/>impact · architect"]
    A --> D["执行与验证<br/>research · prototype<br/>benchmark · verify"]
    A --> E["工程质量<br/>root · guard<br/>audit"]
    A --> F["协作与工作流<br/>arena · swarm<br/>interrogate · reflect<br/>automate"]
```

| 分类 | 模式 | English | 适用场景与主要产出 |
| --- | --- | --- | --- |
| 需求理解 | [align](references/align.md) | Goal Alignment | 复述目标和实际阻碍，校准双方理解 |
| 需求理解 | [interview](references/interview.md) | Requirements Interview | 逐轮提问，澄清隐性需求、判断与成功标准 |
| 需求理解 | [reframe](references/reframe.md) | Problem Reframing | 引入专业概念，形成可继续研究的问题表述 |
| 需求理解 | [sharpen](references/sharpen.md) | Prompt Refinement | 深化原任务，输出可直接使用的提示词 |
| 目标与决策 | [goal](references/goal.md) | Goal Definition | 从指定做法中识别真实目标、指标和约束 |
| 目标与决策 | [principles](references/principles.md) | Decision Principles | 从实践提炼能指导反复取舍的原则 |
| 目标与决策 | [stretch](references/stretch.md) | Stretch Goals | 用激进目标探索其他路径及最小证伪办法 |
| 目标与决策 | [challenge](references/challenge.md) | Assumption Testing | 检查关键假设、维护成本与替代方案 |
| 理解与设计 | [why](references/why.md) | Design History | 追溯提交和评审记录，还原设计原因 |
| 理解与设计 | [teach](references/teach.md) | Code Walkthrough | 沿真实调用链讲解模块行为与设计约束 |
| 理解与设计 | [impact](references/impact.md) | Change Impact Analysis | 识别变更影响的调用方、数据和隐式契约 |
| 理解与设计 | [architect](references/architect.md) | Architecture Design | 明确状态归属、接口与最小改造方案 |
| 执行与验证 | [research](references/research.md) | Evidence-based Research | 通过原始资料和实证形成可追溯的判断 |
| 执行与验证 | [prototype](references/prototype.md) | Rapid Prototyping | 设计或实施最小对照实验，比较候选方案 |
| 执行与验证 | [benchmark](references/benchmark.md) | Benchmark Review | 核对性能基线、指标口径与结论 |
| 执行与验证 | [verify](references/verify.md) | Evidence-based Verification | 核对交付证据、验收条件与未验证范围 |
| 工程质量 | [root](references/root.md) | Root Cause Analysis | 沿调用链定位根因，找到负责业务规则的模块 |
| 工程质量 | [guard](references/guard.md) | Engineering Guardrails | 从真实故障提炼可执行约束，减少重复错误 |
| 工程质量 | [audit](references/audit.md) | Instruction Audit | 审计指令价值，提出删减候选和消融实验 |
| 协作与工作流 | [arena](references/arena.md) | Solution Comparison | 按同一标准比较候选方案，给出推荐 |
| 协作与工作流 | [swarm](references/swarm.md) | Task Decomposition | 拆分独立任务，核对跨模块接口和覆盖范围 |
| 协作与工作流 | [interrogate](references/interrogate.md) | Counterexample Review | 用反例审查方案或改动，逐项复核问题 |
| 协作与工作流 | [reflect](references/reflect.md) | Task Retrospective | 复盘本次任务，在对话中给出改进建议 |
| 协作与工作流 | [automate](references/automate.md) | Workflow Automation Design | 梳理重复任务并设计可复用、可验收的流程 |

## 如何组合工作模式？

使用 `+` 连接多个模式，Agent 按从左到右的顺序执行，并将前一步的有效结论和未决问题交给后一步。组合过程中会保留原始目标、材料和硬约束。

以工程故障分析 `root+guard` 为例：

```mermaid
flowchart LR
    A["故障现象<br/>日志 / 源码"] --> B["root<br/>定位业务根因"]
    B -->|"根因与保障缺口"| C["guard<br/>选择机制约束"]
    C --> D["修复方向<br/>约束落点与验证办法"]
```

| 组合 | 适用场景 |
| --- | --- |
| `align+sharpen` | 先校准需求，再产出更完整的提示词 |
| `interview+goal` | 先澄清业务细节，再整理目标与成功标准 |
| `reframe+sharpen` | 先获得专业问题表述，再形成可提交的任务 |
| `challenge+prototype` | 找到关键分歧，再用对照实验验证 |
| `root+guard` | 定位故障根因，再设计可执行的预防机制 |

如果需要查看组合的适用场景和衔接方式，可使用 `$agent-work help root+guard`。

## 实战示例

以下示例使用 Codex 语法，Antigravity 用户可将 `$agent-work` 替换为 `/agent-work`。

### 需求分析与提示词优化（Prompt Engineering）

```text
$agent-work align+sharpen 把岗位搜索变得更快，同时保持搜索结果准确。
```

先明确用户目标，再输出包含专业方法和验收标准的提示词。

### 技术方案评审（Technical Decision-making）

```text
$agent-work challenge 为了解决偶发超时，有必要单独拆一个微服务吗？
```

基于现有实现、关键假设和维护成本给出推荐，以及会改变推荐的条件。

### 实证研究（Evidence-based Research）

```text
$agent-work research 对比两个候选版本实际如何处理任务重试。
```

沿实际实现及对应资料核对关键主张，区分已验证的结论与推断。

### 根因分析与故障治理（Root Cause Analysis）

```text
$agent-work root+guard 为什么取消后订单状态又变成处理中？
```

先定位违反业务约定的位置，再提出适合的机制约束。

### 代码审查与交付验收（Code Review & Verification）

```text
$agent-work verify 根据刚才的代码修改和日志，判断问题是否已解决。
```

核对实际交付内容、初始目标和已有证据，给出验收结论及需要补充的证据。

### 工作流自动化设计（Workflow Automation）

```text
$agent-work automate 把每周整理异常订单、查日志和分派问题的过程设计成可复用流程。
```

明确触发条件、输入、执行步骤、人工判断和验收办法。

## 设计原则

- **按需加载（Progressive Disclosure）**。入口定义模式目录与路由规则，每次只加载当前模式对应的文档。
- **组合执行（Composable Workflows）**。模式按指定顺序衔接，保留原始目标、硬约束和未决问题。
- **证据优先（Evidence-first）**。明确区分已知事实、推测、实验设计与实际观测。
- **遵循授权（Task Scope）**。沿用宿主和项目的工具、测试及操作规范。需要用户回答的 `interview` 模式会暂停并在回答后继续。
- **明确交付（Deliverables）**。各模式说明自身的产出与结束条件，提示词、设计和审查结论可作为后续任务的输入。

## 常见问题 (FAQ)

### Agent Work 是什么？

Agent Work 是一个通过 `SKILL.md` 调用的 AI Agent Skill。它提供 24 个可组合的工作模式，以及[研发流程](playbooks/delivery.md)和[协作约定](playbooks/collaboration.md)。

### Agent Work 支持哪些 AI 工具？

项目为 Codex 和 Antigravity（agy）提供调用语法，分别使用 `$agent-work` 和 `/agent-work`。其他兼容 `SKILL.md` 的 Agent 宿主需要根据其 Skill 加载机制适配。

### Agent Work 是否需要 API Key 或额外依赖？

Skill 本身由 Markdown 文件组成，无额外 API Key 或运行时依赖要求。实际模型、检索与工具调用使用宿主已有的能力及授权。

### 不知道应该选择哪个模式怎么办？

使用 `$agent-work auto <任务>`。Agent 会根据交付目标选择适用的模式，通常为 1–3 个，并说明选择依据。用 `$agent-work help auto` 可查看理解旧系统、开发与重构、排障、性能分析、审查和复盘这六类任务的处理顺序。

### 选择协作模式会自动调用其他 Agent 吗？

默认由当前 Agent 完成方案比较、分项分析或反例审查。只有明确要求多 Agent 协作或指定其他参与方，且宿主允许时，才会实际委派。例如 `$agent-work arena 请 Codex 和 agy 分别设计订单去重方案，只读，比较后给出推荐`。详见[协作约定](playbooks/collaboration.md)。

### 可以将多个 Agent Skill 模式放在同一条命令中执行吗？

可以。使用 `+` 连接模式名称，例如 `$agent-work align+sharpen <任务>`，按顺序执行并传递上下文。帮助通过 `help <组合>` 查看；`help`、`auto` 具有独立的调用语法。

### 该 Skill 会自动开发代码、执行测试或部署吗？

具体行为取决于所选模式、原始任务和用户授权。比如 `sharpen` 默认输出提示词，`automate` 默认输出工作流设计，`verify` 默认审查已有证据。已选模式本身不会增加执行操作的权限。

## 目录结构与维护

```text
agent-work/
├── README.md      # 项目介绍、安装指南及使用示例
├── SKILL.md       # 技能入口、调用语法、模式目录与执行约定
├── references/    # 24 个工作模式与参考来源
└── playbooks/     # 研发流程与协作约定
```

核心入口：[SKILL.md](SKILL.md)。所有工作模式都在 [references](references/) 下，维护时应同步更新入口目录、对应方法文档和 README。新增模式也应遵循现有的相对路径加载方式。

## 参考来源与致谢

本项目的方法设计参考了以下公开资料。

- [Lauren Tan（@poteto）](https://x.com/poteto) 的 AI 工作方法与实践分享。
- [pstack](https://github.com/cursor/plugins/tree/main/pstack) 的设计、研究及验证方法。

各模式的具体出处保留在对应的 `references/*.md` 中。
