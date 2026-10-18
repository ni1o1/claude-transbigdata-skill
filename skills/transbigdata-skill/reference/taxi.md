# 出租车数据处理功能

输入坐标须为 WGS84；高德/腾讯/百度来源先按 `coordinates.md` 转换。

## 数据格式

| 字段 | 说明 |
|------|------|
| VehicleNum | 车辆编号 |
| Time | GPS 时间 |
| Lng | 经度 |
| Lat | 纬度 |
| OpenStatus | 载客状态（1=载客，0=空车） |

## 核心函数

### `clean_taxi_status(data, col, timelimit=None)`
删除载客状态瞬间变化的异常记录。`col=['id', 'time', 'status']`。

### `taxigps_to_od(data, col)`
从GPS轨迹提取载客OD。`col=['id', 'time', 'lon', 'lat', 'status']`。
返回: `VehicleNum, stime, etime, slon, slat, elon, elat`。

### `taxigps_traj_point(data, od_data, col)`
分离载客轨迹和空驶轨迹，返回 `(data_deliver, data_idle)`。

### `odagg_grid(od_data, params, col, arrow=False)`
OD栅格聚合，`col=['slon', 'slat', 'elon', 'elat']`。

### `odagg_shape(od_data, shape, col)`
OD按行政区聚合。

## 完整示例

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd
import matplotlib.pyplot as plt

data = pd.read_csv('taxi_gps.csv')
data['Time'] = pd.to_datetime(data['Time'])

# 预处理
bounds = [113.75, 22.4, 114.62, 22.86]
data = tbd.clean_outofbounds(data, bounds=bounds, col=['Lng', 'Lat'])
data = tbd.clean_taxi_status(data, col=['VehicleNum', 'Time', 'OpenStatus'], timelimit=60)

# OD提取
od_data = tbd.taxigps_to_od(data, col=['VehicleNum', 'Time', 'Lng', 'Lat', 'OpenStatus'])
assert len(od_data) > 0, "未提取到 OD：检查 OpenStatus 是否为 0/1、时间列是否已转 datetime"
assert (od_data['etime'] > od_data['stime']).all(), "存在结束时间不晚于开始时间的 OD"

# 分离载客/空驶
data_deliver, data_idle = tbd.taxigps_traj_point(data, od_data,
    col=['VehicleNum', 'Time', 'Lng', 'Lat', 'OpenStatus'])

# 上客点栅格化
params = tbd.area_to_params(bounds, accuracy=500)
od_data['LONCOL_s'], od_data['LATCOL_s'] = tbd.GPS_to_grid(od_data['slon'], od_data['slat'], params)
pickup = od_data.groupby(['LONCOL_s', 'LATCOL_s']).size().reset_index(name='count')
pickup['geometry'] = tbd.grid_to_polygon([pickup['LONCOL_s'], pickup['LATCOL_s']], params)
assert pickup['count'].sum() == len(od_data), "上客点聚合丢失了 OD"
gpd.GeoDataFrame(pickup, geometry='geometry', crs='EPSG:4326').plot(column='count', cmap='YlOrRd', legend=True)
```

## 使用建议

- 清洗顺序: 边界过滤 → 状态清洗 → OD提取
- `timelimit` 默认 `None`；出租车数据通常显式设 60 秒
- 载客轨迹分析出行模式，空驶轨迹分析巡游策略
- `OpenStatus` 必须先确认是 0/1；部分数据源用 0=载客、1=空车，需要按数据字典核对
