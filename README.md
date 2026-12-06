# Learning-well

**真正学会的标志，是关掉 AI 之后，你依然会。**

*Learn with AI. Think without it.*

Learning-well 是一个开源、自适应的 AI 学习 Skill。它把 AI 从知识讲解器变成学习导师：帮助你理解复杂知识、主动回忆、纠正错误，并把知识应用到陌生问题中。

![MIT](https://img.shields.io/badge/license-MIT-green) ![Status](https://img.shields.io/badge/status-public%20preview-blue)

## 为什么做 Learning-well？

看懂解释，不等于能够独立解释。做对原题，不等于能够解决新问题。读完一门课，也不等于长期记住了它。

Learning-well 的目标不是生成更多学习资料，而是让学习者逐渐获得独立使用知识的能力。

| 普通 AI 问答 | Learning-well |
| --- | --- |
| 回答当前问题 | 根据目标选择教学、练习或复习 |
| 给出容易理解的解释 | 解释之后可检验独立提取 |
| 重复讲解错题 | 定位错误、提供反馈、换题复测 |
| 依赖当前对话 | 在宿主支持且获授权时记录学习状态 |

## 四个教学目标

- **自愿入门**：用真实问题、具体例子与合适的记忆线索降低学习门槛。
- **主动回味**：让日常情境成为主动回忆知识的机会。
- **正确记忆**：保留术语、条件、方向与例外，避免助记造成误解。
- **独立推理**：逐步撤除提示，在新问题中检验理解与迁移。

## 如何使用

将 [skills/learning-well](skills/learning-well/) 整个目录复制到支持 Agent Skills 的宿主所指定的技能目录，按宿主文档启用。不要只复制 SKILL.md，参考模块和模板也需要保留。

```bash
git clone https://github.com/caiwu557-ai/learning-well.git
```

然后直接用自然语言提出学习需求，无须记忆命令。

| 你可以这样说 | 学习模式 |
| --- | --- |
| 用一句话解释这个术语 | ANSWER |
| 从原理讲懂补体级联 | TEACH |
| 带我系统学习头颈部解剖 | COURSE |
| 继续上次课程 | RESUME |
| 考我股三角，一题一题来 | TEST |
| 帮我复习容易混淆的细胞因子 | REVIEW |
| 给我一道新的病例推理题 | TRANSFER |
| 把本轮知识整理成复习卡片 | EXPORT |

## 学习循环

**定位目标 → 理解知识 → 独立提取 → 精确反馈 → 调整难度 → 延迟复习 → 迁移应用**

不是每次问答都要走完整流程。你可以只看答案、跳过测试或停止课程。没有实际作答，就不会被标记为已经掌握。

## 项目结构

```text
skills/learning-well/
  SKILL.md          # 核心路由与教学契约
  references/      # 教学、课程、提取、连续学习、证据与质量
  templates/       # 学习计划、文章、状态、事件与交接
  tests/           # 30 个行为验收场景
```

学习状态记录区分接触、有提示完成、即时无提示通过与延迟无提示通过。跨会话保存依赖宿主能力与用户授权；本项目不会自行取得文件权限。

## English

Learning-well is an open-source adaptive tutoring skill for AI agents. It combines clear explanations, retrieval practice, corrective feedback, spaced review and transfer tasks. Its goal is independent learning, not dependence on generated answers.

Install the complete skill directory in a compatible host, then ask to learn, practice, review or resume a topic. Direct answers and optional practice are respected. Persistence and scheduling depend on the host and explicit permission.

## Evidence, limitations & credits

The design integrates the author's KnowStick teaching framework with general learning-science principles. DBS Learn is acknowledged as inspiration for continuous learning; upstream source files are not bundled or relicensed. See [evidence](skills/learning-well/references/evidence.md) and [provenance](skills/learning-well/references/integration.md).

This is a public preview. The [acceptance plan](skills/learning-well/tests/acceptance.md) is not a report of completed experiments. Host-specific installation and learning outcomes have not been independently validated. Medical learning examples are educational, not clinical advice.

## License

[MIT](LICENSE) — original public-edition material.

If this project helps you learn independently, consider starring the repository or sharing a reproducible learning scenario in Issues.
