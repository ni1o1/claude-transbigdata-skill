---
name: transbigdata-traj
description: "使用 TransBigData 进行轨迹数据处理。适用于轨迹清洗（漂移、冗余）、平滑、分段、停留识别、路网匹配、轨迹密化稀疏化等任务。Use when the user mentions GPS trajectory cleaning, movement data processing, stay point detection, trajectory smoothing, map matching, or working with location traces using TransBigData."
---

# TransBigData 轨迹处理

## 安装

```bash
pip install transbigdata
```

## 常用函数速查

| 函数 | 用途 | 关键参数 |
|------|------|----------|
| `traj_clean_redundant()` | 删除重复轨迹点 | `col` |
| `traj_clean_drift()` | 清洗漂移点 | `speedlimit`, `dislimit`, `anglelimit` |
| `traj_smooth()` | 卡尔曼滤波平滑 | `process_noise_std`, `measurement_noise_std` |
| `traj_stay_move()` | 停留/移动识别 | `params`, `activitytime` |
| `traj_segment()` | 按时间间隔分段 | `groupby_col`, `retain_col` |
| `traj_densify()` | 插值密化 | `timegap` |
| `traj_sparsify()` | 降采样稀疏化 | `timegap`, `method` |
| `traj_to_linestring()` | 转GeoDataFrame线 | `timecol` |
| `traj_mapmatch()` | 路网匹配 | `G` (OSMnx graph) |
| `traj_length()` | 计算轨迹长度(m) | `method` |

## 核心操作

### 轨迹清洗（先去冗余，再去漂移）

```python
import transbigdata as tbd

n_before = len(data)
data = tbd.traj_clean_redundant(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'])
data = tbd.traj_clean_drift(
    data,
    col=['VehicleNum', 'Time', 'Lng', 'Lat'],
    speedlimit=80,      # km/h
    dislimit=1000,      # m
    anglelimit=30       # 度
)
print(f"清洗: {n_before} → {len(data)} 条")
```

### 停留与移动识别

```python
bounds = [113.75, 22.4, 114.62, 22.86]
params = tbd.area_to_params(bounds, accuracy=500)

stay, move = tbd.traj_stay_move(
    data, params,
    col=['VehicleNum', 'Time', 'Lng', 'Lat'],
    activitytime=1800    # 停留判定阈值（秒）
)
print(f"停留段: {len(stay)}, 移动段: {len(move)}")
```

### 路网匹配

```python
import osmnx as ox

# 需要 osmnx: pip install osmnx
G = ox.graph_from_place('Shenzhen, China', network_type='drive')
matched = tbd.traj_mapmatch(data, G, col=['VehicleNum', 'Time', 'Lng', 'Lat'])
```

> **注意**: `traj_mapmatch()` 依赖 OSMnx 下载路网，需要网络连接。大数据量时建议缓存路网: `ox.save_graphml(G, 'shenzhen.graphml')`

### 轨迹密化与稀疏化

```python
# 密化：插值到15秒间隔
data_dense = tbd.traj_densify(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'], timegap=15)

# 稀疏化：降采样到60秒间隔
data_sparse = tbd.traj_sparsify(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'],
                                 timegap=60, method='subsample')  # 或 'interpolate'
```

## 完整示例：出租车轨迹处理

```python
import pandas as pd
import transbigdata as tbd

# 1. 加载数据
data = pd.read_csv('taxi_gps.csv')
data['Time'] = pd.to_datetime(data['Time'])
print(f"原始数据: {len(data)} 条, {data['VehicleNum'].nunique()} 辆车")

# 2. 清洗（先冗余后漂移）
n_before = len(data)
data = tbd.traj_clean_redundant(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'])
data = tbd.traj_clean_drift(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'],
                            speedlimit=100, dislimit=1000)
print(f"清洗后: {len(data)} 条 (移除 {n_before - len(data)} 条)")
assert len(data) > 0, "清洗后数据为空，请调整 speedlimit/dislimit 参数"

# 3. 停留/移动识别
bounds = [113.75, 22.4, 114.62, 22.86]
params = tbd.area_to_params(bounds, accuracy=500)
stay, move = tbd.traj_stay_move(data, params,
                                col=['VehicleNum', 'Time', 'Lng', 'Lat'],
                                activitytime=1800)
print(f"停留段: {len(stay)}, 移动段: {len(move)}")

# 4. 转换为轨迹线并可视化
traj_gdf = tbd.traj_to_linestring(data, col=['VehicleNum', 'Lng', 'Lat'], timecol='Time')
traj_gdf.plot(figsize=(10, 10))
```

## 参考文档

完整 API 文档: https://transbigdata.readthedocs.io/en/latest/traj.html
