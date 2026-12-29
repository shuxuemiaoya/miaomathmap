# 知识图谱与 Canvas 规范（v5 · 单源建图与全库融合解耦）

在最新 v5 六 Agent 架构中，Canvas 职责严格按「**单源建图**」与「**全库融合**」解耦：
- **`book-llmwiki-chunks-agent`**（`skills/book-canvas-builder`）：专职负责**单源正式教材**的 L1–L4 Canvas 创建与单源审计（产出在 `<chunk_out>/canvas/`）。
- **`mathmap-linker-agent`**（`skills/mathmap-canvas-fusion`）：不新建单源 L1–L4 Canvas，仅专职负责：① 通过 `scripts/migrate_source_canvases.py` 将单源 Canvas 无损迁移至 `KnowledgeGraph/canvas/` 并重写链接路径；② 通过 `scripts/fuse_master_canvas.py` 参考全部单源 Canvas，将所有 `KnowledgeGraph/知识串联/` 下的知识点跨教材融合进全局总图 **`KnowledgeGraph/canvas/miaomathmap.canvas`**。
- **`mathmap-curator-agent`**：不再创建 Canvas，仅通过 `link_audit.py` / `backlink_sync.py` 只读巡检 `.canvas` 链接并同步 `被画布引用`，并在 `schema_audit.py` 中白名单保留 `canvas/miaomathmap.canvas`。
- **`question-type-graph-agent`** 与 **`mathmap-beautifier-agent`**：严格遵守零 Canvas 红线。

## 1. 资产边界铁律（红线）

- **允许生成 Canvas**：仅限正式教材与具有实质概念/推导层级的学科核心知识体系。
- **严禁生成 Canvas**：同步练习、课后作业、单课时试卷、`exercise-tree` 习题树、无知识来源目录、拓展/小结学习单元，以及仅含“一、单选题”“二、填空题”等题型占位组框而无实质概念推导边的空画布。

## 2. 多层级画布架构

全部画布统一存放于小写的 `KnowledgeGraph/canvas/` 目录：

| 层级 | 路径模式 | 归属与承载内容 |
| :--- | :--- | :--- |
| **全局融合总图** | `canvas/miaomathmap.canvas` | **`mathmap-linker-agent` 维护**（白名单豁免 `canvas-` 前缀）：打破单书边界，按数学学科主题域融合全库所有 `知识串联/` 知识点（轻量 `[[KnowledgeGraph/讲解性知识点/...\|短名]]` 卡片、零嵌入、零重叠），参考单源 Canvas 保留域内推导边并叠加跨章/跨册绿色先修依赖边 |
| **一层（单册全书）** | `canvas/一层/canvas-<体系名>.canvas` | **`book-llmwiki-chunks-agent` 创建、Linker 迁移**：单册教材总览，下链全部二层章图（纯导航节点，不嵌原子/重点） |
| **二层（单册章图）** | `canvas/二层/<体系名>/canvas-<章名>.canvas` | 单章极简知识结构图（自上而下复刻教材小结结构图，零分组框/零配色/零嵌入，下链三层节图、拓展 `.md` 与精炼短名核心知识点） |
| **三层（单册节图）** | `canvas/三层/<体系名>/canvas-<节名>.canvas` | 节级导图：骨架源自 `知识串联/` 链接（去例题/小提示/局部思考），知识点节点内部下方嵌入核验 `重点`（及至多 1 条简洁核心公式） |
| **四层（单册课时详图）** | `canvas/四层/<体系名>/canvas-<课时名>.canvas` | 课时详图：四列标准网格排布，知识点节点内部下方嵌入核验 `重点`（及至多 1 条核心公式） |
| **画布索引** | `canvas/索引.md` | 顶部展示全库总图 `miaomathmap.canvas`，其下列出各单源体系一层总入口，保留区块外手工批注 |

## 3. 核心绘制、融合与保护规则

1. **手工布局 100% 保护与碰撞避让**：单源迁移与全局融合均按实际目标路径匹配既有节点，完整保留手工节点的 ID、坐标、尺寸、颜色、批注与连线；新增节点通过包围盒碰撞检测自动避让。
2. **课时 YAML `canvas:` 属性同步**：`知识串联/` 正式课时页在 YAML Frontmatter 维护 `canvas: ["[[KnowledgeGraph/canvas/...]]"]`；`backlink_sync.py` 自动为被单源画布及 `miaomathmap.canvas` 引用的知识点同步 `被画布引用`。
3. **全局融合配置持久化**：跨教材学科主题域与跨章/跨册依赖边审定记录保存于 `KnowledgeGraph/.mathmap-linker/miaomathmap-fusion-spec.json`，后续导入新教材（如选择性必修系列）可直接增量融合进 `miaomathmap.canvas`。

## 4. 标准构建、迁移、融合与质检命令

```bash
# 1. 单源教材创建 L1-L4 Canvas（book-llmwiki-chunks-agent）
cd /Users/oven/Documents/Mathematics-Knowledge-code/book-llmwiki-chunks-agent
python3 scripts/canvas_updater.py "<chunk_out>" --output . --mode full-scope --system "<体系名>" --apply
python3 scripts/canvas_audit.py "<chunk_out>" --output .

# 2. 单源 Canvas 无损迁移入库 + 全局 miaomathmap.canvas 融合（mathmap-linker-agent）
cd /Users/oven/Documents/Mathematics-Knowledge-code/mathmap-linker-agent
python3 scripts/migrate_source_canvases.py /Users/oven/Documents/miaomathmap --chunk-dir "<chunk_out>" --source-id "<sid>" --system "<体系名>" --apply
python3 scripts/fuse_master_canvas.py /Users/oven/Documents/miaomathmap --apply
python3 scripts/fuse_master_canvas.py /Users/oven/Documents/miaomathmap --audit-only

# 3. 全库断链巡检与双向反向引用同步（mathmap-curator-agent）
cd /Users/oven/Documents/Mathematics-Knowledge-code/mathmap-curator-agent
python3 scripts/link_audit.py /Users/oven/Documents/miaomathmap
python3 scripts/backlink_sync.py /Users/oven/Documents/miaomathmap --apply --backup <run_dir>/backlink-backup --sync-registry
```

## 5. 验收门禁（纳入 Gate 1 / Gate 2 / Gate 3）

- 单源 L1–L4 经 `book-llmwiki-chunks-agent/scripts/canvas_audit.py` 返回 `gate_passed: true`；
- 全局融合总图 `KnowledgeGraph/canvas/miaomathmap.canvas` 经 `mathmap-linker-agent/scripts/fuse_master_canvas.py --audit-only` 返回 `gate_passed: true`（100% 知识串联覆盖、0 重复、0 断链、0 重叠、0 嵌入）；
- 再次运行 `fuse_master_canvas.py --dry-run` 与 `backlink_sync.py --dry-run` 均返回 0 变更（跨进程幂等）。
