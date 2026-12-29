# Wiki 编纂与发布规范（v3）

Mathmap Wiki 在已完成 Gate 3 验收的 `/Users/oven/Documents/miaomathmap/Mathmap` 之上，独立维护跨来源语义实体、综合讲解与有据知识关系。本地原子入库、Curator 治理、可选美化、Wiki 编译与网站发布各自解耦、按独立范围执行。

## 1. 输入与增量编纂原则

- **前置前提**：原始教材与教辅必须先完整走完 [来源导入与迁移规范](来源导入与迁移规范.md) 的 Gate 1 → Gate 2 → Gate 3 闭环，严禁直接从未经验收的切分包编译 Wiki。
- **增量变更交接**：导入或治理完成后，可基于入库变更集（`import-change-set/v1`）或与上一次快照的哈希比对定位受影响的实体、来源表述与关系，仅增量复审受影响决定，保护未变动实体的已发布状态与手工编辑。
- **同义聚合与异义保留**：跨来源同义实体共享单一 `entity_id`，`contributions` 完整保留每个来源的原文、ID、路径与 SHA-256；同名异义概念、一般情况与特例以及各来源独立组织树一律独立保留。
- **事实与编辑分层**：来源事实标 `origin: source`，明确授权的跨源综合、对比与教学推断标 `origin: editorial` 并绑定字符区间证据 `[start, end)` 与 `sha256`；若发现上游原子边界或 OCR 错误，先通过 `mathmap-curator-agent` 回库修复，再重编 Wiki。
- **有据关系图**：仅维护有证据支持的有向边（`prerequisite`、`motivates`、`derives`、`practices`/`applies`、`has_answer`、`contains`、`scope`、`references`、`contrasts`、`analogous`、`broader`），强制保证 `prerequisite` 与 `contains` 无环。

## 2. 核心数据契约

| 契约 | 关键字段与约束 |
| :--- | :--- |
| `import-change-set/v1` | `run_id`、`source_ids`、`before_digest`、`after_digest`、`changes`（记录库内相对路径、前后 SHA-256、`create/update/remove` 与类别） |
| `wiki-review/v1` | `status: passed`、`input_digest`、`identities`、`pages`、`relations`、`redirects`、`pending`（激活前清空阻塞项） |
| `graph-snapshot/v1` | `graph_id: mathmap`、内容寻址 `version`，含 `nodes/edges/sources/aliases/redirects/assets/pending` 与按需加载页面 JSON |
| `personal-patch/v1` | 个人标注与私有节点（`private:<UUID>`）独立于共享图谱，共享编译与发布严禁读写个人补丁 |

## 3. 本地编译、查询与发布命令

在 `/Users/oven/Documents/Mathematics-Knowledge-code/mathmap-linker-agent` 目录下运行，输出目录独立置于 `/Users/oven/Documents/miaomathmap/Mathmap-Wiki`（不污染 `KnowledgeGraph/`）：

```bash
python3 skills/mathmap-wiki/scripts/mathmap_wiki.py prepare \
  /Users/oven/Documents/miaomathmap/Mathmap \
  --output /Users/oven/Documents/miaomathmap/Mathmap-Wiki \
  --report /Users/oven/Documents/miaomathmap/.mathmap-runs/wiki-review.json

python3 skills/mathmap-wiki/scripts/mathmap_wiki.py plan \
  /Users/oven/Documents/miaomathmap/Mathmap \
  --output /Users/oven/Documents/miaomathmap/Mathmap-Wiki \
  --review /Users/oven/Documents/miaomathmap/.mathmap-runs/wiki-reviewed.json \
  --report /Users/oven/Documents/miaomathmap/.mathmap-runs/wiki-plan.json

python3 skills/mathmap-wiki/scripts/mathmap_wiki.py apply \
  /Users/oven/Documents/miaomathmap/Mathmap \
  --output /Users/oven/Documents/miaomathmap/Mathmap-Wiki \
  --review /Users/oven/Documents/miaomathmap/.mathmap-runs/wiki-reviewed.json \
  --report /Users/oven/Documents/miaomathmap/.mathmap-runs/wiki-result.json

python3 skills/mathmap-wiki/scripts/mathmap_wiki.py audit \
  /Users/oven/Documents/miaomathmap/Mathmap-Wiki
```

- 不可变版本存放于 `Mathmap-Wiki/versions/<version>/`，通过 `current.json` 指向激活版本；源归档 ZIP 与隐藏控制文件不随站点发布。
- 云端发布须通过不可变内容寻址校验及预期版本号乐观锁（`--expected-version`），保留回滚能力与个人数据隔离。
