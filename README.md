# Claude Code TransBigData Plugin

[English](#english) | [中文](#中文)

---

## 中文

为 [Claude Code](https://claude.ai/code) 提供的 [TransBigData](https://github.com/ni1o1/transbigdata) 插件，帮助 Claude 更好地使用 TransBigData 进行交通时空大数据分析。

### 功能模块

| Skill | 功能 | 调用命令 |
|-------|------|----------|
| **transbigdata-grid** | 栅格化（默认500m/1km方形栅格） | `/transbigdata:transbigdata-grid` |
| **transbigdata-traj** | 轨迹处理（清洗、平滑、分段、停留识别） | `/transbigdata:transbigdata-traj` |
| **transbigdata-preprocess** | 数据预处理与质量评估 | `/transbigdata:transbigdata-preprocess` |
| **transbigdata-coordinates** | 坐标系转换（WGS84/GCJ02/BD09） | `/transbigdata:transbigdata-coordinates` |
| **transbigdata-visualize** | 可视化（热力图、轨迹、OD流向） | `/transbigdata:transbigdata-visualize` |
| **transbigdata-taxi** | 出租车GPS数据处理（OD提取） | `/transbigdata:transbigdata-taxi` |
| **transbigdata-metroline** | 公交地铁网络建模与路径分析 | `/transbigdata:transbigdata-metroline` |
| **transbigdata-getdata** | 数据获取（公交、行政区划、等时圈） | `/transbigdata:transbigdata-getdata` |

### 安装方法

#### 方法一：作为 Plugin 安装（推荐）

```bash
# 克隆仓库
git clone https://github.com/ni1o1/claude-skill-transbigdata.git

# 使用 --plugin-dir 加载插件
claude --plugin-dir ./claude-skill-transbigdata
```

#### 方法二：复制 Skills 到全局目录

```bash
# 克隆仓库
git clone https://github.com/ni1o1/claude-skill-transbigdata.git

# 复制到全局技能目录
cp -r claude-skill-transbigdata/skills/* ~/.claude/skills/
```

#### 方法三：项目级安装

```bash
# 在你的项目目录下
mkdir -p .claude/skills
cp -r /path/to/claude-skill-transbigdata/skills/* .claude/skills/
```

### 使用方法

安装后，在 Claude Code 中可以：

1. **直接调用**：输入 `/transbigdata:transbigdata-grid` 等命令（Plugin 方式）或 `/transbigdata-grid`（Skills 复制方式）
2. **自动触发**：当你询问栅格化、轨迹处理等相关问题时，Claude 会自动加载对应的 skill

### 示例

```
# 询问栅格化
> 如何将GPS数据转换为500米栅格？

# 询问轨迹处理
> 帮我清洗出租车轨迹数据中的漂移点

# 询问坐标转换
> 如何将高德坐标转换为WGS84？
```

### 依赖

- Python 3.7+
- TransBigData: `pip install transbigdata`
- 可选：keplergl（用于交互式可视化）

### 项目结构

```
claude-skill-transbigdata/
├── .claude-plugin/
│   └── plugin.json          # 插件清单文件
├── skills/
│   ├── transbigdata-grid/
│   │   ├── SKILL.md
│   │   └── examples.md
│   ├── transbigdata-traj/
│   │   └── SKILL.md
│   ├── transbigdata-preprocess/
│   │   └── SKILL.md
│   ├── transbigdata-coordinates/
│   │   └── SKILL.md
│   ├── transbigdata-visualize/
│   │   └── SKILL.md
│   ├── transbigdata-taxi/
│   │   └── SKILL.md
│   ├── transbigdata-metroline/
│   │   └── SKILL.md
│   └── transbigdata-getdata/
│       └── SKILL.md
├── README.md
├── LICENSE
└── .gitignore
```

### 相关链接

- [TransBigData 官方文档](https://transbigdata.readthedocs.io/)
- [TransBigData GitHub](https://github.com/ni1o1/transbigdata)
- [Claude Code Plugins 文档](https://docs.anthropic.com/en/docs/claude-code/plugins)

---

## English

A [TransBigData](https://github.com/ni1o1/transbigdata) plugin for [Claude Code](https://claude.ai/code) to help Claude better analyze transportation spatiotemporal big data.

### Modules

| Skill | Function | Command |
|-------|----------|---------|
| **transbigdata-grid** | Gridding (default 500m/1km square grids) | `/transbigdata:transbigdata-grid` |
| **transbigdata-traj** | Trajectory processing (cleaning, smoothing, segmentation) | `/transbigdata:transbigdata-traj` |
| **transbigdata-preprocess** | Data preprocessing & quality assessment | `/transbigdata:transbigdata-preprocess` |
| **transbigdata-coordinates** | Coordinate conversion (WGS84/GCJ02/BD09) | `/transbigdata:transbigdata-coordinates` |
| **transbigdata-visualize** | Visualization (heatmap, trajectory, OD flow) | `/transbigdata:transbigdata-visualize` |
| **transbigdata-taxi** | Taxi GPS data processing (OD extraction) | `/transbigdata:transbigdata-taxi` |
| **transbigdata-metroline** | Transit network modeling & routing | `/transbigdata:transbigdata-metroline` |
| **transbigdata-getdata** | Data acquisition (bus, admin boundaries, isochrone) | `/transbigdata:transbigdata-getdata` |

### Installation

#### Option 1: Install as Plugin (Recommended)

```bash
# Clone the repository
git clone https://github.com/ni1o1/claude-skill-transbigdata.git

# Load plugin with --plugin-dir
claude --plugin-dir ./claude-skill-transbigdata
```

#### Option 2: Copy Skills to Global Directory

```bash
# Clone the repository
git clone https://github.com/ni1o1/claude-skill-transbigdata.git

# Copy to global skills directory
cp -r claude-skill-transbigdata/skills/* ~/.claude/skills/
```

#### Option 3: Project-level Installation

```bash
# In your project directory
mkdir -p .claude/skills
cp -r /path/to/claude-skill-transbigdata/skills/* .claude/skills/
```

### Usage

After installation, in Claude Code you can:

1. **Direct invocation**: Type `/transbigdata:transbigdata-grid` etc. (Plugin mode) or `/transbigdata-grid` (Skills copy mode)
2. **Auto-trigger**: Claude will automatically load relevant skills when you ask about gridding, trajectory processing, etc.

### Dependencies

- Python 3.7+
- TransBigData: `pip install transbigdata`
- Optional: keplergl (for interactive visualization)

### Project Structure

```
claude-skill-transbigdata/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── skills/
│   ├── transbigdata-grid/
│   │   ├── SKILL.md
│   │   └── examples.md
│   ├── transbigdata-traj/
│   │   └── SKILL.md
│   ├── transbigdata-preprocess/
│   │   └── SKILL.md
│   ├── transbigdata-coordinates/
│   │   └── SKILL.md
│   ├── transbigdata-visualize/
│   │   └── SKILL.md
│   ├── transbigdata-taxi/
│   │   └── SKILL.md
│   ├── transbigdata-metroline/
│   │   └── SKILL.md
│   └── transbigdata-getdata/
│       └── SKILL.md
├── README.md
├── LICENSE
└── .gitignore
```

### Links

- [TransBigData Documentation](https://transbigdata.readthedocs.io/)
- [TransBigData GitHub](https://github.com/ni1o1/transbigdata)
- [Claude Code Plugins Documentation](https://docs.anthropic.com/en/docs/claude-code/plugins)

---

## License

MIT License
