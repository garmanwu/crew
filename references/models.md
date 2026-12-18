# crew：选模型、额度、偏好与排行榜

（由 SKILL.md 引用。`$CREW` 指 `<本 skill 所在目录>/scripts/crew.py`，运行方式见 SKILL.md。）

## advise / quota：按任务和额度选模型

```bash
python3 $CREW advise --task frontend        # 推荐 + 候选清单和理由
python3 $CREW quota                         # 三家剩余额度（10 分钟缓存，--refresh 强制重读）
```

- 任务类型在 `defaults.json` 的 `tasks` 里（frontend、coding、agentic、review、writing、vision、research、3d、labeling），每个对应排行榜的若干分类。用户说的任务对不上就选最接近的，并说明选了哪个。
- 规则（返回的 `rule` 字段）：剩余额度 ≥ `min_quota`（默认 20%）且与最高分相差 ≤ `elo_margin`（默认 50，约等于 57% 胜率）的候选里，选单次成本最低的；用户偏好（`prefer`）排在最前；额度不足的仍列出但排最后。没有排行分类的任务（如 3d、labeling）只按偏好和额度排序。
- 汇报时给出推荐、它的 `why`，以及一两个备选；不要只报模型名。
- 默认只在菜单（每个 CLI 前两个）里选，`--all` 考虑全部模型；`--top N` 控制候选清单列几条（默认 6），`--verbose` 列出全部候选。
- `models --all` 列出每个 CLI 的全部模型，`models --no-quota` 不读额度；`quota --agent <cli>` 只读一家。
- 额度读不到时显示为未知，不阻止 spawn。

### 个人偏好：`~/.config/crew/roles.json`

用户说"X 适合做 Y""以后 Y 都用 X""别给组员用 Z"时，写进这个文件（没有就新建），不要改 skill 目录里的 `defaults.json`：

```json
{
  "tasks": {
    "3d":       {"prefer": ["gpt-6.2-astra"]},
    "frontend": {"prefer": ["gemini-4-neon", "gemini-4-carbon"]},
    "slides":   {"label": "做幻灯片", "arena": ["webdev"], "prefer": []}
  },
  "policy": {"min_quota": 20, "elo_margin": 50, "avoid_for_members": []},
  "claude_models": [["fable", "Claude Fable（最新）"], ["opus", "Claude Opus（最新）"]]
}
```

`tasks` 可以覆盖已有任务，也可以新增；`prefer` 和 `avoid` 按模型名的子串匹配。`claude_models` 替换 Claude 的菜单（别名始终指向该系列最新版本）。

### 排行榜：`~/.config/crew/rankings.json`

`python3 $CREW rankings` 查看状态；`rankings show [分类键]` 列出快照里的排名（`in_menu` 标出菜单里对应的模型），用户要看排行榜时用它，并注明抓取日期。返回 `stale: true`（没有，或超过 30 天）时，如果用户在让你挑模型，先更新：

1. 用你的网页读取工具打开 https://arena.ai/leaderboard 及需要的分类页。脚本自己不联网（该站会拒绝脚本请求）。
2. 按返回的 `schema` 写一个 JSON：`fetched` 填今天日期，`categories` 的键用下表，每个分类至少记录前几名和菜单里各模型的 `name`（照抄页面上的名字，含括号里的 effort）、`rank`、`score`，页面给了单次成本就填 `cost`（美元）。页面没有的不要编。
   | 页面上的名称 | 键 |
   |---|---|
   | Agent Arena Index / Work / Coding / Chat / Task Outcome / Steering / Tool Use Index | agent / work / coding / chat / task-outcome / steering / tool-use |
   | Text / Vision / Document / Search | text / vision / document / search |
   | WebDev / Image-to-WebDev | webdev / image-to-webdev |
3. `python3 $CREW rankings import <文件>`，格式不对会报出哪一项。
4. 读不到页面就跳过，`advise` 会只按额度和偏好推荐，并告诉用户排行数据缺失或过期。
