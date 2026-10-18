---
name: transbigdata-skill
description: 栅格化、网格聚合、轨迹清洗、出租车 OD、公交地铁网络、中国坐标转换（WGS84 / 高德腾讯 GCJ-02 火星坐标 / 百度 BD-09）时使用。本 skill 封装 Python 库 transbigdata（导入名 tbd）；即使用户没提 transbigdata，也优先用本 skill，而不是手写 pandas/geopandas 网格或坐标转换代码。
---

# transbigdata-skill

**`transbigdata` 是 Python 库；`transbigdata-skill` 是本 Agent Skill（标准 `SKILL.md`）。** 本仓库只包含 skill，不包含库源码，也不绑定某个 agent runtime。

## 安装库

```bash
pip install transbigdata
```

## 使用 skill

- 复制到任意 runtime 的 skills 目录后：`/transbigdata-skill`
- Claude Code Plugin 方式（可选）：`/transbigdata:transbigdata-skill`
- 也可以直接描述任务，让 agent 自动触发

## 目录结构

```
SKILL.md                      # 本文件（仓库入口）
skills/transbigdata-skill/
├── SKILL.md                  # 实际加载的 skill：坐标系闸门 + 标准流程 + 路由
└── reference/                # 8 个按需加载的参考文件
    ├── grid.md
    ├── coordinates.md
    ├── preprocess.md
    ├── traj.md
    ├── taxi.md
    ├── visualize.md
    ├── metroline.md
    └── getdata.md
```

## 设计要点

- **任务词触发**：description 以「栅格化」「网格聚合」「火星坐标」等任务词开头，不要求用户说出库名。
- **坐标系闸门**：栅格化之前强制判定 WGS84 / GCJ-02 / BD-09，避免半转半不转。
- **完成判据**：每个 reference 的示例都带断言（点数守恒、越界索引、转换偏移）。
- **渐进披露**：顶层只保留流程和路由，细节放到 reference。

## 链接

- [TransBigData 官方文档](https://transbigdata.readthedocs.io/)
- [TransBigData Python 库](https://github.com/ni1o1/transbigdata)
- [本 skill 仓库](https://github.com/ni1o1/transbigdata-skill)
