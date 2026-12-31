# Software Project Learning

一个统一的软件项目学习 Skill。默认进入“项目深度精讲模式”，专业面试训练作为可切换附加模式。每次开启新上下文先确认当前项目名，并按可读路径 `project/<项目名>/学习快照.json` 对接 RDS-JBryon。

## 两种模式

| 模式 | 学习内容 | 回答反馈 |
|---|---|---|
| 项目深度精讲（默认） | 需求 → 问题 → 方案 → 结果 + Mermaid 图 + 源码/模拟实现例子 | 强确认门槛后必反问（每次 1 题、整模块最多 3 条、不过深）；复述只评不卡；按 100 分制（需求 10 / 问题 40 / 方案 40 / 结果 10）评价 |
| 专业面试（按需切换） | 完整项目学习能力，加面试官视角追问与表达训练 | 100 分制面试评分与标准答案；STAR 按需开启 |

每个新业务链路按 **需求 → 实际业务问题 → 解决方案（跨服务/调用链优先 `sequenceDiagram`，分支/演进用 `flowchart`，并按图带例子走完一遍暴露易错业务问题；涉及数据库时补 `erDiagram` 讲清 E-R 关系）→ 源码定位与功能例子 → 结果与核心边界（附简洁可口述答案，取舍与验证按需展开）→ 暂停等待确认** 组织。表达幽默、循循善诱、**说人话少堆书面术语**（保证能直接拿去面试讲），类比后回到真实机制。详见 [详细单元讲解格式](references/detailed-lesson-format.md) 与 [完整单元输入/输出示例](references/examples/unit-2-complete-dialogue.md)。余票展示的完整合成单元见 [余票查询完整对话样例](references/examples/ticket-query-rds-complete-dialogue.md)。范例里的技术结论属于 12306 案例；其他项目必须重新核对源码。

## 正式问答与回顾

- **“展开复习”**（同对话/新对话通用）：从快照读取题目并按最新分数从低到高排序逐题复盘；作答后更新最新分数、保留首次原答与历史评分时间线，并可举一反三追加新题（等到 `projected` 才算保存）。
- **次日轻量口头回忆**：先只读昨日框架，由用户先回忆，补缺后再看当天计划；回顾问答与反馈**零写入**。
- 正式学习和模拟面试共用 RDS-JBryon 同一项目 JSON 快照；保存学习框架、源码锚点、面试题、原答及时间线。首答不可被润色稿覆盖，写入状态以真实 RDS 回执 `projected` 为准。

项目路由、标准操作步骤、快照结构、RDS 状态与冲突处理见 [RDS-JBryon 项目快照契约](references/rds-jbryon-runtime.md)。用户用 `project-12306`、`bilibili`、`rpc` 等可读名称定位项目，不需要提供 UUID。

## 材料与事实

- 有源码：以实际实现为证据，文档与源码冲突时并列指出差异，标注推断。
- 无源码（只有简历/回忆/需求）：先提 1—2 个关键问题共同商议确认前提，再按“需求 → 问题 → 方案 → 结果”生成带模拟实现标注的参考方案。

默认只读，不自动修改项目、部署或保存长期掌握度。

## 入口与验证

- 执行规则：[SKILL.md](SKILL.md)
- 详细单元讲解格式：[detailed-lesson-format.md](references/detailed-lesson-format.md)
- 完整单元输入/输出示例：[unit-2-complete-dialogue.md](references/examples/unit-2-complete-dialogue.md)
- 余票查询完整单元样例：[ticket-query-rds-complete-dialogue.md](references/examples/ticket-query-rds-complete-dialogue.md)
- RDS-JBryon 项目快照契约：[rds-jbryon-runtime.md](references/rds-jbryon-runtime.md)
- 项目深度精讲评分：[standard-mode.md](references/standard-mode.md)
- 专业面试训练：[interview-mode.md](references/interview-mode.md)
- 项目建模：[project-modeling.md](references/project-modeling.md)
- 源码追踪：[source-tracing.md](references/source-tracing.md)
- 可靠性与优化审查：[reliability-review.md](references/reliability-review.md)
- 可复制提示：[copy-paste-prompt.md](references/copy-paste-prompt.md)
- 行为场景：[behavior-scenarios.md](tests/behavior-scenarios.md)

在仓库根运行 `python -m unittest discover -s software-project-learning/tests -v` 检查包完整性；教学效果还需结合行为场景人工验证。
