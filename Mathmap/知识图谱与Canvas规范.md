# 知识图谱与 Canvas 规范（v3 · Curator 独占引擎）

在最新六 Agent 架构中，**`mathmap-curator-agent` 是整个知识图谱体系唯一合法的 Canvas 生产与维护引擎**。`book-llmwiki-chunks-agent`、`question-type-graph-agent`、`mathmap-linker-agent` 与 `mathmap-beautifier-agent` 均严格遵守零 Canvas 红线。

## 1. 资产边界铁律（红线）

- **允许生成 Canvas**：仅限正式教材与具有实质概念/推导层级的学科核心知识体系。
- **严禁生成 Canvas**：同步练习、课后作业、单课时试卷、`exercise-tree` 习题树、无知识来源目录，以及仅含“一、单选题”“二、填空题”等题型占位组框而无实质概念推导边的空画布。

## 2. 多层级画布架构

画布统一存放于小写的 `canvas/` 目录，全库总图位于 `Mathmap/mathmap.canvas`：

| 层级 | 路径模式 | 承载内容 |
| :--- | :--- | :--- |
| **总图** | `Mathmap/mathmap.canvas` | 全库学科宏观总图与跨体系核心入口（保持原名，不加 `canvas-` 前缀） |
| **一层（全书）** | `canvas/一层/canvas-<体系名>.canvas` | 单册教材或完整知识体系总览，下链全部二层章图 |
| **二层（章）** | `canvas/二层/<体系名>/canvas-<章名>.canvas` | 单章知识结构、审核过的跨节先修边，下链全部三层节图与章节拓展图 |
| **三层（节 / 拓展）** | `canvas/三层/<体系名>/canvas-<节名或拓展名>.canvas` | 节级导图（含下层课时入口、知识点卡及重点/概念挂接）；章节级拓展单元（`阅读与思考`、`探究与发现`、`<章名> 小结`）同步生成三层图（`小结` 强制带章名前缀防止多章碰撞） |
| **四层（课时详图）** | `canvas/四层/<体系名>/canvas-<课时名>.canvas` | 具体课时的精细知识拓扑，每个知识点正下方挂接经核验的唯一 `重点-*.md` 及从正文直接提取的 `概念-*.md`、`公式-*.md` 独立文件节点，逐级返回上层 |
| **画布索引** | `canvas/索引.md` | 由 Curator 受管区块自动维护各体系一层总入口，保留区块外手工批注 |

## 3. 核心绘制与保护规则

1. **禁止裸公式文本卡替代原子文件**：画布上挂接的重点、概念与公式必须直接链接真实的 `Mathmap/概念或公式/重点/重点-*.md`、`概念/概念-*.md` 与 `公式/公式-*.md` 文件节点，依据 `.mathmap-linker/concept-ownership/<KID>.json` 精准挂接，严禁用手工裸文本卡代替独立原子。
2. **手工布局 100% 保护与碰撞避让**：
   - 增量更新既有 `.canvas` 时，按实际链接目标识别既有节点，完整保留手工节点的 ID、坐标、尺寸、颜色、分组、批注与手工连线；
   - 新增节点必须执行包围盒碰撞检测（bounding-box collision avoidance）自动避让既有节点，严禁覆盖或压叠已有排版。
3. **课时 YAML `canvas:` 属性自动同步**：
   - `知识串联/` 下每份实际课时页与章节拓展单元页在 YAML Frontmatter 维护 `canvas: ["[[Mathmap/canvas/...]]"]` 双链列表；
   - 四层课时页绑定对应四层详图，章节级拓展单元（`阅读与思考`/`探究与发现`/`小结`）绑定对应三层详图；
   - 反向引用同步（`backlink_sync.py`）自动为被画布直接引用的知识点、概念、公式、重点等写入 `被画布引用`（`知识串联/` 已有专属 `canvas` 键，默认不重复写入）。

## 4. 标准构建、更新与质检命令

在 `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-curator-agent` 目录下执行：

```bash
# 1. 全层级只读预检（L4 -> L3 -> L2 -> L1 + canvas/索引.md + 课时 YAML canvas 同步）
python3 scripts/canvas_updater.py /Users/oven/Documents/miaomathmap \
  --mode full-scope \
  --system "人教A-必修第一册" \
  --report <run_dir>/canvas-plan.json

# 2. 经预检无误后带备份事务写入 + 台账哈希同步
python3 scripts/canvas_updater.py /Users/oven/Documents/miaomathmap \
  --mode full-scope \
  --system "人教A-必修第一册" \
  --apply \
  --backup <run_dir>/canvas-backup \
  --sync-registry \
  --report <run_dir>/canvas-apply.json

# 3. 独立画布质检（断链、节点重叠、重点/概念漏挂、非法占位图、课时 canvas 属性核验）
python3 scripts/canvas_audit.py /Users/oven/Documents/miaomathmap \
  --report <run_dir>/canvas-audit.json

# 4. 刷新全库双向反向引用（同步 `被画布引用`）并复验幂等
python3 scripts/backlink_sync.py /Users/oven/Documents/miaomathmap \
  --apply --backup <run_dir>/backlink-backup --sync-registry
```

## 5. 验收门禁（纳入 Gate 3 · 占 20 分）

- 全部正式教材体系均具备完整的 L1 → L2 → L3 → L4 闭环画布链与 `canvas/索引.md` 入口；
- `canvas_audit.py` 返回 `gate_passed: true`：0 断链、0 非法占位画布、0 节点重叠、所有知识点均已挂接唯一重点卡、所有课时与章节拓展页 `canvas:` 属性指向有效画布；
- 再次运行 `canvas_updater.py --dry-run` 与 `backlink_sync.py --dry-run` 均返回 0 变更（跨进程幂等）。
