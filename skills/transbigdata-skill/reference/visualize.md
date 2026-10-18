# 可视化功能

`pip install transbigdata keplergl matplotlib geopandas`

底图是 WGS84；GCJ-02/BD-09 数据先转换，否则图层会和底图整体错位。

## Kepler 交互式可视化

### `visualization_data(data, col, accuracy=500, height=500, maptype='point')`
点分布可视化。`col=['lon', 'lat']` 或 `['lon', 'lat', 'count']`。`maptype`: `point` 或 `heatmap`。

### `visualization_trip(trajdata, col, height=500)`
轨迹动画。`col=['lon', 'lat', 'id', 'time']`。

### `visualization_od(oddata, col, accuracy=500, mincount=0)`
OD流向图。`col=['slon', 'slat', 'elon', 'elat']`。

## Matplotlib 静态可视化

### `plot_map(plt, bounds, zoom=12, style=4)`
加载底图。`bounds=[lon_min, lat_min, lon_max, lat_max]`。`style`: 0-6 街道图, 7-12 卫星图。

```python
# 可选: 设置 Mapbox token 获取更好底图
tbd.set_mapboxtoken('your_token')
tbd.set_imgsavepath('./map_cache/')
```

### `plotscale(ax, bounds, textsize=10, compasssize=1, accuracy=2000, rect=[0.06, 0.03])`
添加指北针和比例尺。

## 活动分析

### `plot_activity(stay_data, col, figsize)`
活动时空图。`col=['stime', 'etime', 'group']`。

### `ellipse_params(data, col, confidence=95, epsg=None)`
95%置信椭圆参数。返回 `[中心, 长轴, 短轴, 旋转角, 面积, 扁率]`。

### `ellipse_plot(ellip_params, ax, edgecolor, facecolor)`
绘制椭圆。

### `entropy(sequence)` / `entropy_rate(sequence)`
信息熵 / 熵率。

## 完整示例

```python
import pandas as pd
import geopandas as gpd
import transbigdata as tbd
import matplotlib.pyplot as plt

data = pd.read_csv('taxi_gps.csv')
bounds = [113.75, 22.4, 114.62, 22.86]
params = tbd.area_to_params(bounds, accuracy=500)

data['LONCOL'], data['LATCOL'] = tbd.GPS_to_grid(data['Lng'], data['Lat'], params)
grid_count = data.groupby(['LONCOL', 'LATCOL']).size().reset_index(name='count')
assert grid_count['count'].sum() == len(data), "聚合丢失了记录"
grid_count['geometry'] = tbd.grid_to_polygon([grid_count['LONCOL'], grid_count['LATCOL']], params)
gdf = gpd.GeoDataFrame(grid_count, geometry='geometry', crs='EPSG:4326')

fig, ax = plt.subplots(1, 1, figsize=(12, 10))
tbd.plot_map(plt, bounds, zoom=12, style=4)
gdf.plot(ax=ax, column='count', cmap='YlOrRd', alpha=0.7, legend=True)
tbd.plotscale(ax, bounds=bounds, textsize=10)
plt.title('轨迹点密度 (500m栅格)')
plt.savefig('grid_density.png', dpi=300, bbox_inches='tight')
plt.show()
```

完成判据：栅格计数总和等于输入行数；底图上的点/面与已知地物对齐（偏移数十米以上先查坐标系）。

## 使用建议

- 首次 `plot_map` 会下载底图，建议设置 `set_imgsavepath()` 缓存
- Kepler 可视化在 Jupyter 中效果最佳
- 聚合精度通常 500m 或 1km
