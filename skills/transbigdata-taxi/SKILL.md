---
name: transbigdata-taxi
description: "使用 TransBigData 处理出租车 GPS 数据。适用于出租车状态清洗、OD提取、载客/空驶轨迹分离等任务。Use when the user mentions taxi GPS data, trip OD extraction, passenger pickup/dropoff analysis, taxi trajectory separation, or ride-hailing data processing using TransBigData."
---

# TransBigData 出租车数据处理

## 安装

```bash
pip install transbigdata
```

## 数据格式要求

必需字段: `VehicleNum`(车辆编号), `Time`(GPS时间), `Lng`(经度), `Lat`(纬度), `OpenStatus`(载客状态: 1=载客, 0=空车)

## 核心函数

### 状态清洗 — `clean_taxi_status()`

```python
import transbigdata as tbd

# 删除载客状态瞬间变化的异常记录
n_before = len(data)
data = tbd.clean_taxi_status(
    data,
    col=['VehicleNum', 'Time', 'OpenStatus'],
    timelimit=60  # 秒，前后记录间隔小于此值则删除
)
print(f"状态清洗: {n_before} → {len(data)} 条")
```

### OD 提取 — `taxigps_to_od()`

```python
od_data = tbd.taxigps_to_od(
    data,
    col=['VehicleNum', 'Time', 'Lng', 'Lat', 'OpenStatus']
)
# 返回: VehicleNum, stime/etime(上下客时间), slon/slat(上客位置), elon/elat(下客位置)
assert len(od_data) > 0, "OD提取结果为空，请检查 OpenStatus 字段是否包含0/1变化"
```

### 载客/空驶轨迹分离 — `taxigps_traj_point()`

```python
data_deliver, data_idle = tbd.taxigps_traj_point(
    data, od_data,
    col=['VehicleNum', 'Time', 'Lng', 'Lat', 'OpenStatus']
)
print(f"载客: {len(data_deliver)} 点, 空驶: {len(data_idle)} 点")
```

### OD 聚合分析

```python
import geopandas as gpd

# 栅格聚合（生成OD箭头几何）
params = tbd.area_to_params(bounds, accuracy=500)
od_agg = tbd.odagg_grid(od_data, params, col=['slon', 'slat', 'elon', 'elat'], arrow=True)

# 按行政区聚合
districts = gpd.read_file('districts.shp')
od_district = tbd.odagg_shape(od_data, districts, col=['slon', 'slat', 'elon', 'elat'])
```

## 完整示例：出租车数据分析

处理顺序: 边界过滤 → 状态清洗 → OD 提取 → 栅格化 → 可视化

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd
import matplotlib.pyplot as plt

# 1. 加载
data = pd.read_csv('taxi_gps.csv')
data['Time'] = pd.to_datetime(data['Time'])
print(f"原始数据: {len(data)} 条, {data['VehicleNum'].nunique()} 辆车")

# 2. 边界过滤
bounds = [113.75, 22.4, 114.62, 22.86]
data = tbd.clean_outofbounds(data, bounds=bounds, col=['Lng', 'Lat'])
assert len(data) > 0, "边界过滤后数据为空"

# 3. 状态清洗
n_before = len(data)
data = tbd.clean_taxi_status(data, col=['VehicleNum', 'Time', 'OpenStatus'], timelimit=60)
print(f"清洗: {n_before} → {len(data)} 条")

# 4. OD 提取
od_data = tbd.taxigps_to_od(data, col=['VehicleNum', 'Time', 'Lng', 'Lat', 'OpenStatus'])
print(f"提取 {len(od_data)} 条 OD 记录")
assert len(od_data) > 0, "OD为空，检查 OpenStatus 字段"

# 5. 上客点栅格化热力图
params = tbd.area_to_params(bounds, accuracy=500)
od_data['LONCOL_s'], od_data['LATCOL_s'] = tbd.GPS_to_grid(od_data['slon'], od_data['slat'], params)
pickup = od_data.groupby(['LONCOL_s', 'LATCOL_s']).size().reset_index(name='count')
pickup['geometry'] = tbd.grid_to_polygon([pickup['LONCOL_s'], pickup['LATCOL_s']], params)
pickup_gdf = gpd.GeoDataFrame(pickup, geometry='geometry', crs='EPSG:4326')

fig, ax = plt.subplots(figsize=(12, 10))
tbd.plot_map(plt, bounds, zoom=12, style=4)
pickup_gdf.plot(ax=ax, column='count', cmap='YlOrRd', alpha=0.7, legend=True)
tbd.plotscale(ax, bounds=bounds)
plt.title('出租车上客点热力图 (500m栅格)')
plt.show()
```

## 参考文档

完整 API 文档: https://transbigdata.readthedocs.io/en/latest/taxigps.html
