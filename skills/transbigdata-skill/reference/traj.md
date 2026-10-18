# 轨迹处理功能

输入坐标须为 WGS84；GCJ-02/BD-09 先按 `coordinates.md` 转换。`col` 的顺序是 `[id, time, lon, lat]`。

## 核心函数

### `traj_clean_drift(data, col, speedlimit=80, dislimit=1000, anglelimit=30)`
删除速度/距离/角度异常的漂移点。`col=['id', 'time', 'lon', 'lat']`。

### `traj_clean_redundant(data, col)`
删除重复或冗余的轨迹点。

### `traj_smooth(data, col, process_noise_std=0.1, measurement_noise_std=1)`
卡尔曼滤波平滑轨迹。

### `traj_segment(data, col, groupby_col, retain_col)`
根据时间间隔分割轨迹，返回每段起终点信息。

### `traj_slice(data, move, traj_col, slice_col)`
根据给定时间段切割轨迹。`move` 为包含 `stime, etime` 的 DataFrame。

### `traj_stay_move(data, params, col, activitytime=1800)`
识别停留点和移动段。返回 `(stay, move)`。`activitytime` 通常设 1800 秒。

### `traj_densify(data, col, timegap=15)`
在轨迹点间插值，`timegap` 为目标时间间隔（秒）。

### `traj_sparsify(data, col, timegap=60, method='subsample')`
降低采样频率。方法: `subsample` 或 `interpolate`。

### `traj_to_linestring(data, col, timecol)`
将轨迹点转换为 GeoDataFrame 线几何。

### `traj_mapmatch(data, G, col)`
将轨迹匹配到路网。需先用 OSMnx 获取路网: `G = ox.graph_from_place('Shenzhen', network_type='drive')`。

### `traj_length(data, col, method='Haversine')`
计算轨迹总长度（米）。

## 完整示例

```python
import pandas as pd
import transbigdata as tbd

data = pd.read_csv('taxi_gps.csv')
data['Time'] = pd.to_datetime(data['Time'])

# 清洗（先去冗余，再去漂移）
n0 = len(data)
data = tbd.traj_clean_redundant(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'])
data = tbd.traj_clean_drift(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'], speedlimit=100)
assert len(data) > 0, "清洗后为空：检查 col 顺序或坐标系"
print(f"轨迹清洗删除 {n0 - len(data)} 行（{(n0 - len(data)) / n0:.1%}）")

# 平滑
data = tbd.traj_smooth(data, col=['VehicleNum', 'Time', 'Lng', 'Lat'])

# 停留移动识别
bounds = [113.75, 22.4, 114.62, 22.86]
params = tbd.area_to_params(bounds, accuracy=500)
stay, move = tbd.traj_stay_move(data, params, col=['VehicleNum', 'Time', 'Lng', 'Lat'], activitytime=1800)
assert len(stay) + len(move) > 0, "停留/移动识别为空：检查时间字段与 activitytime"

# 转轨迹线
traj_gdf = tbd.traj_to_linestring(data, col=['VehicleNum', 'Lng', 'Lat'], timecol='Time')
assert len(traj_gdf) > 0
traj_gdf.plot(figsize=(10, 10))
```

## 使用建议

- 清洗顺序: 先去冗余 → 再去漂移
- `activitytime` 通常 1800 秒（30分钟）
- 路网匹配需先安装 OSMnx: `pip install osmnx`
- `traj_stay_move` 需要栅格 `params`，通常用 500 米；`activitytime=1800` 表示 30 分钟
