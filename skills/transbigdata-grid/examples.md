# TransBigData 栅格化示例

## 示例 1：500米方形栅格（默认推荐）

```python
import pandas as pd
import transbigdata as tbd

# 示例数据
data = pd.DataFrame({
    'longitude': [114.0, 114.1, 114.05, 114.08],
    'latitude': [22.5, 22.55, 22.52, 22.48]
})

# 500米方形栅格（默认推荐）
bounds = [113.9, 22.4, 114.2, 22.6]
params = tbd.area_to_params(bounds, accuracy=500)

# 映射到栅格
data['LONCOL'], data['LATCOL'] = tbd.GPS_to_grid(
    data['longitude'], data['latitude'], params
)

# 获取栅格中心
data['center_lon'], data['center_lat'] = tbd.grid_to_centre(
    [data['LONCOL'], data['LATCOL']], params
)

print(data)
```

## 示例 2：1公里方形栅格

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd

# 示例数据
data = pd.DataFrame({
    'longitude': [114.0, 114.1, 114.2, 114.3],
    'latitude': [22.5, 22.6, 22.7, 22.8]
})

# 1公里方形栅格（适合区域级分析）
bounds = [113.8, 22.4, 114.5, 22.9]
params = tbd.area_to_params(bounds, accuracy=1000)

# 映射到栅格
data['LONCOL'], data['LATCOL'] = tbd.GPS_to_grid(
    data['longitude'], data['latitude'], params
)

# 生成栅格几何
data['geometry'] = tbd.grid_to_polygon(
    [data['LONCOL'], data['LATCOL']], params
)

# 创建 GeoDataFrame
gdf = gpd.GeoDataFrame(data, geometry='geometry', crs='EPSG:4326')
print(gdf)
```

## 示例 3：出租车数据 500米栅格热力图

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd
import matplotlib.pyplot as plt

# 假设已加载出租车轨迹数据
# data = pd.read_csv('taxi_trajectory.csv')

# 模拟数据
import numpy as np
np.random.seed(42)
n = 10000
data = pd.DataFrame({
    'longitude': np.random.uniform(114.0, 114.3, n),
    'latitude': np.random.uniform(22.5, 22.7, n)
})

# 500米方形栅格（城市交通分析推荐）
bounds = [114.0, 22.5, 114.3, 22.7]
params = tbd.area_to_params(bounds, accuracy=500)

data['LONCOL'], data['LATCOL'] = tbd.GPS_to_grid(
    data['longitude'], data['latitude'], params
)

# 聚合统计
grid_count = data.groupby(['LONCOL', 'LATCOL']).size().reset_index(name='count')

# 生成几何
grid_count['geometry'] = tbd.grid_to_polygon(
    [grid_count['LONCOL'], grid_count['LATCOL']], params
)

# 可视化
gdf = gpd.GeoDataFrame(grid_count, geometry='geometry', crs='EPSG:4326')
fig, ax = plt.subplots(figsize=(12, 10))
gdf.plot(column='count', cmap='YlOrRd', legend=True, ax=ax)
plt.title('轨迹点密度热力图（500米栅格）')
plt.xlabel('经度')
plt.ylabel('纬度')
plt.show()
```

## 示例 4：500米 vs 1公里栅格对比

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd
import matplotlib.pyplot as plt

# 模拟数据
import numpy as np
np.random.seed(42)
n = 5000
data = pd.DataFrame({
    'longitude': np.random.uniform(114.0, 114.2, n),
    'latitude': np.random.uniform(22.5, 22.7, n)
})

bounds = [114.0, 22.5, 114.2, 22.7]

# 500米栅格
params_500 = tbd.area_to_params(bounds, accuracy=500)
data['LONCOL_500'], data['LATCOL_500'] = tbd.GPS_to_grid(
    data['longitude'], data['latitude'], params_500
)
grid_500 = data.groupby(['LONCOL_500', 'LATCOL_500']).size().reset_index(name='count')
grid_500['geometry'] = tbd.grid_to_polygon(
    [grid_500['LONCOL_500'], grid_500['LATCOL_500']], params_500
)
gdf_500 = gpd.GeoDataFrame(grid_500, geometry='geometry', crs='EPSG:4326')

# 1公里栅格
params_1000 = tbd.area_to_params(bounds, accuracy=1000)
data['LONCOL_1000'], data['LATCOL_1000'] = tbd.GPS_to_grid(
    data['longitude'], data['latitude'], params_1000
)
grid_1000 = data.groupby(['LONCOL_1000', 'LATCOL_1000']).size().reset_index(name='count')
grid_1000['geometry'] = tbd.grid_to_polygon(
    [grid_1000['LONCOL_1000'], grid_1000['LATCOL_1000']], params_1000
)
gdf_1000 = gpd.GeoDataFrame(grid_1000, geometry='geometry', crs='EPSG:4326')

# 对比可视化
fig, axes = plt.subplots(1, 2, figsize=(16, 8))
gdf_500.plot(column='count', cmap='YlOrRd', legend=True, ax=axes[0])
axes[0].set_title('500米栅格')
gdf_1000.plot(column='count', cmap='YlOrRd', legend=True, ax=axes[1])
axes[1].set_title('1公里栅格')
plt.tight_layout()
plt.show()
```

## 示例 5：栅格参数优化

```python
import pandas as pd
import transbigdata as tbd

# 轨迹数据
data = pd.DataFrame({
    'longitude': [114.0, 114.05, 114.1, 114.15],
    'latitude': [22.5, 22.52, 22.54, 22.56]
})

# 初始参数（500米方形栅格）
bounds = [113.9, 22.4, 114.2, 22.7]
initial_params = tbd.area_to_params(bounds, accuracy=500)

# 参数优化（最小化到栅格中心距离）
optimized_params = tbd.grid_params_optimize(
    data,
    initial_params,
    method='centerdist'
)

print("初始参数:", initial_params)
print("优化参数:", optimized_params)
```

## 示例 6：与行政区划结合（500米栅格）

```python
import geopandas as gpd
import transbigdata as tbd

# 加载行政区划数据
districts = gpd.read_file('districts.shp')

# 生成 500米方形栅格
bounds = districts.total_bounds
grid, params = tbd.area_to_grid(bounds, accuracy=500)

# 空间连接
grid_with_district = gpd.sjoin(grid, districts, how='left', predicate='within')
print(grid_with_district.head())
```

## 示例 7：Geohash 编码（备选方案）

当需要跨系统共享栅格ID时，可使用 Geohash 编码。

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd

# 数据
data = pd.DataFrame({
    'longitude': [114.0, 114.01, 114.02, 114.0, 114.01],
    'latitude': [22.5, 22.51, 22.52, 22.5, 22.51],
    'value': [10, 20, 30, 15, 25]
})

# Geohash 编码（precision=6 约等于 1km 精度）
data['geohash'] = tbd.geohash_encode(
    data['longitude'], data['latitude'], precision=6
)

# 按 Geohash 聚合
agg = data.groupby('geohash').agg({
    'value': 'sum',
    'longitude': 'first',
    'latitude': 'first'
}).reset_index()

# 生成几何
agg['geometry'] = tbd.geohash_togrid(agg['geohash'])

# 创建 GeoDataFrame
gdf = gpd.GeoDataFrame(agg, geometry='geometry', crs='EPSG:4326')
print(gdf)
```
