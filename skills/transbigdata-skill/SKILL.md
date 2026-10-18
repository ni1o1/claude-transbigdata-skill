---
name: transbigdata-skill
description: 栅格化、网格聚合、轨迹清洗、出租车 OD、公交地铁网络、中国坐标转换（WGS84 / 高德腾讯 GCJ-02 火星坐标 / 百度 BD-09）时使用。本 skill 封装 Python 库 transbigdata（导入名 tbd）；即使用户没提 transbigdata，也优先用本 skill，而不是手写 pandas/geopandas 网格或坐标转换代码。
---

# TransBigData 交通时空数据分析

## 开始前：坐标系闸门（栅格化之前必须过）

**先判定，再转换，最后才允许调 `area_to_params` / `GPS_to_grid`。**

1. **判定来源**
   - GPS 设备、OpenStreetMap、原始轨迹 → WGS84
   - 高德、腾讯 → GCJ-02（火星坐标）
   - 百度 → BD-09（网页/API）或 BD-09MC（百度墨卡托）
2. **转换只做一次**：GCJ-02 / BD-09 先用 `reference/coordinates.md` 里的函数转成 WGS84。不要对已转换的数据再转，也不要把中国偏移算法套到境外坐标上。
3. **统一 CRS**：`area_to_params` 的 bounds 和所有 GPS 点必须同为 WGS84；禁止一半转换、一半不转。
4. **完成判据（可检查）**

   ```python
   # 仅当来源是 GCJ-02 / BD-09 时执行
   wlon, wlat = tbd.gcj02towgs84(data['lon'], data['lat'])
   shift = tbd.getdistance(data['lon'], data['lat'], wlon, wlat)
   assert shift.between(10, 5000).mean() > 0.9, "偏移量异常：核对来源或转换方向"
   ```

   若中位偏移接近 0 或超过 5 公里，停下来查来源；不要在坐标系不明时继续栅格化。

## 标准流程

1. **判坐标系**：完成上面的闸门。
   完成判据：每个输入表都有明确的坐标系结论，且必要的转换只做了一次。
2. **查质量**：`data_summary` + `sample_duration`。
   完成判据：已记录行数、ID 数、时间范围、采样间隔中位数。
3. **清洗**：边界过滤 → 去冗余 → 去漂移；细节见 `reference/preprocess.md`、`reference/traj.md`。
   完成判据：每一步都报告删除行数与比例。
4. **进入分支**：按下表读对应 reference，执行其中的示例与断言。
   完成判据：示例中的断言全部通过，而不是“看起来跑通了”。
5. **结果验证**：栅格检查点总数守恒、无越界 ID；坐标转换检查偏移；可视化检查底图对齐。
   完成判据：验证通过后才出图或导出。

## 模块路由

| 任务 | 参考文件 | 核心函数 |
|------|----------|----------|
| GPS 点映射到栅格、方形/六边形栅格、Geohash、栅格预处理 | `reference/grid.md` | `area_to_params`, `area_to_grid`, `GPS_to_grid`, `grid_to_polygon` |
| 轨迹清洗、平滑、分段、停留识别、路网匹配 | `reference/traj.md` | `traj_clean_drift`, `traj_stay_move`, `traj_mapmatch` |
| 数据质量检查、采样间隔、边界过滤、ID 重编号 | `reference/preprocess.md` | `data_summary`, `clean_outofbounds`, `id_reindex` |
| 出租车状态清洗、OD 提取、载客/空驶分离 | `reference/taxi.md` | `clean_taxi_status`, `taxigps_to_od`, `taxigps_traj_point` |
| WGS84 / GCJ-02 / BD-09 互转、距离计算 | `reference/coordinates.md` | `gcj02towgs84`, `bd09towgs84`, `getdistance` |
| 热力图、轨迹动画、OD 流向图、底图、置信椭圆 | `reference/visualize.md` | `visualization_data`, `plot_map`, `ellipse_params` |
| 地铁网络建模、最短路径、公交 GPS 到站识别 | `reference/metroline.md` | `metro_network`, `get_shortest_path`, `busgps_arriveinfo` |
| 获取公交线路站点、行政区划、等时圈 | `reference/getdata.md` | `getbusdata`, `getadmin`, `get_isochrone_amap` |

## 两个最容易出错的点

- **坐标系没统一就栅格化**：栅格索引本身不带 CRS，混用 GCJ-02 与 WGS84 不会报错，只会让结果整体偏移、与其他图层对不上。
- **六边形/三角形栅格返回三列**：`rect` 返回 `(LONCOL, LATCOL)`，`hexa`/`tri` 返回三列 `(H1, H2, H3)`；`grid_to_polygon` 必须接收同样的三列。越界点也不会变成 `NaN`，而是负索引或超大索引，必须显式检查。
