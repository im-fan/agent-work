# Agent Work

一套面向 AI Agent 的工作方法库，将需求理解、目标决策、实证研究、工程质量与工作流设计组织为 15 个可独立调用、顺序组合的工作模式。方法灵感来自土豆姐（Lauren Tan）的实践分享及 pstack，具体参考资料见各模式文档。

适用于 Codex 和 Antigravity（agy）。可在已有任务的基础上随时调用，也可作为新任务的起点。

## 安装

本项目采用 Agent Skill 的 Markdown 目录结构，无需构建或安装运行时依赖。

### Codex

首次安装时，将仓库克隆到用户级 Skill 目录。当前仓库为私有仓库，请先确保 GitHub 账号拥有访问权限并已配置 Git 认证。

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/im-fan/agent-work.git "$HOME/.agents/skills/agent-work"
```

如果已经安装了同名 Skill，请先保留当前版本，再将其替换为本仓库的内容。重新打开 Codex 会话后，即可使用 `$agent-work` 调用。

通过 Git 克隆安装后，可以执行以下命令更新：

```bash
git -C "$HOME/.agents/skills/agent-work" pull --ff-only
```

### Antigravity（agy）

将本仓库作为 `agent-work` Skill 目录放入 Antigravity 已配置的 Skill 安装位置，保留 `SKILL.md` 和 `references/` 的相对目录结构。安装后通过 `/agent-work` 调用。

## 快速开始

| 操作 | Codex | Antigravity |
| --- | --- | --- |
| 查看模式目录 | `$agent-work help` | `/agent-work help` |
| 查看模式说明 | `$agent-work help verify` | `/agent-work help verify` |
| 自动选择模式 | `$agent-work auto <任务>` | `/agent-work auto <任务>` |
| 指定模式 | `$agent-work challenge <任务>` | `/agent-work challenge <任务>` |
| 组合模式 | `$agent-work root+guard <任务>` | `/agent-work root+guard <任务>` |

省略任务内容时沿用当前对话最近明确的目标、材料和约束。组合模式从左到右执行，模式名称之间用 `+` 连接。使用 `auto` 时，由 Agent 根据任务选择通常 1–3 个适用模式。

## 模式目录

| 分类 | 模式 | 适用场景与主要产出 |
| --- | --- | --- |
| 需求理解 | [align](references/align.md) | 复述目标和实际阻碍，校准双方理解 |
| 需求理解 | [interview](references/interview.md) | 逐轮提问，澄清需求、隐性判断与成功标准 |
| 需求理解 | [reframe](references/reframe.md) | 引入专业概念，形成可继续研究的问题表述 |
| 需求理解 | [sharpen](references/sharpen.md) | 深化原任务，输出可直接使用的提示词 |
| 目标与决策 | [goal](references/goal.md) | 从指定做法中识别真实目标、指标和约束 |
| 目标与决策 | [principles](references/principles.md) | 从实践提炼能指导反复取舍的原则 |
| 目标与决策 | [stretch](references/stretch.md) | 用激进目标探索其他路径及最小证伪办法 |
| 目标与决策 | [challenge](references/challenge.md) | 检查关键假设、维护成本与替代方案 |
| 执行与验证 | [research](references/research.md) | 通过原始资料和实证形成可追溯的判断 |
| 执行与验证 | [prototype](references/prototype.md) | 设计或实施最小对照实验，比较候选方案 |
| 执行与验证 | [verify](references/verify.md) | 逐项核对交付证据、验收条件与未验证范围 |
| 工程质量 | [root](references/root.md) | 沿调用链定位根因，找到负责业务规则的模块 |
| 工程质量 | [guard](references/guard.md) | 从真实故障提炼可执行约束，减少重复错误 |
| 工程质量 | [audit](references/audit.md) | 审计指令价值，提出删减候选和消融实验 |
| 工作流 | [automate](references/automate.md) | 梳理重复任务并设计可复用、可验收的流程 |

## 使用示例

以下使用 Codex 语法，Antigravity 用户可将 `$agent-work` 替换为 `/agent-work`。

**澄清需求并深化任务**

```text
$agent-work align+sharpen 把岗位搜索变得更快，同时保持搜索结果准确。
```

先明确用户目标，再输出包含专业方法和验收标准的提示词。

**评审技术方案**

```text
$agent-work challenge 为了解决偶发超时，有必要单独拆一个微服务吗？
```

基于现有实现、关键假设和维护成本给出推荐。

**定位并防止重复故障**

```text
$agent-work root+guard 为什么取消后订单状态又变成处理中？
```

先定位违反业务约定的位置，再提出适合的机制约束。

**审查交付证据**

```text
$agent-work auto 根据刚才的代码修改和日志，判断问题是否已解决。
```

由 Agent 选择适用模式，检查目标、实际修改与已有证据。

**设计自动化流程**

```text
$agent-work automate 把每周整理异常订单、查日志和分派问题的过程设计成可复用流程。
```

明确触发条件、输入、处理步骤、人工判断和验收办法。

## 工作方式

- **按需加载**。入口定义模式目录与路由规则，每次只加载当前模式对应的文档。
- **组合执行**。模式按指定顺序衔接，保留原始目标、硬约束和未决问题。
- **证据优先**。明确区分已知事实、推测、实验设计与实际观测。
- **遵循授权**。沿用宿主和项目的工具、测试及操作规范。需要用户回答的 `interview` 模式会暂停并在回答后继续。
- **明确交付**。各模式说明自身的产出与结束条件，提示词、设计和审查结论可作为后续任务的输入。

## 目录结构

```text
agent-work/
├── README.md
├── SKILL.md       # 技能入口、调用语法、模式目录与执行约定
└── references/   # 15 个模式的具体工作方法与出处
```

维护时应同步更新入口的模式目录、对应方法文档和 README。新增模式也应遵循现有的相对路径加载方式。

## 参考来源

- [Lauren Tan（@poteto）](https://x.com/poteto)
- [pstack](https://github.com/cursor/plugins/tree/main/pstack)

具体方法的参考链接保留在各自的 `references/*.md` 中。
