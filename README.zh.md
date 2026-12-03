# skills · 中文使用说明

> 面向真实软件工程的 Agent Skills 集合：小而可改、可组合、适配任意模型，用来纠正编码 Agent 的常见失败模式。
>
> 来源仓库：https://github.com/zexiwenyi/skills ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-07-08 ｜ 文件数：136

## 一、这是什么

这套 Skills 来自作者的 `.claude` 目录，定位是“给真正工程师用的技能”，而不是 vibe coding。原 README 认为 GSD、BMAD、Spec-Kit 这类方案试图接管流程，反而让开发者失去控制、流程出错时难以排查；因此这里的技能刻意做得小、易改、可组合，且不限定模型。作者把它们用于修复 Claude Code、Codex 等编码 Agent 的典型问题：没弄清需求就动手、表达啰嗦、代码跑不起来、把代码库变成一团泥。

## 二、核心机制

- **深度追问（grilling）**：用 `/grill-me`、`/grill-with-docs` 让 Agent 反复追问计划与设计，直到决策树的每个分支都被确认，解决“没做我想要的”。
- **共享语言**：`/grill-with-docs` 在追问的同时构建项目领域模型，把术语写进 `CONTEXT.md` 并用 ADR 记录决策。这样变量、函数、文件命名一致，Agent 思考更省 token，解决“太啰嗦”。
- **反馈闭环**：`/tdd` 强制 red-green-refactor，先写失败测试再修；`/diagnosing-bugs` 把复现 → 最小化 → 假设 → 插桩 → 修复 → 回归测试固化成循环，解决“代码不工作”。
- **架构维护**：`/to-prd` 在写 PRD 前追问涉及哪些模块；`/improve-codebase-architecture` 扫描可深化（deep module）的机会，生成可视化 HTML 报告后逐项处理，解决“一团泥”。
- **调用者分类**：user-invoked 技能只能由用户显式输入（如 `/grill-me`），负责编排；model-invoked 技能可由用户或 Agent 自动调用，承载可复用纪律。前者可调用后者，反之不行。

## 三、目录结构

```
skills/
├── README.md / CLAUDE.md / CONTEXT.md / CHANGELOG.md / LICENSE
├── package.json / package-lock.json / 磨模块.md
├── skills/                      # 技能主体
│   ├── engineering/             # ask-matt、grill-with-docs、triage、
│   │                            # improve-codebase-architecture、setup-matt-pocock-skills、
│   │                            # to-issues、to-prd、prototype、
│   │                            # diagnosing-bugs、tdd、domain-modeling、codebase-design
│   ├── productivity/            # grill-me、handoff、teach、writing-great-skills、grilling
│   └── misc/                    # git-guardrails-claude-code、migrate-to-shoehorn、
│                                # scaffold-exercises、setup-pre-commit
├── .claude-plugin/              # Claude 插件配置
├── .changeset/                  # 版本变更集
├── .github/                     # CI 与社区配置
├── .out-of-scope/               # 范围外内容
├── docs/                        # 文档
└── scripts/                     # 辅助脚本
```

每个技能目录以 `SKILL.md` 定义其行为，引用路径形如 `./skills/engineering/tdd/SKILL.md`。

## 四、快速开始

30 秒安装：

```bash
npx skills@latest add mattpocock/skills
```

步骤：

1. 运行上面的 skills.sh 安装器。
2. 选择要安装的技能与目标编码 Agent；**务必选中 `/setup-matt-pocock-skills`**。
3. 在 Agent 中运行 `/setup-matt-pocock-skills`，它会询问：用哪个 issue tracker（GitHub、Linear 或本地文件）、triage 时给工单打什么标签、生成的文档存到哪里。
4. 完成后即可用 `/grill-me`、`/tdd` 等技能。

> 注意：安装命令指向上游仓库 `mattpocock/skills`。

## 五、注意事项

- **本仓库为 fork，上游为 `mattpocock/skills`**：README 徽章、安装命令与所有技能链接都指向上游；原作者为 Matt Pocock。本文只做中文整理，技能内容归属上游。
- 技能本身是提示词/文档，不是可执行程序；效果取决于所使用的 Agent 是否支持斜杠命令与技能加载。
- 每个仓库应先运行一次 `/setup-matt-pocock-skills` 再做其他工程技能，否则 issue tracker 与标签配置缺失。
- 遵循 user-invoked / model-invoked 的边界：不要在 user-invoked 技能里嵌套调用另一个 user-invoked 技能。
- `misc/` 中的 git guardrails 会拦截 `push`、`reset --hard`、`clean` 等危险命令，安装前请了解其影响。
- 想跟进更新可订阅作者 newsletter（原 README 提到约 6 万开发者）。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/skills
- 上游仓库：https://github.com/mattpocock/skills
- skills.sh：https://skills.sh/mattpocock/skills
- 作者 newsletter：https://www.aihero.dev/s/skills-newsletter
