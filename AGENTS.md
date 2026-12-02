# MathMap Vault Security & Data Integrity Contract

本仓库（`/Users/oven/Documents/miaomathmap`）是数学知识图谱核心金库（Master Vault）。所有在此目录或其子目录下操作的 Agent、Subagent 与脚本，必须无条件遵守以下数据安全契约：

## 1. 严格作用域边界与防误删红线 (Strict Scope Boundary)
- **禁止无作用域批量删除**：严禁在未获得用户明确书面授权的情况下，使用通配符（如 `rm -rf *`、`shutil.rmtree` 搭配全局 glob）批量删除既有章节、切分包或题库目录。
- **局部任务绝对隔离**：若当前任务仅指定了特定书籍、章节或专题，操作范围必须严格锁定在该白名单内，绝对禁止波及或清理未指定的其他分册、章节或其他金库。
- **禁止静默粉碎**：任何对已有图谱目录的清理或迁移必须先做只读预检（`--dry-run`）与可验证备份，严禁使用 `ignore_errors=True` 吞噬删除异常。

## 2. 变更后工作区自检门禁 (Post-Mutation Git Audit)
- 执行任何批量写入、重构、迁移或治理命令后，必须检查 `git status --porcelain`。
- 若发现非本次目标范围的文件出现意外的 `deleted` 状态，必须立即阻断后续动作、回滚并向用户警报，绝不允许判定任务成功。

## 3. 手工编辑保护 (Preserve Manual Edits)
- 保护用户在 Obsidian 中手动添加的双链、标签、笔记批注、`<!-- BEGIN mathmap-knowledge-contribution:... -->` 外部贡献块，以及 Canvas 手工节点布局与连线，严禁无差别全量覆盖或抹除。

## 4. Canvas 生成与资产边界红线 (Canvas Asset Boundary)
- **唯一生成引擎**：本仓库中只有 `mathmap-curator-agent` 允许新建或更新 `.canvas` 文件；上游切分（`book-llmwiki-chunks-agent`、`question-type-graph-agent`）、入库融合（`mathmap-linker-agent`）与排版美化（`mathmap-beautifier-agent`）严禁产出任何 `.canvas` 文件。
- **非知识点类文件严禁生成 Canvas**：Canvas 仅用于正式教材与核心知识体系的逻辑图谱；严禁为同步练习、课后作业、单课时试卷、`exercise-tree` 习题树、无知识来源目录或仅含“一、单选题”等空分组占位框的文件生成 Canvas。

## 5. 协作流水线与细则入口
- 知识图谱结构、六 Agent 职责边界、命名/属性与质检门禁详规见 [Mathmap 总控与目录契约](Mathmap/AGENTS.md)。
- 原始切分成果存放于学段来源目录（如 `高中/课本/<来源书名>/`），每个教材切分包根目录下包含可顺序通读全书的 `<完整书名>.md` 与交接报告 `chunking-report.json/.md`。

## 6. 工作记录与 GitHub 交互式自动上传铁律
- **未上传 GitHub 不记录**：[工作记录](Mathmap/工作记录.md) **仅记录已成功上传（`git push`）至 GitHub 远程仓库的更新内容**；所有仅在本地运行、测试或暂存且尚未推送至 GitHub 的变更与过程日志（`.mathmap-runs/`），严禁提前写入 `Mathmap/工作记录.md`。
- **询问确认 + 自动推送与推后同步**：每次本地流水线收尾（Stage 7 之后），Agent 必须主动询问用户是否上传 GitHub；用户确认后由 Agent 自动调用 `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-pipeline-orchestrator/scripts/github_worklog.py push /Users/oven/Documents/miaomathmap --branch main` 自动提交、推送至 GitHub 并同步写入 `Mathmap/工作记录.md`（不再要求用户手动运行 Git 推送命令）。
