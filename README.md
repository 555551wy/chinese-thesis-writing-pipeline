# chinese-thesis-writing-pipeline

面向中文硕博学位论文的串行写作与审校 Agent Skill（兼容 Agent Skills 开放标准，可用于 Claude Code、OpenAI Codex、OpenCode、OpenClaw 等主流编程与文档 Agent）。

## 目录结构

```text
chinese-thesis-writing-pipeline/
├── SKILL.md                                     # 主流程入口 (Step 0 -> Step 4 串行调度)
├── README.md                                    # 安装与使用说明
└── references/
    ├── anti-defensive-and-thesis-style.md       # 反防御性叙事法则、学位论文体例与五维验收清单
    ├── syntax-and-terminology-audit.md          # 中文主谓宾显性化、四类谓宾红线与反造词审计手册
    └── domain-terminology-and-style.md          # 机电液/EHA/轮腿平台与动力学控制领域术语库及风格指纹
```

## 核心能力

1. **反防御性学术叙事 (Step 1)**：清除自黑、免责、叠词弱化与过程流水账，按 6 级优先级客观呈现设计权衡与适用边界。
2. **汉语主谓宾与词性底层审计 (Step 2)**：抽检句子主干、补全缺省主语、拦截动宾语义错配与名动混搭并列、清除"进行/开展/实现 + 名动词"假谓语。
3. **反造词与领域术语锚定 (Step 3)**：拆解抽象复合黑话套娃，统一机电液/EHA/轮腿动力学领域易混术语（如 EHA 中文全称、转矩/横向/试验/黏性），并融合工学博士论文骨架与《机械工程学报》顶刊凝练语感。
4. **终审验收与 LaTeX 保护 (Step 4)**：五维回扫防止串联回退，坚持改写克制原则，审校 `.tex` 文件时严格保护命令、公式、引用与标签。

## 安装到其他 Agent

将解压后的 `chinese-thesis-writing-pipeline/` 整个文件夹复制到对应 Agent 的 skills 目录即可：

- **Claude Code**
  - 全局安装：`~/.claude/skills/chinese-thesis-writing-pipeline`
  - 项目级安装：`<project>/.claude/skills/chinese-thesis-writing-pipeline`
- **OpenAI Codex**
  - 全局安装：`~/.codex/skills/chinese-thesis-writing-pipeline`
  - 项目级安装：`<project>/.agents/skills/chinese-thesis-writing-pipeline`
- **OpenCode**
  - 全局安装：`~/.config/opencode/skills/chinese-thesis-writing-pipeline`
  - 项目级安装：`<project>/.opencode/skills/chinese-thesis-writing-pipeline`
- **OpenClaw**
  - 放入当前工作区的 `skills/chinese-thesis-writing-pipeline` 目录。

## 推荐调用方式

- **全链路审校润色（默认）**：
  > 使用 `chinese-thesis-writing-pipeline` 对下面这段第三章正文执行全链路审校（保留 LaTeX 公式和引用），输出修订正文与分阶段诊断表。
- **写作起草**：
  > 使用 `chinese-thesis-writing-pipeline` 起草第 2 章关于电静液作动器耦合动力学建模的 2.2 节，按给定参数和公式框架写作，缺失数据用占位符标出。
- **单步快检**：
  > 使用 `chinese-thesis-writing-pipeline` 只做 Step 2 谓宾与主干审计，逐句标出动宾错配、缺主语和假谓语。
