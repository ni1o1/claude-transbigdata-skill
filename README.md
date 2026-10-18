# transbigdata-skill

**A portable Agent Skill (`SKILL.md`) for the [`transbigdata`](https://github.com/ni1o1/transbigdata) Python library.**

[English](#english) | [中文](#中文)

---

## 中文

### 命名区分

| 名称 | 是什么 |
|------|--------|
| `transbigdata` | **Python 库**，`pip install transbigdata`，代码里导入为 `tbd` |
| `transbigdata-skill` | **本仓库提供的 Agent Skill**（标准 `SKILL.md` 格式） |
| `transbigdata-skill`（GitHub） | 仓库名，见 https://github.com/ni1o1/transbigdata-skill |

本仓库**不包含** `transbigdata` 库的源码。

### 兼容性

这是一个标准 `SKILL.md` skill，**不绑定 Claude Code**。任何支持 skills 的 agent runtime 都可以使用：

| Runtime | 安装位置 |
|---------|----------|
| Claude Code | `~/.claude/skills/` 或项目 `.claude/skills/` |
| Codex | `~/.codex/skills/` |
| 其他 | 对应 runtime 的 skills 目录 |

`.claude-plugin/` 只是可选的 Claude Code 插件打包，不影响 skill 在其他 runtime 中使用。

### 能做什么

| 任务 | 参考文件 |
|------|----------|
| GPS 点映射到栅格、网格聚合、空间分箱、Geohash | `reference/grid.md` |
| 轨迹清洗、平滑、分段、停留识别、路网匹配 | `reference/traj.md` |
| 数据质量检查、采样间隔、边界过滤、ID 重编号 | `reference/preprocess.md` |
| 出租车状态清洗、OD 提取、载客/空驶分离 | `reference/taxi.md` |
| WGS84 / GCJ-02（火星坐标）/ BD-09 互转、距离计算 | `reference/coordinates.md` |
| 热力图、轨迹动画、OD 流向图、底图、置信椭圆 | `reference/visualize.md` |
| 地铁网络建模、最短路径、公交 GPS 到站识别 | `reference/metroline.md` |
| 获取公交线路站点、行政区划、等时圈 | `reference/getdata.md` |

### 设计要点

- **任务词触发**：description 以「栅格化」「网格聚合」「火星坐标」等任务词开头，即使用户没提 `transbigdata` 也会触发。
- **坐标系闸门**：栅格化之前强制判定 WGS84 / GCJ-02 / BD-09，避免一半转换、一半不转。
- **完成判据**：每个 reference 的示例都带断言（点数守恒、越界索引、转换偏移），不是「跑通就算完成」。
- **渐进披露**：顶层只保留流程和路由，细节按任务加载。

### 安装

#### 方法一：复制 skill（通用，推荐）

```bash
git clone https://github.com/ni1o1/transbigdata-skill.git

# Claude Code
cp -r transbigdata-skill/skills/transbigdata-skill ~/.claude/skills/

# Codex
cp -r transbigdata-skill/skills/transbigdata-skill ~/.codex/skills/
```

#### 方法二：Claude Code Plugin（可选）

```bash
git clone https://github.com/ni1o1/transbigdata-skill.git
claude --plugin-dir ./transbigdata-skill
```

#### 方法三：项目级安装

```bash
mkdir -p .claude/skills
cp -r /path/to/transbigdata-skill/skills/transbigdata-skill .claude/skills/
```

使用其他 runtime 时，把目标目录换成它的项目级 skills 目录即可。

### 使用

1. **自动触发**：直接描述任务，例如「把这批 GPS 点按 500 米网格聚合」「高德坐标转成 WGS84」。
2. **显式调用**：
   - 复制安装后：`/transbigdata-skill`
   - Claude Code Plugin 方式：`/transbigdata:transbigdata-skill`

### 示例

```
> 把这批 GPS 点按 500 米网格聚合
> 火星坐标怎么转成 WGS84？
> 清洗出租车轨迹并提取 OD
> 用六边形栅格统计共享单车热点
> 这批轨迹数据先做质量检查，再栅格化
```

### 依赖

- Python 3.7+
- `pip install transbigdata`
- 可选：`keplergl`（交互式可视化）、`geopandas`、`matplotlib`

### 项目结构

```
transbigdata-skill/
├── .claude-plugin/
│   └── plugin.json              # 可选的 Claude Code 插件清单
├── skills/
│   └── transbigdata-skill/
│       ├── SKILL.md             # 实际加载的 skill
│       └── reference/           # 8 个按需加载的参考文件
│           ├── grid.md
│           ├── coordinates.md
│           ├── preprocess.md
│           ├── traj.md
│           ├── taxi.md
│           ├── visualize.md
│           ├── metroline.md
│           └── getdata.md
├── SKILL.md                     # 仓库入口说明
├── README.md
├── LICENSE
└── .gitignore
```

### 相关链接

- [TransBigData 官方文档](https://transbigdata.readthedocs.io/)
- [TransBigData Python 库](https://github.com/ni1o1/transbigdata)
- [本仓库](https://github.com/ni1o1/transbigdata-skill)
- [Claude Code Plugins 文档](https://docs.anthropic.com/en/docs/claude-code/plugins)

---

## English

### What is what

| Name | Description |
|------|-------------|
| `transbigdata` | The **Python library** (`pip install transbigdata`, imported as `tbd`) |
| `transbigdata-skill` | The **Agent Skill** provided by this repository (standard `SKILL.md`) |
| `transbigdata-skill` (GitHub) | Repository name: https://github.com/ni1o1/transbigdata-skill |

This repository does **not** contain the source code of the `transbigdata` library.

### Compatibility

This is a standard `SKILL.md` skill and is **not tied to Claude Code**. It works with any agent runtime that supports skills:

| Runtime | Install location |
|---------|------------------|
| Claude Code | `~/.claude/skills/` or project `.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Other | Your runtime's skills directory |

`.claude-plugin/` is optional Claude Code packaging and does not affect use in other runtimes.

### Capabilities

| Task | Reference |
|------|-----------|
| Gridding GPS points, spatial binning, Geohash | `reference/grid.md` |
| Trajectory cleaning, smoothing, segmentation, stay detection, map matching | `reference/traj.md` |
| Data quality checks, sampling intervals, boundary filtering, ID reindexing | `reference/preprocess.md` |
| Taxi status cleaning, OD extraction, occupied/idle separation | `reference/taxi.md` |
| WGS84 / GCJ-02 / BD-09 conversion, distance calculation | `reference/coordinates.md` |
| Heatmaps, trajectory animation, OD flow maps, basemaps, confidence ellipses | `reference/visualize.md` |
| Metro network modeling, shortest paths, bus arrival detection | `reference/metroline.md` |
| Bus lines/stops, administrative boundaries, isochrones | `reference/getdata.md` |

### Design

- **Task-word triggers**: the description leads with task vocabulary such as gridding, spatial binning, and GCJ-02, so the skill fires even when the user does not mention `transbigdata`.
- **Coordinate gate**: WGS84 / GCJ-02 / BD-09 must be resolved before gridding, preventing mixed-CRS analysis.
- **Completion criteria**: examples include assertions for point conservation, out-of-range grid IDs, and conversion shifts.
- **Progressive disclosure**: the top-level `SKILL.md` keeps the workflow and router; details load on demand.

### Installation

#### Option 1: Copy the skill (portable, recommended)

```bash
git clone https://github.com/ni1o1/transbigdata-skill.git

# Claude Code
cp -r transbigdata-skill/skills/transbigdata-skill ~/.claude/skills/

# Codex
cp -r transbigdata-skill/skills/transbigdata-skill ~/.codex/skills/
```

#### Option 2: Claude Code Plugin (optional)

```bash
git clone https://github.com/ni1o1/transbigdata-skill.git
claude --plugin-dir ./transbigdata-skill
```

#### Option 3: Project-level

```bash
mkdir -p .claude/skills
cp -r /path/to/transbigdata-skill/skills/transbigdata-skill .claude/skills/
```

For other runtimes, use their project-level skills directory.

### Usage

1. **Auto-trigger**: describe the task, e.g. "bin these GPS points into 500 m grids" or "convert GCJ-02 coordinates to WGS84".
2. **Explicit invocation**:
   - Global copy: `/transbigdata-skill`
   - Claude Code Plugin mode: `/transbigdata:transbigdata-skill`

### Dependencies

- Python 3.7+
- `pip install transbigdata`
- Optional: `keplergl`, `geopandas`, `matplotlib`

### Links

- [TransBigData Documentation](https://transbigdata.readthedocs.io/)
- [TransBigData Python library](https://github.com/ni1o1/transbigdata)
- [This repository](https://github.com/ni1o1/transbigdata-skill)
- [Claude Code Plugins Documentation](https://docs.anthropic.com/en/docs/claude-code/plugins)

---

## License

MIT License
