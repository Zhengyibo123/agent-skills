# Agent Skills

个人可复用的 **Agent Skills** 集合，遵循开放的 [Agent Skills](https://skills.sh/) 目录规范，支持在 **T3 Code**、**Antigravity**、**Claude Code**、**Codex** 等多智能体编程环境中按需加载，避免将个人编排工作流写进项目 `AGENTS.md` / `CLAUDE.md` 造成仓库与子 Agent 污染。

---

## Skills 目录

| Skill | 路径 | 简介 |
| :--- | :--- | :--- |
| **`t3code-commander`** | [`skills/t3code-commander/SKILL.md`](./skills/t3code-commander/SKILL.md) | T3 Code「指挥模式」编排协议：动态探测可用 Agent 并按优缺点选型、强制指定 DeepSeek 模型、Worktree 并行隔离与闭环只读 Review |

---

## 为什么做成全局按需 Skill，而不是写进项目 `AGENTS.md` / `CLAUDE.md`？

1. **防止子 Agent 角色串台**：如果把“你是总指挥，不要写业务代码”写进项目根目录的 `AGENTS.md` / `CLAUDE.md`，被委派干活的子 Agent 进入项目时也会读到这份规则，导致指令冲突并浪费上下文。
2. **零仓库污染**：多模型编排偏好属于个人工作流，不应提交到业务代码仓库。
3. **渐进式披露（Progressive Disclosure）**：Skill 平时仅暴露极简元信息，只有当你明确触发（如说“进入指挥模式”）时才加载完整协议，日常小改动完全零打扰。

---

## 核心 Skill 介绍：`t3code-commander`

### 设计亮点

- **角色门禁**：明确仅在顶层主控线程且用户触发时生效，子 Agent 自动忽略。
- **Agent 不写死，动态选型**：派活前先调用 `orchestrator_capabilities` 探测当前 T3 Code 环境实际可用的 Agent，结合各自工程能力、工具生态与优缺点动态匹配任务，并给出选型理由。
- **严格锁定 DeepSeek 模型**：所有委派任务从目标 Agent 可用的 DeepSeek 系列模型中选择（架构/排错/Review 优先推理版，常规编码优先常规版）；若目标 Agent 未配置 DeepSeek，**禁止静默降级或擅自切换其他模型**，必须暂停并汇报。
- **冷启动自包含任务单**：强制主控先只读调研代码，再把目标边界、文件路径、接口契约、约束与验收命令打包派发，解决下游 Agent 缺上下文跑偏的问题。
- **Worktree 隔离 + 闭环验收**：并行写代码强制走 T3 Code `worktree` 隔离；完成后核验真实 diff 与测试命令，并默认安排全新上下文的只读 Code Review（小问题主控直接修，大问题最多返工 2 轮）。

---

## 安装方式

### 方式 1：使用 `npx skills` 一键全局安装（推荐）

安装单个 Skill 到本机全局目录：

```bash
npx skills add Zhengyibo123/agent-skills@t3code-commander -g
```

或安装本仓库全部 Skills：

```bash
npx skills add Zhengyibo123/agent-skills -g
```

### 方式 2：手动安装到指定引擎的全局目录

如果你固定只用某一个引擎当总指挥，可以把 `skills/t3code-commander/` 复制到对应引擎的全局 Skills 目录，实现**引擎级隔离**：

| 引擎 | 全局 Skills 目录 |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/t3code-commander/` |
| **Claude Code** | `~/.claude/skills/t3code-commander/` |
| **Codex** | `~/.codex/skills/t3code-commander/` |

---

## 快速上手

安装完成后，在 T3 Code 的顶层对话中用 3～4 行即可启动「指挥模式」：

```text
进入指挥模式（先给方案确认）。

【目标】：给订单模块加上导出 CSV 功能。
【红线】：不要改动现有数据库表结构，导出超过 1 万行需支持流式处理。
【验收】：补齐单测，跑通 `pnpm test` 和 `pnpm build`。
```

主控 Agent 会自动：
1. 调用 `orchestrator_capabilities` 探测当前可用的 Agent 与 DeepSeek 模型；
2. 只读摸清相关代码，输出一份带 Agent 选型理由、DeepSeek 模型与 `worktree` 策略的拆解表等你确认；
3. 确认后按自包含任务单派活、核验真实改动与测试，并拉起独立只读 Review 收口。

更多任务单模板见 [`skills/t3code-commander/references/prompt-templates.md`](./skills/t3code-commander/references/prompt-templates.md)。

---

## 仓库结构

```text
agent-skills/
├── README.md
└── skills/
    └── t3code-commander/
        ├── SKILL.md
        └── references/
            └── prompt-templates.md
```

后续新增 Skill 时，在 `skills/<skill-name>/` 下按规范添加 `SKILL.md`（及可选的 `references/`、`scripts/`）并更新本 README 目录表即可。
