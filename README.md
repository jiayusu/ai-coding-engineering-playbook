# AI Coding Engineering Playbook Skill

大型项目与高频迭代场景下的 AI Coding 工程化执行规范（遵循 [Agent Skills](https://agentskills.io/specification) 开放标准）。

涵盖以下核心工程约束与工作流：

1. **架构与上下文隔离原则**：Pipeline 分层读取、单一目标与 Manpage 契约、精简冗余路径、复杂度熔断与人工介入。
2. **PRD 驱动的分段交付工作流**：PRD 唯一事实源、严格分段小步提交、ToDo 状态源维护、并行 Subagent 调度。
3. **测试与 CI/CD 执行纪律**：Day 2 补齐 CI、日常增量测试与发版前全量测试分层、严防逻辑自洽假测试。
4. **输出规范与知识蒸馏（Explain Why）**：主动解释方案选型、Trade-off 与风险，高信噪比沟通。
5. **上下文与工具工程**：系统化 Prompt Engineering 与工具层依赖注入（MCP 生命周期管理）。

## 仓库结构

```text
ai-coding-engineering-playbook/
├── SKILL.md                        # 核心 Skill 定义（YAML frontmatter + 执行规范）
├── references/
│   └── review-checklist.md         # 阶段交付、Review 与发版核查清单（按需加载）
├── README.md                       # 仓库说明与安装指南
├── LICENSE                         # MIT 许可证
└── .gitignore
```

## 安装与使用

### 方式一：通过 `git clone` 安装到常见 Agent 目录

```bash
# Claude Code (个人全局)
git clone https://github.com/jiayusu/ai-coding-engineering-playbook.git ~/.claude/skills/ai-coding-engineering-playbook

# GitHub Copilot (个人全局)
git clone https://github.com/jiayusu/ai-coding-engineering-playbook.git ~/.copilot/skills/ai-coding-engineering-playbook

# 通用 Agent Skills 目录
git clone https://github.com/jiayusu/ai-coding-engineering-playbook.git ~/.agents/skills/ai-coding-engineering-playbook
```

### 方式二：作为项目级 Skill 引入

```bash
# 项目级 (.github/skills/ 或 .claude/skills/)
git clone https://github.com/jiayusu/ai-coding-engineering-playbook.git .github/skills/ai-coding-engineering-playbook
```

## License

[MIT](LICENSE)
