---
name: transbigdata-preprocess
description: "使用 TransBigData 进行数据预处理与质量评估。适用于GPS数据质量检查、采样间隔分析、边界过滤、ID重编号等任务。Use when the user needs to assess data quality, filter GPS points by geographic bounds, analyze sampling intervals, or re-index vehicle/device IDs in transportation trajectory data using TransBigData."
---

# TransBigData 数据预处理

## 安装

```bash
pip install transbigdata
```

## 核心函数

### 数据质量评估

```python
import transbigdata as tbd

# 数据概览（记录数、设备数、时间范围、采样间隔分布）
tbd.data_summary(data, col=['VehicleNum', 'Time'], show_sample_duration=True)

# 计算采样间隔（返回含 'duration' 列的 DataFrame，单位秒）
data = tbd.sample_duration(data, col=['VehicleNum', 'Time'])
print(f"采样间隔: 均值={data['duration'].mean():.1f}s, 中位数={data['duration'].median():.1f}s")
```

### 边界过滤

```python
# 矩形边界过滤
bounds = [113.75, 22.4, 114.62, 22.86]  # [lon_min, lat_min, lon_max, lat_max]
data = tbd.clean_outofbounds(data, bounds=bounds, col=['Lng', 'Lat'])
assert len(data) > 0, "边界过滤后数据为空，请检查 bounds 是否覆盖数据范围"

# 多边形过滤（更精确）
import geopandas as gpd
area = gpd.read_file('study_area.shp')
data = tbd.clean_outofshape(data, shape=area, col=['Lng', 'Lat'], accuracy=500)
```

### ID 重编号

```python
# 按时间间隔: 同一ID超过阈值视为不同个体（出租车常用 timegap=7200）
data = tbd.id_reindex(data, col='VehicleNum', timegap=7200, timecol='Time', suffix='_new')

# 按距离间隔: 同一ID相邻记录距离过大视为不同个体（手机信令常用）
data = tbd.id_reindex_disgap(data, col='VehicleNum', disgap=1000, suffix='_new')
```

## 完整示例：GPS 数据预处理流程

```python
import pandas as pd
import transbigdata as tbd

# 1. 加载数据
data = pd.read_csv('gps_data.csv')
data['Time'] = pd.to_datetime(data['Time'])
print(f"原始数据: {len(data)} 条, {data['VehicleNum'].nunique()} 台设备")

# 2. 数据质量检查
tbd.data_summary(data, col=['VehicleNum', 'Time'])

# 3. 采样间隔分析
data = tbd.sample_duration(data, col=['VehicleNum', 'Time'])
print(f"采样间隔: 均值={data['duration'].mean():.1f}s, 中位数={data['duration'].median():.1f}s")

# 4. 边界过滤（深圳范围）
n_before = len(data)
bounds = [113.75, 22.4, 114.62, 22.86]
data = tbd.clean_outofbounds(data, bounds=bounds, col=['Lng', 'Lat'])
print(f"边界过滤: {n_before} → {len(data)} 条 (移除 {n_before - len(data)} 条)")
assert len(data) > 0, "过滤后数据为空，请调整 bounds 范围"

# 5. ID重编号（处理长时间断点）
data = tbd.id_reindex(data, col='VehicleNum', timegap=3600, timecol='Time')
print(f"重编号后: {data['VehicleNum_new'].nunique()} 台设备")

# 6. 保存
data.to_csv('gps_data_cleaned.csv', index=False)
```

## 参考文档

- 数据质量: https://transbigdata.readthedocs.io/en/latest/quality.html
- 数据预处理: https://transbigdata.readthedocs.io/en/latest/preprocess.html
