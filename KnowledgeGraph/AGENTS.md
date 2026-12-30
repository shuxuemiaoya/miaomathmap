# Mathmap 总控与目录契约（v3 · 六 Agent 协同架构）

本文件是 `/Users/oven/Documents/miaomathmap/Mathmap` 的核心操作宪章，严格遵守父目录 [Vault 安全与数据完整性契约](../AGENTS.md)，并与当前最新六 Agent 插件体系 100% 对齐。

## 1. 六 Agent 职责隔离矩阵（严禁越界）

| 序号 | Agent | 源码目录 | 独占职责与核心契约 | Canvas 权限 |
| :--- | :--- | :--- | :--- | :--- |
| 0 | `mathmap-pipeline-orchestrator` | `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-pipeline-orchestrator` | 文档分流、状态机托管、Gate 1/2/3 独立质检（对标人教A选必一第二章标杆）、定向打回重做（最多 3 轮）、Tier 1/Tier 2 分级自治、Gate 3 通过后询问是否启用美化 | 禁止自建 |
| 1 | `book-llmwiki-chunks-agent` | `/Users/oven/Documents/Mathematics-Knowledge-code/book-llmwiki-chunks-agent` | 单源正式教材/讲义语义切分 + **单源 L1–L4 Canvas 创建与审计**：输出至来源命名目录 `<chunk_out>`（12 目录 + 单源 `canvas/` + 根目录完整通读全书入口 `<完整书名>.md` + 统一前缀 `prefixed-bound-v2` + v2 纯净正文 + 十类缺陷门禁 + 密封 `chunking-report.json/.md`） | **单源 L1–L4 唯一创建者**（仅限正式教材） |
| 2 | `question-type-graph-agent` | `/Users/oven/Documents/Mathematics-Knowledge-code/Question Type Graph` | 教辅/刷题库/真题切分与答案精确匹配，产出 `handoff-report.json/.md`（默认 `generate_canvas: false`） | **严禁生成** |
| 3 | `mathmap-linker-agent` | `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-linker-agent` | 零篡改入库融合（教材走 `import_book_chunks.py` + `preserve-chunks-verbatim/v1`；教辅走 `prepare_exercise_tree.py` + `import_book_graph.py`）、全局台账分配、跨源去重与 `article-reviews`/`concept-ownership` 落盘，以及 **`mathmap-canvas-fusion`（迁移单源 Canvas 至 `KnowledgeGraph/canvas/` + 融合全部知识串联知识点入 `KnowledgeGraph/canvas/miaomathmap.canvas`）** | **单源迁移 + 全局融合总图 `miaomathmap.canvas`** |
| 4 | `mathmap-curator-agent` | `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-curator-agent` | 纯三模块存量治理：存量内容与边界修复（模块一）、断链审计与直接引用双向反向引用同步（模块二，含 `被画布引用`）、命名与静态 YAML 属性终检（模块三，白名单保护 `canvas/miaomathmap.canvas`） | **不新建 Canvas**（仅只读审计与反链同步） |
| 5 | `mathmap-beautifier-agent` | `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-beautifier-agent` | **可选（默认关闭 `beautifier_enabled: false`）** 原子笔记排版优化与三套主题美化（`minimal-callout`/`minimal-clean`/`rich-callout`），仅在 Gate 3 通过并获用户明确确认后运行 | **严禁生成** |

## 2. 十二内容目录 + `canvas/` 结构红线

- **十二内容目录**：
  - 四组原子与对应组织层：`习题/`（含独立原子 `习题/解析/`）↔ `题型/`、`知识点/` ↔ `知识串联/`、`问题袋/` ↔ `问题归类/`、`概念或公式/`（含 `概念/`、`公式/`）↔ `公式总结/`；
  - 两个独立轻原子目录：`约定与规定/`（`R` 前缀，数学默认前提/补充规定/符号作图规范）、`小提示/`（`T` 前缀，教材边注/生活类比/方法提示/易错提醒/思考点拨）；
  - 新增独立扩展原子目录：`趣味知识/`（`F` 前缀身份、`kind: fun_knowledge`；存放数学应用、生活原型、历史文化与课外拓展，和核心知识讲解、小提示分开；单来源正文须独立自洽，配图存本容器 `attachments/`，在课时原位置嵌入）；
  - 上层展开导航：`组织层/`（每套教材/体系汇总为 `组织层/<体系名>.md`）。
- **知识图谱层**：`canvas/`（全库融合总图 `canvas/miaomathmap.canvas` + 单源 `一层/`、`二层/`、`三层/`、`四层/` 及更深层 + `canvas/索引.md`）。
- **附件池**：每个原子容器按需自持 `attachments/<sha256前2位>/<完整sha256>.<ext>`，不预建空桶，不建顶层总附件池。
- **隐藏状态与台账**：`.mathmap-linker/` 存放 `import-registry.json`、`knowledge-number-ledger.json`、`exercise-number-ledger.json`、`sources/`、`source-archives/`、`article-reviews/`、`concept-ownership/` 与 `backups/`。

## 3. 统一命名与 v2 纯净正文铁律

1. **统一 `类型-名称` 前缀（`prefixed-bound-v2`）**：
   - `知识点/` → `知识点-<纯净名称>.md`
   - `概念或公式/概念/` → `概念-<纯净名称>.md`；`公式/` → `公式-<纯净名称>.md`
   - `约定与规定/` → `约定-<纯净名称>.md`
   - `小提示/` → `小提示-<纯净名称>.md`
   - `趣味知识/` → `趣味知识-<纯净名称>.md`（来源包 `local_id`，Mathmap 稳定 `F` 身份；含 `类别`、`来源`、`来源知识点`；知识点用 `趣味知识` 双链属性关联）
   - `问题袋/` → `<来源活动前缀>-<名称>.md`（严格按教材栏目：`情境引入-`、`思考-`、`探究-`、`观察-`、`问题-`、`思考·交流-`、`尝试·思考-`、`观察·思考-`、`回顾·反思-` 等，禁二次叠加双前缀）
   - `canvas/` → `canvas-<内容名称>.canvas`（全局融合总图 `canvas/miaomathmap.canvas` 与历史根总图 `mathmap.canvas` 保持原名）
   - `题型/` 与 `知识串联/` 保持来源树状目录与具体内容名，严禁强加类型前缀。
2. **绑定式习题与解析编号**：
   - 题目：`习题/Q<3位学科码><9位题号>.md`（数学学科码 `070`）；
   - 解析：`习题/解析/A<3位学科码><9位题号>-<2位解析序号>.md`（严格绑定所属 Q 题号，如 `Q070000000001.md` ↔ `A070000000001-01.md`）；禁止新增无 `-01` 绑定后缀的旧式解析文件名。
3. **v2 纯净原子标准（`source-independent/v2`）**：
   - 单来源原子（K/P/C/H/R/T/F/Q/A）正文严禁保留重复 `# 标题`、单来源 `## <来源>`、`## 定义摘录（来源原文）`、游离活动标签（`思考`/`探究`/`观察`/`问题`）以及管理导航分节（`## 相关知识点`/`## 所属组织`/`对应题目：`/`> 来源：` 等）；
   - 独立卡片（`概念或公式/`、`约定与规定/`、`小提示/`、`趣味知识/`）必须语义自洽（展开 `方程(2)`、`式①`、`上式`、`如图` 等残缺指代，补全成立条件与定义域）并通过 KaTeX 校验；
   - 解析 `A*.md` 整体使用 `> [!faq]- <来源名>` 折叠 Callout 包裹；`Q*.md` 末尾顶层使用 `![](解析/A*.md)` 嵌入解析。
4. **正文零篡改与语义决策归 LLM**：
   - **练习闭合与隐含课时边界**：教材中的一组“练习”是课时收束的重要边界证据。须通读练习前后完整上下文，结合学习目标、方法和例题作用审核是否开启新知识组织；即使没有显式新标题、情境引入或新节号，只要练习结束后教学目标转向（如几何性质转向方程应用），也应建立独立课时。不得把同节多个练习块合并到页尾，须为每个已审核课时保留原位练习与独立归属；也不得仅凭“练习”字样或题号机械拆课。审核记录须说明原文范围、练习位置、目标变化及拆分/保留理由。
   - **课时分拆与画布同步**：已审核为不同课时的组织页须同步拆分独立四层图、课时专属练习入口与三层导航；不能只修改标题或自动标记共用图来替代修复。迁移时保留节点身份、尺寸和相对排版，保留旧图留存节点坐标；跨课时连线经语义复核后记录替代关系，严禁悬空边。
   - `book-llmwiki-chunks-agent` 切分主原子必须经 LLM 通读全文确定连续 `source_range` 切片，并双端审核例题解析尾界，杜绝 D1–D10 十类缺陷；
   - `mathmap-linker-agent` 导入切分包必须严格遵守 `preserve-chunks-verbatim/v1`，**禁止私自改写、截断或重写上游原子正文**，若发现上游缺陷须阻断并退回 `book-llmwiki-chunks-agent` 重做。

## 4. 属性职责隔离与双向反链铁律

- **静态固有属性（模块四 `mathmap-schema-normalizer` 独占）**：`id`、`kind`、`title`、`subject_code`、`knowledge_number`、`learning_objective`、`类别`、`tags`、`来源`、`来源知识点`、`引出知识点`、`answer_ids`、`question_id`、`solution_status`、`knowledge_ids`、`先修知识`、`约定与规定`、`小提示`、`趣味知识`、`相关知识点`、`chapter_classifications`、`question_type_classifications`、`canvas` 等；严禁写入 v1 精确追溯键（`source_id`/`source`/`source_files`/`source_node_keys`/`所属组织`）。
- **派生双向反向引用（模块三 `mathmap-link-optimizer` / `backlink_sync.py` 独占）**：`被引用`、`被题型引用`、`被画布引用`；仅收录直接引用、仅非空写入、为空自动清理、正向扫描强制跳过受管反向键以防成环，绝不在正文生成“引用本原子”分节。两个模块严格正交、互不覆盖。

## 5. 规范文档与快捷索引

- [目录规范](docs/目录规范.md) — 12 内容目录 + `canvas/`、命名前缀、静态 YAML 键序与切分包规范
- [原子与学习关系规范](docs/原子与学习关系规范.md) — 原子契约、v2 纯净标准、十类缺陷（D1–D10）与双向反向引用
- [来源导入与迁移规范](docs/来源导入与迁移规范.md) — 六 Agent 协同流程、Gate 1/2/3 门禁、Tier 1/2 分级自治与迁移恢复
- [知识图谱与 Canvas 规范](docs/知识图谱与Canvas规范.md) — Book 单源建图、Linker 迁移与全库融合、手工布局保护与质检
- [图片存放规范](docs/图片存放规范.md) — 原子图片 SHA-256 分桶、相对路径与无损留存规则
- [排版美化规范](docs/排版美化规范.md) — 第 5 子 Agent（`mathmap-beautifier-agent`）可选三主题美化与不变量护栏
- [Wiki 编纂与发布规范](docs/Wiki编纂与发布规范.md) — 跨来源 Wiki 增量编译与发布契约
- [知识点清单](docs/知识点清单.md) — **四维正交五表 `知识串联/` 速查清单**（体系总览 / 正课课时 / 建模拓展小结 / 题型挂载关系 / 覆盖 KID 纯编码反查；不按章节拆表、不列原子层，供 `题型/` 精确链接进 `知识串联/`）
- [工作记录](工作记录.md) — **用户选择上传后，先记录本次工作内容及全库快照，再与成果一并提交、一次上传**（`mathmap-pipeline-orchestrator/scripts/github_worklog.py push`；选择上传同时授权记录，失败保留整批本地提交供重试，未确认时不添加本次记录）
- [总索引](索引.md) — 已导入来源入口与全局导航

## 总结卡与讲解卡

- 全库新增资料不再提取、生成或补齐重点卡。既有小学资料沿用原有卡片和画布，不做追溯迁移。
- 总结卡放在 `总结性知识点/总结-<数学标题>.md`。来源写入 `来源`，文件名、标题、画布别名都不附书名。重名先核对正文，必要时按数学含义消歧，禁止覆盖。
- 仅在讲解卡正文直接支持该知识任务且审核通过时，写入 `summarizes` 和反向的 `来源总结`。上位概念、相邻内容、拓展知识和同名候选均不能代替直接对应。
- 暂无直接对应时，保留原书顺序、题解与辅助卡引用。标记 `link_status: pending`，在[待补清单](docs/待补讲解性知识点的总结卡.md)及缺口登记中逐条列出。不得挂父级、建占位卡或嵌入讲解节点。补齐正文后逐条审阅，再同步双向关系、画布与清单。
- 高中三、四层讲解节点首行保留讲解链接，下面按原书顺序嵌入全部直接总结。没有直接总结时只显示讲解链接。保留原有节点 ID、坐标、尺寸、边和批注，概念与公式原卡继续保留。
