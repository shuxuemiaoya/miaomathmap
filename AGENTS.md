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
- **非知识点类文件严禁生成 Canvas**：Canvas 仅用于正式教材与核心知识体系的逻辑图谱；严禁为同步练习、课后作业、单课时试卷、`exercise-tree` 习题树、无知识来源目录或仅含“一、单选题”等空分组占位框的文件生成 Canvas。

## 5. 协作流水线与细则入口
- 知识图谱结构、六 Agent 职责边界、命名/属性与质检门禁详规见 [Mathmap 总控与目录契约](KnowledgeGraph/AGENTS.md)。
- 原始切分成果存放于学段来源目录（如 `高中/课本/<来源书名>/`），每个教材切分包根目录下包含可顺序通读全书的 `<完整书名>.md` 与交接报告 `chunking-report.json/.md`。

## 6. 工作记录与 GitHub 同批上传铁律
- **一次确认同时授权记录与上传**：本地流水线收尾（Stage 7 之后）主动询问用户是否“记录本次工作内容并上传 GitHub”。用户选择上传即同时授权两项工作，无需另行确认是否写记录；尚未确认或选择暂不上传时，不添加本次记录，也不清空已有记录，过程日志留在 `.mathmap-runs/`。
- **先记录，再一并提交与上传**：确认后由 Agent 调用 `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-pipeline-orchestrator/scripts/github_worklog.py push /Users/oven/Documents/miaomathmap --branch main --note "<本次已完成工作、范围与验收结果>"`，先生成 `KnowledgeGraph/工作记录.md`，再把成果和记录一并提交、一次推送并核验远程；不得先上传成果再另行补推记录，不要求用户手动执行 Git 命令。
- **失败保留整批重试**：推送失败时保留同一本地提交中的成果和记录，不标记上传完成；重试不得重复追加本批次。

<!-- mathmap-canvas-contract:start -->
职责规范源：总控插件 `contracts/pipeline.json`（revision 3）。
- 单源正式教材 L1–L4 创建：`book-llmwiki-chunks-agent`。
- 单源 Canvas 无损迁移：`mathmap-linker-agent`。
- 全库总图融合：`mathmap-linker-agent`。
- Curator 只做内容/链接/属性治理及反链，不创建 Canvas。
- 教辅题型树、试卷和 Beautifier 严格零 Canvas。
<!-- mathmap-canvas-contract:end -->
